# Predviđanje cene polovnih automobila sa sajta CarDekho

Seminarski rad iz predmeta **Uvod u nauku o podacima**

**Autori:** Mihailo Golubović 42/2022, Vladimir Dumanović 47/2022

## O projektu

Cilj rada je da se na osnovu karakteristika polovnog automobila (starost, pređeni kilometri, snaga motora, vrsta goriva, tip menjača, marka, model…) predvidi njegova prodajna cena. Radi se o problemu regresije.

Korišćen je skup podataka [Vehicle dataset](https://www.kaggle.com/datasets/nehalbirla/vehicle-dataset-from-cardekho) sa Kaggle-a, sa podacima o 8128 automobila sa indijskog sajta CarDekho. Posle čišćenja podataka ostalo je 6718 automobila.

## Tok rada

1. **Priprema podataka:** uklanjanje duplikata, pretvaranje tekstualnih kolona u brojeve, svođenje obrtnog momenta na Nm, rešavanje nelogičnih i nedostajućih vrednosti.
2. **Univarijantna analiza:** raspodele svih promenljivih i Shapiro-Wilk test normalnosti cene.
3. **Feature engineering:** starost automobila, kilometri po godini, marka i model iz naziva, spajanje retkih kategorija, logaritam cene.
4. **Multivarijantna analiza:** Spearmanova korelacija, Wilcoxon, Kruskal-Wallis i hi-kvadrat test.
5. **Selekcija promenljivih:** multikolinearnost (VIF).
6. **Modeli:** linearna regresija građena postepeno (M0–M6), Ridge, Lasso, Random forest i XGBoost, uz poređenje na test skupu.

## Rezultati

Rezultati na test skupu (20% podataka, koje modeli nisu videli tokom učenja):

| Model | RMSE (log cena) | R² | Prosečna greška (MAPE) |
|---|---|---|---|
| M0 (predviđanje prosekom) | 0,744 | 0,000 | 72,8% |
| Linearna regresija M5 | 0,223 | 0,910 | 17,0% |
| Ridge | 0,225 | 0,908 | 17,1% |
| Lasso | 0,226 | 0,908 | 17,1% |
| **Random forest** | **0,209** | **0,921** | **15,5%** |
| XGBoost | 0,210 | 0,921 | 15,5% |

## Zaključak

Cena polovnog automobila može se dovoljno pouzdano predvideti za okvirnu procenu vrednosti. Najbolji model, Random forest, objašnjava oko 92% varijabilnosti cene i u proseku greši za oko 15,5% cene.

- Cenu najviše određuje **starost** automobila, a zatim **snaga motora** i **marka i model**. Ostale karakteristike malo doprinose kada su ove poznate.
- **Logaritam cene** bio je ključan za linearne modele, jer je cena jako asimetrična.
- Članovi uvedeni na osnovu grafika (kvadrati starosti i snage, sinergija starosti i tipa menjača) dali su bolji linearni model od Ridge i Lasso regresije, ali nije svaka logična ideja uspela.
- Random forest i XGBoost su tačniji od linearnih modela, ali se teže tumače. Linearni model M5 je bolji izbor kada je cilj objasniti od čega cena zavisi.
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

Rad se dobija otvaranjem `seminarski.Rmd` u RStudio-u i klikom na **Knit**. Ceo dokument se izvršava oko 2 minuta, najviše zbog Random foresta. Za PDF izlaz potreban je LaTeX (npr. `tinytex::install_tinytex()`).
