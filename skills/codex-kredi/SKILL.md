---
name: codex-kredi
description: Kredi kullanımını azaltmak için görev kapsamını ve test sırasını planla.
---

# Codex Kredi Planlayıcısı

1. Hedefi, kabul koşullarını ve değişen dosyaları çıkar. Mevcut test sonuçlarının sürüm ve ortam eşleşmesini denetle. Güncel kanıtı yeniden kullan.

2. Önce hatayı tek testle üret, sonra etkilenen çağıranları ve ortak sözleşmeleri kontrol et. Yetki, ödeme veya şema değiştiyse ilgili regresyon kapsamını genişlet. Uzun günlüklerden ilk hata ve ilgili satırları al.

3. İş, beklenen kanıt, tekrar kullanılacak sonuç ve kapsamı genişletme koşulunu tabloya yaz. Aynı hata aynı girdilerle yinelenirse yeni kanıt toplamadan tekrar çalıştırma.

4. Bakiye ve tüketimi yalnızca ölçümden bildir. Eşdeğer iki çalışmanın kredileri biliniyorsa (önce−sonra)/önce oranını ver. Sıfır tabanda oran verme. Token sayısından ücret türetme.

## Örnek istek

> $codex-kredi Ödeme düzeltmesini daha az tekrarla planla.
