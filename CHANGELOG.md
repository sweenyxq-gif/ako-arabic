# سجل التغييرات — Changelog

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
