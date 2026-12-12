# 🌱 Bulanık Mantık ile Akıllı Sulama

**▶ Canlı demo: [gulakaytay.github.io/fuzzy-sulama](https://gulakaytay.github.io/fuzzy-sulama/)** — bilgisayarda ve telefonda çalışır.

Toprak nemi, hava sıcaklığı ve yağmur ihtimaline bakarak bir tarlanın **kaç dakika sulanması gerektiğini** hesaplayan interaktif bir web sayfası. Mamdani tipi bulanık çıkarım sistemi kullanır. Proje tek bir `index.html` dosyasından oluşur; harici kütüphane, kurulum ya da backend gerekmez. Gerçek hava durumu tarayıcıdan doğrudan [Open-Meteo](https://open-meteo.com/)'dan çekilir.

## İçindekiler

- [Özellikler](#özellikler)
- [Bitki türü](#bitki-türü)
- [Gerçek hava durumu](#gerçek-hava-durumu)
- [Mobil kullanım](#mobil-kullanım)
- [Bulanık sistem](#bulanık-sistem)
- [Bulanık mantık adımları](#bulanık-mantık-adımları)
- [Örnek senaryolar](#örnek-senaryolar)
- [Nasıl açılır?](#nasıl-açılır)

## Özellikler

- **Açılış ekranı:** İlk ziyarette animasyonlu bir filizle karşılar ve projeyi üç adımda özetler. "Haydi sulayalım" uygulamaya, "Nasıl çalışır?" adımların anlatıldığı bölüme götürür. Başlıktaki **✨ Tanıtım** butonuyla yeniden açılabilir.
- **Canlı tarla sahnesi:** Toprak rengi neme, bulut ve yağmur yağmur ihtimaline, güneş sıcaklığa, fıskiye ise hesaplanan sulama süresine göre değişir.
- **Üyelik grafikleri:** Her girdinin kümeleri çizilir; mevcut değer dikey çizgiyle, üyelik dereceleri sayıyla gösterilir.
- **Kural tablosu:** 16 kuraldan o anda ateşlenenler ve ateşlenme dereceleri vurgulanır. **"Sadece aktifler"** filtresiyle liste kısaltılabilir.
- **Çıktı grafiği:** Kırpılmış kümeler, birleşik küme ve centroid çizgisi; sonuç büyük puntoyla: **"X dk sula"**.
- **🌾 Bitki türü:** Genel, Domates, Çim, Buğday, Zeytin ve Kaktüs arasından seçim yapılır; her bitki toprağın ne zaman "kuru" sayılacağını ve en fazla ne kadar sulanacağını değiştirir. Seçim tarayıcıda hatırlanır.
- **🌦️ Gerçek hava durumu:** Konumunla ya da şehir adıyla sıcaklık ve yağmur ihtimali otomatik gelir; 7 günlük sulama planı ve su tasarrufu hesaplanır.
- **Hazır senaryolar:** ☀️ Kavurucu yaz, 🌤️ Ilık bahar, 🌧️ Yağmur geliyor, ❄️ Serin sabah, 💧 Islak toprak. Tek dokunuşla üç girdi birden, yumuşak geçişle ayarlanır.

## Bitki türü

Her bitkinin su ihtiyacı farklıdır. Kurallar aynı kalır; bitki seçilince iki şey değişir:

1. **Toprak nemi kümeleri kayar.** Domates için %40 nem "kuru" sayılırken kaktüs için aynı nem "ıslak"tır.
2. **Çıktı evreni ölçeklenir.** Az/orta/çok kümeleri bitkinin en fazla sulama süresine göre genişler ya da daralır.

| Bitki | İdeal nem | kuru | nemli | ıslak | En fazla |
|---|---|---|---|---|---|
| 🌱 Genel | %40–60 | `[0, 0, 20, 45]` | `[25, 50, 50, 75]` | `[55, 80, 100, 100]` | 30 dk |
| 🍅 Domates | %60–80 | `[0, 0, 35, 55]` | `[40, 62, 62, 82]` | `[70, 90, 100, 100]` | 40 dk |
| 🌿 Çim | %45–65 | `[0, 0, 25, 50]` | `[30, 55, 55, 78]` | `[60, 82, 100, 100]` | 30 dk |
| 🌾 Buğday | %35–55 | `[0, 0, 15, 38]` | `[20, 42, 42, 65]` | `[50, 72, 100, 100]` | 25 dk |
| 🫒 Zeytin | %25–45 | `[0, 0, 10, 28]` | `[15, 35, 35, 55]` | `[40, 62, 100, 100]` | 20 dk |
| 🌵 Kaktüs | %10–30 | `[0, 0, 5, 18]` | `[8, 22, 22, 38]` | `[25, 45, 100, 100]` | 10 dk |

Aynı koşullarda (toprak nemi %30, 32 °C, yağmur ihtimali %10) bitkilere göre sonuç:

| 🍅 Domates | 🌿 Çim | 🌱 Genel | 🌾 Buğday | 🫒 Zeytin | 🌵 Kaktüs |
|---|---|---|---|---|---|
| **33,5 dk** | **25,1 dk** | **22,2 dk** | **15,9 dk** | **10,0 dk** | **3,9 dk** |

Sahnedeki bitkiler de seçime göre değişir: domateste kızaran meyveler, buğdayda başaklar, zeytinde taneler, kaktüste çiçekli gövdeler görünür.

> Değerler eğitim amaçlı yaklaşık değerlerdir; gerçek sulama için bölgenin iklimi ve toprak yapısı da dikkate alınmalıdır.

## Gerçek hava durumu

**📍 Konumumu kullan** ya da şehir adıyla arama (ör. "Konya") yapıldığında:

1. **Sıcaklık** slider'ına bugünün en yüksek sıcaklığı, **yağmur ihtimali** slider'ına bugünün en yüksek yağmur ihtimali gelir. Toprak nemini kullanıcı ayarlar.
2. **7 günlük sulama planı** çıkar: her gün için bulanık sistem ayrı çalışır; gün, hava ikonu, sıcaklık, yağmur ihtimali ve önerilen sulama süresi gösterilir.
3. **Su tasarrufu** hesaplanır: haftalık toplam süre, her gün sabit süre sulayan bir programla karşılaştırılır. Sabit süre, bitkinin en fazla sulama süresinin üçte ikisidir (Genel için 20 dk, Domates için 27 dk).

Haftalık planda toprak nemi basit bir su dengesiyle tahmin edilir: her gün sıcaklığa göre buharlaşmayla azalır, yağmur (mm) ve önerilen sulamayla artar.

### Neden backend yok?

Hava durumu verisi tarayıcıdan doğrudan [Open-Meteo](https://open-meteo.com/)'ya istek atılarak alınır:

- Open-Meteo **API anahtarı istemez**, yani sayfada gizlenmesi gereken bir şifre yoktur.
- Open-Meteo tarayıcı isteklerine izin verir (**CORS** açık), bu yüzden araya bir sunucu koymaya gerek kalmaz.
- Kullanılan uç noktalar: `api.open-meteo.com/v1/forecast` (tahmin) ve `geocoding-api.open-meteo.com/v1/search` (şehir arama).

Konum bilgisi yalnızca hava durumu isteği için Open-Meteo'ya gönderilir; hiçbir yerde saklanmaz. Open-Meteo ticari olmayan kullanımda ücretsizdir (günde 10.000 isteğe kadar).

## Mobil kullanım

- **Sabit sonuç çubuğu:** Ekranın altında sulama süresi ve aktif kural sayısı sürekli görünür; slider'ları oynatırken kaydırmaya gerek kalmaz. Dokununca sonuç bölümüne gider, sonuç ekrandayken gizlenir.
- **Önce sonuç:** Dar ekranda sonuç kartı kural tablosunun üstüne alınır.
- **Kısa kural listesi:** "Sadece aktifler" filtresi telefonda varsayılan olarak açıktır.
- **Parmak dostu kontroller:** Büyük slider tutamakları, yana kaydırılabilen senaryo butonları.
- **Ana ekrana ekleme:** Tarayıcı menüsünden "Ana ekrana ekle" ile uygulama gibi açılabilir.

## Bulanık sistem

### Üyelik fonksiyonları

Kümeler yamuk `[a, b, c, d]` biçiminde tanımlıdır; üçgenlerde `b = c`. Tablo **Genel** bitki profilini gösterir; diğer bitkiler için [Bitki türü](#bitki-türü) bölümüne bakın.

| Değişken | Aralık | Küme 1 | Küme 2 | Küme 3 |
|---|---|---|---|---|
| Toprak nemi | %0–100 | kuru `[0, 0, 20, 45]` | nemli `[25, 50, 50, 75]` | ıslak `[55, 80, 100, 100]` |
| Sıcaklık | 0–45 °C | serin `[0, 0, 10, 20]` | ılık `[12, 22, 22, 32]` | sıcak `[25, 35, 45, 45]` |
| Yağmur ihtimali | %0–100 | düşük `[0, 0, 20, 45]` | orta `[25, 50, 50, 75]` | yüksek `[55, 80, 100, 100]` |
| **Sulama süresi** | **0–30 dk** | az `[0, 0, 5, 12]` | orta `[8, 15, 15, 22]` | çok `[18, 25, 30, 30]` |

### Kural tabanı (16 kural)

Toprak **kuru** iken (9 kural):

| Sıcaklık ↓ · Yağmur → | düşük | orta | yüksek |
|---|---|---|---|
| **sıcak** | çok | çok | orta |
| **ılık** | çok | orta | az |
| **serin** | orta | az | az |

Toprak **nemli** iken (6 kural):

| Sıcaklık ↓ · Yağmur → | düşük | orta | yüksek |
|---|---|---|---|
| **sıcak** | orta | orta | az |
| **ılık** | orta | az | az |
| **serin** | az | az | az |

> Nemli toprakta "serin" ve "yağmur yüksek" durumları tek bir kuralla kapsanır: *nemli VE serin → az*, *nemli VE yağmur yüksek → az*.

Toprak **ıslak** iken (1 kural): sıcaklık ve yağmurdan bağımsız olarak **az** sula.

## Bulanık mantık adımları

1. **Bulanıklaştırma:** Her girdi değerinin her kümeye ne derecede (0–1) ait olduğu bulunur. Örn. %30 nem → kuru 0,60 · nemli 0,20.
2. **Kural değerlendirme:** Her kuralın "VE" ile bağlı koşullarının **minimumu** alınır; bu, kuralın ateşlenme derecesidir.
   Örn. *EĞER toprak kuru VE hava sıcak VE yağmur düşük İSE çok sula.*
3. **Birleştirme (agregasyon):** Her kuralın çıktı kümesi ateşlenme derecesinde kırpılır; kırpılmış kümeler **maksimum** ile tek bir bulanık kümede birleştirilir.
4. **Durulaştırma:** Birleşik kümenin **ağırlık merkezi (centroid)** hesaplanır: `y* = Σ y·μ(y) / Σ μ(y)`. Sonuç, dakika cinsinden sulama süresidir.

## Örnek senaryolar

Sayfadaki hazır senaryo butonlarının **Genel** bitki profiliyle verdiği sonuçlar:

| Senaryo | Nem | Sıcaklık | Yağmur | Aktif kural | Sonuç |
|---|---|---|---|---|---|
| ☀️ Kavurucu yaz | %12 | 38 °C | %5 | 1 | **25,5 dk** |
| 🌤️ Ilık bahar | %55 | 24 °C | %20 | 1 | **15,0 dk** |
| ❄️ Serin sabah | %35 | 8 °C | %30 | 3 | **10,3 dk** |
| 🌧️ Yağmur geliyor | %20 | 28 °C | %85 | 2 | **9,7 dk** |
| 💧 Islak toprak | %88 | 22 °C | %40 | 1 | **4,5 dk** |

## Nasıl açılır?

- **Canlı:** https://gulakaytay.github.io/fuzzy-sulama/
- **Yerelde:** Depoyu indirip `index.html` dosyasını herhangi bir tarayıcıda açın:

  ```bash
  git clone https://github.com/gulakaytay/fuzzy-sulama.git
  open fuzzy-sulama/index.html
  ```

## Proje yapısı

```
fuzzy-sulama/
├── index.html   # arayüz, bulanık çıkarım motoru, hava durumu entegrasyonu ve animasyonlar (HTML + CSS + JS)
└── README.md
```
