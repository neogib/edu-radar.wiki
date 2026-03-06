[![en](https://img.shields.io/badge/lang-en-red.svg)](Scoring-System)
[![pl](https://img.shields.io/badge/lang-pl-white.svg)](Scoring-System-PL)

# System punktacji i rankingów

Ta strona opisuje **aktualną implementację** obliczania wyników szkół i rankingów na podstawie wyników egzaminów.

## 1. Obliczanie wyniku (`Scorer`)

### 1.1 Typy wyników i wagi przedmiotów

Pipeline oblicza wyniki osobno dla:

- `E8` (egzamin ósmoklasisty)
- `EM` (zbiór danych egzaminu maturalnego używany później dla rankingów `EM_LO` / `EM_TECH`)

Skonfigurowane wagi przedmiotów:

- **E8**
  - `język polski`: `0.25`
  - `matematyka`: `0.5`
  - `język angielski`: `0.25`
- **EM**
  - `język polski poziom podstawowy`: `0.25`
  - `matematyka poziom podstawowy`: `0.5`
  - `język angielski poziom podstawowy`: `0.25`

### 1.2 Wartość używana w formule dla pojedynczego rekordu

Dla każdego rocznego rekordu wyniku:

- Jeśli istnieje `mediana` (lepiej odzwierciedla wartość "typową"), używana jest `mediana` (w praktyce dla tych 3 przedmiotów branych pod uwagę przy obliczaniu wyniku mediana jest dostępna w większości przypadków).
- W przeciwnym razie używana jest średnia z karą 0.7. Brak mediany jest więc karany o 30%.

### 1.3 Zanikanie w czasie i ważony wynik przedmiotu

Dla jednego przedmiotu wynik to średnia ważona między latami:

```math
S_{subject} = \frac{\sum_{y} (v_y \cdot n_y \cdot d_y)}{\sum_{y} (n_y \cdot d_y)}
```

gdzie:

- `v_y` = wartość wybrana w 1.2 (mediana albo średnia po karze),
- `n_y` = `liczba_zdajacych`,
- `d_y = DECAY_FACTOR^(Y_max - y)`, gdzie `DECAY_FACTOR = 0.7`,
- `Y_max` = najnowszy rok dla danego typu wyniku.

Przykłady zanikania:

- najnowszy rok: `1.0`
- najnowszy-2: `0.7`
- najnowszy-3: `0.49`

### 1.4 Końcowy wynik szkoły

Po obliczeniu wyniku dla każdego przedmiotu:

```math
Score_{school} = \sum_{subject} (w_{subject} \cdot S_{subject})
```

Wartość jest zapisywana do `Szkola.wynik`.

Ponieważ wejścia to procentowe wyniki egzaminów (0-100), średnie ważone pozostają w zakresie 0-100.

## 2. Praktyczny przykład (E8)

Załóżmy, że najnowszy rok E8 to `2025`.

### 2.1 Surowe dane wejściowe dla jednej szkoły

| Year | Polski (mediana, n) | Matematyka (mediana/średnia, n) | Angielski (mediana, n) |
| ---- | ------------------- | -------------------------------- | ---------------------- |
| 2025 | 61, 80              | 68, 80                           | 72, 80                 |
| 2024 | 60, 75              | 66, 75                           | 70, 75                 |
| 2023 | 58, 70              | średnia=62, 70                   | 69, 70                 |

Dla matematyki w 2023 nie ma mediany, więc:

- wartość po karze = `62 * 0.7 = 43.4`

### 2.2 Obliczenia dla przedmiotów

Wspólne mnożniki roczne (`n * decay`):

- 2025: `80 * 1.0 = 80`
- 2024: `75 * 0.7 = 52.5`
- 2023: `70 * 0.49 = 34.3`

Polski:

```text
numerator = 61*80 + 60*52.5 + 58*34.3 = 10019.4
denominator = 80 + 52.5 + 34.3 = 166.8
S_polish = 10019.4 / 166.8 = 60.07
```

Matematyka:

```text
numerator = 68*80 + 66*52.5 + 43.4*34.3 = 10393.62
denominator = 166.8
S_math = 10393.62 / 166.8 = 62.31
```

Angielski:

```text
numerator = 72*80 + 70*52.5 + 69*34.3 = 11801.7
denominator = 166.8
S_english = 11801.7 / 166.8 = 70.75
```

### 2.3 Końcowy wynik E8

Wagi: polski `0.25`, matematyka `0.5`, angielski `0.25`.

```text
Score = 0.25*60.07 + 0.5*62.31 + 0.25*70.75
      = 63.86
```

Końcowy zapisany wynik: **63.86**.

## 3. Przykład wykluczenia

Jeśli szkoła ma polski i matematykę w 2025, ale angielski tylko do 2024, to dla angielskiego:

- `max_year != most_recent_year`
- wynik przedmiotu to `None`
- cała szkoła jest pomijana dla tego typu wyniku.

To zapobiega rankingowaniu szkół z niepełnym pokryciem przedmiotów dla bieżącego roku.

## 4. Obliczanie rankingów

### 4.1 Które szkoły są rankingowane

Job rankingowy używa najnowszych lat osobno:

- najnowszy rok w `WynikE8` -> typ rankingu `E8`
- najnowszy rok w `WynikEM` -> typy rankingów `EM_TECH` i `EM_LO`

Uwzględniane są tylko szkoły z:

- rekordem egzaminu w tym najnowszym roku, oraz
- `Szkola.wynik IS NOT NULL`

### 4.2 Pozycja i rozstrzyganie remisów

W każdej grupie rankingowej szkoły są sortowane po:

1. `score` malejąco
2. `school_id` rosnąco (deterministyczny tie-breaker)

Pozycje są nadawane od 1.

Kalkulator zapisuje metryki rankingowe dla:

- kraju (`kraj`)
- województwa (`województwo`)
- powiatu (`powiat`)

### 4.3 Wzór percentyla używany w kodzie

```math
percentyl = \frac{position}{population\_size} \cdot 100
```

Niższa wartość oznacza lepszą pozycję.

### 4.4 Przykład rankingu

Załóżmy, że w jednym powiecie po filtrowaniu mamy 5 szkół:

| School ID | Score |
| --------- | ----- |
| 10        | 90.0  |
| 7         | 91.0  |
| 20        | 84.0  |
| 4         | 77.0  |
| 30        | 60.0  |

Sortowanie (`score desc`, `id asc`):

1. ID 7
2. ID 10
3. ID 20
4. ID 4
5. ID 30

Percentyle w tym powiecie:

- ID 7: `1/5 * 100 = 20`
- ID 10: `2/5 * 100 = 40`
- ID 20: `3/5 * 100 = 60`
- ID 4: `4/5 * 100 = 80`
- ID 30: `5/5 * 100 = 100`
