# Piesi i rowerzyści ranni w wypadkach — prognoza z Prophet

Miesięczna liczba świadczeń medycznych udzielonych pieszym i rowerzystom rannym w wypadkach komunikacyjnych, od stycznia 2014 do czerwca 2024. Zrobisz prognozę do końca 2026 r., osobno dla pieszych i dla rowerzystów, i sprawdzisz, jak dobrze model sobie radzi.

Dane liczą świadczenia, a nie wypadki ani pacjentów: jeden ranny może dostać kilka świadczeń, np. wyjazd karetki i pobyt w szpitalu.

## Pliki

| Plik | Zawartość |
| --- | --- |
| `piesi_i_rowerzysci_dane.csv` | dane do zadań, 8556 wierszy |
| `piesi_i_rowrzysci_wypadki_2014-2024.xml` | oryginalne zestawienie (arkusz Excela w formacie XML), z opisem metodyki |
| `pederstrains_and_bikers.ipynb` | pusty notatnik na rozwiązanie |

## Dane

| Kolumna | Zawartość |
| --- | --- |
| `Rok` | 2014–2024 |
| `Miesiąc` | polska nazwa miesiąca (`styczeń` … `grudzień`) albo `łącznie` |
| `Rodzaj świadczenia` | np. `Leczenie szpitalne`, `Ratownictwo medyczne`, `Podstawowa opieka zdrowotna` albo `łącznie` |
| `Rozopznanie (Kod ICD-10)` | rozpoznanie z kodem ICD-10 albo `łącznie` (literówka w nazwie kolumny pochodzi z oryginału) |
| `Liczba świadczeń` | liczba albo `<5`, gdy świadczeń było mniej niż pięć |
| `Kategoria` | `Piesi` albo `Rowerzyści` |

Wiersz z wartością `łącznie` w którejś kolumnie to suma innych wierszy.

Kategorie obejmują te kody ICD-10:

- **Piesi:** V01 (pieszy ranny w kolizji z rowerem) i V02 (pieszy ranny w kolizji z pojazdem dwu- lub trzykołowym z silnikiem). Pieszych potrąconych przez samochód w tych danych nie ma.
- **Rowerzyści:** V10–V19, czyli wszystkie wypadki komunikacyjne rowerzystów.

Zestawienie przygotowano według stanu bazy na 26.08.2024.

## Zadania

Pracujesz na dwóch szeregach miesięcznych: piesi i rowerzyści.

1. **Przygotowanie danych**
   - Zbuduj kolumnę z datą (pierwszy dzień miesiąca) z kolumn `Rok` i `Miesiąc`.
   - Zamień `Liczba świadczeń` na liczby. Zdecyduj, co zrobić z `<5`.
   - Zrób dwa szeregi miesięczne. Uważaj na wiersze `łącznie`: żadne świadczenie nie może się policzyć dwa razy.
   - Sprawdzenie: w 12 miesiącach 2014 r. pieszym udzielono 746 świadczeń, a rowerzystom 12 691. Jeśli wychodzi Ci kilka razy więcej, coś liczysz podwójnie.

2. **Eksploracja**
   - Narysuj oba szeregi. Opisz trend i sezonowość.
   - Co widać wiosną 2020 r.?

3. **Prognoza**
   - Dopasuj model Prophet osobno dla pieszych i dla rowerzystów i zrób prognozę do grudnia 2026 r.
   - Narysuj prognozę i składowe modelu (`plot_components`). Zaznacz na wykresie punkty zmiany trendu (`add_changepoints_to_plot`).
   - Porównaj sezonowość addytywną i multiplikatywną (`seasonality_mode`). Która lepiej pasuje do rowerzystów?

4. **Ocena modelu**
   - Zrób walidację krzyżową z horyzontem 12 miesięcy i policz MAPE. Który szereg łatwiej prognozować?
   - Sprawdź kolumnę `coverage`: jaka część obserwacji wpada w przedział niepewności? Prophet domyślnie rysuje przedział 80%.

5. *(dla chętnych)* **Pandemia**
   - Potraktuj marzec–maj 2020 r. jako jednorazowe święto (`holidays`), tak jak w przykładzie [PEDESTRAINS/docs_example.ipynb](../PEDESTRAINS/docs_example.ipynb). Jak duży jest efekt lockdownu? Czy zmienia się prognoza?

> **Podpowiedzi**
>
> - Dane są miesięczne, więc w `make_future_dataframe` podaj `freq='MS'`.
> - Sezonowość tygodniowa i dobowa nie mają tu sensu, Prophet sam je wyłączy. Nie dodawaj też sezonowości miesięcznej (`period=30.5`): przy jednej obserwacji na miesiąc nie da się jej oszacować.
> - Walidacja krzyżowa: `cross_validation(m, initial='1826 days', period='180 days', horizon='365 days')`, potem `performance_metrics`.

## Jak zacząć

```bash
git clone https://github.com/marcinkieruzel/PROPHET.git
cd PROPHET
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install prophet pandas matplotlib seaborn ipykernel
```

Notatnik otwierasz w VS Code z rozszerzeniem Jupyter (jądro z `.venv`) albo w JupyterLab: `pip install jupyterlab`, potem `jupyter lab`.

Ćwiczenie sprawdzone na Pythonie 3.13 z prophet 1.5.0.
