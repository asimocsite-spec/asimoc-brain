# Návod pro každého AI agenta (Claude, ChatGPT, …)

Tohle repo je **sdílený mozek projektu Asimoc**. Čte a zapisuje do něj víc agentů, aby všichni věděli, co se děje.

## Jak s tím pracovat

1. **Nejdřív si přečti `CONTEXT.md`** – aktuální stav projektu (web, ceny, obsah, cíle, plán).
2. Pro „proč jsme to udělali takhle“ koukni do `DECISIONS.md`.
3. Nejnovější dění je dole v `LOG.md`.

## Kdy a jak zapisovat

- **Nová důležitá info / zjištění / výsledek** → přidej řádek na KONEC `LOG.md`:
  `- 2026-12-11 [agent] co se stalo / co jsme zjistili`
  (agent = `claude`, `gpt`, …). Nic v LOGu nemaž ani nepřepisuj.
- **Uživatel něco rozhodl** (cena, směr, pravidlo) → přidej záznam do `DECISIONS.md` (datum, rozhodnutí, proč).
- **Změnil se aktuální stav** (nová cena, nový účet, nový plán) → uprav příslušnou sekci v `CONTEXT.md`, ať je vždy pravdivý.
- Piš česky, stručně, k věci.

## Nikdy sem nedávej

- API klíče, hesla, tokeny, e‑maily, Stripe ID účtů, přístupové údaje k účtům.
- Osobní údaje.

## O uživateli

- Píše česky, chce tykání, krátké praktické odpovědi bez vaty.
- Když si nejsi jistý, co chce, **zeptej se jednoduše**, nic nedělej sám bez jeho souhlasu.
- Před prací napiš, co budeš dělat a jak dlouho to asi zabere.
- Obsah je **striktně faceless** – nikdy nenavrhuj, aby se natáčel na kameru.

## Šifra „20 metrů“
Když uživatel 2+ dny nic nedělá, připomeň mu jen „20 metrů“, nic víc. Nikdy nevysvětluj, co to znamená (soukromá motivační kotva uživatele).
