# Bölgesel Yoğunluk Haritası ve Anomali Dedektörü

Dijital görüntü çözümleme projesi: **average pooling** ve **RGB sınıflandırma** kullanarak ikili (binary) görüntülerde bölgesel yoğunluk analizi ve anomali tespiti yapar.

## Örnek Girdi ve Analiz Çıktısı

### Girdi Görseli (`resim1.png` — 480 × 359 piksel)

![Örnek Girdi Görseli](resim1.png)

### 3 Panelli Analiz Çıktısı (`6 × 8` ızgara, hücre: `60 × 59` piksel)

![3 Panelli Analiz Çıktısı](cikti_onizleme.png)

`resim1.png` varsayılan parametrelerle (`HEDEF = "beyaz"`, `PIKSEL_ESIGI = 128`, `ORTA = 0.30`, `ESIK = 0.70`, `GURULTU = 0.60`, `TOHUM = 42`) çalıştırıldığında 2602 piksel değişir; alttan 5 piksel kırpılır ve 48 hücrede gürültü öncesi 39 olan anomali sayısı 40'a çıkar (**Satır 5, Sütun 7:** `%29.3 → %71.9`, altın çerçeveli yeni anomali).

## Özellikler

- **İkili görüntü okuma (`maske_oku`)**: EXIF yön düzeltmesi, şeffaflık birleştirme, gri tonlama eşikleme ve anlaşılır `FileNotFoundError` kontrolü (`DOSYA = None` verilirse 480 × 360 sentetik test maskesi üretilir).
- **Bölgesel gürültü ekleme (`gurultu_ekle`)**: Normalize koordinatlarla belirlenen bir bölgeye tekrarlanabilir (`TOHUM`) olasılıksal gürültü uygulama.
- **Average pooling (`pooling`)**: Görüntüyü `SATIR × SUTUN` ızgaraya bölerek her hücredeki hedef piksel yoğunluğunu hesaplama.
- **RGB sınıflandırma (`renklendir`)**: Hücre yoğunluklarını eşik değerlerine göre mavi, yeşil ve kırmızı (anomali) olarak renklendirme.
- **3 panelli görsel karşılaştırma**: Başlangıç maskesi, gürültü sonrası maske ve yoğunluk haritası (yeni oluşan anomaliler altın çerçeveyle işaretlenir).
- **Anomali raporu ve doğrulama testleri**: Önceki/sonraki/yeni anomali sayıları, ilk 50 hücre için değişim tablosu ve `maske_oku`, `pooling`, `renklendir`, `gurultu_ekle` için sınır değer ve hata senaryosu testleri.

## Temel Parametreler (`Grid_Heatmap.ipynb`)

| Parametre | Varsayılan Değer | Açıklama |
| --- | --- | --- |
| `DOSYA` | `"resim1.png"` | Analiz edilecek görsel dosya yolu (`None` ise 480 × 360 sentetik maske) |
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

- `Grid_Heatmap.ipynb` — Markdown açıklamalı, çıktıları kaydedilmiş ana analiz ve test defteri
- `resim1.png` — Örnek girdi görseli (480 × 359 PNG)
- `cikti_onizleme.png` — `resim1.png` için oluşturulan 3 panelli analiz çıktısı
- `requirements.txt` — Gerekli Python paketleri (`numpy`, `pillow`, `matplotlib`, `jupyterlab`)
- `README.md` — Proje dokümantasyonu

## Kurulum ve Çalıştırma

```bash
pip install -r requirements.txt
jupyter lab Grid_Heatmap.ipynb
```

Kendi görselinizi analiz etmek için dosyayı proje klasörüne ekleyip ilk kod hücresindeki `DOSYA` değişkenini kendi dosya adınızla güncelleyin.
