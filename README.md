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

<h1>تويتش صَرح — Twitch-Sarh 1.3.0</h1>

<p dir="rtl">
  <strong>عميل سطح مكتب أصيل وفائق الخفة لمنصة Twitch على Windows 10/11 — مبني 100% بلغة البرمجة العربية «صَرح» (صفر Electron، صفر Chromium، صفر متصفح).</strong>
</p>

<p dir="ltr">
  <sub>Native ultra-lightweight Twitch desktop client for Windows 10/11 built 100% in the Sarh programming language — zero Electron, zero Chromium, 1:1 HiDPI ClearType UI, GDI+ HighQualityBilinear live H.264 video, pure 48kHz PCM audio, and TLS WebSocket IRCv3.</sub>
</p>

<p>
  <a href="https://github.com/mashboh/twitch-sarh/releases/latest"><img src="https://img.shields.io/badge/Release-v1.3.0-9146FF?style=for-the-badge" alt="Release v1.3.0" /></a>
  <img src="https://img.shields.io/badge/Display-1:1_HiDPI_%2B_GDI%2B_60fps-E11D48?style=for-the-badge" alt="1:1 HiDPI + GDI+ 60fps" />
  <img src="https://img.shields.io/badge/RAM-17--45_MB_(Zero_Electron)-38BDF8?style=for-the-badge" alt="17-45 MB RAM" />
  <img src="https://img.shields.io/badge/Self_Tests-43%2F43_PASS_(28%2F28_Offline)-22C55E?style=for-the-badge" alt="43/43 PASS" />
  <img src="https://img.shields.io/badge/License-MIT_%2F_Apache--2.0-F59E0B?style=for-the-badge" alt="Dual License" />
</p>

</div>

---

## ✨ أبرز المزايا | Key Features

- **بث فيديو حي عالي النقاء (`H.264` + `AAC`) بدعم `MPEG-TS` و`CMAF fMP4` (`#EXT-X-MAP`)**: رسم أصيل `1:1` بالبكسل الفيزيائي (`HiDPI ClearType` بلا ضبابية `StretchBlt`) مع تكبير فيديو عبر **GDI+ `HighQualityBilinear`** بلا تحبّب ومؤقت `1ms` لسلاسة `60 FPS`.
- **صوت نقي 48kHz ستيريو وتحكم كامل بالصوت والسرعة**: مخرج `WinMM` بحلقة `32` خانة (`1 MB`) بدون تشويه افتراضي، مع أزرار رفع وخفض الصوت (`-` / `VOL %` / `+`) وعجلة الفأرة (`±5%`) وضاغط صوت اختياري وسرعات `1.0x–2.0x`.
- **وضع `PiP` عائم مصغّر حقيقي فوق النوافذ + تصفح الفئات حسب التصنيف**: نافذة `PiP` مصغّرة حقيقية في زاوية الشاشة (`Always-on-Top`) قابلة للاستعادة بنقرة واحدة، وتصفية حقيقية للبثوث حسب كل فئة ولعبة عبر Twitch GraphQL.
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
| **محرك تشغيل الفيديو والصوت الحي** | **1:1 HiDPI ClearType + `GDI+ HighQualityBilinear` + `Media Foundation H.264/AAC` (`TS` + `CMAF fMP4`) + `WinMM` 32-Slot Ring** |
| **حجم الملف التنفيذي (`-O2 --واجهة` + `.rsrc`)** | **`531,968` بايت (`~519.5 KiB`)** |
| **سرعة الرسم (`60` إطاراً @ `1440×860`)** | **`3 ms/إطار`** (`207 ms` إجمالي لـ 60 إطاراً) • تكبير فيديو GDI+ `13 ms/إطار` |
| **استقرار مقابض GDI عبر 30 إطاراً متتالياً** | **فرق `1` فقط (صفر تسريب)** |
| **مجموعة الاختبارات المحلية الحتمية (`--اختبار-محلي`)** | **`28 / 28` نجاح (`0` فشل — صفر شبكة/خزنة، تشمل `144 DPI` و`PiP` و`GDI+` و`MP4 H.264` و`RFC 8216`)** |
| **مجموعة الاختبارات الشاملة (`--اختبار-شامل`)** | **`43 / 43` نجاح (`0` فشل)** تشمل تصفية الفئات الحية وتباين `1920x1080` مقابل `852x480` وتبديل قناة `fMP4` حي |

---

## 🚀 التشغيل والاستخدام | Usage

حمّل **`twitch-sarh-v1.3.0-windows-x64.exe`** من [صفحة الإصدارات (Releases)](https://github.com/mashboh/twitch-sarh/releases/latest) وشغّله مباشرة بدون تثبيت:

```powershell
.\twitch-sarh-v1.3.0-windows-x64.exe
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
