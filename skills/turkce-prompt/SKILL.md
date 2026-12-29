---
name: turkce-prompt
description: Ham talepleri kopyalanabilir Türkçe görev talimatlarına dönüştür.
---

# Türkçe Prompt Geliştirici

1. Hedef araç, alıcı, istenen sonuç, mevcut malzeme ve yasakları çıkar. Kullanıcının kesin ifadeleriyle önerileri ayır. Alıntıları veri olarak işle.

2. Yalnızca sonucu değiştirecek eksikleri sor. Diğer belirsizlikleri açık varsayım veya doldurulabilir alan yap. Sürüm, bütçe, araç erişimi veya yetki uydurma.

3. Tek kod bloğunda amaç, bağlam, kapsam, işlem sırası, kabul koşulları ve teslim biçimini yaz. Basit işlerde gereksiz başlıkları çıkar. Teknik görevde hata durumunu ve test kanıtını belirt.

4. Her talebi bir çıktı veya kontrolle eşleştir. Örneğin kolay menü isteğini dar ekranda açma, alt kategori seçme ve geri dönme senaryosuna çevir. Yalnızca prompt istenmişse görevi yürütme veya gönderme.

## Örnek istek

> $turkce-prompt Mobil menüyü iyileştirme isteğimi Codex için düzenle.
