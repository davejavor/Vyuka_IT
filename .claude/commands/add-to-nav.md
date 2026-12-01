# Přidání stránky na rozcestník

Přidej existující HTML soubor na rozcestník (`index.html` → `app.jsx`).

## Vstupní parametry
Zeptej se na (co jde vyčíst ze souboru, jen nabídni k potvrzení):
1. **Cesta k souboru** (např. `hardware/novy-soubor.html`)
2. **Kategorie** — klíč z `CAT`: `web` / `network` / `hardware` / `security` / `prog`
3. **Badge** (krátký label, např. HTML, NET, HW, SCR)
4. **Typ** — `Přehled` / `Návod` / `Tahák` / `Projekt`
5. **Titulek a popis** karty (výchozí: `<h1>` a `.subtitle` ze stránky)

## Postup
1. Přidej záznam do pole `MATS` v `app.jsx`, ke kartám stejné kategorie:
   ```js
   { id:'kratke-id', cat:'hardware', badge:'HW', type:'Návod', title:'Titulek', desc:'Popis', href:'hardware/novy-soubor.html' },
   ```
   `id` musí být unikátní.
2. Pokud kategorie v `CAT` neexistuje, přidej ji (`label`, `color`, `light`, `glow` v oklch) a doplň tabulku barev v CLAUDE.md
3. Zkontroluj, že breadcrumb a badge stránky mají stejnou barvu jako kategorie v `CAT`
4. Commitni `app.jsx` (a CLAUDE.md, pokud se měnil)

`components.js` (`NAV_MENU`) je legacy a stránky ho nenačítají — není potřeba ho upravovat.
