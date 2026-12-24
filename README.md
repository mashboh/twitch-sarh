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

<h1>تويتش صَرح — Twitch-Sarh 1.2.0</h1>

<p dir="rtl">
  <strong>عميل سطح مكتب أصيل وفائق الخفة لمنصة Twitch على Windows 10/11 — مبني 100% بلغة البرمجة العربية «صَرح» (صفر Electron، صفر Chromium، صفر متصفح).</strong>
</p>

<p dir="ltr">
  <sub>Native ultra-lightweight Twitch desktop client for Windows 10/11 built 100% in the Sarh programming language — zero Electron, zero Chromium, native WinHTTP HLS &amp; TLS WebSocket IRCv3.</sub>
</p>

<p>
  <a href="https://github.com/mashboh/twitch-sarh/releases/latest"><img src="https://img.shields.io/badge/Release-v1.2.0-9146FF?style=for-the-badge" alt="Release v1.2.0" /></a>
  <img src="https://img.shields.io/badge/Live_Video-H.264_%2B_AAC_(TS_%2B_CMAF_fMP4)-E11D48?style=for-the-badge" alt="Native H.264 + AAC Live Video" />
  <img src="https://img.shields.io/badge/RAM-17--45_MB_(Zero_Electron)-38BDF8?style=for-the-badge" alt="17-45 MB RAM" />
  <img src="https://img.shields.io/badge/Self_Tests-40%2F40_PASS_(26%2F26_Offline)-22C55E?style=for-the-badge" alt="40/40 PASS" />
  <img src="https://img.shields.io/badge/License-MIT_%2F_Apache--2.0-F59E0B?style=for-the-badge" alt="Dual License" />
</p>

</div>

---

## ✨ أبرز المزايا | Key Features

- **بث فيديو حي حقيقي (`H.264` + `AAC`) بدعم كامل لـ MPEG-TS وCMAF fMP4 (`#EXT-X-MAP`)**: محرك مزدوج الخيوط (جلب مسبق في حلقة من 4 مقاطع + فك عتادي فوري عبر `Windows Media Foundation` و`WinMM`) يعمل بسلاسة على جميع قنوات Twitch بلا تقطيع أو تجميد.
- **تبديل حقيقي ودقيق للجودات مع عرض الدقة الفعلية**: مطابقة دقيقة لجودات `1080p60 (Source / chunked)` و`720p60` و`480p` و`360p` و`audio_only` مع رسم `HALFTONE` حاد وتكبير متوازن على شاشات 4K.
- **تصفح حيّ فوري دون تسجيل دخول**: جلب أشهر البثوث الحية والفئات عبر Twitch GraphQL في خيط خلفي غير حاجز مع دعم RFC 8216 §4.1 الكامل للروابط المطلقة والنسبية والصاعدة في قوائم HLS.
- **تدفقات Usher v2 HLS + حجب الإعلانات (`Swap+` / `Live VOD` / `Custom Proxy` / `Off`)**: تدوير ذكي للملفات مع منع التجميد عند وجود إعلانات `pre-roll` أو عند إيقاف الحجب.
- **وضع الصوت فقط وتطبيع الصوت (`Audio Compressor`)**: تعطيل مسار الفيديو على مستوى Media Foundation والاكتفاء بتدفق `audio_only` مع توازن تلقائي لمستوى الصوت.
- **دردشة IRCv3 حيّة عبر `wss://irc-ws.chat.twitch.tv:443` + رموز الطرف الثالث**: اتصال TLS WebSocket أصلي مع شارات (`HOST` / `MOD` / `VIP` / `SUB`)، وتعزيز تلقائي لتباين ألوان الأسماء، وجلب حي لرموز **`7TV` و`BetterTTV` و`FrankerFaceZ`** مع درج اختيار الرموز ومرشّح الكلمات وإخفاء المستخدمين.
- **بث متعدد مدمج حتى 6 قنوات (`Multi-Stream`) بحفظ نسبة `16:9`**: 4 تخطيطات هندسية (`Auto Grid` / `Focus` / `Cinema` / `Side-by-Side`) بدون مطّ أو تشويه مع تبديل فوري للفيديو الحي والصوت والدردشة عند النقر على أي قناة.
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
| **محرك تشغيل الفيديو والصوت الحي** | **Windows Media Foundation `H.264` + `AAC` (دعم `MPEG-TS` + `CMAF fMP4 #EXT-X-MAP`) + `WinMM`** |
| **حجم الملف التنفيذي (`-O2 --واجهة` + `.rsrc`)** | **`493,568` بايت (`~482 KiB`)** |
| **سرعة الرسم (`60` إطاراً @ `1440×860`)** | **`3 ms/إطار`** (`207 ms` إجمالي لـ 60 إطاراً) |
| **استقرار مقابض GDI عبر 30 إطاراً متتالياً** | **فرق `1` فقط (صفر تسريب)** |
| **مجموعة الاختبارات المحلية الحتمية (`--اختبار-محلي`)** | **`26 / 26` نجاح (`0` فشل — صفر شبكة/خزنة، تشمل MP4 H.264 وRFC 8216)** |
| **مجموعة الاختبارات الشاملة (`--اختبار-شامل`)** | **`40 / 40` نجاح (`0` فشل)** تشمل تباين `1920x1080` مقابل `852x480` وتبديل قناة `fMP4` حي |

---

## 🚀 التشغيل والاستخدام | Usage

حمّل **`twitch-sarh-v1.2.0-windows-x64.exe`** من [صفحة الإصدارات (Releases)](https://github.com/mashboh/twitch-sarh/releases/latest) وشغّله مباشرة بدون تثبيت:

```powershell
.\twitch-sarh-v1.2.0-windows-x64.exe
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
