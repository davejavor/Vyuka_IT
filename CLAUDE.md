# IT Návody — Projektový kontext pro Claude Code

## Co je tento projekt
Statický web na GitHub Pages s výukovými materiály z informatiky pro žáky 7.–9. třídy Montessori ZŠ Archa.
URL: https://jadelab.cz/Vyuka_IT/ (také https://davejavor.github.io/Vyuka_IT/)

## Struktura repozitáře

```
├── index.html              # Rozcestník — jen kostra, obsah renderuje app.jsx
├── app.jsx                 # React rozcestník: kategorie (CAT), materiály (MATS), slovníček (GLOSSARY)
├── style.css               # Sdílený stylesheet VŠECH stránek (proměnné, světlý/tmavý režim, tisk)
├── navod-sablona.html      # Šablona pro nové materiály (REFERENČNÍ VZOR)
├── components.js           # Starý Web Component <site-nav> — žádná stránka ho nenačítá (legacy)
├── navody-print.css        # Starý stylesheet — žádná stránka ho nepoužívá (legacy)
├── tweaks-panel.jsx        # Pomocný panel (nepoužívá se v obsahu)
├── CLAUDE.md               # Tento soubor
├── .claude/commands/       # Slash příkazy (/new-tutorial, /add-to-nav, /check-links)
│
├── web/                    # HTML, CSS, GitHub tutoriály
├── network/                # IP, DNS, protokoly, internet
├── hardware/               # Logická hradla, micro:bit, Raspberry Pi, 3D tisk
├── bezpecnost/             # Digitální stopa, metadata, hesla, phishing
├── Scratch/                # Scratch projekty (kategorie Programování), obrázky v Scratch/img/
└── img/                    # Favicony a ikony
```

Obrázky k materiálu patří do podsložky `img/` vedle HTML souboru (např. `Scratch/img/chytacka-*.png`), pojmenované `<materiál>-<popis>.png`.

## Navigace a rozcestník

Rozcestník (`index.html`) je React aplikace načítaná přes Babel z CDN. Veškerý obsah je v `app.jsx`:

- `CAT` — kategorie: klíč, `label`, `color`, `light`, `glow` (barvy v oklch). Sekce na rozcestníku se generují automaticky z `CAT`; kategorie bez materiálů se nezobrazí.
- `MATS` — karty materiálů: `{ id, cat, badge, type, title, desc, href }`. `type` je jedno z: `Přehled`, `Návod`, `Tahák`, `Projekt`.
- `GLOSSARY` — slovníček pojmů `{ term, tag, cat, def }`.

Jednotlivé stránky nemají společné menu — mají vlastní hlavičku s breadcrumbem (`IT Návody / Kategorie / Název`) zpět na rozcestník.

### Přidání nové stránky:
1. Zkopíruj `navod-sablona.html` do správné složky a vyplň místa označená `UPRAVIT`
2. Uprav cesty na `../style.css`, `../img/favicon.ico`, `../index.html`
3. Přidej záznam do `MATS` v `app.jsx` (případně novou kategorii do `CAT`)
4. Volitelně přidej nové pojmy do `GLOSSARY`

## Barvy kategorií (z `CAT` v app.jsx)

| Klíč | Label | Barva |
|---|---|---|
| `web` | Web | `oklch(48% 0.22 228)` |
| `network` | Sítě | `oklch(46% 0.19 162)` |
| `hardware` | Hardware | `oklch(46% 0.19 295)` |
| `security` | Bezpečnost | `oklch(50% 0.21 38)` |
| `prog` | Programování | `oklch(55% 0.16 85)` |

Stejnou barvu použij v breadcrumbu a badge stránky. Badge: `color:<barva>; background:<light>; border:1px solid <barva> / 30%`.

## HTML konvence pro materiály

Vzorem je vždy `navod-sablona.html`. Kostra stránky:

```html
<head>
  <title>Název | IT Návody</title>
  <link rel="icon" href="../img/favicon.ico">
  <!-- Google Fonts: Plus Jakarta Sans + IBM Plex Mono -->
  <link rel="stylesheet" href="../style.css">
  <script>/* obnovení tmavého režimu z localStorage */</script>
</head>
<body>
  <header class="site-header">  <!-- breadcrumb + tlačítka Tisknout / Tmavý -->
  <div class="doc-wrap">
    <header class="doc-header"> <!-- .badge, h1, .subtitle -->
    <!-- obsah: section.section, hr.section-divider … -->
    <footer>Autor: David · Montessori ZŠ Archa · CC BY-SA 4.0</footer>
  </div>
  <script>/* toggleDark() */</script>
</body>
```

### Dostupné CSS třídy (ze style.css):
- `.section` — ohraničená sekce, `hr.section-divider` — oddělovač
- `.tip` / `.info` — zelený box (💡), `.warning` — žlutý box (⚠️)
- `ol.steps` — číslované kroky s kroužky
- `.step-row` + `.step-num` — samostatný řádek kroku
- `.two-col` — dvousloupcový layout (v tisku jeden sloupec)
- `.info-grid` + `.info-card` — mřížka karet
- `table.truth-table` — kompaktní pravdivostní tabulka
- `<details>/<summary>` — rozbalovací sekce (při tisku se rozbalí)
- `.no-print` — skryje se při tisku
- `<pre><code>` — code block

Styly specifické pro jednu stránku (např. vykreslené Scratch bloky, `figure`) patří do `<style>` v hlavičce té stránky, ne do `style.css`.

## Styl psaní

- **Jazyk**: čeština
- **Osoba**: první osoba množného čísla ("ukážeme si", "projdeme"); pokyny žákovi v tykání ("přidej", "vyzkoušej")
- **Tón**: stručný, konkrétní, přátelský — bez formálností
- **Příklady**: vždy konkrétní, ne abstraktní
- **Struktura**: krátké odstavce, hodně ukázek, vizuální oddělení sekcí
- **Výzvy pro pokročilé**: v `<details>`, s obtížností ⭐–⭐⭐⭐, bez hotových řešení a bez přesných názvů bloků — jen cíl a návodná otázka

## Tisk

- Tlačítko tisku je v hlavičce stránky (skryje se při tisku)
- `<details>` se při tisku automaticky rozbalí
- Layout optimalizovaný pro A5
- Prohlížeč: Chrome — zapnout "Barvy a obrázky na pozadí"

## Důležitá pravidla

- VŽDY použij `navod-sablona.html` jako referenční vzor pro nové materiály
- NIKDY neupravuj `style.css` bez explicitního pokynu
- Po vytvoření nového materiálu VŽDY přidej kartu do `MATS` v `app.jsx`
- Relativní cesty: soubory ve složkách používají `../` prefix
- Licence: CC BY-SA 4.0 — patička v každém souboru
- `components.js` a `navody-print.css` jsou legacy — nové stránky je nepoužívají
