# Ogled postajališč linije G2 in vrnitev na seznam povezav

**Avtor:** Leon Bračko ([@LeonBracko37](https://github.com/LeonBracko37))\
**ID testa:** TS-01\
**Funkcionalnost:** F02 – pregled voznih redov\
**Povezana ocena:** [KLM za TS-01](../klm/klm-1-podrobnosti-g2.md)

## Namen

Potnik želi izvedeti, kdaj avtobus G2 odpelje s postajališča Center. Preverimo, ali se odpre vozni red izbrane linije, ali se časi ujemajo s seznamom povezav in ali se potnik lahko vrne na seznam.

## Predpogoji

- Na računalniku odpri [začetno stran Marprom](https://leonbracko37.github.io/Marprom/) v brskalniku z omogočenim JavaScriptom.
- Počakaj, da se prikaže naslov **Načrtuj svojo pot**. Obrazca ni treba izpolniti.
- Uporabi vzorčno povezavo **Glavna avtobusna postaja → Univerza v Mariboru** z odhodom ob **15:42**. Prijava ni potrebna.

## Koraki

1. V zgornjem meniju klikni **Vozni red**. Počakaj, da se odpre stran **Rezultati povezav** s povezavami G1, G2 in G3.
2. Poišči vrstico **G2** s časom **15:42 → 15:59** in trajanjem **17 min**. Na desni strani te vrstice klikni **PODROBNOSTI →**.
3. Na strani **Podrobnosti linije G2** v razdelku **Postajališča in odhodi** poišči **Center**. Preberi čas levo od imena postajališča in ga primerjaj s spodnjo tabelo.
4. Pod naslovom strani klikni **← Nazaj na povezave**. Preveri, ali se spet prikaže seznam vseh treh linij.

## Pričakovani rezultat

Po drugem koraku se odpre [stran linije G2](https://leonbracko37.github.io/Marprom/linije.html?linija=G2). Prikažejo se odhod ob **15:42**, prihod ob **15:59**, trajanje **17 min** in shema trase s štirimi postajališči.

| Postajališče | Čas |
| --- | ---: |
| Glavna avtobusna postaja | 15:42 |
| **Center** | **15:47** |
| Gosposvetska cesta | 15:53 |
| Univerza v Mariboru | 15:59 |

Po četrtem koraku se na strani **Rezultati povezav** znova prikažejo G1, G2 in G3. Pri G2 je še vedno prikazan čas **15:42 → 15:59**.
