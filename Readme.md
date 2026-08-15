# Sigorta Masrafı (Insurance Charges) Tahmini — Regresyon Projesi

## Amaç
Bu proje, bir kişinin yaş, cinsiyet, BMI, çocuk sayısı, sigara kullanımı ve
yaşadığı bölge gibi özelliklerine dayanarak yıllık sağlık sigortası masrafını
(`charges`) tahmin eden bir **regresyon** modeli geliştirmeyi amaçlar.

## Veri Seti
Veri seti, notebook içinde doğrudan aşağıdaki URL üzerinden okunmaktadır (ayrıca
indirmenize gerek yoktur):

```
https://raw.githubusercontent.com/stedy/Machine-Learning-with-R-datasets/master/insurance.csv
```

- 1338 satır, 7 sütun (age, sex, bmi, children, smoker, region, charges)
- Hedef değişken: `charges`

## Nasıl Çalıştırılır
1. Gerekli kütüphaneleri kurun:
   ```bash
   pip install -r requirements.txt
   ```
2. `Final_Homework_annotated.ipynb` dosyasını Jupyter'de açıp hücreleri sırayla
   çalıştırın (internet bağlantısı gereklidir, veri seti bir URL'den okunur).

## Kısa Sonuç Yorumu
Üç model (Linear Regression, Ridge Regression, Random Forest Regressor)
karşılaştırıldı. Linear Regression ve Ridge Regression birbirine çok yakın ve en
iyi performansı gösterdi (R² ≈ 0.86), Random Forest ise daha düşük kaldı. Bu,
veri setindeki ilişkilerin büyük ölçüde doğrusal olduğunu gösteriyor.
Hiperparametre optimizasyonuyla seçilen Ridge Regression, test setinde
**R² ≈ 0.88, RMSE ≈ $4300** performansı gösterdi. En belirleyici özellik, sigara
kullanımı ve obeziteyi birlikte yakalayan türetilmiş `is_smoker_obese` değişkeni
oldu.
