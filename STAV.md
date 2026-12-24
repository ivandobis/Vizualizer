# STAV projektu – Vizualizér potlače

_Posledná aktualizácia: 24. 12. 2026_

## Hotové
- Repozitár založený, pravidlá v `CLAUDE.md`.
- Prototyp prenesený z Claude artefaktu „Vizualizér potlače tašky“ do priečinka `prototyp/` (62 súborov, overené kontrolnými súčtami SHA-256 voči artefaktu).

## Čo prototyp obsahuje (overené v kóde)
- Jedna stránka `prototyp/index.html`: náhľad produktu cez WebGL, editor potlače (Fabric.js 5.3.0 z CDN jsDelivr), farby (paleta + miešadlo), materiály, záložky O produkte / Galéria / Cenník, export náhľadu a tlačových dát (PNG).
- 5 produktov s podkladmi v `prototyp/p/`: taška na rebrík (`taska`), Traveler – rozložený/zložený (`traveler`), FAN PLUS – s uškom/bez uška (`fan`), FAN KVADR (`fank`), FAN RATAN (`fanr`). Textúry látok v `prototyp/mat/`.
- Cenník je zapnutý len pri taške na rebrík.

## Obmedzenia prototypu (rozdiel oproti cieľu v CLAUDE.md)
- Produkty sú zapísané natvrdo v JavaScripte, nie ako samostatná konfigurácia.
- Tlačové dáta sa generujú v prehliadači na 150 DPI, nie na serveri v plnom rozlíšení.
- Podklady produktov sú náhľadové (cca 1100–1450 px), nie tlačové.
- Chýba backend: admin, prístupy agentúr, ukladanie návrhov, vkladací kód pre cudzie weby.
- Prototyp nebol po prenose spustený ani otestovaný mimo artefaktu.

## Rozhodnutia
- **Editor loga zostáva na Fabric.js** (Ivan schválil 24. 12. 2026). Prototyp ostáva na 5.3.0, na 7.4.0 sa prejde až pri stavbe ostrej verzie.
  - Posun, veľkosť a otáčanie robí Fabric.js. Masku podľa tvaru produktu robí vlastný WebGL kód a ten sa nemení.
  - Samotná výmena verzie prototyp rozbije (overené v dočasnej kópii): zasekne sa načítavanie a nefungujú tlačidlá dopredu, dozadu a duplikovať. Treba upraviť aj dotykové ovládanie a znova otestovať všetkých 5 produktov na desktope aj mobile.
  - Verzia 5.3.0 má dve známe zraniteľnosti v exporte do SVG (dnes sa nepoužíva), vo verzii 7.4.0 sú opravené. Dovtedy export do SVG nepridávať.
  - Editor a generovanie tlače na serveri musia používať rovnakú verziu Fabric.js.

## Známe nedostatky editora (neopravené)
- Po „Vyplniť“ sú úchyty širokého loga mimo plochy, takže sa nedá chytiť na zmenšenie ani otočenie.
- Obrázky nad 3000 px sa pri nahratí zmenšia a originál sa neuchová. Pre tlač zo servera ho treba ukladať.

## Rozpracované
- —

## Otvorené otázky
- Doména a hosting: Ivan overuje dostupné domény. Možnosti sú spísané v projektovom vlákne (odporúčanie: spravovaná platforma s kontajnerom v EÚ + databáza + úložisko obrázkov; neutrálna doména/subdoména).

## Ďalší krok
1. Rozhodnúť doménu a hosting.
2. PLAN architektúry: konfigurácia produktov, admin, agentúry, generovanie tlačových dát na serveri, vkladací kód.

## Dôležité súbory
- `CLAUDE.md` – pravidlá projektu
- `prototyp/index.html` – prototyp vizualizéra
- Podklady (PSD, PDF, skripty `masks.py`, `bake_trav.py`) sú v zdieľanom priečinku projektu „Moved chats“, nie v repozitári.

## Zásobník nápadov
- —
