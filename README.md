# APCD: Vtláčanie odpadových vôd a zemetrasenia v Oklahome

Projekt skúma priestorové a časové vzťahy medzi vtláčaním odpadových vôd a seizmickou aktivitou v Oklahome. Obsahuje prieskumnú analýzu údajov a tri modely na predikciu počtu zemetrasení a ich maximálnej magnitúdy.

## Súbory projektu

### Notebooky

- [`zadanie.ipynb`](./zadanie.ipynb) – prieskumná analýza údajov, časových radov a priestorovej autokorelácie.
- [`conv3d_1.ipynb`](./conv3d_1.ipynb) – priestorovo-časová predikcia pomocou modelu Conv3D.
- [`gconvgru_2.ipynb`](./gconvgru_2.ipynb) – predikcia pomocou grafovej rekurentnej siete GConvGRU.
- [`cnn_lstm_3.ipynb`](./cnn_lstm_3.ipynb) – predikcia pomocou kombinácie CNN a LSTM.

Všetky tri modelové notebooky používajú spoločné vstupné údaje a časové rozdelenie: trénovacie obdobie do roku 2016, validáciu za rok 2017 a testovanie za roky 2018–2019. Cieľom je predikovať výsledky na nasledujúci mesiac v priestorovej mriežke 20 × 20.

### Údaje

- [`data/uic_injection_volumes_2011_2019.csv`](./data/uic_injection_volumes_2011_2019.csv) – mesačné objemy vtláčania záznamov UIC za roky 2011–2019.
- [`data/earthquakes_2010_2026.csv`](./data/earthquakes_2010_2026.csv) – katalóg zemetrasení za roky 2010–2026.

Súbor so zemetraseniami je príliš veľký na uloženie v Gite a je v `.gitignore`. Pred spustením notebookov ho získajte samostatne a uložte pod uvedeným názvom do priečinka `data`.

## Spustenie

Otvorte notebooky v Jupyteri z koreňového priečinka projektu a spúšťajte ich bunky postupne zhora nadol. Potrebujete Python, Jupyter a knižnice používané v notebookoch: NumPy, pandas, Matplotlib, seaborn, statsmodels, libpysal, esda a PyTorch. Notebooky pracujú s oboma súbormi v priečinku `data`.
