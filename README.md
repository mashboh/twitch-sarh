<div align="center">

<img src="assets/banner.svg" alt="تويتش صَرح 1.0 — Twitch-Sarh 1.0" width="100%" />

<br />

<p dir="rtl">
  <strong>منظومة وتطبيقات أصلية مبنية 100% بلغة «صَرح» — انقر على أي شعار للانتقال مباشرة إلى المشروع</strong><br />
  <sub>Official Sarh Ecosystem — Native Applications Powered 100% by Sarh (Click any emblem to open)</sub>
</p>

<table>
  <tr>
    <td align="center" width="138">
      <a href="https://github.com/mashboh/sarh">
        <img src="assets/ecosystem/sarh-logo.svg" alt="لغة صَرح — Sarh Language" width="98" /><br />
        <strong>لغة صَرح</strong>
      </a><br />
      <sub>المترجم الذاتي والنواة</sub>
    </td>
    <td align="center" width="138">
      <a href="https://github.com/mashboh/sarh-files">
        <img src="assets/ecosystem/app-sarh-files.svg" alt="ملفات صَرح — Sarh Files" width="98" /><br />
        <strong>ملفات صَرح</strong>
      </a><br />
      <sub>مدير ملفات Windows 11</sub>
    </td>
    <td align="center" width="138">
      <a href="https://github.com/mashboh/frame-sarh">
        <img src="assets/ecosystem/app-frame-sarh.svg" alt="إطار صَرح — Frame Sarh" width="98" /><br />
        <strong>إطار صَرح</strong>
      </a><br />
      <sub>محرك خلفيات حية</sub>
    </td>
    <td align="center" width="138">
      <a href="https://github.com/mashboh/sarhdive">
        <img src="assets/ecosystem/app-sarhdive.svg" alt="غوص صَرح — SarhDive" width="98" /><br />
        <strong>غوص صَرح</strong>
      </a><br />
      <sub>تحكم ذكي وMCP</sub>
    </td>
    <td align="center" width="138">
      <a href="https://github.com/mashboh/obssarh">
        <img src="assets/ecosystem/app-obssarh.svg" alt="أوبس صَرح — ObsSarh" width="98" /><br />
        <strong>أوبس صَرح</strong>
      </a><br />
      <sub>تسجيل شاشة H.264</sub>
    </td>
    <td align="center" width="138">
      <a href="https://github.com/mashboh/twitch-sarh">
        <img src="assets/ecosystem/app-twitch-sarh.svg" alt="تويتش صَرح — Twitch-Sarh" width="98" /><br />
        <strong>تويتش صَرح</strong>
      </a><br />
      <sub>عميل بث مباشر ودردشة</sub>
    </td>
  </tr>
</table>

<h1>تويتش صَرح — Twitch-Sarh 1.1.1</h1>

<p dir="rtl">
  <strong>عميل سطح مكتب أصيل وفائق الخفة لمنصة Twitch على Windows 10/11 — مبني 100% بلغة البرمجة العربية «صَرح» (صفر Electron، صفر Chromium، صفر متصفح).</strong>
</p>

<p dir="ltr">
  <sub>Native ultra-lightweight Twitch desktop client for Windows 10/11 built 100% in the Sarh programming language — zero Electron, zero Chromium, native WinHTTP HLS &amp; TLS WebSocket IRCv3.</sub>
</p>

<p>
  <a href="https://github.com/mashboh/twitch-sarh/releases/latest"><img src="https://img.shields.io/badge/Release-v1.1.1-9146FF?style=for-the-badge" alt="Release v1.1.1" /></a>
  <img src="https://img.shields.io/badge/Live_Video-H.264_%2B_AAC_(MF)-E11D48?style=for-the-badge" alt="Native H.264 + AAC Live Video" />
  <img src="https://img.shields.io/badge/RAM-24--45_MB_(Zero_Electron)-38BDF8?style=for-the-badge" alt="24-45 MB RAM" />
  <img src="https://img.shields.io/badge/Self_Tests-36%2F36_PASS-22C55E?style=for-the-badge" alt="36/36 PASS" />
  <img src="https://img.shields.io/badge/License-MIT_%2F_Apache--2.0-F59E0B?style=for-the-badge" alt="Dual License" />
</p>

</div>

---

## ✨ أبرز المزايا | Key Features

