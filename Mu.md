![Skjermdump av Mu editor](https://github.com/oivron/coding-without-seeing/blob/master/img/mu.png)

Mu editor er en app som lar deg programmere Python i forskjellige sammenhenger. Viktigst her er kanskje Python for micro:bit og «vanlig» Python. Mu kan dessuten brukes til å lage enkle nettsider.

## Hurtigtaster
Oversikt over hurtigtaster: https://codewith.mu/en/tutorials/1.0/shortcuts.

## Tilrettelegging for elever med synsnedsettelse

### Tilpasningsmuligheter
- Zoom av editor-vinduet (Ctrl++ / Ctrl+-)
- 3 ulike fargeoppsett (F1)

#### Forstørring og kontrast
Løsningen selv gir ganske god kontrast, enten du velger mørkt eller lyst fargeoppsett. Windows Høykontrast påvirker ikke Mu. Det gjør derimot Windows Fargefiltre.

Moderat bruk av Windows Forstørrelsesprogram kan egne seg. Vær oppmerksom på at Zoom-funksjonen i Mu bare forstørrer selve editor-området. Knappene blir ikke forstørret. Samtidig har Mu ganske mange hurtigtaster slik at det ikke er nødvendig å bruke knappene.

#### Skjermleser
Både JAWS og NVDA kan brukes, men vil ikke fungerer i alle sammenhenger.
- Bruk av piltaster i koden fungerer fint. Både tale og leselist viser innholdet i koden.
- Navigering med leselist fungerer fint.
- Det ser ut til at markørhenterne fungerer.
- Code completion fungerer dårlig med skjermleser. Det fører gjerne til at skjermleseren henger. Du får brukt denne funksjonaliteten, men det fører til at skjermleseren (i hvert fall leselist) henger etter bruk. Dette kan løses ved å bruke Alt+Tab to ganger.
- Funksjonen Check code (F2) brukes for å kontrollere koden for feil. Check code er ikke synlig for leselist eller tale. Dermed finnes det ingen måte å kontrollere syntaks på.
- Kjøring av kode fungerer fint. Fokus flyttes automatisk til terminal-delen av Mu. Output fra programmet leses enkelt med leselist, men ikke med tale.
- Toggle REPL (Ctrl+Shift+I) kan vise feilmeldinger direkte på for eksempel micro:bit. Informasjonen fra REPL vises på leselist, men ikke med tale.

## Detaljer
<details>
<summary>Klikk for å utvide.</summary>

### Versjonsinfo
- Mu 1.1.0-alpha2
- Windows 10.2004
- NVDA 2020.2
- JAWS 2021.2011
</details>