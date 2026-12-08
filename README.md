# Araba Fiyatı Tahmini (Doğrusal Regresyon)

Bir arabanın teknik özelliklerinden (motor hacmi, beygir gücü, ağırlık, marka, kasa tipi vb.) fiyatını tahmin eden regresyon çalışması.

## Veri seti

`CarPrice_Assignment.csv`: 205 araba, 26 sütun. Eksik ya da tekrarlanan kayıt yok. Hedef değişken `price` (fiyat).

## Yapılanlar

1. **Keşifçi veri analizi:** Sayısal özelliklerin dağılımları, kategorik özelliklerin sıklıkları, her kategorik özelliğe göre fiyat kutu grafikleri ve korelasyon ısı haritası.
2. **Ön işleme:** `CarName` sütunundan `brand` (marka) ve `model` çıkarıldı. Kategorik sütunlar `LabelEncoder` ile sayıya çevrildi.
3. **Özellik mühendisliği:** Güç/ağırlık oranı (`horsepower / curbweight`), sayısal özelliklerin kareleri ve motor hacminin logaritması eklendi.
4. **Modelleme:** `LinearRegression` ile farklı özellik setleri denendi (eğitim %80, test %20).

## Sonuçlar (test seti)

| Model | Özellikler | R² | Ortalama mutlak hata (MAE) |
|---|---|---|---|
| Model 1 | Tüm özellikler ve türetilmiş özellikler | 0,86 | ~2.040 $ |
| Model 2 | Orijinal sayısal sütunlar çıkarılmış, türetilmiş özellikler kalmış | 0,85 | ~2.114 $ |

Model 3, Model 2'nin ölçeklenmiş verilerle eğitilmiş hâlidir. Sonucu Model 2 ile aynı çıktı; bu beklenen bir durum, çünkü doğrusal regresyonun başarısı ölçeklemeden etkilenmez.

## Çalıştırma

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Research2.ipynb
```

**Kullanılan teknolojiler:** Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn
