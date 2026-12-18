# GRZS-analiza

[**Odpri najnovejšo analizo z grafi**](https://ada1312.github.io/GRZS-analiza/)

Analiza gorskih reševanj v Sloveniji od leta 2006. Grafi prikazujejo trende
intervencij, dejavnosti, vrste reševalnih akcij, poškodbe in primerjave enot.

## Javni vir podatkov

Gorska reševalna zveza Slovenije (GRZS) na svoji spletni strani javno objavlja
letne statistike po reševalnih enotah. Zajete so intervencije, ki so
administrativno zaključene ali imajo popolno poročilo. Podatki za tekoče leto
so lahko nepopolni. [Statistika nesreč GRZS](https://www.grzs.si/resevanje/statistika-nesrec/)

## Najnovejši podatki in grafi

Prvi dan v mesecu se osvežijo podatki in na spletni strani objavijo novi grafi. Odprite
zadnji uspešni zagon in v razdelku **Artifacts** prenesite
**grzs-monthly-report**. Arhiv vsebuje CSV, letne datoteke JSON in zvezek
`notebooks/grzs_analiza.executed.ipynb` z izrisanimi grafi.
[Zagoni mesečnega osveževanja](https://github.com/ada1312/GRZS-analiza/actions/workflows/refresh-data.yml)

## Zagon v svojem okolju

[Jupyterjev zvezek](notebooks/grzs_analiza.ipynb) lahko zaženete tudi lokalno.

```bash
python3 -m pip install -r requirements-notebook.txt
python3 scripts/fetch_stats.py
jupyter lab notebooks/grzs_analiza.ipynb
```
