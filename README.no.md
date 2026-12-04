# F10/F11/F18-instruksjonsbok på NBT EVO (ID6) – uten nedgradering

**Laget av:** Haug530D · *English version: [README.md](README.md)*

BMW leverte aldri NBT EVO i 5-serien F10/F11/F18. Ettermonterer du en, viser den innebygde
bruksanvisningen boken til den modellen enheten er kodet som (som regel F06/F12/F13). Da får du den
bilens 3D-modell, utstyr og rattplassering. Den vanlige «løsningen» er å nedgradere fastvaren.

Dette prosjektet får **den originale F10/F11/F18-boken til å virke på NBT EVO med ID6-fastvare**, og gjør mer:

- **Bilkapitlene** kommer fra **F10/F11/F18-boken**. De filtreres på forhånd for *din* bil: modell,
  I-Step etter produksjonsdato, utstyr og venstre- eller høyrestyring.
- **Infotainment-kapitlene** kommer fra **enhetens egen ID6-bok**: iDrive med touchpad, forbindelser,
  Bluetooth, navigasjon, radio, audio, telefon, ConnectedDrive og CarPlay. Boken stemmer dermed med
  skjermen du faktisk har, og ikke med CIC.
- **Søkefunksjonene virker:** trykkpunktene på 3D-bilen, Bildesøk og Stikkordsøk.
- **Alt testes først i RAM på benken.** Etterpå installeres det permanent ved å bytte én enkelt fil,
  med kontrollert sikkerhetskopi og én kommando for å gå tilbake.

Utviklet og verifisert på en F11 530d fra 2010 med NBT EVO på norsk. Andre språk og F10/F18 bør
fungere med samme metode, men er **ikke testet**.

> **Repoet inneholder ikke noe BMW-innhold.** Bøkene, bildene og fastvaren er BMWs opphavsrettslig
> beskyttede materiale. Du bygger resultatet selv fra data du allerede har: F10/F11-boken fra dine egne
> E-Sys/psdzdata-filer, og ID6-boken lest fra din egen enhet.

## ⚠️ Ansvarsfraskrivelse

Bruk helt på eget ansvar.
- **Tilgang:** Metoden krever root-tilgang via SSH til enheten.
- **BMW:** Prosjektet er ikke godkjent av, tilknyttet eller støttet av BMW.
- **Permanent steg:** `/mnt/data` åpnes kort for skriving. En feil der kan gi tom instruksjonsbok, men
  enheten virker ellers som før (se *Tilbake til originalen*).
- **Ikke stopp:** `HmiMain3D`, watchdog eller navigasjonens loopback-driver (`prefix=vstore`).
- **Oppdateringer:** En fremtidig programvareoppdatering av enheten kan legge originalboken tilbake.

## Slik laster enheten boken (kort)

- **Oppstart:** `starter.cfg` kjører `/opt/hmi/scripts/mount_iba_ece.sh`. Skriptet gjør tre ting:
  - Det monterer `/mnt/data/iba.bmw/text-ece/iba_text.iso` på `/mnt/data/iba.bmw/swe1`.
  - Det starter **`/bin/inflator`**, som pakker ut filene fortløpende. Uten den er alle menyer døde.
  - Det lager RAM-lenken `ln -sP /mnt/data/iba.bmw /mnt/data/iba`.

  Ingen kontrollsum eller signatur blir sjekket.
- **Bokvalg:** `HmiMain3D -iba1=/mnt/data/iba/swe1/` leser `no.zip/config.xml`, som velger bokmappe
  etter modellkode (kategori 1, for eksempel F06 = 1360 og F11 = 386).
- **Betingelser:** Alle `<select>/<case>` i alle innholdsfiler evalueres live mot enhetens egen profil
  (modell, I-Step og utstyrskoder). Derfor viser en F06-kodet EVO feil ting. Løsningen er å
  **evaluere betingelsene på forhånd for din bil** og bake resultatet inn i filene.
