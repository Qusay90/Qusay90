# Codex Skills · Qusay90

Two small workflows for reviewing evidence and shipping changes safely. No external scripts or API keys required.

| Skill | Use it when |
| --- | --- |
| [Proje Koordinatörü](proje-koordinatoru/SKILL.md) 🇹🇷 | Compare reports, identify missing evidence and prepare the next Codex task in Turkish. |
| [Safe Delivery](safe-delivery/SKILL.md) 🇬🇧 | Plan a scoped patch, protect existing edits and check regressions using local fixtures. |

## Install in Codex

Copy the desired folder into your project's `.agents/skills/` directory, keeping the SKILL.md inside its named folder. Start a new session and try one of these prompts.

- `$proje-koordinatoru Son iki raporu karşılaştır. Kapanmış işleri tekrar açmadan sonraki görevi yaz.`
- `$proje-koordinatoru Web testleri geçti, Android testi atlandı. Kabul durumunu ve eksik kanıtı belirt.`
- `$safe-delivery Review the checkout retry flow. Give me a local test plan without changing code.`

## What a useful review looks like

| Evidence | Decision | Next step |
| --- | --- | --- |
| Web test passed on this revision | Web verified for the tested case | Keep the result |
| Android test skipped | Mobile acceptance pending | Run the same scenario on an emulator |
| Local mock payment succeeded | Local behavior checked | Keep live payments outside the test |

## Türkçe

İstediğin becerinin klasörünü proje içindeki `.agents/skills/` dizinine kopyala. Yeni bir oturum açıp yukarıdaki örneklerden birini dene. Raporlara parola, erişim anahtarı veya müşteri bilgisi ekleme.

If these workflows helped you, a star on [Qusay90/Qusay90](https://github.com/Qusay90/Qusay90) is appreciated. Feedback with anonymized examples is welcome.
