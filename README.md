# Predviđanje cena porodičnih kuća u Njujorku

Projekat iz mašinskog učenja: regresija prodajne cene kuća sa 1 do 3 stana u Njujorku. Porede se pojedinačni modeli (Ridge, KNN, stablo odlučivanja) i ansambli (HistGradientBoosting, Random Forest, stacking), ispituje se redukcija dimenzionalnosti (selekcija atributa, LASSO), a završno poređenje dva izabrana modela na test skupu ocenjuje se 95% intervalom poverenja (upareni bootstrap).

Ceo postupak, rezultati i diskusija nalaze se u notebook-u `projekat.ipynb`.

## Podaci

- Izvor: Kaggle, [Current NYC Property Sales](https://www.kaggle.com/datasets/datasciencedonut/current-nyc-property-sales)
- Jedan red je jedna prodaja nekretnine; ciljna promenljiva je `SALE PRICE` (USD).
- Koriste se prodaje kuća sa 1–3 stana od 2019. godine. Trening skup: januar 2019 – septembar 2022, test skup: oktobar 2022 – novembar 2023 (vremenska podela).

Podaci nisu u repozitorijumu (oko 380 MB). Za pokretanje:
1. preuzeti CSV fajl sa gornjeg linka;
2. sačuvati ga kao `data/nyc-property-sales.csv` (folder `data` u korenu repozitorijuma).

## Pokretanje

Potreban je Python 3.13.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

Zatim otvoriti `projekat.ipynb` (VS Code sa Jupyter ekstenzijom ili Jupyter Notebook), izabrati kernel iz `.venv` i pokrenuti sve ćelije redom (Restart Kernel and Run All). Ceo notebook se izvršava za oko 25–30 minuta, najduže traju podešavanje hiperparametara i stacking.

## Ponovljivost

- `random_state = 42` (konstanta `RANDOM_STATE`) fiksiran je u svim modelima, pretragama, podelama unutar stackinga i bootstrap-u.
- Validacione podele (`TimeSeriesSplit`, 5 podela) ne zavise od slučajnosti.
- Verzije biblioteka su u `requirements.txt` (ključne: scikit-learn 1.9.1, pandas 3.1.2, numpy 2.5.5).
- Sve što uči iz podataka (imputacija, skaliranje, kodiranje, selekcija) nalazi se u scikit-learn `Pipeline`-u, pa se uči samo na trening delu svake podele.

## Glavni rezultati (test skup)

| Model | MAE | RMSE | R² |
|---|---|---|---|
| LASSO (`alpha = 0,0003`) | oko 244.100 \$ | oko 780.500 \$ | 0,63 |
| Stacking (boosting + Random Forest) | oko 222.000 \$ | oko 671.800 \$ | 0,73 |

Razlika u MAE je oko 22.100 \$ (9,1%), sa 95% intervalom poverenja od oko 18.900 \$ do 25.500 \$.