- **Rattplassering:** Kategori 7 styrer den. `167` er venstrestyrt og `176` er høyrestyrt.
- **2D-trykkpunkter** (`<dyngfx>`) kan ikke hoppe inn på en side som er delt over flere
  innholdsoppføringer, eller på en side som ikke står i noen innholdsfortegnelse. De virker når de peker
  til kapitlets innholdsfil (`.mml`). 3D-trykkpunkter har ikke denne begrensningen.
- **Meny:** Menyen har ingen innholdsfortegnelse. Du kommer inn via flisene i Oversikt, som leder videre
  til innholdsfiler og sider. I tillegg finnes Bildesøk, Stikkordsøk og Animasjoner.

Alle detaljer, funksjonsadresser i `HmiMain3D` og hele testloggen: [docs/FINDINGS_no.md](docs/FINDINGS_no.md).

## Krav

- PC med Windows PowerShell, Python 3.11+ (bare standardbiblioteket) og OpenSSH-klient.
- Nettverk/SSH til enheten (`root@169.254.199.99`, jacinto). Skriptene bruker Qnet for å nå `hu-omap`.
  Eldre algoritmer må slås på: `-o HostKeyAlgorithms=+ssh-rsa -o MACs=+hmac-sha1`.
- F10/F11/F18-bokdata (prosjekt `44062343_f10-f11-f18`) fra dine egne IBAD-filer i psdzdata.
- RAM-disken `/ramdisk/mm` på enheten har cirka 44 MB. Skriptene rydder før hver test.

## Mapper

