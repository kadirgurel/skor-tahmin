# xG testi (son 10 maç)

Eşleşen maç oranı %100.0. Eğitim 2018-23: **8806** maç, test 2023-26: **5195** maç (5 büyük lig, Bet365 oranları, Understat xG; kaynak: xGTables).

| Model | Skor logL ↑ | MS ↑ | Tahmin skoru ↑ | İlk 3 skor ↑ | 2.5 A/Ü ↑ | RPS ↓ |
|---|---|---|---|---|---|---|
| oran | -2.8849 | %53,99 | %11,68 | %34,15 | %59,13 | 0.1938 |
| oran_kal | -2.8850 | %53,97 | %11,67 | %34,05 | %59,19 | 0.1940 |
| oran_xg | -2.8853 | %53,96 | %11,67 | %33,74 | %58,81 | 0.1940 |
| oran_gol | -2.8850 | %53,97 | %11,67 | %34,03 | %59,23 | 0.1939 |
| sadece_xg | -2.9489 | %51,65 | %10,66 | %32,15 | %56,46 | 0.2045 |

## Karar

oran_xg − oran_kal: logL **-0.0002**, MS **-0.02** puan, tahmin skoru **+0.00** puan, RPS **+0.0001**.

xG **anlamlı katkı vermedi**: oranlar bu bilgiyi zaten içeriyor (fark gürültü düzeyinde).

## Lig bazında (oran_kal → oran_xg)

| Lig | Test maç | logL | MS | Tahmin skoru |
|---|---|---|---|---|
| Bundesliga | 897 | -3.0389 → -3.0389 | %53,40 → %54,18 | %9,25 → %9,36 |
| Premier Lig | 1125 | -2.9598 → -2.9597 | %54,40 → %53,96 | %9,96 → %10,04 |
| Ligue 1 | 908 | -2.9457 → -2.9463 | %53,08 → %53,30 | %10,46 → %10,68 |
| Serie A | 1130 | -2.7480 → -2.7483 | %53,81 → %53,81 | %13,98 → %13,36 |
| La Liga | 1135 | -2.7772 → -2.7776 | %54,89 → %54,45 | %13,92 → %14,19 |

## Katsayılar (ev golü modeli: sabit, log oran golü, log xG/gol, log rakip xGA/gol; parantez p değeri)

- oran_kal: -0.001 (0.9406), 0.987 (0.0)
- oran_xg: -0.008 (0.6336), 0.953 (0.0), 0.036 (0.3783), 0.034 (0.3808)
- oran_gol: -0.0 (0.9813), 0.997 (0.0), -0.006 (0.8242), -0.011 (0.6766)
- sadece_xg: 0.041 (0.0156), 0.71 (0.0), 0.512 (0.0)

Not: skorlar burada basit Poisson ile hesaplandı (uygulamadaki COM-Poisson değil); kıyas aynı model üzerinde olduğu için adil.
## Kayıt (son 60 satır)
```
xG I1 2023 380
football-data I1 2023 380
xG I1 2024 380
football-data I1 2024 380
xG I1 2025 380
football-data I1 2025 380
xG F1 2017 380
xG F1 2018 380
football-data F1 2018 380
xG F1 2019 279
football-data F1 2019 279
xG F1 2020 380
football-data F1 2020 380
xG F1 2021 380
football-data F1 2021 380
xG F1 2022 380
football-data F1 2022 380
xG F1 2023 306
football-data F1 2023 306
xG F1 2024 306
football-data F1 2024 306
xG F1 2025 306
football-data F1 2025 306
eşleşme %100.0 · eğitim 8806 · test 5195
# xG testi (son 10 maç)

Eşleşen maç oranı %100.0. Eğitim 2018-23: **8806** maç, test 2023-26: **5195** maç (5 büyük lig, Bet365 oranları, Understat xG; kaynak: xGTables).

| Model | Skor logL ↑ | MS ↑ | Tahmin skoru ↑ | İlk 3 skor ↑ | 2.5 A/Ü ↑ | RPS ↓ |
|---|---|---|---|---|---|---|
| oran | -2.8849 | %53,99 | %11,68 | %34,15 | %59,13 | 0.1938 |
| oran_kal | -2.8850 | %53,97 | %11,67 | %34,05 | %59,19 | 0.1940 |
| oran_xg | -2.8853 | %53,96 | %11,67 | %33,74 | %58,81 | 0.1940 |
| oran_gol | -2.8850 | %53,97 | %11,67 | %34,03 | %59,23 | 0.1939 |
| sadece_xg | -2.9489 | %51,65 | %10,66 | %32,15 | %56,46 | 0.2045 |

## Karar

oran_xg − oran_kal: logL **-0.0002**, MS **-0.02** puan, tahmin skoru **+0.00** puan, RPS **+0.0001**.

xG **anlamlı katkı vermedi**: oranlar bu bilgiyi zaten içeriyor (fark gürültü düzeyinde).

## Lig bazında (oran_kal → oran_xg)

| Lig | Test maç | logL | MS | Tahmin skoru |
|---|---|---|---|---|
| Bundesliga | 897 | -3.0389 → -3.0389 | %53,40 → %54,18 | %9,25 → %9,36 |
| Premier Lig | 1125 | -2.9598 → -2.9597 | %54,40 → %53,96 | %9,96 → %10,04 |
| Ligue 1 | 908 | -2.9457 → -2.9463 | %53,08 → %53,30 | %10,46 → %10,68 |
| Serie A | 1130 | -2.7480 → -2.7483 | %53,81 → %53,81 | %13,98 → %13,36 |
| La Liga | 1135 | -2.7772 → -2.7776 | %54,89 → %54,45 | %13,92 → %14,19 |

## Katsayılar (ev golü modeli: sabit, log oran golü, log xG/gol, log rakip xGA/gol; parantez p değeri)

- oran_kal: -0.001 (0.9406), 0.987 (0.0)
- oran_xg: -0.008 (0.6336), 0.953 (0.0), 0.036 (0.3783), 0.034 (0.3808)
- oran_gol: -0.0 (0.9813), 0.997 (0.0), -0.006 (0.8242), -0.011 (0.6766)
- sadece_xg: 0.041 (0.0156), 0.71 (0.0), 0.512 (0.0)

Not: skorlar burada basit Poisson ile hesaplandı (uygulamadaki COM-Poisson değil); kıyas aynı model üzerinde olduğu için adil.
```
