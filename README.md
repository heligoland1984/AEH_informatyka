 Klasyfikacja stadiów snu (Sleep Staging) z danych EEG

## Opis projektu
Projekt realizuje automatyczny potok (pipeline) przetwarzania danych neurobiologicznych w celu 
klasyfikacji stadiów snu na podstawie sygnałów EEG. Celem jest przejście od surowych plików .edf 
do wytrenowanego modelu Random Forest, który rozpoznaje fazy snu.

## Źródło danych
Dane pochodzą z bazy **Sleep-EDF Database** dostępnej w serwisie **PhysioNet**.
- Pobieranie odbywa się automatycznie za pomocą skryptu `data/download.py`.

## Struktura projektu

sleep_staging/
│
├── data/
│   ├── download.py        # pobiera pliki Sleep-EDF .edf z PhysioNet
│   ├── loader.py          # odczytuje surowe EDF + plik hipnogramu
│   └── epocher.py         # dzieli sygnał ciągły na 30s fragmenty
│
├── features/
│   ├── band_power.py      # scipy.signal.welch → 5 band powers per epoch
│   ├── stats_features.py  # wariancja, skośność, zero-crossing rate
│   └── build_dataset.py   # łączy wszystkie atrybuty w jeden DataFrame + etykiety
│
├── model/
│   ├── train.py           # train/test split, Random Forest, cross-validation
│   ├── evaluate.py        # accuracy, F1 per stage, confusion matrix plot
│   └── model.pkl          # saved model (joblib)
│
├── output/
│   ├── hypnogram.py       # plots predicted stages across the whole night
│   ├── band_heatmap.py    # seaborn heatmap of band power per channel
│   └── report.csv         # epoch-by-epoch predictions + true labels
│
├── main.py                # runs the whole pipeline end to end
└── requirements.txt       # numpy, scipy, pandas, scikit-learn, matplotlib, seaborn
