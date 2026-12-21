# Ocena KLM za ogled linije G2

**Avtor:** Leon Bračko ([@LeonBracko37](https://github.com/LeonBracko37))\
**ID testa:** [TS-01 – ogled postajališč linije G2](../testni-scenariji/scenarij-1-podrobnosti-g2.md)

**Skupni predvideni čas je 10,40 s.**

Uporabnik začne na naloženi začetni strani z roko na miški. Pozna postopek in vidi vse potrebne gumbe brez pomikanja po strani. Cilj je preveriti čas odhoda s postajališča Center in se vrniti na seznam.

## Izračun

| Korak | Operatorji | Čas |
| --- | --- | ---: |
| 1. V meniju klikne »Vozni red« in počaka na seznam. | M + P + 2B + R₁ | 3,030 s |
| 2. Izbere G2, klikne »PODROBNOSTI →« in počaka na prikaz. | M + P + 2B + R₂ | 3,041 s |
| 3. Pri postajališču Center preveri čas 15:47. | M | 1,350 s |
| 4. Klikne »← Nazaj na povezave« in počaka na seznam. | M + P + 2B + R₃ | 2,983 s |
| **Skupaj** | **4M + 3P + 6B + R₁ + R₂ + R₃** | **10,404 s** |

M pomeni miselno pripravo ali preverjanje enega podatka (1,35 s), P premik kazalca na cilj (1,10 s) in B pritisk ali spust gumba miške (0,10 s). En klik šteje kot 2B. Tipkovnice ne uporabimo, zato sta K in H enaka nič.

## Izmerjeni odzivi sistema

Na [objavljeni strani Marprom](https://leonbracko37.github.io/Marprom/) je začetnemu poskusu sledilo pet ponovitev v oddaljenem brskalniku Chrome. Za vsak prehod je bil izmerjen čas od ukaza za klik do dogodka `load` na ciljni strani. Meritev vključuje tudi zakasnitev oddaljenega upravljanja brskalnika. Za R uporabimo mediano petih meritev, da posamezen počasen odziv manj vpliva na oceno.

| Prehod | 1. (ms) | 2. (ms) | 3. (ms) | 4. (ms) | 5. (ms) | Mediana |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| R₁ – vozni red | 398 | 284 | 312 | 908 | 380 | 0,380 s |
| R₂ – podrobnosti G2 | 391 | 275 | 252 | 446 | 399 | 0,391 s |
| R₃ – vrnitev | 333 | 240 | 568 | 755 | 276 | 0,333 s |

Izračun v sekundah je **4 × 1,35 + 3 × 1,10 + 6 × 0,10 + 0,380 + 0,391 + 0,333 = 10,404**.

## Komentar in predlog izboljšave

Najdlje traja odpiranje podrobnosti G2 v drugem koraku (3,041 s), vendar so vsi trije prehodi časovno zelo podobni. Če bi že v vrstici G2 prikazali vmesni postajališči z urama, bi potnik takoj videl podatek **Center ob 15:47**. Prihranil bi dva klika in čakanje na dve strani.
