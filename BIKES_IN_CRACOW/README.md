# Ruch rowerowy w Krakowie — prognoza z Prophet

![Kraków — rower nad Wisłą](krk.jpg)

Dobowa liczba rowerzystów z automatycznych liczników w Krakowie, razem z dobowymi danymi o pogodzie. Zrobisz prognozę ruchu na lata 2026–2028 modelem Prophet i sprawdzisz, jak z ruchem wiąże się pogoda.

## Pliki

| Plik | Zawartość |
| --- | --- |
| `bikes.csv` | dane: jeden wiersz na dzień, od 18.11.2016 do 3.01.2026 (3334 dni) |
| `bikes.ipynb` | pusty notatnik na rozwiązanie |

## Dane

Pierwsza kolumna to `Date` w formacie `RRRR-MM-DD`. Dalej jest 19 kolumn z licznikami (liczba rowerów na dobę) i 5 kolumn z pogodą.

Liczniki uruchamiano w różnych latach. Dopóki licznik nie działał, jego kolumna jest pusta.

| Działa od | Liczniki |
| --- | --- |
| 11.2016 | Bulwary, Dworzec Główny, Kotlarska, Mogilska, Wadowicka, Wielicka |
| 11.2017 | Monte Cassino, Smoleńsk, Tyniecka |
| 07.2018 | Bora-Komorowskiego, Klimeckiego, Kopernika, Nowohucka |
| 12.2020 | Armii Krajowej, Grzegórzecka, Kamieńskiego, Niepołomska |
| 11–12.2025 | Brożka, Nawojki |

Kolumny z pogodą:

- `Maksymalna temperatura dobowa [°C]`
- `Minimalna temperatura dobowa [°C]`
- `Średnia temperatura dobowa [°C]`
- `Temperatura minimalna przy gruncie [°C]`
- `Suma dobowa opadów [mm]`

Dane o pogodzie kończą się 30.09.2024. Od 1.10.2024 w pliku są już tylko liczniki.

## Zadania

Zadania robisz dla jednego licznika z długą serią, np. `Bulwary`.

1. **Przygotowanie danych**
   - Przekonwertuj kolumnę `Date` na typ `datetime`.
   - Sprawdź, czy w danych są braki i wartości odstające.

2. **Prognoza ruchu rowerowego**
   - Zrób modelem Prophet prognozę ruchu na lata 2026–2028.
   - Narysuj prognozę razem z przedziałem niepewności (`yhat_lower`, `yhat_upper`).

3. **Korelacja z pogodą**
   - Zbadaj korelację ruchu rowerowego z temperaturą i sumą opadów.
   - Narysuj wykresy rozrzutu i macierz korelacji.

4. **Regresor**
   - Spróbuj dodać do modelu temperaturę jako regresor (`add_regressor`).

> **Podpowiedź do zadania 4.** Prophet potrzebuje wartości regresora także dla dat, które prognozujesz. Zastanów się, skąd je wziąć na lata 2026–2028.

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
