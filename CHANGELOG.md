# سجل التغييرات — Changelog

## v1.2.1 (2026-12-27)

### العربية
- **أكو كاست — ربط التلفاز برمز QR أو PIN من 6 أرقام (بدون Google Cast):** خادم استقبال مدمج أصيل داخل تطبيق التلفاز و TV Box يعمل عبر شبكة Wi-Fi المحلية بأسلوب SmartTube، مع اقتران فوري عبر مسح QR أو إدخال 6 أرقام، اكتشاف تلقائي على الشبكة، تشغيل مباشر على ExoPlayer مع تحكّم كامل من الهاتف (تشغيل/إيقاف/تقديم/صوت/ترجمة)، وبديل تلقائي عبر الهاتف عند الحاجة.
- **التحقق الذكي التلقائي من Cloudflare:** نافذة تحقق محسّنة تكتشف تحديات Cloudflare/Turnstile تلقائياً، تتجاوز التحقق بصمت عند الإمكان وتُغلق فور النجاح مع حفظ جلسة التحقق، مع إمكانية التفاعل اليدوي عند طلب التحقق البشري.
- **إصلاحات عرض RTL للأرقام والرموز:** عزل رمز الـ PIN وعنوان الشبكة باتجاه LTR لمنع انعكاس نصفي الرمز في الواجهة العربية وتحديث اتجاه سهم الرجوع.
- **تحديث مستودع المصادر (`ako-providers v2.5.1`):** 17 مصدراً عربياً نظيفاً (إزالة المصدرين المحصورين داخل العراق)، إصلاح شامل لمصدر **عرب فليكس (ArabFleex)** (التصنيفات، الصفحات، روابط 1080p المباشرة والترجمات)، تفعيل دعم تحقق Cloudflare الشامل لجميع المصادر، وإضافة بديل HTTPS/HTTP لقنوات **ياسين TV**.

### English
- **Ako Cast — SmartTube-Style QR & 6-Digit PIN TV Receiver (Zero Google Cast Needed):** Built-in native Android TV receiver (`NanoHTTPD` on port `47821` + SSDP & UDP LAN discovery) so any Android TV Box without Google Cast or Play Services pairs instantly via QR scan or 6-digit PIN, plays streams directly on ExoPlayer with two-way mobile playback controls, and falls back to phone proxy seamlessly if needed.
- **Smart Cloudflare Auto-Verify & Auto-Close WebView:** Passive challenge detection across HTML providers with live localized status feedback, redirect clearance cookie persistence, automatic dialog close on pass, and interactive fallback when human verification is required.
- **Arabic RTL BiDi Fixes:** Isolated 6-digit PINs and LAN IP addresses in LTR so Arabic RTL never swaps digit halves, plus mirrored RTL navigation arrow polish.
- **Providers Update (`ako-providers v2.5.1`):** 17 clean Arabic sources (removed 2 Iraq-IP-only sources), full **ArabFleex** DB-SPA repair (categories, pagination, direct 1080p streams & embed subtitles), universal Cloudflare WebView verification support, and HTTPS/HTTP failover for **Yacine TV**.

## v1.2.0 (2026-12-25)

### العربية
- **الترجمة العربية والمشغّل:** فك تشفير ملفات الترجمة العربية `Windows-1256 (CP1256)` و `UTF-16` تلقائياً لمنع الرموز المشوّهة، ضبط اتجاه النص العربي (RTL) وعلامات الترقيم، تفعيل خط `IBM Plex Sans Arabic` افتراضياً، شريط مزامنة الترجمة المباشر، 4 قوالب جاهزة لمظهر الترجمة، وميزة نافذة داخل نافذة التلقائية (Auto-PiP) وتشغيل الصوت في الخلفية.
- **تحسينات شاملة لـ Android TV والريموت:** شريط عنوان وتدرّج علوي/سفلي للمشغّل، إصلاح شريط التقدّم في وضع RTL، تنقّل ذكي بالأزرار (`CH+`/`CH-`، زر القائمة، تسريع التقديم التدريجي)، تحميل تلقائي عند التمرير في القوائم، وإصلاح زر التحديث والتنقل بالريموت عبر جميع الشاشات.
- **تعريب كامل وتجربة استخدام أنظف:** تعريب قوائم الحلقات والمكتبة والتنزيلات والاستكشاف والإعدادات، شريط تبديل سريع للمزودات في الرئيسية، أشرطة تقدّم وشارات المشاهدة على الحلقات، شاشة إعدادات الشبكة المستقلة (DoH / WARP / ByeDPI)، شرائح قفز حسب المصدر في نتائج البحث، وشرائح فلترة في قوائم التصنيفات.
- **سرعة وأداء أعلى بكثير:** تخزين مؤقت لوحدات المزودات في الـ Sandbox (خفض نقل البيانات عبر الجسر بنسبة ~95%)، رفع التزامن على الهواتف إلى 4 عمليات متزامنة، استكمال تنزيلات HLS عبر تحديث الروابط مع دعم تشفير `AES-128`، نسخ احتياطية مضغوطة (~4 KB بدلاً من ~5 MB)، وفحص متوازٍ للحلقات الجديدة مع دعم ByeDPI/WARP في الخلفية.
- **تحديث مستودع المصادر (`ako-providers v2.5.0`):** 19 مصدراً عربياً (بإضافة **أكوام Akwam**)، استخراج الترجمة العربية المضمّنة من 11 موقعاً، تحسين البحث العربي (تجاهل التشكيل وتطبيع الهمزات تلقائياً)، قسم **مباريات اليوم** في **ياسين TV**، وأقسام **أحدث الحلقات** عبر المصادر الرئيسية.

