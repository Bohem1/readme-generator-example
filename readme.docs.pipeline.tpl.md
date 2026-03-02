# {{ repo }}

## Pipeline

Dette er et terraform koderepo for {{ repo }} for automatisert deployment til en Azure landingssone i Skyplattformen. Repoet er etablert som en terraform modul.

- _IT-Løsning_: {{ tag_solution }}
- _Eier_: {{ tag_owner }}

## Pipeline oversikt

```yml
.
├─ .github/
│  └─ workflows/          ## github actions
│     └─ ci-{{ env }}.yml ## continous integration pipeline
│     └─ cd-{{ env }}.yml ## continous deploymnet pipeline
│     └─ util.yml         ## utility pipeline
├─ ....
```

Dette repoet inneholder to ferdige pipeliner som leverer utviklingsstøtte fra første stund, `ci-env.yml` og `cd-env.yml` blir opprettet og knyttet til det miljøet man har bestillt en landingssone for. De fleste team vil starte med et FoU miljø og da vil pipelinene hete `ci-fou.yml` og `cd-fou.yml`.

Pipelinene inneholder steg for å sette opp terraform konfigurasjonen til å benytte remote state fil som lagres på en Storage account i subscripitonet til landingssonen.
Autentiseirngen er også satt opp til å benytte den miljøe spesifikke `Managed Identity` opprettet for hver landingssone.

Vi anbefaler at de blir liggende selv om man ikke benytter dem. Alle team kan opprette egne pipelines, men autentiseringen og oppsettet av terraform bør beholdes i nye filer.

I større konfigurasjoner kan det være naturlig å dele koden sin inn i en miljøspesifikk struktur. Opprett katalogen `./environments` og opprett egne ktaloger for miljøene man har under denne. Dupliser koden fra roten av repoet inn i hver av disse katalogene. Tilpass koden til hvert miljø slik at den gjenspeiler den konfigurasjonen som er nødvendig.

```yml
.
├─ environments/
│  ├─ fou/
│  │  └─ main.tf, versions.tf, variables.tf, outputs,tf
│  ├─ atm/
│  │  └─ main.tf, versions.tf, variables.tf, outputs,tf
│  └─ prod/
│     └─ main.tf, versions.tf, variables.tf, outputs,tf
├─ ....
```

For å støtte en slik struktur i koden må man endre på pipeline konfigurasjonen slik at terraform konfigurasjonen blir lest fra riktig katalog for riktig miljø.

Dette kan man gjøre på to måter

- endre verdien i `working-directory=./environmnets/{{ env }}` i stegene i github actions
- benytte terraform argumentet `-chdir=./environmnets/{{ env }}` i de samme stegene
