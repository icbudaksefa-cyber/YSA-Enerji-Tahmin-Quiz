# Akıllı Ev Günlük Enerji Tüketimi Tahmini (YSA Quiz)

Bu proje; bir akıllı ev sisteminde ortam sıcaklığı, evde bulunan kişi sayısı, aktif elektronik cihaz sayısı ve ortalama cihaz kullanım süresi verilerini kullanarak günlük enerji tüketimini (kWh) tahmin eden bir Yapay Sinir Ağı (YSA) modelini içermektedir.

## 1. Veri Seti
* **Dosya:** `enerji_veri_seti.csv`
* **Satır Sayısı:** 750 (sentetik, fiziksel ve doğrusal olmayan ilişkiler + rastgele sapmalar içerir)
* **Özellikler (Bağımsız Değişkenler):** `Ortam_Sicakligi_C` (°C), `Kisi_Sayisi`, `Aktif_Cihaz_Sayisi`, `Ortalama_Kullanim_Suresi_Saat` (saat)
* **Hedef Değişken (Bağımlı Değişken):** `Gunluk_Enerji_Tuketimi_kWh`

## 2. Model Mimarisi
* **Giriş Katmanı:** 4 nöron (ölçeklendirilmiş özellikler)
* **Gizli Katman 1:** 64 nöron, `ReLU`
* **Gizli Katman 2:** 32 nöron, `ReLU`
* **Gizli Katman 3:** 16 nöron, `ReLU`
* **Çıkış Katmanı:** 1 nöron, `Linear` (regresyon problemi için)
* **Optimizer:** Adam (`learning_rate = 0.001`)
* **Eğitim Ayarları:** `epochs = 20`, `batch_size = 32`, `validation_split = 0.20`

## 3. Model Karşılaştırması (MSE vs MAE)
İki model aynı veri bölümü (%80 eğitim, %20 test) ve aynı başlangıç ağırlıkları (`set_weights`) kullanılarak eğitilmiş, aynı test veri seti üzerinde değerlendirilmiştir.

| Model | Loss Fonksiyonu | MSE | MAE | RMSE | R² Skoru |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Model 1 | Mean Squared Error (MSE) | *(Colab tablosundan yaz)* | *(Colab tablosundan yaz)* | *(Colab tablosundan yaz)* | *(Colab tablosundan yaz)* |
| Model 2 | Mean Absolute Error (MAE) | *(Colab tablosundan yaz)* | *(Colab tablosundan yaz)* | *(Colab tablosundan yaz)* | *(Colab tablosundan yaz)* |

**Grafikler:** Eğitim/doğrulama kayıp eğrileri ve gerçek vs. tahmin karşılaştırması `performans_grafikleri.png` dosyasındadır.

## 4. Değerlendirme Sorularının Cevapları

1. **Bu problem neden bir regresyon problemidir?**  
   Tahmin edilmek istenen hedef değişken (`Gunluk_Enerji_Tuketimi_kWh`) bir sınıf veya kategori değil, sürekli sayısal bir değer olduğu için bu bir regresyon problemidir.

2. **MSE ve MAE kayıp fonksiyonları arasındaki fark nedir?**  
   * **MSE (Mean Squared Error):** Hataların karesinin ortalamasını alır; türevi pürüzsüzdür ve büyük hataları karesel olarak cezalandırır.
   * **MAE (Mean Absolute Error):** Hataların mutlak değerlerinin ortalamasını alır; hataya doğrusal tepki verir ve birimi doğrudan hedef değişkenle (kWh) aynıdır.

3. **Hangi kayıp fonksiyonu büyük tahmin hatalarına karşı daha duyarlıdır?**  
   **MSE** daha duyarlıdır. Çünkü hatanın karesi alındığı için büyük sapmalar ve aykırı değerler (outliers) kayıp değerini çok daha fazla büyütür.

4. **Optimizer ve kayıp fonksiyonu arasındaki fark nedir?**  
   **Kayıp fonksiyonu**, modelin tahminlerinin gerçek değerlerden ne kadar saptığını ölçen hata puanıdır. **Optimizer (Adam vb.)** ise bu hatayı en aza indirmek için ağırlıkları ve bias değerlerini hangi yönde ve ne kadar güncelleyeceğine karar veren algoritmadır.

5. **Modeli kaydetmenin ve yeniden yüklemenin avantajları nelerdir?**  
   Modeli her kullanımda sıfırdan eğitmek zaman ve işlemci/GPU maliyeti yaratır. Eğitimli ağırlıkları (`.keras`) ve aynı ölçeklendirme nesnesini (`.joblib`) kaydetmek, modeli saniyeler içinde yükleyip yeni verilerde ve gerçek uygulamalarda tekrar kullanabilmeyi sağlar.

## 5. Repository Dosya Yapısı
* `*.ipynb`: Google Colab kaynak kodu ve değerlendirme soruları
* `enerji_veri_seti.csv`: Sentetik veri seti (750 satır)
* `enerji_tahmin_modeli.keras`: En başarılı kaydedilen YSA modeli
* `scaler.joblib`: `StandardScaler` özellik ölçeklendirme nesnesi
* `performans_grafikleri.png`: Kayıp ve gerçek/tahmin karşılaştırma grafikleri
* `README.md`: Proje özeti, mimari, karşılaştırma tablosu ve soru cevapları
