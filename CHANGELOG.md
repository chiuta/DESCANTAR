# Changelog

## 1.5.1 — 2026-12-27

- fff-kit 1.8.5: bara de zoom nu mai acoperă controale; anularea importului și sincronizarea nu mai pierd date.

## 1.5.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.
- Instalabilă ca aplicație (PWA): manifest, icoane-monogramă și service worker; după prima deschidere funcționează și offline. Deschisă din fișier (file://) rămâne la fel ca înainte.
- fff-kit 1.8.3 (sursa din hub, reinjectată): modulul quality — dialogul „Calitate și securitate” se deschide și la #/calitate, fără să încurce routerul aplicației.

## Neversionat — 2026-12-13 (remedieri P0)

- Corectată eticheta: descântecele sunt compuse de autor, nu «tradiționale» culese (meta descriere, JSON-LD, app.json, package.json, README în 8 limbi, nota din aplicație în 8 limbi).
- Disclaimer vizibil în fila Descântece (8 limbi): compuse, nu vindecă, medic, 112.

## 1.4.5 — 2026-12-13

- Reparat: scriptul principal era blocat de propriul CSP (hash SHA-256 rămas în urmă după relicențierea Apache-2.0), iar aplicația nu mai pornea; hash-ul a fost recalculat.
- CI: permisiuni minime (`contents: read`), acțiuni fixate pe SHA.
- SEO: `canonical`, Open Graph, Twitter Card, JSON-LD `WebApplication`, `robots.txt` și `sitemap.xml`, `meta referrer`.

## 1.4.4 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 1.4.3 — 2026-11-19

- Cu valori corupte în stocarea browserului (de exemplu `null` sau `[]` la cheia limbii), aplicația nu mai cade la pornire: indicele limbii se validează ca număr întreg, iar citirea din stocare întoarce valoarea implicită când tipul valorii citite nu se potrivește (constatat de bateria adversarială din 19 noiembrie 2026)

## 1.4.2 — 2026-11-17

- Older-browser compatibility (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kit 1.8.0 brings the compatibility layer (fallbacks for APIs missing in old engines), and JavaScript syntax newer than ES2017 was replaced with equivalent forms where it existed; newer regular expressions and `import()` go through fallbacks. No functional changes intended. Verified with an ES2017 parser and in a simulated old engine, not on real devices.

## 1.4.1 — 2026-11-15

- New: social-sharing buttons (vertical, on the left edge; no external scripts, plain links opened only on click); the magnifier zoom and “fit screen” bar returns to the right edge, vertically centred; fixed overlapping layout at high zoom (panels sized in vh/vw no longer overflow the screen).

## 1.4.0 — 2026-11-15

- New: accessibility on every screen — the “Aa” button (text size, high contrast, no animations, readable text, underlined links, read aloud), a “Back to top” arrow and “Skip to content”; the window always fits the screen; the magnifier zoom and “fit screen” controls now sit on the left edge (fff-kit 1.6.0).

## 1.3.2 — 2026-11-15

- Changed: shared interface kit refreshed (ux v2) — on touch screens, small controls get a 44 px touch target; rows that would no longer fit keep their size. No change to the app's own logic or texts.

## 1.3.1 — 2026-11-15

- New: hyper-detailed fractal textures (fff-texturi 1.1.2) — the background and large surfaces (cards, panels, headers, buttons; tabs and dialogs that are hidden at load, once they open) get a locally generated material (WebGL2, no network, no images) that tiles seamlessly; the app keeps its own colours. Turn it off in the "Transparency" dialog or with `?notex=1`.

## 1.3.0 — 2026-11-14

- All folklore content (readings, signs, 12 charms, Oltenian rules, guide) translated into EN, FR, IT, ES, PT, DE, HU, with Romanian fallback. AI-generated, not reviewed by native speakers.
- Footer note updated; test covers translated results in all languages.

## 1.2.0 — 2026-11-14

- First public release: three methods (3×3 by the book, Oltenia with strict/wide readings, three piles), copyable guide, 12 charms, history.
- fff-kit 1.5.0, `#app-version`, metas, `app.json`; CSP with SHA-256 script hashes; axe 0 violations.
