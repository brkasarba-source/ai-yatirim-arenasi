# Durum

## Bot ligi: her bota 1000 $ sanal bütçe

Başlangıç 2026-10-22 | son veri 2026-12-17 | işlem günü 39. Karar kapanışta, uygulama ertesi gün açılışta, maliyet %0,15.

| Bot | Değer $ | Getiri % | Maks. düşüş % | Pozisyon | İşlem |
|---|---:|---:|---:|---:|---:|
| FinRL PPO | 995.41 | -0.46 | -0.64 | 5 | 11 |
| freqtrade RSI | 989.53 | -1.05 | -1.33 | 4 | 4 |
| FinRL A2C | 979.51 | -2.05 | -4.39 | 9 | 50 |
| qlib LightGBM | 973.86 | -2.61 | -4.85 | 5 | 45 |
| SMA 20/100 | 963.95 | -3.60 | -6.12 | 2 | 14 |
| Bollinger | 961.67 | -3.83 | -6.75 | 6 | 26 |
| Lojistik ML | 940.67 | -5.93 | -11.04 | 7 | 27 |
| RSI | 922.62 | -7.74 | -10.87 | 8 | 8 |
| MACD | 917.44 | -8.26 | -9.10 | 0 | 36 |
| Gradient Boosting ML | 914.44 | -8.56 | -11.40 | 4 | 126 |
| Trend EW (bizim bot) | 908.17 | -9.18 | -10.62 | 2 | 32 |
| Momentum 6 ay | 901.99 | -9.80 | -11.96 | 4 | 30 |
| Al-ve-tut (referans) | 898.94 | -10.11 | -15.31 | 10 | 10 |

Son işlemler:

| Tarih | Bot | İşlem | Hisse | Fiyat $ | Tutar $ | Neden |
|---|---|---|---|---:|---:|---|
| 2026-12-17 | Gradient Boosting ML | SAT | AMZN | 254.8 | 91.81 | Model yükseliş ihtimalini <=%52 gördü |
| 2026-12-17 | Gradient Boosting ML | SAT | NVDA | 130.41 | 96.25 | Model yükseliş ihtimalini <=%52 gördü |
| 2026-12-17 | Gradient Boosting ML | AL | GOOGL | 271.09 | 90.77 | Model yarın için yükseliş ihtimalini >%52 gördü |
| 2026-12-17 | Bollinger | AL | SPY | 704.91 | 95.14 | Fiyat alt Bollinger bandının altına düştü (aşırı satım) |
| 2026-12-16 | RSI | AL | AAPL | 326.58 | 89.3 | RSI 30'un altına indi (aşırı satım) |
| 2026-12-16 | MACD | SAT | QQQ | 635.36 | 93.43 | MACD sinyal çizgisini aşağı kesti |
| 2026-12-16 | Gradient Boosting ML | SAT | GOOGL | 263.29 | 89.02 | Model yükseliş ihtimalini <=%52 gördü |
| 2026-12-16 | Gradient Boosting ML | SAT | XOM | 146.98 | 89.97 | Model yükseliş ihtimalini <=%52 gördü |
| 2026-12-15 | SMA 20/100 | SAT | AMZN | 257.92 | 103.64 | 20 günlük ort. 100 günlüğün altına indi (trend aşağı) |
| 2026-12-15 | MACD | SAT | GOOGL | 268.84 | 92.59 | MACD sinyal çizgisini aşağı kesti |
| 2026-12-15 | Lojistik ML | SAT | TSLA | 375.72 | 95.59 | Model yükseliş ihtimalini <=%52 gördü |
| 2026-12-15 | Gradient Boosting ML | SAT | QQQ | 637.43 | 90.52 | Model yükseliş ihtimalini <=%52 gördü |

**Son veri:** 2026-12-17 | **Takip gunu:** 40 | **Baslangic:** 2026-10-22

Al-ve-tut referansi: %-11.68. Referansi gecen: Bollinger Dönüş, SMA 20/100 Kesişim, RSI Ortalamaya Dönüş, ML: Gradient Boosting (walk-forward), MACD Trend, ML: Lojistik (walk-forward), 6 Ay Momentum.

| Strateji | Getiri % | Maks. dusus % | Sepet pozisyonu (son sinyal) |
|---|---:|---:|---:|
| Bollinger Dönüş | -3.53 | -6.90 | 5/10 hisse |
| SMA 20/100 Kesişim | -5.14 | -6.02 | 2/10 hisse |
| RSI Ortalamaya Dönüş | -7.22 | -11.53 | 8/10 hisse |
| ML: Gradient Boosting (walk-forward) | -9.16 | -9.96 | 5/10 hisse |
| MACD Trend | -9.78 | -9.52 | 2/10 hisse |
| ML: Lojistik (walk-forward) | -9.82 | -12.44 | 5/10 hisse |
| 6 Ay Momentum | -10.08 | -10.73 | 4/10 hisse |
| Buy & Hold (referans) | -11.68 | -15.74 | 10/10 hisse |

Son sinyal tarihi: 2026-12-17. Sanal portfoy, gercek para yok. Yatirim tavsiyesi degildir.

## Gercek repolar: FinRL ve qlib (2025 ve 2026 testi)

Egitim 2016-2024 (qlib: 2016-2022), ajanlarin hic gormedigi donemlerde test. Ayni 10 hisse/ETF, %0,15 maliyet.

