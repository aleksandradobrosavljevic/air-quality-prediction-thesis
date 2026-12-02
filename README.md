# Predviđanje koncentracije suspendovanih čestica PM2.5 i PM10 primenom metoda mašinskog učenja

Projekat za završni rad: **Predviđanje koncentracije suspendovanih čestica PM2.5 i PM10 u vazduhu primenom metoda mašinskog učenja**
(Prirodno-matematički fakultet, Univerzitet u Kragujevcu).

Notebook `airPollutionThesis.ipynb` sadrži ceo postupak: učitavanje i ispravku podataka, kontrolu kvaliteta, istraživačku analizu,
formiranje atributa, modele i evaluaciju. Cilj je predviđanje dnevne koncentracije PM10 i PM2.5 za 1, 3 i 7 dana unapred
na stanicama Agencije za zaštitu životne sredine Republike Srbije (SEPA).

## Podaci

| Fajl | Opis | Izvor |
|---|---|---|
| `2013.xlsx` ... `2024.xlsx` | dnevne koncentracije PM10 i PM2.5 po stanicama (jedan fajl po godini) | SEPA, Portal otvorenih podataka Republike Srbije (data.gov.rs, skup „Kvalitet vazduha“) |
| `Popovac.csv`, `Kosjeric.csv`, ... (14 fajlova) | dnevni meteorološki podaci za lokaciju svake stanice | Open-Meteo (reanaliza ERA5) |
| `blh_*.csv` (14 fajlova po stanicama i zbirni fajl  `blh_dnevno.csv`) | dnevni proseci visine graničnog sloja (BLH) za svaku stanicu | Open-Meteo (reanaliza ERA5) |

Fajlovi `blh_*.csv` se nalaze u repozitorijumu, pa pokretanje notebook-a ne zavisi od internet veze ni od dostupnosti Open-Meteo servisa.
Ćelija za BLH preuzima podatke sa API-ja samo ako odgovarajući fajl ne postoji u folderu.

## Ispravke ulaznih podataka

Provera originalnih Excel fajlova pokazala je dve greške koje notebook ispravlja (odeljak „Ispravka ulaznih PM2.5 podataka“):

1. **Duplirane serije.** PM2.5 za Obrenovac Centar (2019) i Popovac (2020) je kopija PM2.5 serije Kosjerića; ove dve serije se uklanjaju.
2. **Pomeraj od jednog dana.** PM2.5 od 1. 3. do 31. 12. 2020. kasni jedan dan u odnosu na PM10. U fajlovima nije nađena konkretna greška u datumima,
   pa je zaključak statistički (korelacije sa PM10 i sa vremenskim prilikama, kao i izbor početka pomeraja, prikazani su u notebook-u).
   Vrednosti su vraćene na prethodni datum, a 29. 2. 2020. za PM2.5 je izostavljen.

Godišnji proseci ispravljenih serija uporedivi su sa godišnjim izveštajima SEPA za 2019. i 2020. godinu (tabela u notebook-u).
Posle ispravke i dalje postoje dani u kojima je PM2.5 veći od PM10 (564 para na 13 izabranih stanica; najviše na pojedinim beogradskim stanicama
i godinama, na primer Stari grad 2018. i Novi Beograd 2021.). To je ostao nerešen problem u ulaznim podacima.

## Pokretanje

1. Instalirati Python 3 (rad je rađen sa verzijom 3.8) i potrebne biblioteke:
   ```
   pip install -r requirements.txt
   ```
2. Pokrenuti Jupyter u folderu projekta i otvoriti notebook:
   ```
   jupyter notebook zavrsniRad.ipynb
   ```
3. Izvršiti ćelije redom (*Run All*). Svi ulazni fajlovi (`.xlsx` i `.csv`) moraju biti u istom folderu kao notebook.
   Izvršavanje može da traje duže zbog podešavanja hiperparametara (Optuna) i LSTM modela.

