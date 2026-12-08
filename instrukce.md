# Vstupní stránky školení ICT Pro

Repo/složka slouží k tvorbě jednostránkových vstupních stránek (landing pages) pro marketingové kampaně, které zvou na školení z https://www.skoleni-ict.cz. První stránka: kurz CLVC (Claude AI – vibe coding), `index.html`.

## Zadání
- Výstup = **jeden `index.html`** (vanilla HTML + CSS, bez frameworků, bez externích CDN). Případný JS jen minimální.
- Jazyk stránky: česky. Kód a komentáře: anglicky.
- Cíl stránky: přivést návštěvníka k tlačítku „Objednat“ u konkrétního termínu.

## Postup pro nové školení
1. Načti stránku kurzu na skoleni-ict.cz (agent `web-fetch`) a zjisti: název, kód, anotaci, cílovku, předpoklady, osnovu, délku, cenu (bez DPH i s DPH), formu (prezenčně/online/hybridně), **všechny termíny a místa**, lektory, co je v ceně, certifikát, kontakt, odkazy na objednávku jednotlivých termínů.
2. Údaje (ceny, data, URL objednávek, kontakty) přenášej přesně. Nic nevymýšlej: žádné reference, hodnocení, čísla ani garance, které na zdroji nejsou.
3. Texty piš vlastními slovy, ne kopií zdroje. Na zdroji bývá sekce „Zobrazit všechny termíny“ sbalená, ověř, zda neexistují další termíny.
4. Vytvoř `index.html` ve stejné struktuře jako CLVC (viz níže) a ověř v prohlížeči (desktop i mobil, ≤860 px).

## Povinná součást každého index.html
- Na každé stránce (i budoucích) musí být před patičkou sekce **Obchodní podmínky** (`id="obchodni-podminky"`) s plným textem VOP ICT Pro (obsah, základní ustanovení až ochrana osobních údajů). Odkaz „Obchodní podmínky“ v patičce vede na tuto sekci.
- Aktuální znění je v `index.html` v sekci `obchodni-podminky`. Při nové stránce ho zkopíruj včetně CSS bloku `/* terms */`. Text neměň ani nekrať.

## Struktura stránky
Sticky lišta s logem + CTA → hero (nadpis, lead, 2 tlačítka, 3 klíčová fakta) → proč → pro koho → osnova (rozbalovací `details`) → co si odnesete (tmavá sekce) → termíny (karty, každá s přímým odkazem na objednávku) + cena a „v ceně“ → lektoři → FAQ → závěrečná výzva → patička (logo, kontakt na koordinátora kurzu, odkaz na plné info, obchodní podmínky).

## Vizuální identita (shodná s skoleni-ict.cz)
- Barvy: text/tmavé sekce `#381A0C`, pozadí `#F4F3F2`, žlutá akcentní `#FAB90F` (hover `#ECAC00`), jemná žlutá `#F9EDCB`, karty bílé. Text na žluté je vždy hnědý. Žlutou nepoužívej jako barvu textu na světlém pozadí (kontrast), použij `#8A5F00`.
- Fonty: nadpisy `vag-black`, tlačítka/štítky/tučné prvky `vag-bold` (VAG Rounded), tělo `arial, helvetica, sans-serif`. Fonty jsou lokálně v `assets/fonts/*.woff2`. Nepoužívej `font-weight:bold` na VAG fontech (vzniká falešné tučné).
- Tlačítka: hranatá (`border-radius:0`), velká písmena, žlutá s hnědým textem. Ostatní prvky `border-radius` ~4 px.
- Logo: `assets/ictpro-logotype.svg` (hnědá + žlutá, určeno na světlé pozadí) v záhlaví a patičce. Na tmavé pozadí ho nedávej bez úpravy.

## Soubory
- `index.html` – stránka
- `assets/ictpro-logotype.svg`, `assets/fonts/` – staženo ze skoleni-ict.cz (`/css/design/ictpro-logotype.svg`, `/fonts/vag-rounded-ce-*.woff2`)
- Nasazuje se **celá složka**, ne jen `index.html`.

## Pozor
- Fonty se načtou jen přes `http(s)`, ne z náhledu `file://`/`data:`. Pro kontrolu spusť lokální server (`python -m http.server`) a po kontrole ho ukonči.
- Stránka neobsahuje měření ani formulář, tlačítka vedou přímo na objednávku u ICT Pro. Pokud kampaň vyžaduje UTM, GA/Pixel nebo sběr leadů, je to nové zadání, zeptej se.
- Necommituj ani nepushuj bez výslovného pokynu.
