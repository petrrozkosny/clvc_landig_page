# Kontext session (stav k 2026-12-07)

Výpis toho, co mám aktuálně v kontextu. Systémový prompt a úplné schémata nástrojů sem nevkládám, jen jejich shrnutí.

## 1. Prostředí
- Pracovní složka: `C:\Users\petrrozkosny\OneDrive - CC Marketing Group\Plocha\clvc-landingpage`
- Windows 11, shell PowerShell (Bash také k dispozici). Složka **není git repozitář** a leží v OneDrive.
- Model: Sonnet 5.5 (`claude-sonnet-5-5`), kontext zhruba 43 % z 400k před kompakcí.
- Scratchpad (dočasné soubory): `C:\Users\PETRRO~1\AppData\Local\Temp\claude\s\158627899228\scratchpad\`
  - `terms.html` (snippet s VOP), `inject.py` (skript pro vložení VOP do stránek)
- Přihlášení vyžadující OAuth (nepoužito): BigQuery, Hex, Datadog, GitHub, PagerDuty, LSEG, Ahrefs, Canva, HubSpot, Klaviyo, Similarweb, Supermetrics, Amplitude, Figma, Fireflies, Intercom, Pendo, Asana, Atlassian, ClickUp, Linear, Monday, Notion, Slack. Nedostupný: `plugin:data:definite` (ENDPOINT_NOT_FOUND).

## 2. Pokyny od uživatele (globální `~/.claude/CLAUDE.md`, stručně)
- Komunikace česky, kód, commity a komentáře v kódu anglicky.
- Odpovídat výhradně na položenou otázku, stručně, závěr první. Žádné nevyžádané seznamy možností.
- Netriviální odpovědi ve třech blocích: Závěr, Co to pro mě znamená (laicky), Co rozhodnout (číslované body).
- Technické věci vždy vysvětlit i laicky.
- Nezačínat kódit bez pokynu. Dělat přesně zadané, vedlejší nálezy zapsat, neřešit.
- „Hotovo“ jen po ověření. Žádný tichý no-op.
- Nikdy necommitovat ani nepushovat bez výslovného přání. `git add` jen vlastní soubory.
- Deploy jen přes GitHub Actions. Server přes `ssh root@hetzner`. Secrets jen z `/opt/shared/global.env`.
- Na konci session stavový report: NASAZENO A OVĚŘENO / ČEKÁ NA TEBE / NEHOTOVO.
- Repa nepatří do OneDrive (pracovní kopie mimo synchronizované složky).

## 3. Pokyny projektu
- `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`: každý má 3 řádky a odkazuje na `instrukce.md`.
- `instrukce.md`: kopie původního CLAUDE.md (33 řádků) plus sekce „Povinná součást každého index.html“:
  - Před patičkou musí být sekce **Obchodní podmínky** (`id="obchodni-podminky"`) s plným textem VOP ICT Pro.
  - Odkaz „Obchodní podmínky“ v patičce vede na tuto sekci.
  - Aktuální znění je v `index.html`. U nové stránky ho zkopírovat včetně CSS bloku `/* terms */`, text neměnit ani nekrátit.
- Obecně z instrukcí: vanilla HTML a CSS, jeden samostatný `index.html` na kurz, bez CDN, fonty lokálně v `assets/fonts/*.woff2`, logo `assets/ictpro-logotype.svg`. Fonty se načtou jen přes http(s), proto se kontroluje přes `python -m http.server`, který se potom musí ukončit.

## 4. Co se v session udělalo
1. **CLVC** (kořenový `index.html`): ověřeno proti zdroji `https://www.skoleni-ict.cz/kurz/Claude-AI-vibe-coding-a-tvorba-aplikaci-bez-programovani-CLVC.aspx`, byl aktuální. Přidána sekce VOP, CSS `/* terms */`, odkaz v patičce na `#obchodni-podminky`.
2. **CLPRG1** (nová stránka `clprg1/index.html`, na přání uživatele v podsložce, aby se nepřepsal CLVC). Zdroj: `https://www.skoleni-ict.cz/kurz/Claude-Code-autonomni-agentni-vyvoj-MCP-integrace-CLPRG1.aspx`.
   - Hero: „Dejte agentovi práci. Vy držte kormidlo.“
   - 3 termíny, vše Praha a hybridně: 18.–19. 2. 2027 (T=45278), 13.–14. 5. 2027 (T=45722), 5.–6. 8. 2027 (T=49214). Objednávka: `https://www.skoleni-ict.cz/Objednavka_kurzu.aspx?K=CLPRG1&T=...`.
   - Cena 15 800 Kč bez DPH, 19 118 Kč s DPH. Zahrnuje licenci Claude Code po dobu kurzu a týden po něm.
   - 11 bloků osnovy, 3 lektoři (Martin Nuc, Jan Polišenský, Jiří Sviták), FAQ, kontakt Klára Homolková (+420 775 864 951, klara.homolkova@ictpro.cz).
   - Cesty k assetům `../assets/...`. Patička i sekce VOP.
