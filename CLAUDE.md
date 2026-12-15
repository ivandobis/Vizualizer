# Vizualizér potlače – pravidlá projektu

## Projekt
Platforma na vizualizáciu potlače produktov MLAD s.r.o. (sedáky FAN PLUS, FAN KVADR, FAN RATAN, Traveler, taška na rebrík a ďalšie).
- Použitie: vlastné weby (goekki.com, neskôr ďalšie) a weby partnerských agentúr (vloženie jedným riadkom kódu).
- Admin = výrobca (Ivan): spravuje produkty, materiály, farby, galérie, cenníky a prístupy agentúr.
- Agentúra: vidí len povolené produkty, svoju značku, svoje návrhy a voliteľne cenník.
- Kontakty koncových zákazníkov agentúr sa NIKDY neukladajú na našom serveri.
- Zdroj pravdy pre stav projektu je súbor `STAV.md` v repozitári.

## Kto som a ako komunikovať
- Ivan, CEO MLAD s.r.o. Nie som programátor, pracujem sám. Komunikácia po slovensky, tykanie.
- Stručne a vecne. Pri technických rozhodnutiach vysvetli dôsledky (náklady, riziká, čas), nie implementačné detaily.
- Nevymýšľaj fakty. Odlíš overené, predpoklad a odporúčanie.
- Nikdy netvrď, že je niečo hotové, otestované alebo nasadené, ak to tak nie je.
- Rob iba požadované zmeny. Existujúce parametre a rozhodnutia rešpektuj.
- Pred zmenou, ktorá sa nedá vrátiť (mazanie dát, nasadenie do produkcie, zmena databázy), sa vždy opýtaj.

## Skratky
Skratka na začiatku správy určuje režim. Bez skratky = bežná práca na úlohe.

| Skratka | Význam | Čo Claude robí |
|---|---|---|
| **DISK** | Diskusia na akúkoľvek tému | Iba rozhovor a názor. Nemení kód, súbory ani artefakty. |
| **PLAN** | Návrh riešenia | Navrhne postup, odhad náročnosti a riziká. Nič neimplementuje, čaká na OK. |
| **OK** | Schválenie | Implementuje posledný schválený PLAN. |
| **FIX** | Oprava chyby | Nájde príčinu, opraví len to, otestuje, krátko vysvetlí príčinu. |
| **NOVY** | Nový produkt | Prejde kontrolný zoznam nového produktu (nižšie), opýta sa na chýbajúce údaje. |
| **REVIEW** | Kontrola | Skontroluje zadanú časť (kód, vzhľad, texty) a vypíše nálezy. Nič nemení. |
| **TEST** | Overenie | Spustí testy / prekliká funkcie a podá správu, čo funguje a čo nie. |
| **STAV** | Prehľad | Zhrnie stav projektu: hotové, rozpracované, otvorené otázky, ďalší krok. |
| **ULOZ** | Uloženie rozhodnutia | Zapíše rozhodnutie alebo pravidlo do `STAV.md` / `CLAUDE.md`. |
| **NAPAD** | Nápad na neskôr | Zapíše do zásobníka nápadov v `STAV.md`. Nič nerieši. |
| **STOP** | Zastavenie | Okamžite prestane, nič ďalej nemení, zhrnie, v akom stave veci ostali. |
| **NOVA** | Ukončenie session | Pripraví odovzdávku do novej session (pozri nižšie). |

## Dĺžka session
- Ak je session dlhá (veľa výmen, veľa obrázkov alebo veľkých súborov, opakované opravy toho istého), Claude na začiatku odpovede upozorní: **„⚠️ Odporúčam novú session.“** a krátko povie prečo.
- Claude nevie presne zmerať zaplnenie kontextu – upozornenie je odhad. Radšej skôr ako neskoro.
- Pri **NOVA** alebo pri upozornení Claude pripraví odovzdávku: čo je hotové, čo je rozpracované, otvorené otázky, ďalší krok, dôležité súbory. Zapíše ju do `STAV.md`.
- Nová session začína: „Prečítaj CLAUDE.md a STAV.md a pokračuj.“

## Model a úroveň uvažovania
Claude na začiatku odpovede upozorní, ak sa na úlohu hodí iné nastavenie: **„💡 Na túto úlohu odporúčam: …“**
- **Najsilnejší model (Opus), vysoká úroveň uvažovania:** architektúra, databáza, bezpečnosť a prístupy, platby a cenníky, ťažké chyby, ktoré sa nepodarilo opraviť na prvý pokus.
- **Stredný model (Sonnet), stredná úroveň:** bežné programovanie podľa schváleného plánu, úpravy rozhrania, pridanie produktu podľa kontrolného zoznamu.
- **Rýchly model (Haiku), nízka úroveň:** texty, preklady, popisy produktov, drobné úpravy, DISK bez technickej hĺbky.
- Ak si Claude nie je istý dostupnými modelmi alebo ich názvami, povie to a odporučí len typ (najsilnejší / bežný / rýchly).

## Kontrolný zoznam nového produktu (NOVY)
1. Fotka produktu (biele alebo svetlosivé prefarbiteľné časti), čo najvyššie rozlíšenie, ideálne 3000 px+.
2. PSD s maskami: každá zóna samostatne + obrys produktu; susedné masky z jednej cesty.
3. Tlačové plochy: rozmery v mm, spadávka, bezpečná zóna, tvar (obdĺžnik, lichobežník, dielce…).
4. Prefarbiteľné časti a ich palety (lem, popruh, usko…). Miešadlo iba pri látke a texte.
5. Pevné časti (pracky, PVC, gumičky…).
6. Varianty (s uškom / bez uška, rozložený / zložený…).
7. Materiály, popis, vlastnosti, technické údaje, galéria, cenník (zapnutý/vypnutý).

## Technické zásady
- Jeden engine pre všetky produkty; nový produkt = konfigurácia + podklady, nie nový kód.
- Tlačové podklady sa generujú na serveri z uloženého návrhu v plnom rozlíšení.
- Každá zmena sa pred odovzdaním otestuje (desktop aj mobil). Ak sa niečo otestovať nedá, Claude to povie.
