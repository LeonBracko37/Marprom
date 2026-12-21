# Marprom

Marprom je študijski prototip za načrtovanje avtobusnih poti v Mariboru. Uporabnik lahko vnese želeno pot, primerja tri vzorčne povezave in preveri ure odhodov na posameznih postajališčih.

[Odpri spletno stran Marprom](https://leonbracko37.github.io/Marprom/)

## Namestitev in zagon

Za lokalni ogled zadostuje sodoben spletni brskalnik z omogočenim JavaScriptom. Projekt ne potrebuje podatkovne zbirke ali dodatnih knjižnic.

1. Na GitHubu izberi **Code → Download ZIP** in razširi arhiv. Če uporabljaš Git, lahko repozitorij preneseš tudi z ukazom `git clone https://github.com/LeonBracko37/Marprom.git`.
2. Odpri preneseno mapo in dvoklikni datoteko `index.html`. Prikazati se mora naslov **Načrtuj svojo pot**.
3. Za hiter preizkus klikni **Vozni red** in v vrstici **G2** izberi **PODROBNOSTI →**. Pri postajališču **Center** se mora izpisati **15:47**.

## Glavne funkcionalnosti

| Stran | Kaj omogoča |
| --- | --- |
| `index.html` | Vnos začetnega in končnega postajališča, datuma in ure odhoda. |
| `rezultati.html` | Prikaz izbrane poti ter primerjavo odhodov, prihodov in trajanja voženj G1, G2 in G3. |
| `linije.html` | Pregled postajališč izbrane linije, časov odhodov in sheme trase ter vrnitev na seznam povezav. |

Vse tri strani uporabljajo skupno datoteko `style.css`.

## Znane pomanjkljivosti

- Podatki so demonstracijski. Sprememba poti, datuma ali ure posodobi povzetek iskanja, seznam treh povezav pa ostane enak.
- Izbira v meniju **Razvrsti** še ne spremeni vrstnega reda povezav.
- Zemljevid je shematski in ne prikazuje trenutnega položaja avtobusov.
- Po vrnitvi iz podrobnosti linije se prvotni podatki iz iskalnega obrazca ne ohranijo.

## Testiranje in uporabnost

- [Testni scenariji](./testni-scenariji/)
- [Ocene uporabnosti po metodi KLM](./klm/)

## Člana skupine

| Ime in priimek | GitHub | Vloga |
| --- | --- | --- |
| Leon Bračko | [@LeonBracko37](https://github.com/LeonBracko37) | Vodja skupine |
| Tijan Eisenhut List | [@list871](https://github.com/list871) | Član skupine |

## Samodejna objava in dokumentacija

[GitHub Actions](.github/workflows/pages.yml) ob spremembah datotek HTML, CSS ali JavaScript, vsebine mape `assets` ali samega postopka objave na veji `main` posodobi stran na GitHub Pages.

- [Dokumentacija spletne strani (PDF)](dokumentacija/spletna_stran.pdf)
- [Izvorna koda dokumentacije (LaTeX)](dokumentacija/spletna_stran.tex)
