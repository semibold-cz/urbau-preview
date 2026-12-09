# Náhledy pro klienta (GitHub Pages)

Statický web se dvěma náhledy pro Vlasatice, určený k publikaci na GitHub Pages (samostatné veřejné repo, obsah zrcadlí tuto složku).

- `mapa/` – scrollovací mapa okolí (export artifactu „Lokalita Vlasatice“, verze 3. 12. 2026). Na konci mapy otevírá 3D z `mapa/areal3d/`.
- `3d/` – samostatný 3D náhled lokality (export artifactu „Vlasatice ve 3D“).
- MapLibre je přibalený ve `mapa/vendor/`, three.js a fonty se načítají z CDN (jsDelivr, Google Fonts).
- Stránky mají `noindex` a `robots.txt` zakazuje indexaci.

## Aktualizace

1. Upravit artifact (nebo zdroj v `src/vlasatice/lokalita-3d-mapa` na větvi `feat/vlasatice-webflow-custom-code`).
2. Stáhnout nové `index.html` (a změněné assety) do `preview/mapa` nebo `preview/3d`.
3. Commitnout a pushnout do repa s Pages; GitHub web přegeneruje během ~1 minuty, odkaz zůstává stejný.
