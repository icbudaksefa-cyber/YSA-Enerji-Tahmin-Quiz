# Akıllı Ev Günlük Enerji Tüketimi Tahmini (YSA Quiz)

Bu proje; bir akıllı ev sisteminde ortam sıcaklığı, evde bulunan kişi sayısı, aktif elektronik cihaz sayısı ve ortalama cihaz kullanım süresi verilerini kullanarak günlük enerji tüketimini (kWh) tahmin eden bir Yapay Sinir Ağı (YSA) modelini içermektedir.

---

## 1. Veri Seti

- **Dosya Adı:** `enerji_veri_seti.csv`
- **Satır Sayısı:** 750 (sentetik, doğrusal olmayan ilişkiler ve rastgele sapmalar içerir)
- **Bağımsız Değişkenler (Özellikler):**
  - `Ortam_Sicakligi_C` (°C)
  - `Kisi_Sayisi`
  - `Aktif_Cihaz_Sayisi`
  - `Ortalama_Kullanim_Suresi_Saat` (saat)
- **Bağımlı Değişken (Hedef):** `Gunluk_Enerji_Tuketimi_kWh`

---

## 2. Model Mimarisi

- **Giriş Katmanı:** 4 nöron (ölçeklendirilmiş özellikler)
- **Gizli Katman 1:** 64 nöron, ReLU aktivasyon
- **Gizli Katman 2:** 32 nöron, ReLU aktivasyon
- **Gizli Katman 3:** 16 nöron, ReLU aktivasyon
- **Çıkış Katmanı:** 1 nöron, Linear aktivasyon (regresyon problemi için)

**Eğitim Parametreleri:**
- **Optimizer:** Adam (`learning_rate = 0.001`)
- **Epoch:** 20
- **Batch Size:** 32
- **Validation Split:** 0.20

---

## 3. Model Karşılaştırması (MSE vs MAE)

İki model aynı veri bölümü (%80 eğitim, %20 test) ve aynı başlangıç ağırlıkları (`set_weights`) kullanılarak eğitilmiş, aynı test veri seti üzerinde değerlendirilmiştir.

| Model | Loss Fonksiyonu | MSE | MAE | RMSE | R² Skoru |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Model 1** | Mean Squared Error (MSE) | *(Colab değerini yaz)* | *(Colab değerini yaz)* | *(Colab değerini yaz)* | *(Colab değerini yaz)* |
| **Model 2** | Mean Absolute Error (MAE) | *(Colab değerini yaz)* | *(Colab değerini yaz)* | *(Colab değerini yaz)* | *(Colab değerini yaz)* |

> **Karşılaştırma Sonucu:** *(Buraya hangi modelin daha düşük hata ve daha yüksek R² skoru ile daha başarılı olduğunu tek cümleyle ekle.)*

**Grafikler:** Eğitim/doğrulama kayıp eğrileri ve gerçek vs. tahmin karşılaştırması `performans_grafikleri.png` dosyasında yer almaktadır.

---

## 4. Değerlendirme Sorularının Cevapları

### 1. Bu problem neden bir regresyon problemidir?
Tahmin edilmek istenen hedef değişken (`Gunluk_Enerji_Tuketimi_kWh`) bir sınıf veya kategori değil, sürekli sayısal bir değer olduğu için bu bir regresyon problemidir.

### 2. MSE ve MAE kayıp fonksiyonları arasındaki fark nedir?
- **