| Model | 2025 getiri % | 2025 Sharpe | 2026 getiri % | 2026 Sharpe |
|---|---:|---:|---:|---:|
| Al-ve-tut (FinRL donemi) | 24.5 | 1.03 | 15.5 | 1.29 |
| FinRL PPO | 22.6 | 1.05 | 4.7 | 0.42 |
| FinRL A2C | 15.5 | 0.56 | -3.1 | -0.02 |
| Al-ve-tut (qlib donemi) | 26.3 | 1.06 | 17.3 | 1.35 |
| qlib LightGBM ilk 5 | -9.1 | -0.16 | 0.3 | 0.11 |

qlib ortalama IC: 0.01 (sifira yakin: model hisseleri ayirt edemedi).
Sonuc: hicbiri iki yilda tutarli bicimde al-ve-tut'u gecemedi. FinRL egitimi kisa (60 bin adim, tek tohum); qlib 10 hisselik kucuk evrende zayif bir test. Kodlar: repos_tests/

## Birlesik evren: 10 ABD + 20 BIST (hepsi USD)

| Model | 2025 getiri % | 2025 Sharpe | 2026 getiri % | 2026 Sharpe |
|---|---:|---:|---:|---:|
| Al-ve-tut, tum evren | 2.1 | 0.2 | 0.4 | 0.12 |
| Al-ve-tut, sadece ABD | 24.5 | 1.01 | 15.5 | 1.27 |
| Al-ve-tut, sadece BIST (USD) | -9.1 | -0.22 | -7.1 | -0.2 |
| FinRL PPO | 9.7 | 0.48 | 10.4 | 0.56 |
| FinRL A2C | 24.7 | 1.04 | 8.0 | 0.64 |
| qlib LightGBM ilk 10 | -48.6 | -2.97 | -29.2 | -2.14 |

qlib IC: -0.006, ortalama BIST agirligi: %62.3. FinRL tek tohum, 100 bin adim. Yatirim tavsiyesi degildir.

## freqtrade (birlesik evren, 30 hisse)

| Model | 2025 getiri % | 2025 Sharpe | 2026 getiri % | 2026 Sharpe |
|---|---:|---:|---:|---:|
| freqtrade RSI sablonu (hyperopt) | 3.61 | 0.29 | 2.56 | 0.28 |

Hisseler Binance cift adlariyla etiketlendi (repos_tests/freqtrade/ft_mapping.json); icerideki veri hisse verisi. Yatirim tavsiyesi degildir.

## FinRL kararlilik testi (5 rastgele tohum, birlesik evren)

| Ajan, yil | Tohum getirileri % | Ortalama | Std | Tum evren al-ve-tut'u gecen | ABD al-ve-tut'u gecen |
|---|---|---:|---:|---:|---:|
| PPO 2025 | 9.7, 13.8, 53.9, 14.8, 2.6 | 19.0 | 18.0 | 5/5 | 1/5 |
| PPO 2026 | 10.4, 11.5, 8.6, 9.2, 19.9 | 11.9 | 4.1 | 5/5 | 1/5 |
| A2C 2025 | 24.7, 16.1, 31.0, 16.0, 18.2 | 21.2 | 5.8 | 5/5 | 2/5 |
| A2C 2026 | 8.0, 9.8, 9.4, 16.7, 21.4 | 13.1 | 5.1 | 5/5 | 2/5 |

Referans (al-ve-tut %): tum evren 2025 +2.1, 2026 +0.4; sadece ABD 2025 +24.5, 2026 +15.5. Yatirim tavsiyesi degildir.

## FinRL ajanlari ne tutuyor? (5 tohum ortalamasi)

| Ajan, yil | ABD agirligi % (tohum araligi) | BIST agirligi % | En cok tutulan hisseler |
|---|---|---|---|
| PPO 2025 | 91.4-98.7 | 0.7-7.5 | AAPL 15.7, AMZN 15.4, GOOGL 14.8, MSFT 14.6 |
| PPO 2026 | 93.0-98.9 | 0.4-6.0 | QQQ 18.2, AMZN 15.7, AAPL 15.0, MSFT 14.6 |
| A2C 2025 | 96.4-98.3 | 1.2-3.0 | MSFT 26.5, QQQ 17.3, GOOGL 10.3, AAPL 9.3 |
| A2C 2026 | 95.7-98.4 | 0.9-3.5 | MSFT 21.9, QQQ 19.8, GOOGL 13.3, JPM 9.0 |

Evrende BIST payi %67; ajanlar BIST'ten kacip buyuk ABD hisselerine yogunlasti. Yatirim tavsiyesi degildir.

## Bizim bot (Trend EW): uzun geçmiş doğrulaması, 12 ETF, 2005-bugün

Kurallar test öncesi sabitlendi. Yıllık getiri % / Sharpe / maks. düşüş %.

| Dönem | Trend EW | Eşit ağırlık al-ve-tut | SPY al-ve-tut |
|---|---|---|---|
| 2005-bugun | 4.2 / 0.58 / -11.2 | 9.4 / 0.69 / -41.1 | 10.8 / 0.64 / -55.2 |
| 2008 krizi | -3.8 / -0.94 / -7.2 | -25.5 / -0.74 / -40.0 | -37.1 / -0.92 / -51.9 |
| 2020 cokusu | -5.3 / -0.68 / -9.9 | -5.2 / 0.01 / -27.5 | -6.4 / 0.08 / -33.7 |
| 2022 dususu | -5.3 / -1.08 / -6.1 | -9.6 / -0.52 / -17.5 | -18.2 / -0.71 / -24.5 |
| 2023-bugun | 6.3 / 0.88 / -6.9 | 15.0 / 1.37 / -11.2 | 21.5 / 1.38 / -18.8 |

Sonuç: düşüşleri çok iyi koruyor (2008'de -%7, SPY -%44) ama uzun vadede getiri geride (yıllık %4,2'ye karşı SPY %10,8). Yatırım tavsiyesi değildir.
