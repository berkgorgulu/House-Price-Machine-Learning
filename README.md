# Ev Fiyatı Tahmini (House Prices)

Kaggle [House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques) veri setiyle (1.460 ev, 79 özellik) evlerin satış fiyatını tahmin eden regresyon çalışması.

## Yöntem

1. **Doğru değerlendirme kurgusu:** Kaggle `test.csv` dosyasında gerçek fiyat olmadığı için, etiketli `train.csv` %80 eğitim / %20 test olarak ayrıldı. `test.csv` yalnızca Kaggle gönderim dosyası (`submission.csv`) için kullanılır.
2. **Hedef dönüşümü:** Sağa çarpık fiyat dağılımı nedeniyle `log(1 + SalePrice)` modellendi.
3. **Eksik değerler:** Kategorik boşluklar "Yok" (ör. havuz/garaj yok), sayısal boşluklar train medyanı ile dolduruldu.
4. **Özellik üretimi:** Toplam alan, ev yaşı, yenilenme yaşı, toplam banyo, toplam veranda alanı.
5. **Pipeline:** Ön işleme (doldurma, one-hot kodlama, log + ölçekleme) `ColumnTransformer` ile modelle birlikte çapraz doğrulamaya sokuldu; veri sızıntısı yok.
6. **Modeller:** Lineer Regresyon, Ridge, Random Forest, Gradient Boosting, HistGradientBoosting (5 katlı CV); Ridge ve Gradient Boosting için `RandomizedSearchCV`; iki modelin ortalaması (blend).
7. **Yorumlama:** Permütasyon önemi.

## Sonuçlar

Çapraz doğrulama (train, RMSE log ölçekte):

| Model | CV RMSE (log) |
|---|---|
| Ridge | 0.126 ± 0.018 |
| Gradient Boosting | 0.128 ± 0.015 |
| HistGradientBoosting | 0.133 ± 0.017 |
| Lineer Regresyon | 0.139 ± 0.013 |
| Random Forest | 0.143 ± 0.016 |

Test seti (%20, modelin hiç görmediği veri):

| Model | RMSE (log) | RMSE | MAE | R² |
|---|---|---|---|---|
| Ridge | 0.133 | $27,503 | $15,818 | 0.901 |
| Gradient Boosting | 0.130 | $26,195 | $14,744 | 0.911 |
| Ortalama (Ridge + GB) | 0.128 | $25,924 | $14,387 | 0.912 |

En iyi sonuç: **Ridge + Gradient Boosting ortalaması, R² = 0.912, ortalama mutlak hata ≈ $14,387.**

## Dosyalar

* `House_Price_Tahmini.ipynb` – analiz ve modelleme
* `train.csv`, `test.csv` – Kaggle veri seti
* `submission.csv` – Kaggle gönderim dosyası (notebook tarafından üretilir)

## Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook House_Price_Tahmini.ipynb
```
