# 🌱 Bulanık Mantık ile Akıllı Sulama

Toprak nemi, hava sıcaklığı ve yağmur ihtimaline bakarak bir tarlanın **kaç dakika sulanması gerektiğini** hesaplayan interaktif bir web sayfası. Mamdani tipi bulanık çıkarım sistemi kullanır; tek bir `index.html` dosyasından oluşur, harici kütüphane yoktur.

## Ne yapar?

- **Açılış ekranı:** İlk ziyarette animasyonlu bir filizle karşılama ekranı açılır; projeyi üç adımda özetler. "Haydi sulayalım" uygulamaya, "Nasıl çalışır?" adımların anlatıldığı bölüme götürür. Ekran bir kez görüldükten sonra tekrar açılmaz; başlıktaki "✨ Tanıtım" butonuyla yeniden açılabilir.
- **Girdiler (slider):** Toprak nemi (%0–100), Sıcaklık (0–45 °C), Yağmur ihtimali (%0–100)
- **Çıktı:** Sulama süresi (0–30 dk)
- Her girdinin üyelik fonksiyonlarını çizer; mevcut değeri dikey çizgiyle, üyelik derecelerini sayıyla gösterir.
- 16 kurallık tabloda o anda ateşlenen kuralları ve ateşlenme derecelerini vurgular.
- Çıktı grafiğinde kırpılmış kümeleri, birleşik kümeyi ve centroid çizgisini gösterir.
- Üstteki animasyonlu tarla sahnesinde toprak rengi neme, bulut/yağmur yağmur ihtimaline, fıskiye ise hesaplanan sulama süresine göre değişir.
- **Hazır senaryolar:** ☀️ Kavurucu yaz, 🌤️ Ilık bahar, 🌧️ Yağmur geliyor, ❄️ Serin sabah, 💧 Islak toprak butonları üç girdiyi tek dokunuşla, yumuşak geçişle ayarlar.
- **"Sadece aktifler" filtresi:** Kural tablosunda yalnızca o an ateşlenen kuralları gösterir.

## Mobil kullanım

Sayfa telefonda rahat kullanılacak şekilde tasarlandı:

- **Sabit sonuç çubuğu:** Ekranın altında sulama süresi, renkli bir doluluk çubuğu ve aktif kural sayısı sürekli görünür; slider'ları oynatırken sonucu görmek için kaydırmaya gerek kalmaz. Çubuğa dokununca sonuç bölümüne gidilir; sonuç zaten ekrandayken çubuk gizlenir.
- **Önce sonuç:** Dar ekranda sonuç kartı kural tablosunun üstüne alınır.
- **Kısa kural listesi:** "Sadece aktifler" filtresi telefonda varsayılan olarak açıktır.
- **Parmak dostu kontroller:** Büyük slider tutamakları, yana kaydırılabilen senaryo butonları.
- **Ana ekrana ekleme:** Tarayıcı menüsünden "Ana ekrana ekle" ile uygulama gibi açılabilir; tarayıcı çubuğu temanın yeşil rengini alır.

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

- Canlı sürüm: https://gulakaytay.github.io/fuzzy-sulama/ (telefonda da açılır)
- Yerelde: `index.html` dosyasını herhangi bir tarayıcıda çift tıklayarak açmanız yeterli; sunucu ya da kurulum gerekmez.
