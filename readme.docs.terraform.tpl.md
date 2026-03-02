# {{ repo }}

```yml
.
├─ .config/
│  ├─ .GitVersion.yml.      ## GitVersion configuration
│  └─ .terraform-docs.yml   ## Terraform-docs configuration
├─ .github/
│  └─ workflows/            ## github actions
│     ├─ ci-{{ environment }}.yml     ## continous integration pipeline
│     ├─ cd-{{ environment }}.yml     ## continous deploymnet pipeline
│     └─ util.yml           ## utility pipeline
├─ .vscode/                 ## Konfigurasjonsfiler for VSCode ligger her
├─ docs/                    ## ytterligere dokumentasjon legges her
│  ├─ readme.md             ## generell oversikt (<-- Denne filen)
│  ├─ readme.codespaces.md  ## informasjon om bruk av codespaces
│  ├─ readme.pipeline.md    ## informasjon om default pipelines
│  └─ readme.terraform.md   ## informasjon om terraform oppsett
├─ environments/            ## Denne strukturen kan man opprette ved behov
│  └─ {{ environment }}/    ## Gjenbruk godkjente miljønavn
│     ├─ main.tf            ## hovedkonfigurasjon for terraform modulen
│     ├─ ...                ## andre tf filer
│     └─ readme.md          ## dokumentasjon om denne konfigurasjonen
├─ examples/                ## funksjonelle eksempler på koden legges her
│  └─ simple/
│     └─ main.tf            ##  funksjonelt eksempel på bruk
├─ .editorconfig
├─ .gitattributes
├─ .gitignore
├─ LICENSE                ## Lisensfil (default MIT)
├─ main.tf                ## iac
├─ outputs.tf             ## iac
├─ variables.tf           ## iac
├─ versions.tf            ## iac
└─ README.md              ## repo readme (denne filen)
```

## Terraform konfigurasjon

I roten av dette repoet ligger det tomme template filer for terraform.

En av de første oppgavene teamet har i en ny landingssone er å angi subnet man kan benytte for å deploye tjenester inn i. Denne konfigurasjonen er kommentert ut i eksempelet i repoet.

### Providers

For å kommunisere med Azure Resource Manager (ARM) APIet benytter terraform en egen provider for dette, `azurerm` provideren. Denne må konfigureres med de rette parameterne for å kunne kommunisere med subscriptionet i landingssonen.

Konfigurasjonen er todelt, noe er angitt i `versions.tf` filen direkte. Dette er typisk versjonen av provideren man ønsker å benytte. Andre deler av konfigurasjoen blir håndtert i pipelinen for gjeldende miljø. her ligger subscription_id, storage account for terraform state fil. Nok konfigurasjon til å kunne deploye ved første forsøk.

### Ressurser

Ressurser blir definert med egne ressurs blokker i konfigurasjonen. Alle ressurser som kan benyttes for Azure RM APIet er knyttet opp mot prefikset `azurerm_`.

Alle ressurser som kan benyttes er beskrevet i [dokumentasjonen](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs) til provideren.

### Variabler

Definer variabler i filen `variables.tf` for hver modul. Dette gjør det enklere å få oversikt over hva som er satt og hva som er forventet input til hver modul.

Eksempel på en string variabel. Dersom det ikke angis noe annet vil default verdien for denne variabelen være `FOU`

```hcl
variable "environment" {
  description = "Angi hvilket miljø som skal benyttes"
  type        = string
  default     = "FOU"
}
```

Det er mulig å validere variabler ved å benytte en validation blokk. Under condition kan man benytte terraform funksjonskall for å validere input til variablene.
I eksempelet under validerer vi input mot et sett med gyldige verdier. Variabelen må matche en av disse for at konfigurasjonen skal være gyldig.

```hcl
variable "environment" {
  description = "Angi hvilket miljø som skal benyttes"
  type        = string
  default     = ""

  validation {
    condition     = contains(["FOU", "UTV", "ATM", "STM", "PROD"], var.environment)
    error_message = "Miljø må angis som FOU, UTV, ATM, STM eller PROD"
  }
}
```

### Terraform moduler

Terraform opererer med begrepet moduler. En modul er i utgangspunktet bundet til terraform konfigurasjon i en enkelt katalog. Terraform leser kun koden fra gjeldende katalog dersom man ikke peker konfigurasjonen til å lese fra en annen katalog.

