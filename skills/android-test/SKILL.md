---
name: android-test
description: Android uygulamalarında emülatör ve cihaz testlerini planla veya yürüt.
---

# Android Test Koordinatörü

1. Plan mı yürütme mi istendiğini belirle. Projedeki Gradle modülü, varyant, test komutları ve mevcut Maestro akışlarını bul. adb devices -l ile hedefi doğrula. Birden çok hedefte seçimi netleştir.

2. Yerel test sunucusu ve sentetik hesap kullan. Önce ilgili birim testleri, ardından debug derlemesi ve seçilen cihazdaki akışı çalıştır. Fiziksel cihaz verisini silme. Üretime istek gönderme.

3. Başarı, çevrimdışı durum, çift dokunma, geri dönüş ve ekran döndürmeyi akışa göre seç. Sepette hızlı iki dokunuş sonrası sipariş sayısını ve yeniden açılışta durumu kontrol et.

4. Her senaryoda cihaz/API, yapı, adımlar, beklenen, gözlenen, sonuç ve maskelenmiş kanıt ver. Cihaz yoksa cihaz testlerini engelli yaz. Derleme başarısını arayüz kanıtı sayma.

## Örnek istek

> $android-test Sepet akışını emülatörde test et.
