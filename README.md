# 4MX — formmix

Eenpagina-website voor 4MX (formmix): productdesign, engineering, projectmanagement en levering.

## Inhoud

- `index.html` — de volledige website (HTML, CSS en JavaScript in één bestand)
- `images/` — de foto's: `hero.jpg` plus één foto per project

## Lokaal bekijken

Open `index.html` in een browser.

## Online zetten met GitHub Pages

1. Zet deze bestanden in een repository op GitHub.
2. Ga in de repository naar **Settings → Pages**.
3. Kies bij **Source**: `Deploy from a branch`, branch `main`, map `/ (root)`.
4. Na een minuut staat de site op `https://<gebruikersnaam>.github.io/<repository>/`.

## Teksten of foto's aanpassen

De projecten staan onderin `index.html` in de lijst `const projects = [ ... ]`.
Elk project heeft `img` (pad naar de foto), `title`, `line` (de korte zin) en `text` (de tekst in het venster).
Een foto vervangen: zet de nieuwe afbeelding in `images/` en pas het pad in `img` aan.
