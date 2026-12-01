# Nový tutoriál

Vytvoř nový výukový materiál podle šablony `navod-sablona.html`.

## Vstupní parametry
Zeptej se na (co už je zřejmé ze zadání, nepotvrzuj znovu):
1. **Název** materiálu
2. **Kategorie** — klíč z `CAT` v `app.jsx` (`web` / `network` / `hardware` / `security` / `prog`), nebo nová kategorie
3. **Složka a název souboru** (kebab-case, bez diakritiky, `.html`), např. `Scratch/chytacka.html`
4. **Badge text** (krátký label: HTML, CSS, NET, HW, SEC, SCR…)
5. **Typ** — `Přehled` / `Návod` / `Tahák` / `Projekt`
6. **Stručný popis** (1 věta pro subtitle a kartu)
7. **Osnova** — jaké sekce/kroky má materiál obsahovat; případně screenshoty

## Postup
1. Zkopíruj `navod-sablona.html` do cílové složky
2. Smaž úvodní komentář šablony a vyplň všechna místa označená `UPRAVIT`
3. Uprav cesty na `../style.css`, `../img/favicon.ico`, `../index.html`
4. Nastav barvu kategorie (z `CAT` v `app.jsx`) v breadcrumbu i v badge
5. Vyplň obsah podle osnovy — styl psaní z CLAUDE.md
   - obrázky ulož do `<složka>/img/<materiál>-<popis>.png`
   - styly jen pro tuto stránku dej do `<style>` v hlavičce, `style.css` neměň
   - výzvy pro pokročilé v `<details>`, s ⭐–⭐⭐⭐, bez řešení a bez přesných názvů bloků/příkazů
6. Přidej kartu do `MATS` v `app.jsx`:
   ```js
   { id:'kratke-id', cat:'prog', badge:'SCR', type:'Projekt', title:'Název', desc:'Popis', href:'Slozka/soubor.html' },
   ```
7. Pokud je kategorie nová, přidej ji do `CAT` (`label`, `color`, `light`, `glow` v oklch) a doplň tabulku barev v CLAUDE.md
8. Volitelně přidej nové pojmy do `GLOSSARY`
9. Spusť `/check-links`, pak commitni všechny změněné soubory
