![Skjermdump av TextMate](https://github.com/oivron/coding-without-seeing/blob/master/img/TextMate.png)

TextMate er en kildekode-editor for macOS som støtter en rekke programmeringsspråk.

## Installasjon
TextMate installeres på vanlig måte fra https://macromates.com/.

## Programmering i Python
Vær klar over at macOS leveres med Python 2. Det anbefales at du installerer Python 3 i tillegg, til bruk for dine egne programmer. Operativsystemet kan være avhengig av Python 2, og du bør derfor ikke fjerne versjon 2. Python 3 kan lastes ned fra: https://www.python.org/downloads/mac-osx/.

Etter installasjon av Python 3, gjør du følgende for at programmene du lager skal bruke Python 3 i stedet for Python 2, som fremdeles vil være standard Python-versjon på Mac-en:
- Åpne TextMate.
- Gå inn i menyen **TextMate** og velg **Preferences**. Velg deretter fanen **Variables**.
- Velg pluss-symbolet for å legge til en ny variabel. Gi variabelen navn=**TM_PYTHON** og verdi=**/usr/local/bin/python3.8** (eller tilsvarende avhengig av hvilken versjon du installerte). Pass på å krysse av avkryssingsboksen foran navn/verdi i lista.
- For å få bekreftet at programmene dine bruker Python 3 i stedet for 2, kan du lage følgende testprogram:

    ```
    import sys
    print(sys.version_info)
    ```

- Lagre filen (for eksempel som versjon.py) og kjør programmet med **Command+R**. Resultatet vil se omtrent slik ut:
    ```
    sys.version_info(major=3, minor=8, micro=5, releaselevel=’final’, serial=0)
    ```
 
Dette betyr altså at TextMate bruker Python versjon 3.8.5.

## Bruk
Python-filer kan kjøres med Cmd+R. Programmene blir da kjørt i et eget vindu. Men dette er problematisk for kode som ber om brukerinput. I stedet bør du kjøre programmene dine i appen Terminal (**Cmd+Shift+R**) som er installert som standard i macOS.

## Tilrettelegging for elever med synsnedsettelse
### Tilpasningsmuligheter
- Rundt 20 ulike fargeoppsett.
- Zoom (kun i editorvindu). Ikke egentlig zoom. Veksler mellom maksimert vindu og normalt vindu. Nesten det samme som fullskjermmodus.
- Font bigger/smaller. Endrer skriftstørrelsen i editor-vinduet. (**CMD+PLUSS/CMD+MINUS**)
- Mange hurtigtaster.
### Forstørring og kontrast
- TextMate vil egne seg med moderat forstørrelse ved hjelp av Zoom (**Systemvalg > Tilgjengelighet > Zoom**).
- Invertering av farger (**Systemvalg > Tilgjengelighet > Skjerm > Skjerm**). Dette er kanskje ikke så aktuelt. Det kan være bedre å endre fargeoppsettet i TextMate (**View > Theme**).
- Økt kontrast (**Systemvalg > Tilgjengelighet > Skjerm > Skjerm**).
### VoiceOver
- Det er ikke testet grundig, men ser ut til at VoiceOver fungerer bra.
- Vær oppmerksom på at det blir stående en 0 (null) på slutten av hver linje på leselist.
- VO+Pil opp/ned blar i teksten i terminalvinduet.

## Detaljer
<details>
<summary>Klikk for å utvide.</summary>

### Versjonsinfo
- macOS 10.15.6
- TextMate 2.0.6
- Python 3.8.5
</details>