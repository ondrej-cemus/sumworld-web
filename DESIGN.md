# SUMWORLD s.r.o. — DESIGN.md

Směr: sebevědomý moderní web poradenské firmy. Tmavě zelené pásy, zelená z loga jen jako akcent,
velká typografie. Účetnictví jako dominantní karta přes celou šířku, pod ní dvě klidnější karty a seznam
dalších služeb. Bez fotek ze stockových bank.

## Barvy

| Token | Světlý | Tmavý režim | Role |
|---|---|---|---|
| --deep | #10230b | #0b1807 | hlavička, úvod, kontakt, hlavní karta služeb |
| --lime | #88cf41 | #88cf41 | zelená z loga: jen tlačítka, glóbus, graf v kartě účetnictví a drobné akcenty |
| --tint | #e3efc9 | #22301a | světle zelená karta |
| --paper | #f4f5ef | #121311 | pozadí světlých sekcí |
| --card | #ffffff | #1b1c1a | bílé karty, sekce O nás |
| --ink | #111111 | #ededea | text na světlém |
| --mute | #5a5d52 | #a3a39c | vedlejší text |
| --on / --on-mute | #eef2e6 / #a9b99a | stejné | text na tmavě zelené |
| --lime-ink | #3f6b1c | #a8d45a | zelené odkazy na světlém |

Kontrast (WCAG) ověřen: text na --deep 14,6:1, --on-mute na --deep 8,0:1, černá na --lime 8,5:1.

## Typografie

- Písma jsou uložená přímo na webu ve složce `fonts/` (bez Google Fonts), oříznutá na české znaky.
- Nadpisy: Archivo (variabilní, váha 500–800, šířka 100–115 %). Rozšířený řez (110 %) jen hlavní nadpis úvodu,
  nadpisy sekcí 104 %, karty a ostatní nadpisy normální šířka, váha 620–680.
- Text: Inter 400/500/600, 17 px, řádek 1,6.
- Popisky nad nadpisy karet: 14 px, tlumená barva (ne zelená).

## Tvar a pohyb

- Karty: zaoblení 28 px (mobil 22 px), bez stínů; tlačítka plně zaoblená
- Pohyb: nadpis vyjede při načtení, pražský poledník na glóbu se vykreslí, tečka na Praze pulzuje,
  karty se při scrollu vynořují. Bez běžícího pásu. Vše vypnuto při prefers-reduced-motion.

## Obraz

- Úvod: linkový glóbus (poledníky a rovnoběžky), zelený pražský poledník a tečka na Praze
- Mobil a tablet (pod 860 px): glóbus velký (min(120vw, 600px)) za textem úvodu, přesahuje pravý okraj (right = −31 % šířky glóbu), linky tlumené (0,1 / 0,22), poledník tenčí (2 px, 75 %); tečka na Praze zůstává celá vidět. Text nad glóbem (z-index).
- Logo: `logo-dark.svg` (vektor z původního PDF, optimalizovaný, světlé písmo pro tmavé pozadí)
- U podpisu v O nás malý glóbus (místo fotky)
- Karta Účetnictví (od 1060 px): ilustrační graf – 12 sloupců, hladká křivka s výplní, pulzující bod na konci (stejný motiv jako tečka na glóbu). Bez čísel a popisků, je to ilustrace, ne data. Sloupce a křivka se kreslí při scrollování (`animation-timeline: view()`); kde to prohlížeč neumí nebo je zapnutý omezený pohyb, zobrazí se hotový graf. Nahradil pruhovanou sigmu (v7.6).
- Firemní údaje: IBAN se nikdy nezalamuje; popisky vedle hodnot, při úzkém sloupci (container query: CS < 320 px, EN < 400 px) pod sebou; Obchodní rejstřík vždy přes celou šířku.
- `og.png` 1200×630 – náhled pro sdílení na sítích
- České texty: pevná mezera po jednopísmenných předložkách a spojkách

## Jazykové verze

- Čeština `/index.html`, britská angličtina `/en/index.html`; přepínač CS | EN v hlavičce (na mobilu vedle loga).
- Obě stránky mají canonical a hreflang (cs, en, x-default = cs); anglická má vlastní `og-en.png`.
- Anglický hlavní nadpis je o něco menší (clamp 36–72 px), protože je delší.
- Každá změna českého textu se musí promítnout i do angličtiny (a naopak).

## Bezpečnost a údržba

- Žádné skripty, formuláře ani prvky třetích stran; vše (písma, logo, obrázky) z vlastního webu.
- `Content-Security-Policy` v `<meta>`: default-src 'none'; img-src 'self' data:; style-src 'self' 'unsafe-inline'; font-src 'self'; base-uri 'none'; form-action 'none'; upgrade-insecure-requests. Při přidání skriptu, formuláře nebo externího zdroje je nutné politiku rozšířit.
- `referrer`: strict-origin-when-cross-origin.
- HTTPS vynucené na GitHub Pages; certifikát se obnovuje automaticky.
- Patička bez roku (© SUMWORLD s.r.o.), aby web nestárnul.