I repoet vil alle `*.tf` filer utgjøre default modulen av konfigurasjonen.
Etter hvert som konfigurasjonen blir større og man ønsker å kunne gjenbruke enkelte konfigurasjoner vil de aller fleste benytte flere moduler i koden sin.

For å benytte moduler i konfigurasjonen er det anbefalt å opprette en katalog i rotmodulen som heter `./modules/` og opprette modulene som egne kataloger under denne `./modules` katalogen. Slike moduler kalles for submodule.

En modul trenger å inneholde minimum en enkelt `main.tf` fil, men vi anbefaler å opprette

- `main.tf` fil til ressurskallene
- `variables.tf` til å beskrive alle variabler (input variabler til modulen)
- `locals.tf` fil for å administrere alle de lokale variabelene innenfor en module eller submodul
- `outputs.tf` fil til å beskrive alle output variabler fra modulen.

Input variabler sendes inn fra hovedmodulen og gjør submodulen konfigurerbar ved behov.

Ouput variabler kan leses fra hovedmodulen og benyttes videre i konfigurajsonen.

Dersom man oppretter en `App Service` som en submodul (`./modules/appservice`) er det en ide å beskrive url som opprettes og sende denne tilbake til hovedmodulen slik at den kan bli skrevet ut til pipeline eller til konsollet som informasjon til brukeren av koden.

En felle mange går i når man starter å skrive koden som moduler er å lage moduler for de minste ting. Glanseksempelet er at man oppretter en modul for å lage ressursgrupper. Det er ikke en god bruk av tid. Legg heller inn de nødvendige ressursene i samme modul der det er naturlig. Alle ressurser som opprettes må eksistere i en ressursgruppe. Enten opprett denne på forhånd og send inn id som en inputvariabel eller opprett denne i submodulen for `App Servicen`.

Siden terraform leser alle `*.tf` filer i en modul kan man enkelt dele opp konfigurasjoen i flere filer. Det er ikke uvanlig at man oppretter

- `main.tf` for hoveddelen av konfigurasjonen
- `iam.tf` for å administrere til IAM features
- `subnet.tf` for å administrere subnet funksjonalitet

En fordel med å splitte opp konfigurasjonen i flere filer er at man minimerer merge konflikter dersom flere arbeider med samme modul samtidig.

## Arbeide med flere miljøer

Terraform koden benytter variabler til å støtte DRY prinsippet mellom miljøer. For Variabler kan angis på flere måter (se terraform dokumentasjonen for mer informasjon).
Ut av boksen er dette repositoriet satt opp til å ha en kodebase som er identisk på tvers av miljøene som bygges. Dette vil fungere for de aller fleste team til å begynne med.

Etter hvert som man ser behovet for å kunne ha større forskjeller mellom et UTV og et PROD miljø er det anbefalt å endre repositoriet til å støtte dette bedre.

I større konfigurasjoner kan det være naturlig å dele koden sin inn i en miljøspesifikk struktur. Opprett katalogen `./environments` og opprett egne ktaloger for miljøene man har under denne. Dupliser koden fra roten av repoet inn i hver av disse katalogene. Tilpass koden til hvert miljø slik at den gjenspeiler den konfigurasjonen som er nødvendig.

```yml
.
├─ environments/
│  ├─ fou/
│  │  └─ main.tf, readme.md (versions.tf, variables.tf, outputs,tf)
│  ├─ atm/
│  │  └─ main.tf, readme.md (versions.tf, variables.tf, outputs,tf)
│  └─ prod/
│     └─ main.tf, readme.me (versions.tf, variables.tf, outputs,tf)
├─ examples/                ## funksjonelle eksempler på koden legges her
│  └─ simple/
│     └─ main.tf            ##  funksjonelt eksempel på bruk
├─ ....
```

For å støtte en slik struktur i koden må man endre på [pipeline konfigurasjonen](./readme-pipeline.md) slik at terraform konfigurasjonen blir lest fra riktig katalog for riktig miljø.

Dette kan man gjøre på to måter

- endre verdien `working-directory=./environmnets/{{ environment }}` i stegene github actions benytter tilhørende hvert miljø
- benytte terraform argumentet `-chdir=./environmnets/{{ environment }}` i de samme stegene
