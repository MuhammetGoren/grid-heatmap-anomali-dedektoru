# 🧠 Beyin MR Tümör (Parlak Lezyon) Tespiti

Kafatası temizleme, otomatik eşikleme, bilateral simetri filtresi ve **average pooling** ızgara analizi kullanarak beyin MR görüntüsündeki asimetrik parlak odakları (tümör adayı) tespit eden Python tabanlı sayısal görüntü işleme projesi.

> *Not: Bu proje eğitim ve sayısal görüntü işleme amaçlıdır; tıbbi tanı aracı olarak kullanılmamalıdır.*

## 📑 İçindekiler

* [Projenin Amacı](#-projenin-amacı)
* [İşlem Akışı ve Yöntem](#-işlem-akışı-ve-yöntem)
* [Öne Çıkan Özellikler ve İyileştirmeler](#-öne-çıkan-özellikler-ve-iyileştirmeler)
* [Notebook Yapısı](#-notebook-yapısı)
* [Ayarlar (Parametreler)](#-ayarlar-parametreler)
* [Örnek Çıktı ve Tespit Özeti](#-örnek-çıktı-ve-tespit-özeti)
* [Dosya Yapısı](#-dosya-yapısı)
* [Kurulum ve Çalıştırma](#-kurulum-ve-çalıştırma)
* [Geliştirici](#-geliştirici)

## 🎯 Projenin Amacı

Karmaşık derin öğrenme modellerine ihtiyaç duymadan; **NumPy**, **Pillow (PIL)** ve **Matplotlib** ile açıklanabilir ve tekrarlanabilir bir beyin MR parlak lezyon tespit hattı oluşturmak hedeflendi.

## 🧠 İşlem Akışı ve Yöntem

```text
Girdi MR Görüntüsü (beyin2.jpg)
            │
            ▼
  Gri Tonlamaya Dönüştürme (gri_oku)
            │
            ▼
 Kafatası Temizleme (beyin_maskesi_cikar)
            │
            ▼
 Otomatik / Sabit Eşikleme (ort + 2.5 × std)
            │
            ▼
 Bilateral Simetri Filtresi (simetri_filtresi)
            │
            ▼
 Morfolojik Açma Filtresi (acma_filtresi)
            │
            ▼
  30 × 24 Average Pooling (pooling)
            │
            ▼
RGB Sınıflandırma (Mavi / Yeşil / Kırmızı)
            │
            ▼
4 Panelli Görselleştirme ve Tespit Raporu
```

### Yoğunluk Sınıflandırma Eşikleri

| Yoğunluk Seviyesi | Renk | Eşik Aralığı | Yorum |
| :--- | :--- | :--- | :--- |
| **Düşük Yoğunluk** | 🔵 Mavi | `< %15` | Normal doku / düşük yoğunluk |
| **Orta Yoğunluk** | 🟢 Yeşil | `%15 – %35` | Geçiş / sınır bölgesi |
| **Yüksek Yoğunluk (Anomali)** | 🔴 Kırmızı | `> %35` | Tümör adayı / anomali odağı |

## ✨ Öne Çıkan Özellikler ve İyileştirmeler

* **Kafatası Temizleme (`beyin_maskesi_cikar`):** Dış kafatası ve saçlı deri halkasını çıkarıp yalnızca beyin iç bölgesini bırakır.
* **Otomatik Eşikleme:** `PIKSEL_ESIGI = None` olduğunda sağlıklı beyin dokusunun istatistiklerinden otomatik eşik ($\mu + 2.5\sigma$) hesaplanır; istenirse sabit bir eşik değeri de verilebilir.
* **Bilateral Simetri Filtresi (`simetri_filtresi`):** Beyin orta hattına göre karşı yarı kürede benzer parlaklıkta karşılığı olan normal yapıları (ör. simetrik koroid pleksuslar) ve orta hat damarlarını maskeden çıkarır.
* **Morfolojik Açma Filtresi (`acma_filtresi`):** Çevredeki 1–2 piksellik küçük gürültü ve parazitleri temizler.
* **İnce Izgara (`30 × 24`) Average Pooling:** Önceki `20 × 16` ızgarada tümör birden fazla hücreye bölündüğü için düşük kalan yoğunluk skorları, `30 × 24` ince ızgara (`19 × 20` px hücreler) ile daha net ayrıştırılır.
* **Sadeleştirilmiş Kod:** Eski sürümdeki gürültü simülasyonu (`gurultu_ekle`, `GURULTU`, `BOLGE`, `TOHUM`), sentetik dikdörtgen maske, siyah/beyaz hedef geçişi ve uzun doğrulama testi bloğu kaldırılmıştır.

## 📓 Notebook Yapısı

Ana çalışma dosyası olan **`beyin_tumor_tespit.ipynb`**, adım adım çalışan **5 bölümden** (5 kod hücresi + açıklama hücreleri) oluşur:

| Bölüm | Başlık | İşlev Özeti |
| :--- | :--- | :--- |
| **1** | Kütüphaneler ve Ayarlar | Gerekli kütüphanelerin içe aktarılması ve görüntü, eşik, filtre ve ızgara parametrelerinin tanımlanması |
| **2** | Görüntü Okuma, Kafatası Temizleme ve Simetri Filtresi | `gri_oku`, `beyin_maskesi_cikar`, otomatik/sabit eşikleme, `simetri_filtresi` ve `acma_filtresi` adımlarının uygulanması |
| **3** | Average Pooling ve RGB Sınıflandırma | `30 × 24` ızgara üzerinde `pooling` ve `renklendir` fonksiyonlarıyla yoğunluk haritasının ve tümör maskesinin üretilmesi |
| **4** | 4 Panelli Görsel Karşılaştırma | Orijinal MR + tespit kutusu, ham parlak bölgeler, izole tümör maskesi ve yoğunluk haritasının yan yana çizdirilmesi |
| **5** | Tespit Raporu | Eşiği aşan hücrelerin ve tespit edilen odağın alan, merkez, sınır ve parlaklık istatistiklerinin özetlenmesi |

## ⚙️ Ayarlar (Parametreler)

Farklı MR görüntülerinde genellikle yalnızca `DOSYA` (gerekirse `OTOMATIK_K` veya `KENAR_ORANI`) değerlerini güncellemeniz yeterlidir:

| Parametre | Varsayılan Değer | Açıklama |
| :--- | :--- | :--- |
| `DOSYA` | `"beyin2.jpg"` | İşlenecek MR görüntü dosyası |
| `PIKSEL_ESIGI` | `None` | `None` ise otomatik eşik kullanılır; aksi hâlde 0–255 arası sabit eşik |
| `OTOMATIK_K` | `2.5` | Otomatik eşik çarpanı (`ortalama + K × std`) |
| `KAFA_ESIGI` | `40` | Kafatası/beyin dış sınır tespiti için parlaklık eşiği |
| `KENAR_ORANI` | `0.06` | Kafatası halkasını aşındırma (erozyon) oranı |
| `SIMETRI_FILTRESI` | `True` | Bilateral simetri filtresini etkinleştirme |
| `ARAMA_PAYI` | `25` | Simetri karşılaştırmasında kullanılan pencere genişliği (tek sayı) |
| `ACMA_CEKIRDEK` | `5` | Morfolojik açma filtresi çekirdek boyutu (`0` veya pozitif tek sayı) |
| `SATIR`, `SUTUN` | `30`, `24` | Average pooling ızgara boyutları |
| `ORTA`, `ESIK` | `0.15`, `0.35` | Orta yoğunluk (%15) ve anomali (%35) eşikleri |

## 📊 Örnek Çıktı ve Tespit Özeti

`beyin2.jpg` (`474 × 618` px) üzerinde elde edilen çıktı:

* **Beyin alanı:** `100,574 px` (ort parlaklık: `90.4`, std: `21.3`)
* **Otomatik eşik:** `143.6`
* **Parlak pikseller:** Ham `1724` → Simetri sonrası `580` → Temizlenmiş `462`
* **Izgara:** `30 × 24` (`720` hücre, hücre boyutu `19 × 20` px)
* **Sınıflandırma:** `1` Anomali (`> %35`), `2` Orta (`%15–%35`)

### Öne Çıkan Hücreler (1-tabanlı)

| Satır | Sütun | Yoğunluk | Sınıf |
| :---: | :---: | :---: | :---: |
| `22` | `11` | `%76.8` | **ANOMALİ** |
| `22` | `12` | `%25.3` | Orta |
| `21` | `11` | `%19.2` | Orta |

### Tespit Edilen Odak Özeti

* **Alan:** `462 px` (beyin alanının `%0.46`'sı)
* **Merkez (X, Y):** `(202.8, 426.7)`
* **Sınırlar (X, Y):** `X=[190, 216]`, `Y=[416, 439]` (`27 × 24 px`)
* **Parlaklık:** ort=`183.1`, maks=`231` (normal beyin ort=`90.4`, fark=`+4.4σ`)

## 📂 Dosya Yapısı

```text
grid-heatmap-anomali-dedektoru/
├── beyin_tumor_tespit.ipynb   # Ana uygulama notebook'u
└── README.md                  # Proje dokümantasyonu
```

> *Not: Notebook'u kendi ortamınızda çalıştırırken kullandığınız MR görüntü dosyasını (varsayılan: `beyin2.jpg`) aynı klasöre eklemeyi unutmayın.*

## 🚀 Kurulum ve Çalıştırma

### 1. Gereksinimler

* **Python 3.x**
* `numpy`
* `pillow` (PIL)
* `matplotlib`
* `jupyter` / `jupyterlab`

### 2. Kurulum ve Çalıştırma

```bash
git clone https://github.com/MuhammetGoren/grid-heatmap-anomali-dedektoru.git
cd grid-heatmap-anomali-dedektoru
pip install numpy pillow matplotlib jupyterlab
jupyter lab beyin_tumor_tespit.ipynb
```

Açılan arayüzde **Run All** (*Tüm Hücreleri Çalıştır*) seçeneğini kullanarak tüm adımları ve 4 panelli görsel karşılaştırmayı çalıştırabilirsiniz.

## 👤 Geliştirici

**Muhammet Gören**  
Burdur Mehmet Akif Ersoy Üniversitesi — Bilişim Sistemleri ve Teknolojileri  
GitHub: [@MuhammetGoren](https://github.com/MuhammetGoren)
