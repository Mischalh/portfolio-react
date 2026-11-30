# Online zetten (GitHub Pages)

De site is klaar voor GitHub Pages met het eigen domein **mischaleijder.nl**
(`public/CNAME` wordt automatisch meegenomen in de build).

## Het 404-probleem en de oplossing

React Router regelt pagina's in de browser. GitHub Pages kent alleen echte bestanden:
als iemand direct naar `mischaleijder.nl/werk/kryst` gaat, bestaat dat bestand niet,
en geeft GitHub een 404.

**Oplossing:** `npm run build` kopieert `index.html` ook naar `404.html`. GitHub Pages
toont bij een onbekend pad `404.html`, dus laadt de app alsnog, en React Router toont
de juiste pagina. Echt onbekende URL's tonen de eigen 404-pagina van de site.

## Stappen

1. `npm run build`
2. De inhoud van `dist/` is de complete website.
3. Publiceren kan op twee manieren:
   - **Handmatig:** zet de inhoud van `dist/` op de branch die GitHub Pages serveert.
   - **Automatisch (aanbevolen):** een GitHub Actions-workflow die bij elke push
     `npm ci && npm run build` draait en `dist/` publiceert. Zet in de repo onder
     *Settings → Pages* de bron op "GitHub Actions".

Altijd eerst lokaal controleren met `npm run preview`.
