# {{ repo }}

## Oversikt

Dette er et terraform koderepo for {{ repo }} for automatisert deployment til en Azure landingssone i Skyplattformen. Repoet er etablert som en terraform modul.

- _IT-Solution_: {{ tag_solution }}
- _Owner_: {{ tag_owner }}

## Repository oversikt

```yml
.
├─ .config/
│  ├─ .GitVersion.yml       ## GitVersion configuration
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

Version 2 av repo oppsettet

```php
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
├─ LICENSE                  ## Lisensfil (default MIT)
├─ main.tf                  ## iac
├─ outputs.tf               ## iac
├─ variables.tf             ## iac
├─ versions.tf              ## iac
└─ README.md                ## repo readme (denne filen)
```

## Komme i gang

### Lokal utvikling

For å kunne arbeide med koden er det nødvendig å ha `git` installert lokalt på utviklingsmaskinen.

#### 1. Klone repository

Naviger til en katalog hvor du administrerer koden repoene dine, i dette eksempelet bruker vi `git:` som drive. Dette er mappet i PowerShell ved å opprette en ny PSDrive som peker til hvor git rotkatalogen er (sjekk `Get-Help New-PSDrive -Examples` for mer info)

```pwsh
New-PSDrive -Name git -PSProvider FileSystem -Root ~/git

cd git:
git clone https://github.com/{{ githubowner }}/{{ repo }}.git
cd {{ repo }}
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

Dette vil trigge kjøring av en ci-{{ environment }} pipeline før merging til main.

#### 3. Opprett en Pull Request

Opprett en Pull Request, enten via GitHub UI, vscode integrasnon, lokalt installert gh cli.

Beskriv hva PR løser og få denne merget til main og deployet til produksjon.

Prosessen for kodebehandling og deployment kan variere pr team og blir derfor ikke beskrevet her.

#### 4. Slett brancher som er merget

Hold orden i eget hus ved å slette unna brancher som er merget.
