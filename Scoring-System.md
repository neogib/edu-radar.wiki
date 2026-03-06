[![en](https://img.shields.io/badge/lang-en-red.svg)](Scoring-System)
[![pl](https://img.shields.io/badge/lang-pl-white.svg)](Scoring-System-PL)

# Scoring and Ranking System

This page describes the **current implementation** for calculating school scores and rankings based on exam results.

## 1. Score Calculation (`Scorer`)

### 1.1 Score types and subject weights

The pipeline calculates scores separately for:

- `E8` (exam ósmoklasisty)
- `EM` (exam maturalny dataset used later for `EM_LO` / `EM_TECH` rankings)

Configured subject weights:

- **E8**
  - `język polski`: `0.25`
  - `matematyka`: `0.5`
  - `język angielski`: `0.25`
- **EM**
  - `język polski poziom podstawowy`: `0.25`
  - `matematyka poziom podstawowy`: `0.5`
  - `język angielski poziom podstawowy`: `0.25`

### 1.2 Per-row value used in formula

For each yearly result row:

- If `mediana` (median better reflects "typical" value) exists, use `mediana` (essentially, for these 3 subjects taken into account when calculating scores, median is available in most cases).
- Otherwise use mean with penalty 0.7. So missing median is penalized by 30%.

### 1.3 Time decay and weighted subject score

For one subject, score is a weighted average across years:

```math
S_{subject} = \frac{\sum_{y} (v_y \cdot n_y \cdot d_y)}{\sum_{y} (n_y \cdot d_y)}
```

where:

- `v_y` = value chosen in 1.2 (median, or penalized mean),
- `n_y` = `liczba_zdajacych`,
- `d_y = DECAY_FACTOR^(Y_max - y)`, with `DECAY_FACTOR = 0.7`,
- `Y_max` = latest year for this score type.

Decay examples:

- latest year: `1.0`
- latest-2: `0.7`
- latest-3: `0.49`

### 1.4 Final school score

After computing each subject score:

```math
Score_{school} = \sum_{subject} (w_{subject} \cdot S_{subject})
```

The value is saved to `Szkola.wynik`.

Because inputs are exam percentages (0-100), weighted averages remain in 0-100.

## 2. Pracitcal Example (E8)

Assume latest E8 year is `2025`.

### 2.1 Raw input for one school

| Year | Polski (mediana, n) | Matematyka (mediana/mean, n) | Angielski (mediana, n) |
| ---- | ------------------- | ---------------------------- | ---------------------- |
| 2025 | 61, 80              | 68, 80                       | 72, 80                 |
| 2024 | 60, 75              | 66, 75                       | 70, 75                 |
| 2023 | 58, 70              | mean=62, 70                  | 69, 70                 |

For 2023 mathematics there is no median, so:

- penalized value = `62 * 0.7 = 43.4`

### 2.2 Subject calculations

Common yearly multipliers (`n * decay`):

- 2025: `80 * 1.0 = 80`
- 2024: `75 * 0.7 = 52.5`
- 2023: `70 * 0.49 = 34.3`

Polish:

```text
numerator = 61*80 + 60*52.5 + 58*34.3 = 10019.4
denominator = 80 + 52.5 + 34.3 = 166.8
S_polish = 10019.4 / 166.8 = 60.07
```

Mathematics:

```text
numerator = 68*80 + 66*52.5 + 43.4*34.3 = 10393.62
denominator = 166.8
S_math = 10393.62 / 166.8 = 62.31
```

English:

```text
numerator = 72*80 + 70*52.5 + 69*34.3 = 11801.7
denominator = 166.8
S_english = 11801.7 / 166.8 = 70.75
```

### 2.3 Final E8 score

Weights: Polish `0.25`, Math `0.5`, English `0.25`.

```text
Score = 0.25*60.07 + 0.5*62.31 + 0.25*70.75
      = 63.86
```

Final stored score: **63.86**.

## 3. Exclusion Example

If a school has Polish and Math in 2025 but English only up to 2024, then for English:

- `max_year != most_recent_year`
- subject score is `None`
- whole school is skipped for that score type.

This prevents ranking schools with incomplete current-year subject coverage.

## 4. Ranking Calculation

### 4.1 Which schools are ranked

The ranking job uses latest years separately:

- latest year in `WynikE8` -> ranking type `E8`
- latest year in `WynikEM` -> ranking types `EM_TECH` and `EM_LO`

Only schools with:

- exam row in that latest year, and
- `Szkola.wynik IS NOT NULL`

are included.

### 4.2 Position and tie-breaking

Within each ranking group, schools are sorted by:

1. `score` descending
2. `school_id` ascending (deterministic tie-breaker)

Positions are assigned from 1.

The calculator stores ranking metrics for:

- country (`kraj`)
- voivodeship (`województwo`)
- county (`powiat`)

### 4.3 Percentile formula used in code

```math
percentyl = \frac{position}{population\_size} \cdot 100
```

Lower value means better rank.

### 4.4 Ranking example

Suppose in one county we have 5 schools after filtering:

| School ID | Score |
| --------- | ----- |
| 10        | 90.0  |
| 7         | 91.0  |
| 20        | 84.0  |
| 4         | 77.0  |
| 30        | 60.0  |

Sorted (`score desc`, `id asc`):

1. ID 7
2. ID 10
3. ID 20
4. ID 4
5. ID 30

Percentiles in this county:

- ID 7: `1/5 * 100 = 20`
- ID 10: `2/5 * 100 = 40`
- ID 20: `3/5 * 100 = 60`
- ID 4: `4/5 * 100 = 80`
- ID 30: `5/5 * 100 = 100`
