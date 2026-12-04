# 🌱 Bulanık Mantık ile Akıllı Sulama

Toprak nemi, hava sıcaklığı ve yağmur ihtimaline bakarak bir tarlanın **kaç dakika sulanması gerektiğini** hesaplayan interaktif bir web sayfası. Mamdani tipi bulanık çıkarım sistemi kullanır; tek bir `index.html` dosyasından oluşur, harici kütüphane yoktur.

## Ne yapar?

- **Girdiler (slider):** Toprak nemi (%0–100), Sıcaklık (0–45 °C), Yağmur ihtimali (%0–100)
- **Çıktı:** Sulama süresi (0–30 dk)
- Her girdinin üyelik fonksiyonlarını çizer; mevcut değeri dikey çizgiyle, üyelik derecelerini sayıyla gösterir.
- 16 kurallık tabloda o anda ateşlenen kuralları ve ateşlenme derecelerini vurgular.
- Çıktı grafiğinde kırpılmış kümeleri, birleşik kümeyi ve centroid çizgisini gösterir.
- Üstteki animasyonlu tarla sahnesinde toprak rengi neme, bulut/yağmur yağmur ihtimaline, fıskiye ise hesaplanan sulama süresine göre değişir.

## Bulanık kümeler

| Değişken | Kümeler |
|---|---|
| Toprak nemi (%) | kuru, nemli, ıslak |
| Sıcaklık (°C) | serin, ılık, sıcak |
| Yağmur ihtimali (%) | düşük, orta, yüksek |
| Sulama süresi (dk) | az, orta, çok |

Kümeler üçgen ve yamuk üyelik fonksiyonlarıyla tanımlanır.

## Bulanık mantık adımları

1. **Bulanıklaştırma:** Her girdi değerinin her kümeye ne derecede (0–1) ait olduğu üyelik fonksiyonlarıyla bulunur. Örn. %30 nem → kuru 0,60 · nemli 0,20.
2. **Kural değerlendirme:** Her kuralın "VE" ile bağlanmış koşullarının **minimumu** alınarak ateşlenme derecesi hesaplanır.
   Örn. *EĞER toprak kuru VE sıcak VE yağmur düşük İSE çok sula.*
3. **Birleştirme (agregasyon):** Her kuralın çıktı kümesi ateşlenme derecesinde kırpılır (min), tüm kırpılmış kümeler **maksimum** ile tek bir bulanık kümede birleştirilir.
4. **Durulaştırma:** Birleşik kümenin **ağırlık merkezi (centroid)** hesaplanır: `y* = Σ y·μ(y) / Σ μ(y)`. Sonuç, dakika cinsinden sulama süresidir.

## Nasıl açılır?

- Canlı sürüm: GitHub Pages bağlantısı (depo ayarlarında "Pages" bölümü).
- Yerelde: `index.html` dosyasını herhangi bir tarayıcıda çift tıklayarak açmanız yeterli; sunucu ya da kurulum gerekmez.
