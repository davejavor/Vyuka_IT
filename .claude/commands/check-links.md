# Kontrola odkazů a konzistence

Zkontroluj, že odkazy, cesty a rozcestník jsou konzistentní.

## Kontroly
1. `grep -rn 'style.css' . --include='*.html'` — soubory v kořeni `style.css`, ve složkách `../style.css`
2. `grep -rn 'favicon.ico' . --include='*.html'` — totéž (`img/…` vs `../img/…`)
3. `grep -rn 'index.html' . --include='*.html'` — breadcrumb ve složkách vede na `../index.html`
4. `grep -rln 'navody-print.css\|components.js' . --include='*.html'` — nic by nemělo najít (legacy)
5. Každý `href` v `MATS` (`app.jsx`) odkazuje na existující soubor
6. Každé `cat` v `MATS` existuje v `CAT`; `id` jsou unikátní
7. HTML soubory ve složkách, které NEJSOU v `MATS` (kromě šablony a pracovních kopií typu `* - kopie.html`) — vypiš je
8. Lokální obrázky (`<img src>`) v každé stránce existují
9. Barva breadcrumbu a badge odpovídá barvě kategorie v `CAT`
10. Každá stránka má patičku s licencí CC BY-SA 4.0

Vypiš zjištěné nesrovnalosti a nabídni opravu — nic neopravuj bez potvrzení.