### English
- **Arabic Subtitles & Player:** Automatic Windows-1256 (CP1256) / UTF-16 BOM subtitle transcoding, RTL cue direction & punctuation fixes, `IBM Plex Sans Arabic` default styling + 4 presets + live sync overlay, Auto-PiP & Background Audio on Android, screen-lock Back interception, Android/TV Playback Details ("Stats for Nerds"), and Live TV DVR behind-live offset + Channels drawer.
- **Android TV & Remote Craft:** RTL-safe TV timeline, TV player title/scrim header, progressive seek acceleration, `CH+`/`CH-` & Menu shortcuts, TV auto-load-more pagination, and mirrored RTL TV focus navigation across tabs.
- **Complete Arabic UI & Power UX:** Full localization across SeasonList, Downloads, Library, Feed, and Settings; quick provider switcher on Home; watched badges & progress bars; dedicated Network Settings subpage; `FlashList`-virtualized Search Results with 2-min cache & source jump chips; and active filter chips in catalog grids.
- **Major Performance Gains:** Sandbox module-hash caching (-94.9% bridge bytes), 4-way mobile concurrency, HLS signed-URL resume + AES-128 support, compact backups (5.17 MB → 4.3 KB), parallel background episode checks with ByeDPI/WARP warm-up, and idle SAF sync throttling.
- **Provider Ecosystem (`ako-providers v2.5.0`):** 19 standalone Arabic sources (including **Akwam**), embedded `.vtt`/`.srt` subtitle extraction across 11 embed sites, Arabic tashkeel/hamza fallback search & relevance ranking, Yacine TV **Today's Matches** EPG shelf, and **Latest Episodes** shelves.

## v1.0.0 (2026-12-24)

### العربية
- الإصدار الرسمي الأول لتطبيق **أكو عربي (Ako Arabic)** بتصميم داكن كامل ودعم كامل للغة العربية (RTL) وخط `IBM Plex Sans Arabic`.
- ربط تلقائي بمستودع المصادر العربي الرسمي (`ako-providers v2.3.0`) الذي يضم 18 مصدراً و 222 تصنيفاً وقسماً شاملاً للأفلام، المسلسلات، رمضان 2026، الأنمي، الكرتون، وقنوات البث المباشر (**ياسين TV**).
- تحسين مشغّل الفيديو (Media3 / ExoPlayer) لإصلاح تعارض ترويسة `User-Agent`، وتشغيل سيرفرات **VidiPlay** و **ShoofLive** و **TopCinema** و **Yacine TV** بأعلى جودة HD تلقائياً.
- تعافٍ تلقائي للاتصال والبروكسي (DoH / ByeDPI / WARP) عند العودة للتطبيق من الخلفية، مع تفضيل IPv4 لتجنّب تعليق الشبكات المزدوجة.
- دعم التحديث التلقائي المباشر عبر GitHub Releases داخل التطبيق.
- توقيع رسمي بمفتاح إصدار دائم وموثّق (`com.ako.arabic`).

### English
- First official signed release of **Ako Arabic (`com.ako.arabic`)**, featuring an always-dark Arabic-first UI with full RTL support and bundled `IBM Plex Sans Arabic` typography.
- Connected to the official standalone Arabic provider catalog (`ako-providers v2.3.0`) with 18 sources and 222 browsable categories across movies, series, Ramadan 2026, anime, cartoons, and live TV (**Yacine TV**).
- Hardened Media3/ExoPlayer playback (single deduplicated `User-Agent` header, automatic HD quality selection, multi-server health probing & dead-server filtering).
- Background socket/proxy recovery (DoH / ByeDPI / WARP) and IPv4-first DNS resolution.
- Built-in GitHub Releases in-app updater + remote startup notices and update policy support.
- Signed with Ako Arabic's permanent release certificate.