Skriptene bruker `%USERPROFILE%\Desktop\IBA_Research` som standard. Legg `tools\`, `evo\` og `profiles\` der.

| Sti | Hva |
|---|---|
| `tools/bmw_iba_extractor_v12.py`, `bmw_iba_converter_v10/11.py`, `bmw_iba_builder_v11/12/13.py` | Grunnlag: henter F10/F11-boken fra IBAD-data, konverterer til ID5/ID6-format og bygger grunn-ISO (v1.3) |
| `tools/prefilter.py`, `bmw_iba_builder_v15/18/19*.py` | Betingelser evalueres på forhånd, 3D-trykkpunkter, trykkpunktrettinger, fast bilprofil (v1.9f) |
| `tools/prepare_id6.py`, `bmw_iba_builder_v20/21.py` | Fletter inn ID6-infotainment fra enhetens egen bok (v2.0/v2.1) |
| `tools/elfmap.py`, `adis.py` | Hjelpeverktøy for reversering av `HmiMain3D` (ARM ELF) |
| `evo/evo_iba.ps1` + `iba_tool.sh` | Benktest i RAM: laster opp ISO, monterer, starter inflator, bytter lenke. `-Restore` bytter tilbake |
| `evo/hent_id6.ps1`, `hent_bilder.ps1` | Leser ID6-boken og bildene fra enheten (bare lesing) |
| `evo/evo_permanent.ps1` | Permanent installasjon: `-Status`, `-Backup`, `-Install`, `-Swap`, `-Rollback` |
| `profiles/F11_530d_2010_equipment.tsv` | Eksempel på utstyrsprofil (kategori, kode, EVO-verdi og verdi for bilen) |

## Fremgangsmåte

1. **Grunn-ISO (v1.3).** Bygg den med grunnverktøyene fra dine F10/F11-IBAD-data. Rekkefølgen er
   `extractor_v12` → `converter_v10` → `converter_v11` → `builder_v11` → `builder_v12` → `builder_v13`.
   Disse stegene er fra første fase av prosjektet. Se `--help` i hvert skript.
2. **Les enhetens profil.** `bmw_iba_builder_v18.py` lager en test-ISO med en *PROFIL-TEST*-side. Siden
   viser JA/nei for hver utstyrskode boken bruker. Last den med `evo\evo_iba.ps1`: sett enheten på
   engelsk først og bytt til norsk når skriptet sier AKTIV. Ta bilder av siden.
3. **Lag bilprofilen din.** Kopier `profiles/F11_530d_2010_equipment.tsv`. Fyll kolonnen `EVO` med
   verdiene fra testsiden. Sett `forslag_F11` til JA eller nei etter bilens utstyr (FA/SA-koder).
   Tom celle betyr at EVO-verdien beholdes.
4. **Bygg v1.9f (bildelen) og test den på benken:**
   `python tools\bmw_iba_builder_v19f.py --input <v1.3-iso> --profile <din tsv> --out F11_Builder_v19f`.
   Legg til `--any-source` hvis v1.3-ISO-en din ikke er byte-identisk med referansen. Fila heter
   `F11_TEST_iba_text_v19.iso`, så gi den nytt navn til `..._v19f.iso`.
5. **Hent ID6-boken** (bare lesing):
   1. Kjør `evo\hent_id6.ps1`.
   2. Kjør `python tools\prepare_id6.py docs --f11-iso F11_Builder_v19f\F11_TEST_iba_text_v19f.iso`.
   3. Kjør `evo\hent_bilder.ps1`.
   4. Kjør `python tools\prepare_id6.py images`.
6. **Bygg v2.1 og test den på benken:**
   1. Kjør `python tools\bmw_iba_builder_v21.py --input <v1.3-iso> --profile <din tsv> --out F11_Builder_v21`.
   2. Gi fila nytt navn til `..._v21.iso`.
   3. Kjør `evo\evo_iba.ps1 -Iso F11_Builder_v21\F11_TEST_iba_text_v21.iso`.

   Med `-BootTest` monteres den på samme måte som oppstartsskriptet gjør (`mount -t udf`).
7. **Installer permanent** når alt er verifisert:
   1. `evo\evo_permanent.ps1 -Backup` laster ned original-ISO-en (ca. 1,3 GB) til `Backup_original\`
      med SHA256.
   2. `evo\evo_permanent.ps1 -Install` åpner `/mnt/data` for skriving, laster opp ISO-en din som
      `iba_text.iso.new`, laster den ned igjen for å kontrollere den og lukker `/mnt/data`.
   3. Originalen er montert og kan ikke omdøpes («Resource busy»). Sett derfor HMI-en på RAM-kopien
      først med `evo\evo_iba.ps1 -Iso ...v21.iso`. Kjør deretter `evo\evo_permanent.ps1 -Swap`. Den
      kontrollerer `.new` på nytt, stopper original-inflator og avmonterer originalen. Så bytter den
      navn fra `iba_text.iso` til `.orig` og fra `.new` til `iba_text.iso`, og lukker `/mnt/data` igjen.
   4. Slå strømmen av og på. Enheten laster boken din selv ved hver oppstart.

**Andre biler:** `tools/hotspot_retarget_v19d.json` er laget for denne bilens profil. Med en annen
profil bygger du v1.9 først og lager fila på nytt:
`python tools\gen_retarget.py <v19-iso> tools\hotspot_retarget_v19d.json hotspots.tsv`.

### Tilbake til originalen
Kjør `evo\evo_permanent.ps1 -Rollback` og slå strømmen av og på. Originalen ligger på enheten som
`iba_text.iso.orig` og på PC-en i `Backup_original\`.

Alle skript spør før de skriver noe, og sier hva de endrer.

## Ikke gjort / kjente begrensninger
- **3D-modell:** Det finnes ingen ekte F10/F11-3D-modell i fastvaren. F06-modellen vises med
  F06-koordinater på trykkpunktene. F31-modellen kan bare vises hvis en lenke lages før `HmiMain3D`
  starter. Det krever en endring ved oppstart, og den er ikke med.
- **Animasjoner:** BMW laget aldri noen for F10/F11, og ID6-animasjonene er ikke lagt inn.
- **Android Auto:** finnes ikke i ID6-boken, som er fra 2018.
- **Testomfang:** Bare norsk, F11 Touring og én enhet er testet.

## Kreditering
Research, testing og bil: **Haug530D**. Analyse, skript og dokumentasjon er laget med hjelp av Claude
(Anthropic). Takk til forumet *Bimmers*.

## Lisens
Kode og dokumentasjon: MIT (se [LICENSE](LICENSE)). BMW, BMWs instruksjonsbøker, bilder og fastvare
tilhører BMW AG. De dekkes **ikke** av lisensen og er ikke inkludert.
