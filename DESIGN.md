# SUMWORLD s.r.o. — DESIGN.md

Směr: sebevědomý moderní web poradenské firmy. Tmavě zelené pásy, zelená z loga, velká typografie,
služby v „bento" mřížce, jemný pohyb. Bez fotek ze stockových bank.

## Barvy

| Token | Světlý | Tmavý režim | Role |
|---|---|---|---|
| --deep | #10230b | #0b1807 | hlavička, úvod, kontakt, hlavní karta služeb |
| --lime | #88cf41 | #88cf41 | zelená z loga: tlačítka, zvýraznění, pás služeb |
| --tint | #e3efc9 | #22301a | světle zelená karta |
| --paper | #f4f5ef | #121311 | pozadí světlých sekcí |
| --card | #ffffff | #1b1c1a | bílé karty, sekce O nás |
| --ink | #111111 | #ededea | text na světlém |
| --mute | #5a5d52 | #a3a39c | vedlejší text |
| --on / --on-mute | #eef2e6 / #a9b99a | stejné | text na tmavě zelené |
| --lime-ink | #3f6b1c | #a8d45a | zelené odkazy na světlém |

Kontrast (WCAG) ověřen: text na --deep 14,6:1, --on-mute na --deep 8,0:1, černá na --lime 8,5:1.

## Typografie

- Nadpisy: Inter Tight 600/700, tracking −0,035 až −0,045 em
- Text: Inter 400/500, 17 px, řádek 1,6
- Úvodní nadpis clamp(40px, 6vw, 86px); nadpisy sekcí clamp(40px, 6vw, 84px)
- Mobil (pod 760 px): logo nahoře, pod ním řádek odkazů Služby · O nás · Kontakt; glóbus 200 px, pod 480 px 160 px

## Tvar a pohyb

- Karty: zaoblení 28 px (mobil 22 px), bez stínů; tlačítka plně zaoblená
- Pohyb: nadpis vyjede při načtení, pražský poledník na glóbu se vykreslí, tečka na Praze pulzuje,
  karty se při scrollu vynořují. Bez běžícího pásu. Vše vypnuto při prefers-reduced-motion.

## Obraz

- Úvod: linkový glóbus (poledníky a rovnoběžky), zelený pražský poledník a tečka na Praze
- Logo: `logo-dark.svg` (vektor z původního PDF, světlé písmo pro tmavé pozadí)
- České texty: pevná mezera po jednopísmenných předložkách a spojkách
