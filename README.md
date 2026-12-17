# Prophet — ściąga

Najważniejsze funkcje biblioteki [Prophet](https://facebook.github.io/prophet/) w jednym miejscu. Przyda się przy ćwiczeniach z tego repozytorium:

- [BIKES_IN_CRACOW](BIKES_IN_CRACOW/README.md): dobowy ruch rowerowy w Krakowie,
- [PEDERSTIANS_AND_BIKERS_ACCIDENTS](PEDERSTIANS_AND_BIKERS_ACCIDENTS/README.md): miesięczna liczba świadczeń dla rannych pieszych i rowerzystów,
- [PEDESTRAINS/docs_example.ipynb](PEDESTRAINS/docs_example.ipynb): przykład z dokumentacji, lockdowny jako święta.

Wszystko sprawdzone na prophet 1.5.0 (Python 3.13, pandas 3.1, cmdstanpy 1.3).

> **Zanim zaczniesz.** Prophet 1.5.0 nie działa z cmdstanpy 2.0, a `pip install prophet` instaluje właśnie tę wersję. Model się dopasuje, ale `cross_validation` skończy się błędem `Unknown variable name: runset`. Zainstaluj starszą wersję:
>
> ```bash
> pip install "cmdstanpy<2"
> ```

## Importy

```python
import pandas as pd
import matplotlib.pyplot as plt
from prophet import Prophet
from prophet.plot import add_changepoints_to_plot, plot_cross_validation_metric
from prophet.diagnostics import cross_validation, performance_metrics
```

## Dane wejściowe

Prophet przyjmuje ramkę z dwiema kolumnami o stałych nazwach:

| Kolumna | Typ | Zawartość |
| --- | --- | --- |
| `ds` | `datetime`, bez strefy czasowej | data (albo data z godziną) |
| `y` | liczba | wartość, którą prognozujesz |

```python
df = dane[['data', 'liczba']].rename(columns={'data': 'ds', 'liczba': 'y'})
df['ds'] = pd.to_datetime(df['ds'])
```

- Braki w `y` są dozwolone: `fit` pomija te wiersze, a prognoza i tak obejmie ich daty. Wartość odstającą najprościej zamienić na brak: `df.loc[warunek, 'y'] = None`.
- Brak w `ds` kończy się błędem.
- Strefę czasową usuniesz tak: `df['ds'] = df['ds'].dt.tz_localize(None)`.

## Podstawowy schemat

```python
m = Prophet()                                    # 1. model i jego ustawienia
m.fit(df)                                        # 2. dopasowanie do danych
future = m.make_future_dataframe(periods=365)    # 3. daty: historia + 365 dni
forecast = m.predict(future)                     # 4. prognoza
fig = m.plot(forecast)                           # 5. wykres prognozy
fig = m.plot_components(forecast)                #    i składowych
```

- Model dopasujesz tylko raz. Żeby zmienić parametry albo dane, utwórz nowy `Prophet()`.
- `add_seasonality`, `add_regressor` i `add_country_holidays` wywołujesz przed `fit`.

## Wynik `predict`

| Kolumna | Zawartość |
| --- | --- |
| `ds` | data |
| `yhat` | prognoza |
| `yhat_lower`, `yhat_upper` | przedział niepewności, domyślnie 80% (`interval_width`) |
| `trend`, `trend_lower`, `trend_upper` | trend |
| `yearly`, `weekly`, `daily` | składowe sezonowe, tylko te, które są w modelu |
| `holidays` | łączny efekt świąt; każde święto ma też własną kolumnę |
| nazwa regresora | wkład regresora |
| `additive_terms`, `multiplicative_terms` | suma składowych addytywnych i multiplikatywnych |

`yhat = trend * (1 + multiplicative_terms) + additive_terms`

```python
forecast[['ds', 'yhat', 'yhat_lower', 'yhat_upper']].tail()
```

## Parametry `Prophet(...)`

| Parametr | Domyślnie | Co robi |
| --- | --- | --- |
| `growth` | `'linear'` | rodzaj trendu: `'linear'`, `'logistic'` (z nasyceniem, zob. niżej) albo `'flat'` (stały) |
| `changepoint_prior_scale` | `0.05` | elastyczność trendu: więcej = trend łatwiej zmienia kierunek. Zwykle 0.001–0.5 |
| `n_changepoints` | `25` | liczba kandydatów na punkty zmiany trendu |
| `changepoint_range` | `0.8` | jaką część historii, licząc od początku, przeszukać w poszukiwaniu punktów zmiany |
| `changepoints` | `None` | własna lista dat punktów zmiany |
| `yearly_seasonality` | `'auto'` | `True`, `False` albo liczba składników Fouriera (domyślnie 10) |
| `weekly_seasonality` | `'auto'` | jak wyżej, domyślnie 3 składniki |
| `daily_seasonality` | `'auto'` | jak wyżej, domyślnie 4 składniki |
| `seasonality_mode` | `'additive'` | `'multiplicative'`, gdy wahania sezonowe rosną razem z trendem |
| `seasonality_prior_scale` | `10.0` | siła sezonowości: mniej = słabsza i gładsza. Zwykle 0.01–10 |
| `holidays` | `None` | ramka ze świętami i wydarzeniami |
| `holidays_prior_scale` | `10.0` | siła efektu świąt |
| `holidays_mode` | jak `seasonality_mode` | tryb świąt: addytywny albo multiplikatywny |
| `interval_width` | `0.8` | szerokość przedziału niepewności, np. `0.95` |
| `mcmc_samples` | `0` | liczba > 0 włącza pełne próbkowanie MCMC: wolniej, ale przedział obejmuje też niepewność sezonowości |
| `uncertainty_samples` | `1000` | `0` wyłącza przedziały niepewności i przyspiesza `predict` |

Co oznacza `'auto'` przy sezonowościach:

- roczna włącza się przy co najmniej 2 latach historii,
- tygodniowa przy co najmniej 2 tygodniach historii i obserwacjach częstszych niż co tydzień,
- dobowa przy co najmniej 2 dniach historii i obserwacjach częstszych niż raz na dobę.

## Daty do prognozy: `make_future_dataframe`

```python
future = m.make_future_dataframe(periods=365)                        # 365 dni
future = m.make_future_dataframe(periods=24, freq='MS')              # 24 miesiące
future = m.make_future_dataframe(periods=52, freq='W')               # 52 tygodnie
future = m.make_future_dataframe(periods=30, include_history=False)  # tylko przyszłość
```

- `periods` to liczba kroków o długości `freq`, a nie liczba dni.
- `freq` przyjmuje kody pandas: `'D'` dzień, `'W'` tydzień, `'MS'` pierwszy dzień miesiąca, `'ME'` ostatni dzień miesiąca, `'h'` godzina. Dobierz go do swoich danych.
- W pandas 3 kod `'M'` już nie działa: użyj `'MS'` albo `'ME'`.

Prognoza do konkretnej daty:

```python
koniec = pd.Timestamp('2028-12-31')
future = m.make_future_dataframe(periods=(koniec - df['ds'].max()).days)

# albo zbuduj daty samodzielnie
future = pd.DataFrame({'ds': pd.date_range(df['ds'].min(), koniec, freq='D')})
```

## Sezonowość

```python
m = Prophet(weekly_seasonality=False)    # wyłącza wbudowaną sezonowość tygodniową
m = Prophet(yearly_seasonality=20)       # bardziej elastyczna sezonowość roczna

m = Prophet()
m.add_seasonality(name='miesieczna', period=30.5, fourier_order=5)
```

`add_seasonality(name, period, fourier_order, prior_scale=None, mode=None, condition_name=None)`

| Argument | Znaczenie |
| --- | --- |
| `period` | długość cyklu w dniach: rok `365.25`, tydzień `7`, miesiąc `30.5` |
| `fourier_order` | więcej = bardziej złożony kształt, ale też łatwiej o przeuczenie |
| `prior_scale` | siła tej jednej sezonowości |
| `mode` | `'additive'` albo `'multiplicative'` dla tej jednej sezonowości |
| `condition_name` | kolumna z `True`/`False`: sezonowość działa tylko w wierszach z `True` |

Sezonowość warunkowa, np. inny rytm tygodnia latem i poza latem:

```python
df['lato'] = df['ds'].dt.month.isin([6, 7, 8])
df['nie_lato'] = ~df['lato']

m = Prophet(weekly_seasonality=False)
m.add_seasonality(name='tydzien_lato', period=7, fourier_order=3, condition_name='lato')
m.add_seasonality(name='tydzien_reszta', period=7, fourier_order=3, condition_name='nie_lato')
m.fit(df)

future = m.make_future_dataframe(periods=365)
future['lato'] = future['ds'].dt.month.isin([6, 7, 8])    # te same kolumny w future
future['nie_lato'] = ~future['lato']
```

## Święta i wydarzenia

```python
swieta = pd.DataFrame({
    'holiday': 'majowka',
    'ds': pd.to_datetime(['2023-05-01', '2024-05-01', '2025-05-01', '2026-05-01']),
    'lower_window': -1,   # efekt zaczyna się dzień wcześniej
    'upper_window': 2,    # i trwa jeszcze dwa dni po
})
m = Prophet(holidays=swieta)
```

| Kolumna | Wymagana | Zawartość |
| --- | --- | --- |
| `holiday` | tak | nazwa święta |
| `ds` | tak | data; każde wystąpienie to osobny wiersz |
| `lower_window` | razem z `upper_window` | ile dni przed `ds`, liczba ≤ 0 |
| `upper_window` | razem z `lower_window` | ile dni po `ds`, liczba ≥ 0 |
| `prior_scale` | nie | siła efektu tego święta |

- Jeśli święto ma działać w prognozie, wpisz też jego przyszłe daty.
- Wydarzenie jednorazowe, np. lockdown, to jeden wiersz z `upper_window` równym długości w dniach. Model nie przeniesie go na przyszłość. Zob. [PEDESTRAINS/docs_example.ipynb](PEDESTRAINS/docs_example.ipynb).
- Do kilku wydarzeń naraz połącz ramki: `pd.concat([swieta, lockdowny])`.

Święta państwowe:

```python
m = Prophet()
m.add_country_holidays(country_name='PL')
m.fit(df)
m.train_holiday_names        # święta, które trafiły do modelu
```

Te same święta jako zwykła ramka, np. żeby coś do niej dopisać:

```python
from prophet.make_holidays import make_holidays_df

swieta_pl = make_holidays_df(year_list=[2024, 2025, 2026], country='PL')
```

## Regresory (dodatkowe zmienne)

```python
m = Prophet()
m.add_regressor('temperatura')                  # przed fit
m.fit(df)                                       # df ma kolumny: ds, y, temperatura

future = m.make_future_dataframe(periods=365)
future['temperatura'] = ...                     # wartości także dla przyszłych dat
forecast = m.predict(future)
```

`add_regressor(name, prior_scale=None, standardize='auto', mode=None)`

- Kolumna regresora musi być w `df` i w `future`, bez braków. W `df` dotyczy to wierszy z `y`.
- Regresor domyślnie jest standaryzowany, chyba że ma tylko wartości 0 i 1.
- Wkład regresora jest w kolumnie `forecast` o jego nazwie, a na `plot_components` w panelu `extra_regressors_additive`.

Współczynniki regresorów:

```python
from prophet.utilities import regressor_coefficients

regressor_coefficients(m)    # kolumny: regressor, regressor_mode, center, coef_lower, coef, coef_upper
```

`coef` mówi, o ile zmienia się `y`, gdy regresor rośnie o 1 (w trybie multiplikatywnym: jaka to część trendu).

## Trend z nasyceniem

Gdy wartości nie mogą przekroczyć pewnego poziomu:

```python
df['cap'] = 1000         # górna granica, wymagana
df['floor'] = 0          # dolna granica, opcjonalna
m = Prophet(growth='logistic')
m.fit(df)

future = m.make_future_dataframe(periods=365)
future['cap'] = 1000     # granice także w future
future['floor'] = 0
forecast = m.predict(future)
```

## Wykresy

| Funkcja | Co rysuje |
| --- | --- |
| `m.plot(forecast)` | dane (czarne kropki), prognozę i przedział niepewności |
| `m.plot_components(forecast)` | trend, sezonowości, święta i regresory, każde osobno |
| `add_changepoints_to_plot(fig.gca(), m, forecast)` | punkty zmiany trendu (czerwone linie) i trend |
| `plot_cross_validation_metric(df_cv, metric='mape')` | błąd w zależności od horyzontu prognozy |
| `plot_seasonality(m, 'yearly')` | jedną sezonowość |
| `plot_forecast_component(m, forecast, 'trend')` | jedną składową prognozy |
| `plot_components_plotly(m, forecast)` | interaktywne składowe, potrzebny `plotly` |

Funkcje bez `m.` importujesz z `prophet.plot`. Interaktywny `plot_plotly(m, forecast)` w prophet 1.5.0 kończy się błędem `The truth value of a DataFrame is ambiguous`, więc prognozę rysuj przez `m.plot`.

```python
fig = m.plot(forecast, xlabel='Data', ylabel='Liczba')
add_changepoints_to_plot(fig.gca(), m, forecast)
plt.show()

fig, ax = plt.subplots(figsize=(12, 5))   # wykres na własnej osi
m.plot(forecast, ax=ax)
```

`add_changepoints_to_plot` pokazuje tylko zmiany nachylenia większe niż `threshold=0.01`.

## Walidacja krzyżowa i metryki

```python
df_cv = cross_validation(m, initial='730 days', period='180 days', horizon='365 days')
df_p = performance_metrics(df_cv)
df_p[['horizon', 'mape', 'coverage']]
```

Prophet dopasowuje model kilka razy, za każdym razem na danych do innego punktu odcięcia, i porównuje prognozę z tym, co się naprawdę stało.

| Argument | Znaczenie |
| --- | --- |
| `initial` | długość pierwszego zbioru treningowego; domyślnie 3 × `horizon` |
| `period` | co ile przesuwać punkt odcięcia; domyślnie `horizon` / 2 |
| `horizon` | jak daleko prognozować |
| `cutoffs` | własna lista punktów odcięcia zamiast `initial` i `period` |
| `parallel` | `'processes'` liczy na kilku rdzeniach, szybciej |

- `parallel='processes'` w notatniku działa od razu. W zwykłym skrypcie `.py` kod uruchamiający walidację musi być pod `if __name__ == '__main__':`.
- Długości podajesz jak dla `pd.Timedelta`: `'365 days'`, `'52 W'`, `'24 h'`. Miesięcy tu nie ma, więc dla danych miesięcznych też licz w dniach.
- `df_cv` ma kolumny `ds`, `yhat`, `yhat_lower`, `yhat_upper`, `y`, `cutoff`.

`performance_metrics(df_cv, metrics=None, rolling_window=0.1, monthly=False)`

| Metryka | Znaczenie |
| --- | --- |
| `mse`, `rmse` | średni błąd kwadratowy i jego pierwiastek; `rmse` jest w jednostkach `y` |
| `mae` | średni błąd bezwzględny, w jednostkach `y` |
| `mape` | średni bezwzględny błąd procentowy jako ułamek: `0.12` to 12%. Pomijany, gdy któreś `y` jest równe 0 |
| `mdape` | jak `mape`, ale mediana zamiast średniej |
| `smape` | symetryczny `mape`, też ułamek |
| `coverage` | jaka część obserwacji wpadła w przedział `[yhat_lower, yhat_upper]`; przy `interval_width=0.8` dobrze, gdy wynosi około 0.8 |

- `rolling_window` mówi, jaką część wyników uśrednić w jednym wierszu. `rolling_window=1` daje jeden wiersz dla wszystkich horyzontów naraz.
- `monthly=True` liczy horyzont w miesiącach kalendarzowych, co przydaje się przy danych miesięcznych.
- `metrics=['mae', 'mape']` wybiera tylko część metryk.

## Strojenie parametrów

Porównujesz kilka ustawień walidacją krzyżową i wybierasz to z najmniejszym błędem. Każde ustawienie to osobna walidacja, więc to trwa.

```python
import itertools

siatka = {
    'changepoint_prior_scale': [0.001, 0.01, 0.1, 0.5],
    'seasonality_prior_scale': [0.01, 0.1, 1.0, 10.0],
}
wyniki = []
for cps, sps in itertools.product(*siatka.values()):
    m = Prophet(changepoint_prior_scale=cps, seasonality_prior_scale=sps).fit(df)
    df_cv = cross_validation(m, horizon='365 days', parallel='processes')
    rmse = performance_metrics(df_cv, rolling_window=1)['rmse'].iloc[0]
    wyniki.append({'changepoint_prior_scale': cps, 'seasonality_prior_scale': sps, 'rmse': rmse})

pd.DataFrame(wyniki).sort_values('rmse').head()
```

## Zapis i odczyt modelu

```python
from prophet.serialize import model_to_json, model_from_json

with open('model.json', 'w') as f:
    f.write(model_to_json(m))

with open('model.json') as f:
    m = model_from_json(f.read())
```

## Przydatne atrybuty modelu

| Atrybut | Zawartość |
| --- | --- |
| `m.changepoints` | daty kandydatów na punkty zmiany trendu |
| `m.params['delta']` | zmiana nachylenia trendu w każdym z tych punktów |
| `m.seasonalities` | sezonowości w modelu i ich ustawienia |
| `m.extra_regressors` | regresory i ich ustawienia |
| `m.train_holiday_names` | święta w modelu |
| `m.predictive_samples(future)` | losowe próbki prognozy, np. do własnych przedziałów |

## Mniej komunikatów

`fit` wypisuje komunikaty biblioteki cmdstanpy. Wyłączysz je tak:

```python
import logging
logging.getLogger('cmdstanpy').setLevel(logging.WARNING)
```

Przy `parallel='processes'` komunikaty z pozostałych procesów i tak się pokażą.

W `cross_validation` pasek postępu wyłącza `disable_tqdm=True`. Ostrzeżenie `IProgress not found` w notatniku znika po `pip install ipywidgets`.

## Typowe problemy

| Objaw | Co zrobić |
| --- | --- |
| `Unknown variable name: runset` w `cross_validation` | `pip install "cmdstanpy<2"` i zrestartuj jądro notatnika |
| `Prophet object can only be fit once` | utwórz nowy `Prophet()` przed kolejnym `fit` |
| `Regressors must be added prior to model fitting` (albo `Seasonality…`, `Country holidays…`) | wywołaj `add_…` przed `fit` |
| `Regressor 'x' missing from dataframe` | w `future` brakuje kolumny regresora |
| `Found NaN in column 'x'` | regresor ma braki; uzupełnij je albo usuń te wiersze |
| `Column ds has timezone specified` | `df['ds'] = df['ds'].dt.tz_localize(None)` |
| `Dataframe has less than 2 non-NaN rows` | w `y` prawie same braki; sprawdź, czy wybrałeś dobrą kolumnę |
| `Holidays must have both lower_window and upper_window, or neither` | dodaj obie kolumny albo żadnej |
| prognoza spada poniżej zera, choć dane nie mogą | `growth='logistic'` z `floor=0` albo prognozuj `np.log1p(y)` i przelicz wynik przez `np.expm1` |
| dane miesięczne, a prognoza dzienna i dziwnie falująca | podaj `freq='MS'` w `make_future_dataframe` |
| `Invalid frequency: M` | w pandas 3 użyj `'MS'` albo `'ME'` |

## Więcej

- [Dokumentacja: pierwsze kroki](https://facebook.github.io/prophet/docs/quick_start.html)
- [Walidacja i strojenie](https://facebook.github.io/prophet/docs/diagnostics.html)
- [Sezonowość, święta i regresory](https://facebook.github.io/prophet/docs/seasonality,_holiday_effects,_and_regressors.html)
