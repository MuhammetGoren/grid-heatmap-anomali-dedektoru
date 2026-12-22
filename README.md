# Bölgesel Yoğunluk Haritası ve Anomali Dedektörü

Dijital görüntü çözümleme projesi: **average pooling** ve **RGB sınıflandırma** kullanarak ikili (binary) görüntülerde bölgesel yoğunluk analizi ve anomali tespiti yapar.

## Örnek Girdi Görseli

![Örnek Girdi Görseli](resim1.png)

`Grid_Heatmap.ipynb` defterinde `DOSYA = "resim1.png"` olarak ayarlandığında bu görsel gri tonlamaya çevrilip `PIKSEL_ESIGI` değerine göre ikili maskeye dönüştürülür. `DOSYA = None` bırakılırsa NumPy ile 360×480 piksellik sentetik bir test maskesi üretilir.

## Özellikler

- **İkili görüntü okuma (`maske_oku`)**: EXIF yön düzeltmesi, gri tonlamaya dönüştürme ve piksel eşikleme ile boolean maske oluşturma (dosya verilmezse sentetik maske üretimi).
- **Bölgesel gürültü ekleme (`gurultu_ekle`)**: Normalize koordinatlarla belirlenen bir bölgeye tekrarlanabilir (`TOHUM`) olasılıksal gürültü uygulama.
- **Average pooling (`pooling`)**: Görüntüyü `SATIR × SUTUN` ızgaraya bölerek her hücredeki hedef piksel yoğunluğunu hesaplama.
- **RGB sınıflandırma (`renklendir`)**: Hücre yoğunluklarını eşik değerlerine göre mavi, yeşil ve kırmızı (anomali) olarak renklendirme.
- **3 panelli görsel karşılaştırma**: Başlangıç maskesi, gürültü sonrası maske ve yoğunluk haritası (yeni oluşan anomaliler altın renkli çerçeveyle işaretlenir).
- **Anomali raporu ve doğrulama testleri**: Önceki/sonraki/yeni anomali sayıları, ilk 50 hücre için değişim tablosu ve `pooling`, `renklendir`, `gurultu_ekle` fonksiyonları için `assert` / `np.testing` kontrolleri.

## Temel Parametreler (`Grid_Heatmap.ipynb`)

| Parametre | Varsayılan Değer | Açıklama |
| --- | --- | --- |
| `DOSYA` | `None` (örnek için `"resim1.png"`) | Analiz edilecek görsel dosya yolu (`None` ise 360×480 sentetik maske) |
| `HEDEF` | `"beyaz"` | Yoğunluğu hesaplanacak piksel sınıfı (`"beyaz"` veya `"siyah"`) |
| `PIKSEL_ESIGI` | `128` | Gri tonlamalı görüntüyü ikili maskeye ayırma eşiği (0–255) |
| `SATIR, SUTUN` | `6, 8` | Izgara (grid) boyutu |
| `ORTA` | `0.30` | Orta yoğunluk alt sınırı |
| `ESIK` | `0.70` | Anomali üst eşiği |
| `GURULTU` | `0.60` | Seçilen bölgeye uygulanacak gürültü olasılığı (0–1) |
| `BOLGE` | `(0.50, 5/6, 0.625, 0.875)` | Gürültü uygulanacak normalize bölge sınırları |
| `TOHUM` | `42` | Rastgele sayı üreteci tohumu (tekrarlanabilir sonuçlar için) |

## Renk Sınıflandırması

- **Mavi:** Yoğunluk `< ORTA` (`< 0.30`)
- **Yeşil:** `ORTA <= yoğunluk <= ESIK` (`0.30 – 0.70`)
- **Kırmızı (Anomali):** Yoğunluk `> ESIK` (`> 0.70`)

## Proje Yapısı

- `Grid_Heatmap.ipynb` — Ana analiz, görselleştirme, raporlama ve doğrulama testleri defteri
- `resim1.png` — Örnek girdi görseli
- `requirements.txt` — Gerekli Python paketleri (`numpy`, `pillow`, `matplotlib`, `jupyterlab`)
- `README.md` — Proje dokümantasyonu

## Kurulum ve Çalıştırma

```bash
pip install -r requirements.txt
jupyter lab Grid_Heatmap.ipynb
```

Örnek görseli veya kendi görselinizi kullanmak için `Grid_Heatmap.ipynb` içindeki ilk kod hücresinde `DOSYA = "resim1.png"` (veya kendi dosya adınız) olarak güncelleyin.