- **بث فيديو حي حقيقي (`H.264` + `AAC`) داخل نافذة التطبيق**: تشغيل مباشر ومتواصل لمقاطع `Usher v2 HLS (.ts)` عبر `Windows Media Foundation` و`WinMM` مع مزامنة صوت وصورة حقيقية (صفر Electron، صفر VLC، صفر ffmpeg).
- **تصفح حيّ فوري دون تسجيل دخول**: جلب أشهر البثوث الحية والفئات عبر Twitch GraphQL في خيط خلفي غير حاجز (إقلاع فوري خلال `1 ms` بلا أي تعليق).
- **تدفقات Usher v2 HLS + حجب الإعلانات (`Swap+` / `Live VOD` / `Custom Proxy`)**: تحليل جودات `Source / 1080p60 / 720p60 / 480p / audio_only` مع مصفّي مقاطع الإعلانات المدمجة في `M3U8` وتأخير منخفض (`Low-Latency`).
- **وضع الصوت فقط `0% GPU` وتطبيع الصوت (`Audio Compressor`)**: استمع للبثوث عبر `audio_only` باستهلاك `0%` من كرت الشاشة مع توازن تلقائي لمستوى الصوت.
- **دردشة IRCv3 حيّة عبر `wss://irc-ws.chat.twitch.tv:443` + رموز الطرف الثالث**: اتصال TLS WebSocket أصلي مع شارات (`HOST` / `MOD` / `VIP` / `SUB`)، وتعزيز تلقائي لتباين ألوان الأسماء، وجلب حي لرموز **`7TV` و`BetterTTV` و`FrankerFaceZ`** مع درج اختيار الرموز ومرشّح الكلمات وإخفاء المستخدمين.
- **بث متعدد مدمج حتى 6 قنوات (`Multi-Stream`)**: 4 تخطيطات هندسية (`Auto Grid` / `Focus` / `Cinema` / `Side-by-Side`) مع مبدّل صوت ودردشة فوري بين القنوات.
- **نقاط القناة (`+50`) + حملات الهدايا (`Drops`) + خزينة ويندوز**: تتبّع إحصاءات المشاهدة وحملات الهدايا وحفظ اختياري آمن لرمز الحساب عبر `Windows Credential Manager`.
- **واجهة ثنائية اللغة و5 سمات**: تبديل فوري بين العربية `RTL` والإنجليزية `LTR` و5 سمات لونية (`Twitch Dark` / `Obsidian` / `Emerald` / `Amber` / `Light`) مع نافذة `PiP` دائماً فوق النوافذ.

---

## 📸 لقطات حقيقية من التطبيق | Live Screenshots

### الرئيسية والبثوث الحية (عربي RTL)
<img src="assets/shot_home_ar.png" alt="تويتش صَرح — الرئيسية والبثوث الحية" width="100%" />

### المشغّل الحي + الدردشة الحية (IRCv3) + درج الرموز (7TV / BTTV / FFZ)
<img src="assets/shot_player_chat_ar.png" alt="تويتش صَرح — المشغّل والدردشة ودرج الرموز" width="100%" />

### البث المتعدد المدمج (Multi-Stream + مبدّل الدردشة)
<img src="assets/shot_multistream_ar.png" alt="تويتش صَرح — البث المتعدد" width="100%" />

### الإعدادات المتقدمة (التشغيل والصوت 0% GPU وحجب الإعلانات)
<img src="assets/shot_settings_ar.png" alt="تويتش صَرح — الإعدادات" width="100%" />

### الواجهة الإنجليزية الكاملة (English LTR)
<img src="assets/shot_home_en.png" alt="Twitch-Sarh — English LTR Interface" width="100%" />

---

## 📊 القياسات الفعلية المُثبتة | Verified Measurements

| المعيار | النتيجة المقاسة |
|---|---|
| **محرك تشغيل الفيديو والصوت الحي** | **Windows Media Foundation `H.264` + `AAC` + `WinMM` (صفر VLC/ffmpeg)** |
| **زمن إقلاع خيط الواجهة (إقلاع غير حاجز)** | **`1 ms`** (خيط خلفي أصلي `CreateThread` — صفر تعليق) |
| **سرعة الرسم (`60` إطاراً @ `1440×860`)** | **`4 ms/إطار`** (`240 ms` إجمالي لـ 60 إطاراً) |
| **استقرار مقابض GDI عبر 30 إطاراً متتالياً** | **فرق `1` فقط (صفر تسريب)** |
| **مجموعة الاختبارات والأمان والأداء والبث الحي** | **`36 / 36` نجاح (`0` فشل)** تشمل فك H.264/AAC حي، ووضع `0% GPU`، والدردشة الحية |

---

## 🚀 التشغيل والاستخدام | Usage

حمّل **`twitch-sarh-v1.1.1-windows-x64.exe`** من [صفحة الإصدارات (Releases)](https://github.com/mashboh/twitch-sarh/releases/latest) وشغّله مباشرة بدون تثبيت:

```powershell
.\twitch-sarh-v1.1.1-windows-x64.exe
```

---

## 🛠️ البناء من المصدر بلغة «صَرح» | Build from Source

```powershell
# بناء النسخة الأصلية (صفر NASM / صفر GCC / صفر Rust)
صرح_ذاتي.exe بناء -O2 --واجهة تويتش_صرح.صرح -o twitch-sarh.exe
```

---

## 📄 الترخيص | License

مرخّص بشكل مزدوج تحت **MIT** و**Apache-2.0** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