Notebook piše nove fajlove u svoj folder (`master_long.csv`, `meteo_spojeno.csv`, `finalni_skup_*.csv`, `rezultati_*.csv`, slike u `slike_za_rad/`);
ti fajlovi su navedeni u `.gitignore` i ne nalaze se u repozitorijumu.

**Ponovljivost.** Slučajna semena su fiksirana (seed 42), pa XGBoost, ARIMA/ARIMAX i podešavanje pomoću Optune daju iste rezultate pri svakom pokretanju.
LSTM modeli se, uprkos fiksiranom semenu, malo razlikuju između pokretanja (na primer MAE višekanalnog LSTM modela za PM10 na 3 dana
kreće se oko 13,5–13,8 µg/m³). Brojevi u radu potiču iz jednog, završnog pokretanja notebook-a, čiji su izlazi sačuvani u `zavrsniRad.ipynb`.

## Glavni rezultati

Test skup 2023–2024, sve stanice (mere: R² i MAE u µg/m³).

| Model / zagađivač | 1 dan | 3 dana | 7 dana |
|---|---|---|---|
| XGBoost, PM10 (R², MAE) | 0,655 / 10,19 | 0,402 / 13,96 | 0,359 / 14,77 |
| XGBoost, PM2.5 (R², MAE) | 0,759 / 6,76 | 0,527 / 9,66 | 0,481 / 10,27 |
| Naivna prognoza, PM10 (R²) | 0,537 | 0,009 | −0,008 |
| Naivna prognoza, PM2.5 (R²) | 0,678 | 0,220 | 0,207 |

- XGBoost je najbolji ili izjednačen sa najboljim; LSTM nije dosledno bolji.
  Optuna i gama funkcija cilja daju samo male promene.
- Tačnost najviše opada između 1 i 3 dana unapred.
- Prekoračenje praga od 50 µg/m³ (PM10, 1 dan): preciznost 0,723, odziv 0,731,
  F1 0,727.
- Visoke koncentracije se sistematski potcenjuju, a greške su u grejnoj sezoni više nego dvostruko veće.
  
## Struktura notebook-a

1. Priprema podataka: učitavanje Excel fajlova, provera i ispravka grešaka, provera učitavanja
2. Meteorološki podaci i izbor stanica (stanice sa najmanje 5 godina PM10 i PM2.5)
3. Istraživačka analiza podataka, kontrola kvaliteta i nedostajuće vrednosti (popunjavanje unapred do 7 dana)
4. Inženjering atributa: kalendarske promenljive, prethodne vrednosti i klizni proseci koncentracija, meteorološke promenljive istog dana
   i temperatura sa kašnjenjem od jednog dana (kašnjenje i klizni prosek za ostale meteorološke promenljive se ne koriste)
5. Modeli za PM10 i PM2.5: naivni i sezonski naivni, ARIMA/ARIMAX, XGBoost (osnovni, Optuna, gama funkcija cilja), LSTM (osnovni, rano zaustavljanje, višekanalni)
6. Evaluacija: MAE, RMSE, R², MAPE, MASE, klasifikacija prekoračenja (dnevna vrednost PM10 ≥ 50 µg/m³), sezone, poređenje metoda popunjavanja, slike za rad

Hronološka podela: trening do kraja 2021, validacija 2022, test od 2023. godine.

## Rezultati

Svi rezultati (MAE, RMSE, R², MAPE, MASE, klasifikacija prekoračenja, analiza po sezonama i po nivou koncentracije) nalaze se u notebook-u,
a zbirna tabela svih modela upisuje se u `rezultati_svih_modela.csv`. Poređenje modela i zaključci opisani su u radu; napomene o ograničenjima
(ARIMA i ARIMAX su ocenjeni samo na stanici Beograd Mostar, a ARIMAX koristi stvarne buduće meteorološke vrednosti) nalaze se u odgovarajućim odeljcima notebook-a.
