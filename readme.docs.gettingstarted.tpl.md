# {{ repo }}

## Oversikt

Dette er et terraform koderepo for {{ repo }} for automatisert deployment til en Azure landingssone i Skyplattformen. Repoet er etablert som en terraform modul.

- _IT-Løsning_: {{ tag_solution }}
- _Eier_: {{ tag_owner }}

## Repository oversikt

```yml
.
├─ .config/
│  ├─ .GitVersion.yml     ## GitVersion configuration
│  └─ .terraform-docs.yml ## Terraform-docs configuration
├─ .devcontainer/
│  └─ devcontainer.json   ## devcontainer standard konfigurasjon
├─ .github/
│  └─ workflows/          ## github actions
│     └─ ci-{{ env }}.yml ## continous integration pipeline
│     └─ cd-{{ env }}.yml ## continous deploymnet pipeline
│     └─ util.yml         ## utility pipeline
├─ .vscode/               ## Konfigurasjonsfiler for vscode
├─ docs/                  ## dokumentasjon legges her
│  ├─ gettingstarted.md   ## kom i gang informasjon ( <-- Denne filen )
│  ├─ pipeline.md         ## informasjon om default pipelines
│  └─ terraform.md        ## informasjon om terraform oppsett
├─ examples/              ## funksjonelle eksempler på koden legges her
│  └─ simple/
│     └─ main.tf          ## funksjonelt eksempel på bruk
├─ .editorconfig
├─ .gitattributes
├─ .gitignore
├─ .terraform-docs.yml
├─ LICENSE                ## Lisensfil (default MIT)
├─ main.tf                ## iac
├─ outputs.tf             ## iac
├─ variables.tf           ## iac
├─ versions.tf            ## iac
└─ README.md              ## repo readme
```

## Komme i gang

Under er det beskrevet to vanlige måter å arbeide med koden, Lokal utvikling og arbeide via GitHub Codespaces. Ikke alle team kommer til å arbeide med Codespaces som standard.

### Lokal utvikling

For å kunne arbeide med koden er det nødvendig å ha `git` installert lokalt på utviklingsmaskinen.

#### 1. Klone repository

Naviger til en katalog hvor du administrerer koden repoene dine.

I dette eksempelet bruker vi `git:` som drive. Dette er mappet i PowerShell ved å opprette en ny PSDrive som peker til hvor git rotkatalogen er (sjekk `Get-Help New-PSDrive -Examples` for mer info)

```pwsh
New-PSDrive -Name git -PSProvider FileSystem -Root ~/git

cd git:
git clone https://github.com/{{ githubowner }}/{{ repo }}.git
cd {{ repo }}

# Start vscode i denne katalogen
code .
```

Denne kommandoen vil opprette en klone av repoet i `git:/{{ repo }}`

#### 2. Utfør endringen i kode

Opprett en ny branch eller naviger til en eksistrende branch, utfør endringen og push endringen tilbake til GitHub. Opprett en Pull Request for å merge koden tilbake til main.

```bash
git checkout -b feature/min-nye-feature
git add navn-på-endret.fil
git commit -m "added: lagt til ny fil med fantastisk kode"
git push
```

Dette vil trigge kjøring av en ci-{{ env }} pipeline før merging til main.

#### 3. Opprett en Pull Request

Opprett en Pull Request, enten via GitHub UI, vscode integrasjon, GitHub Desktop, lokalt installert GitHub CLI. Det er flere muligheter her.

Beskriv hva PR løser og få denne merget til main og deployet til produksjon.

Prosessen for kodebehandling og deployment kan variere pr team og blir derfor ikke beskrevet her.

#### 4. Slett brancher som er merget

Det er viktig å holde orden i eget hus. Når det er flere som arbeider med brancher er det god hygiene å slette unna gamle brancher som er merget og ikke lenger er aktive.

I GitHub settes det opp en policy som automatisk sletter branchene som blir merget. Sørg for at du sletter lokale brancher som er merget.

### GitHub Codespaces

Dersom man benytter GitHub Codespaces har man ikke behov for lokalt installert git for å utvikle kode, det ligger i codespace konfigurajsonen. Codespaces fungerer direkte i GitHub UI, eller ved å benytte VSCode og en extension for Remote Development (dersom man benytter vscode installert lokalt er det vanlig å ha git installert lokalt uansett).

#### 1. Opprett et codespace

Opprett en ny branch via GitHub UI, velg denne branchen og klikk på Code knappen. Velg Opprett nytt Codespace i denne branchen.

Dette vil starte et nytt codespace som du kan åpne i vscode.

#### 2. Utfør endringen i kode

```pwsh
PS /workspaces/{{ repo }}>
git add navn-på-endret.fil
git commit -m "added: lagt til ny fil med fantastisk kode"
git push
```

Dette vil pushe endringen til branchen i GitHub.

Opprett en Pull Request når endringen er ferdig og du ønsker å merge denne til main.

## Pipeline GitHub Actions

Det er satt opp pipeline støtte for deployment mot landingssone subscription for det miljøet som er bestilt.

Det opprettes ett sett av pipelines pr miljø. Disse heter `cd-<miljø>.yml` og `ci-<miljø>.yml`.

For hvert miljø blir det opprettet en miljøkonfigurasjon i GitHub repoet. Hvert av disse miljøene inneholder pekere og autentisering som gjør det mulig for GitHub Action å kommunisere med riktig Azure subscription med tilhørende rettigheter slik at det er mulig for den samme terraform koden å nå flere subscription.

## Terraform konfigurasjon

I roten av dette repoet ligger det tomme template filer for terraform.
