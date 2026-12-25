# Predviđanje cene polovnih automobila sa sajta CarDekho

Seminarski rad iz predmeta **Uvod u nauku o podacima**

**Autori:** Mihailo Golubović 42/2022, Vladimir Dumanović 47/2022

## O projektu

Cilj rada je da se na osnovu karakteristika polovnog automobila (starost, pređeni kilometri, snaga motora, vrsta goriva, tip menjača, marka, model…) predvidi njegova prodajna cena. Radi se o problemu regresije.

Korišćen je skup podataka [Vehicle dataset](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho) sa Kaggle-a, sa podacima o 8128 automobila sa indijskog sajta CarDekho. Posle čišćenja podataka ostalo je 6718 automobila.

## Tok rada

1. **Priprema podataka:** uklanjanje duplikata, pretvaranje tekstualnih kolona u brojeve, svođenje obrtnog momenta na Nm, rešavanje nelogičnih i nedostajućih vrednosti, podela na trening i test skup. Cela dalja analiza radi se samo na trening skupu.
2. **Univarijantna analiza:** raspodele svih promenljivih i Shapiro-Wilk test normalnosti cene.
3. **Feature engineering:** starost automobila, kilometri po godini, marka i model iz naziva, spajanje retkih kategorija, logaritam cene, ograničena starost (najviše 17 godina).
4. **Bivarijantna analiza:** Pearsonova i Spearmanova korelacija, Wilcoxon, Kruskal-Wallis i hi-kvadrat test, vozila koja odskaču od ostalih.
5. **Multivarijantna analiza:** zajednički uticaj više promenljivih na cenu (npr. starost i snaga motora).
6. **Selekcija promenljivih:** multikolinearnost (GVIF) i `step` za linearnu regresiju, Lasso, važnost promenljivih za Random forest i XGBoost, uz poređenje šta je koji model izabrao.
7. **Modeli:** linearna regresija građena postepeno (M0–M8), Ridge, Lasso, Random forest (uz podešavanje `mtry`) i XGBoost, uz poređenje na test skupu.

## Rezultati

Rezultati na test skupu (20% podataka, koje modeli nisu videli tokom učenja):

| Model | RMSE (log cena) | R² | Prosečna greška (MAPE) |
|---|---|---|---|
| M0 (predviđanje prosekom) | 0,744 | 0,000 | 72,8% |
| Linearna regresija M8 | 0,220 | 0,913 | 16,6% |
| Ridge | 0,220 | 0,913 | 16,7% |
| Lasso | 0,227 | 0,907 | 17,1% |
| **Random forest** | **0,211** | **0,919** | **15,7%** |
| XGBoost | 0,212 | 0,919 | 15,6% |

## Zaključak

Cena polovnog automobila može se dovoljno pouzdano predvideti za okvirnu procenu vrednosti. Najbolji model, Random forest, objašnjava oko 92% varijabilnosti cene i u proseku greši za oko 15,7% cene.

- Cenu najviše određuje **starost** automobila, a zatim **snaga motora** i **marka i model**. Ostale karakteristike malo doprinose kada su ove poznate.
- **Logaritam cene** bio je ključan za linearne modele, jer je cena jako asimetrična.
- Od izmena uvedenih na osnovu grafika linearnom modelu je najviše pomogla najjednostavnija, **ograničavanje starosti na 17 godina**, ali nije svaka logična ideja uspela.
- Sva četiri modela sa selekcijom zadržala su starost, marku, model, snagu, zapreminu motora i potrošnju goriva.
- Random forest i XGBoost su tačniji od linearnih modela, ali se teže tumače. Linearni model M8 je bolji izbor kada je cilj objasniti od čega cena zavisi.
- Modeli najviše greše kod retkih i skupih automobila, pre svega skoro novih luksuznih, čiju cenu potcenjuju.

## Struktura repozitorijuma

| Fajl | Opis |
|---|---|
| `seminarski.Rmd` | ceo rad: tekst, kod i tumačenja |
| `data/Car details v3.csv` | skup podataka |
| `stil.docx` | Word šablon za izgled dokumenta (naslov i podnaslovi) |

## Pokretanje

Potrebni su R (4.x) i paketi:

```r
install.packages(c("tidyverse", "car", "glmnet", "randomForest", "xgboost", "knitr", "rmarkdown"))
```

Rad se dobija otvaranjem `seminarski.Rmd` u RStudio-u i klikom na **Knit**. Ceo dokument se izvršava oko 5 minuta, najviše zbog Random foresta. Za PDF izlaz potreban je LaTeX (npr. `tinytex::install_tinytex()`).
