[![en](https://img.shields.io/badge/lang-en-red.svg)](Home)
[![pl](https://img.shields.io/badge/lang-pl-white.svg)](Home-PL)

# EduRadar Wiki

EduRadar pomaga rodzicom i uczniom porównywać szkoły w Polsce, korzystając z oficjalnych publicznych zbiorów danych, rankingów oraz interaktywnej mapy.

## Główne MVP

### Cel

Ocenianie szkół w znormalizowanej skali `0-100` (na podstawie wyników egzaminów) i prezentowanie wyników poprzez:

- widok mapy z kolorowanymi znacznikami wyników i klastrowaniem,
- widok rankingu z filtrowaniem, sortowaniem i wyszukiwaniem.

### Zaimplementowane funkcjonalności

- Pobieranie danych z publicznych źródeł (`OKE`, `SIO`) oraz rocznych plików egzaminacyjnych.
- Typy rankingów obsługiwane w backendzie/frontendzie:
  - `E8` (egzamin ósmoklasisty),
  - `EM_LO` (liceum),
  - `EM_TECH` (technikum).
- Zasięgi rankingów:
  - `KRAJ`,
  - `WOJEWÓDZTWO`,
  - `POWIAT`.
- Filtry rankingów:
  - rok,
  - typ rankingu,
  - kierunek (najlepsze/najgorsze),
  - status szkoły (publiczna/niepubliczna),
  - wyszukiwanie po nazwie szkoły.
- Filtry mapy:
  - typ szkoły, status, kategoria, kształcenie zawodowe,
  - zakres wyników (`0-100`),
  - bounding box + wyszukiwanie tekstowe.

## Powiązane strony Wiki

- [Projekt bazy danych](database_design/Database-Design)
- [System oceniania](database_design/Scoring-System)
