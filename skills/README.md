# Codex Skills · Qusay90

Nine reusable workflows for Codex. Eight are written in Turkish and one in English. Device tests and live research require access to the relevant tools.

| Skill | Use it when |
| --- | --- |
| [Proje Koordinatörü](proje-koordinatoru/SKILL.md) 🇹🇷 | Compare reports, identify missing evidence and prepare the next Codex task in Turkish. |
| [Safe Delivery](safe-delivery/SKILL.md) 🇬🇧 | Plan a scoped patch, protect existing edits and check regressions using local fixtures. |
| [Codex Kredi Planlayıcısı](codex-kredi/SKILL.md) 🇹🇷 | Plan focused tests and track measured credit use. |
| [Proje Devir Kaydı](proje-devri/SKILL.md) 🇹🇷 | Resume a project with decisions, evidence and blockers intact. |
| [Android Test Koordinatörü](android-test/SKILL.md) 🇹🇷 | Separate build results from device and emulator tests. |
| [E-Ticaret Rakip Analizi](pazaryeri-analizi/SKILL.md) 🇹🇷 | Compare shopping flows with dated sources. |
| [3B Mimari İnceleme](mimari-3b/SKILL.md) 🇹🇷 | Check plans against 3D models and document uncertainty. |
| [Web Tasarım Denetimi](web-tasarim/SKILL.md) 🇹🇷 | Prioritize responsive design and accessibility fixes. |
| [Türkçe Prompt Geliştirici](turkce-prompt/SKILL.md) 🇹🇷 | Turn a rough idea into a testable Turkish prompt. |

## Install in Codex

Copy the desired folder into your project's `.agents/skills/` directory, keeping the SKILL.md inside its named folder. Start a new session and try one of these prompts.

- `$proje-koordinatoru Son iki raporu karşılaştır. Kapanmış işleri tekrar açmadan sonraki görevi yaz.`
- `$proje-koordinatoru Web testleri geçti, Android testi atlandı. Kabul durumunu ve eksik kanıtı belirt.`
- `$safe-delivery Review the checkout retry flow. Give me a local test plan without changing code.`

## Türkçe örnekler

- `$codex-kredi Ödeme düzeltmesini daha az tekrarla planla.`
- `$proje-devri Son turu yeni sohbete devret.`
- `$android-test Sepet akışını emülatörde test et.`
- `$pazaryeri-analizi İki pazar yerinin mobil filtrelerini karşılaştır.`
- `$mimari-3b İkinci katın planıyla 3B görünümünü karşılaştır.`
- `$web-tasarim Başvuru sayfasını mobil ve masaüstünde denetle.`
- `$turkce-prompt Mobil menüyü iyileştirme isteğimi Codex için düzenle.`

## What a useful review looks like

| Evidence | Decision | Next step |
| --- | --- | --- |
| Web test passed on this revision | Web verified for the tested case | Keep the result |
| Android test skipped | Mobile acceptance pending | Run the same scenario on an emulator |
| Local mock payment succeeded | Local behavior checked | Keep live payments outside the test |

## Türkçe

İstediğin becerinin klasörünü proje içindeki `.agents/skills/` dizinine kopyala. Yeni bir oturum açıp yukarıdaki örneklerden birini dene. Raporlara parola, erişim anahtarı veya müşteri bilgisi ekleme.

If these workflows helped you, a star on [Qusay90/Qusay90](https://github.com/Qusay90/Qusay90) is appreciated. Feedback with anonymized examples is welcome.
