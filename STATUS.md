# Durum

## Bot ligi: her bota 1000 $ sanal bütçe

Başlangıç 2026-10-22 | son veri 2026-12-15 | işlem günü 37. Karar kapanışta, uygulama ertesi gün açılışta, maliyet %0,15.

| Bot | Değer $ | Getiri % | Maks. düşüş % | Pozisyon | İşlem |
|---|---:|---:|---:|---:|---:|
| FinRL PPO | 995.41 | -0.46 | -0.64 | 5 | 11 |
| freqtrade RSI | 989.53 | -1.05 | -1.33 | 4 | 4 |
| FinRL A2C | 979.51 | -2.05 | -4.39 | 9 | 50 |
| qlib LightGBM | 973.86 | -2.61 | -4.85 | 5 | 45 |
| SMA 20/100 | 962.57 | -3.74 | -6.12 | 2 | 14 |
| Bollinger | 946.66 | -5.33 | -6.52 | 5 | 25 |
| MACD | 917.55 | -8.25 | -9.10 | 1 | 35 |
| Lojistik ML | 915.51 | -8.45 | -11.04 | 7 | 27 |
| Trend EW (bizim bot) | 907.01 | -9.30 | -10.35 | 2 | 32 |
| Gradient Boosting ML | 903.37 | -9.66 | -11.40 | 7 | 121 |
| Momentum 6 ay | 898.01 | -10.20 | -11.47 | 4 | 30 |
| RSI | 896.90 | -10.31 | -10.77 | 7 | 7 |
| Al-ve-tut (referans) | 870.64 | -12.94 | -14.79 | 10 | 10 |

Son işlemler:

| Tarih | Bot | İşlem | Hisse | Fiyat $ | Tutar $ | Neden |
|---|---|---|---|---:|---:|---|
| 2026-12-15 | SMA 20/100 | SAT | AMZN | 257.92 | 103.64 | 20 günlük ort. 100 günlüğün altına indi (trend aşağı) |
| 2026-12-15 | MACD | SAT | GOOGL | 268.84 | 92.59 | MACD sinyal çizgisini aşağı kesti |
| 2026-12-15 | Lojistik ML | SAT | TSLA | 375.72 | 95.59 | Model yükseliş ihtimalini <=%52 gördü |
| 2026-12-15 | Gradient Boosting ML | SAT | QQQ | 637.43 | 90.52 | Model yükseliş ihtimalini <=%52 gördü |
| 2026-12-15 | Gradient Boosting ML | SAT | JPM | 291.45 | 87.83 | Model yükseliş ihtimalini <=%52 gördü |
| 2026-12-15 | Gradient Boosting ML | AL | NVDA | 123.15 | 90.89 | Model yarın için yükseliş ihtimalini >%52 gördü |
| 2026-12-15 | Gradient Boosting ML | AL | GOOGL | 268.84 | 90.89 | Model yarın için yükseliş ihtimalini >%52 gördü |
| 2026-12-15 | Gradient Boosting ML | AL | XOM | 148.49 | 90.89 | Model yarın için yükseliş ihtimalini >%52 gördü |
| 2026-12-14 | Trend EW (bizim bot) | SAT | XOM | 153.0 | 85.3 | Kapanış 200 günlük ort. altına indi veya 126 günlük getiri negatife döndü |
| 2026-12-14 | MACD | SAT | XOM | 153.0 | 91.56 | MACD sinyal çizgisini aşağı kesti |
| 2026-12-14 | Gradient Boosting ML | SAT | NVDA | 127.31 | 81.81 | Model yükseliş ihtimalini <=%52 gördü |
| 2026-12-14 | Gradient Boosting ML | SAT | TSLA | 357.1 | 93.89 | Model yükseliş ihtimalini <=%52 gördü |

**Son veri:** 2026-12-15 | **Takip gunu:** 38 | **Baslangic:** 2026-10-22

Al-ve-tut referansi: %-14.79. Referansi gecen: SMA 20/100 Kesişim, Bollinger Dönüş, MACD Trend, ML: Gradient Boosting (walk-forward), RSI Ortalamaya Dönüş, 6 Ay Momentum, ML: Lojistik (walk-forward).

| Strateji | Getiri % | Maks. dusus % | Sepet pozisyonu (son sinyal) |
|---|---:|---:|---:|
| SMA 20/100 Kesişim | -5.27 | -6.02 | 2/10 hisse |
| Bollinger Dönüş | -5.77 | -6.90 | 5/10 hisse |
| MACD Trend | -9.65 | -9.41 | 0/10 hisse |
| ML: Gradient Boosting (walk-forward) | -9.88 | -9.40 | 5/10 hisse |
| RSI Ortalamaya Dönüş | -10.25 | -10.74 | 8/10 hisse |
| 6 Ay Momentum | -10.51 | -10.22 | 4/10 hisse |
| ML: Lojistik (walk-forward) | -12.48 | -11.85 | 7/10 hisse |
| Buy & Hold (referans) | -14.79 | -14.70 | 10/10 hisse |

Son sinyal tarihi: 2026-12-15. Sanal portfoy, gercek para yok. Yatirim tavsiyesi degildir.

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
