# YSA-Enerji-Tahmin-Quiz

## Projenin Amacı

Akıllı ev sistemlerinde sıcaklık, kişi sayısı,
aktif cihaz sayısı ve cihaz kullanım süresine
göre günlük enerji tüketimini tahmin etmek.

## Veri Seti

- 1000 sentetik veri
- 4 bağımsız değişken
- 1 bağımlı değişken
- %80 eğitim, %20 test
- StandardScaler ile ölçeklendirme

## Model Mimarisi

- Giriş katmanı: 4 özellik
- Birinci gizli katman: 64 nöron, ReLU
- İkinci gizli katman: 32 nöron, ReLU
- Üçüncü gizli katman: 16 nöron, ReLU
- Çıkış katmanı: 1 nöron, Linear
- Toplam parametre: 2945

## Eğitim Parametreleri

- Optimizer: Adam
- Learning rate: 0.001
- Epoch: 20
- Batch size: 32
- Validation split: 0.20
- Loss: MSE ve MAE

## Model Karşılaştırması

| Model | MSE | MAE | RMSE | R2 |
|---|---|---|---|---|
| MSE | 2.2525 | 1.0865 | 1.5008 | 0.9680 |
| MAE | 0.8578 | 0.6977 | 0.9262 | 0.9878 |

MAE modeli tüm test metriklerinde daha başarılı
olduğu için kaydedilmiştir.

## Ev Senaryoları

| Senaryo | Tahmini Enerji |
|---|---|
| Ev 1 | 5.16 kWh |
| Ev 2 | 11.05 kWh |
| Ev 3 | 34.15 kWh |

## Performans Grafikleri

![MSE](grafikler/mse_loss.png)

![MAE](grafikler/mae_loss.png)

![Gerçek ve Tahmin](grafikler/gercek_tahmin.png)

## Kullanılan Teknolojiler

Python, TensorFlow, Keras, NumPy, Pandas,
Scikit-learn, Matplotlib, Joblib, Google Colab.

## Sonuç

MAE modeli sentetik test verisinde başarılı
sonuçlar vermiştir. Gerçek ev verileriyle
ayrıca doğrulanması gerekmektedir.
