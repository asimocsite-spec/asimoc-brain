# Asimoc – aktuální kontext

_Poslední aktualizace: 2026-12-11. Udržuj pravdivé – když se něco změní, přepiš to tady._

## Co je Asimoc
- **asimoc.site** – placená webová služba: uživatel nahraje export svých TikTok dat a uvidí statistiky (kolik času/videí na TikToku strávil atd.).
- Zpracování dat probíhá **jen v prohlížeči** (nic se neposílá na server kromě platby).
- Trh: zatím **jen CZ (+SK)**. PL a DE až CZ vydělává (s vlastními lokalizovanými weby/značkami).

## Web
- Stack: **Vite + React + Tailwind**, hosting **Vercel** (Hobby), doména asimoc.site + www (DNS u WEDOS).
- Repo webu: `asimocsite-spec/asimoc` (private), `main` se automaticky deployuje.
- Flow: landing → nahrání TikTok exportu → rozmazaný náhled výsledků → ceník → Stripe Checkout → odemčení.
- Platby: Stripe Checkout přes `/api/checkout`, odemčení se ověřuje na serveru přes `/api/verify`. Webhook ani Supabase zatím NE (rozhodnutí uživatele).
- `/api/live` = live ticker z reálných Stripe nákupů (social proof).
- Stránky: footer, /obchodni-podminky, /ochrana-udaju. Kontakt jen přes e‑mail webu (bez IČO/jména – přání uživatele).
- Design: **zůstává jeho původní** – černá #080808, elektrická modrá (#0013DE / #3355FF / #6D84FF), Space Grotesk + Inter, úzký centrovaný sloupec. Nenavrhovat redesigny, řešit funkce.
- Favicon: tenká modrá statistická čára s gradientem, černý zaoblený čtverec.
- Žádný TikTok pixel, žádné reklamy (lidé píšou asimoc.site ručně).

## Ceny (live od 2026-12-09)
- **Standard: 54,99 Kč** (přeškrtnuto 79 Kč)
- **Premium: 89 Kč** (přeškrtnuto 149 Kč)
- **Upgrade Standard → Premium: 29 Kč**
- Strategie: objem před marží.

## Cíle
- Prosinec 2026: **min. 100 000 Kč** za měsíc.
- Důkaz potenciálu: jedno virální CZ video = **173 prodejů za den**.
- Sezóna: konec prosince = „roční recap“ sezóna, nejlepší období (hity @elysaa666 byly 28.12.–27.1.).

## Obsah / marketing
- Výhradně **organicky**, bez reklam. **Faceless** – uživatel se nenatáčí.
- Hlavní účet: TikTok **@elysaa666** (dřívější hity 378K, 247K, 198K, 163K, 157K, 131K).
- Nové: 2 CZ TikTok účty na druhém mobilu (založené cca 6.–8. 12. 2026), warmup. Bez proxy, vlastní telefony.
- Spolupráce s **@n1a_ll** – smíme používat její klipy. 4 hotové edity (prosinec 2026), stejné klipy znovu nepoužívat.
- Generování AI videí je **pozastavené** (od 2026-12-10).

### Co funguje (vítězná formule)
- Hook: přiznání v 1. osobě + **velké konkrétní číslo** („TikTok mě jednou zabije, já která viděla 140 tisíc videí“).
- Výzva: „Nejsi závislá na TikToku? Dokaž to“, soft CTA „koukni do komentářů“ / „tutorial na profilu“.
- Text: **nativní TikTok text, velký, 2–3 řádky**, v horní třetině / pod bradou, nikdy přes obličej. Musí hned říct „dá se to zjistit“ + moje velké číslo + „zjisti si svoje“.
- Hezká holka = drží pozornost (archetyp CZ teen holka, lo-fi selfie v posteli/v noci). Hlavní driver ale je **porovnávání čísel v komentářích** + zvědavost („jak to zjistím“).
- Délka 6–12 s. Výsledková karta Asimoc v záběru od 1. sekundy pomáhá.

### Co nefunguje
- Hromadné postování (20 videí za 1,5 h po pauze → všechna ~250 views).
- Text schovaný dole, bez čísla, obecné „ty“, šablonovitý popisek s hashtagy.
- Pravidlo: **1–2 videa denně na účet**, ne víc.

## Plán (aktuální pořadí)
1. ✅ Web hotový (ceny, právní stránky, platby, favicon).
2. ▶ Obsah na CZ účtech (elysa styl, nové hooky, 1–2/den/účet).
3. Po 14 dnech vyhodnotit.
4. PL / DE až CZ vydělává – lokalizované weby, lokální platby (BLIK, Klarna), DE Impressum. Případně GeeLark/virtuální telefony (1 účet = 1 telefon = 1 e‑mail = 1 proxy).