3. **Instrukce**: obsah CLAUDE.md přesunut do `instrukce.md`, tři odkazující soubory vytvořeny.
4. **VOP**: plný text vložen do obou stránek (11 kapitol, od „Základní ustanovení“ po „Ochrana osobních údajů“). V prohlížeči ověřeno 11 nadpisů a žádný horizontální posun. Testovací servery ukončeny.

## 5. Neověřeno a otevřené
- Text VOP nebyl porovnán znak po znaku, vkládal se beze změn z uživatelova vložení.
- Vzhled sekce VOP nebyl zkontrolován rolováním a screenshotem.
- U CLPRG1 zdroj neuvádí: úplný seznam toho, co cena zahrnuje, přiřazení lektorů k termínům, podmínky certifikátu, potřebu vlastního notebooku. Je potřeba ověřit s koordinátorkou.
- Nic není commitnuté ani nasazené.

## 6. Zprávy uživatele v této session
1. URL kurzu CLVC.
2. URL kurzu CLPRG1.
3. „Podsložka clprg1/“
4. „obsah claude.md přesuň do instrukce.md a následně na tento dokument linkuj z CLAUDE.md AGENTS.md GEMINI.md“
5. „potřebuji mít na index html vždy i tento text:“ a plné znění VOP.
6. Spuštěné příkazy `/context` a `/compact`.
7. „vypiš mi do context.md vše, co máš nyní v kontextu“ (tento soubor).

## 7. Dostupné nástroje a skilly (shrnutí)
- Soubory a shell: Read, Write, Edit, Glob, Grep, Bash. Agenti: Agent (typy claude, Explore, Plan, general-purpose, web-fetch, claude-code-guide, statusline-setup).
- Prohlížeč: vestavěný (`mcp__Claude_Browser__*`) a Claude in Chrome, plus computer-use.
- Konektory: ClickUp, claude-artifacts, docs, scheduled-tasks, terminál, správa session a okno aplikace.
- Skilly: pluginy `anthropic-skills`, `marketing`, `engineering`, `data`, `design`, `product-management`, `productivity`, `lseg`, `petr-kit` (deploy-verify, handoff, uzavri-session, watch-run, docs-sync), plus vestavěné (code-review, simplify, ship, loop, schedule, run, init, security-review, ...).
- Paměť: adresář `C:\Users\petrrozkosny\.claude\projects\C--Users-petrrozkosny-OneDrive---CC-Marketing-Group-Plocha-clvc-landingpage\memory\`. Zatím tam nebylo nic uloženo.
- Plný přepis předchozí části konverzace: `C:\Users\petrrozkosny\.claude\projects\C--Users-petrrozkosny-OneDrive---CC-Marketing-Group-Plocha-clvc-landingpage\0a33fe80-fe98-4489-bb0d-b6c5b826cf0a.jsonl`
