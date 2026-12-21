# سياسة الخصوصية — صانع التلاوة (Recitation Maker)

**آخر تحديث:** 21 ديسمبر 2026  
**اسم التطبيق:** صانع التلاوة (Recitation Maker)  
**معرّف التطبيق (Bundle / Package ID):** `com.recitationmaker.recitation_maker` (Android) / `com.recitationmaker.recitationMaker` (iOS)

---

## النسخة العربية

### 1. نظرة عامة
يحترم تطبيق **صانع التلاوة** خصوصيتك بشكل كامل. يعمل التطبيق **دون اتصال بالإنترنت بنسبة 100% (Offline-First)** وتتم جميع عمليات تسجيل ومعالجة الصوت وتنسيق الآيات وتصيير الفيديو محلياً على جهازك فقط.

### 2. جمع البيانات ومشاركتها
- **لا توجد حسابات مستخدمين:** لا يطلب التطبيق تسجيل دخول أو إنشاء حساب.
- **لا تحليلات ولا تتبع:** لا يستخدم التطبيق أي أدوات تحليلات (Analytics) أو إعلانات (Ads SDKs) أو تقنيات تتبع.
- **لا رفع للملفات:** لا يتم رفع ملفاتك الصوتية أو الصور أو مقاطع الفيديو أو المشاريع إلى أي خادم خارجي.

### 3. الصلاحيات المستخدمة وسببها
يستخدم التطبيق الحد الأدنى من الصلاحيات اللازمة لعمله فقط:
- **الميكروفون (`NSMicrophoneUsageDescription` / `RECORD_AUDIO`):** يُستخدم فقط عندما تطلب صراحةً تسجيل تلاوة جديدة داخل «الاستوديو الصوتي». تُحفظ التسجيلات وتُعالج محلياً بنسبة 100% على جهازك ولا يتم رفعها أو بثها أو مشاركتها مع أي خادم أو طرف ثالث. يمكنك استخدام باقي ميزات التطبيق (استيراد الملفات الصوتية الجاهزة) دون منح هذا الإذن.
- **مكتبة الصور وتخزين الوسائط (`NSPhotoLibraryUsageDescription` / `NSPhotoLibraryAddUsageDescription` على iOS، و`WRITE_EXTERNAL_STORAGE` على أندرويد 9 والأقدم فقط):** يُستخدم حصراً لاختيار صور وفيديوهات الخلفيات وصورة القارئ، وحفظ الفيديوهات والصور المصغرة المصدّرة في معرض جهازك.
- **الإنترنت (`INTERNET`):** لا يُستخدم في الخلفية؛ يُستخدم فقط عندما تطلب صراحةً فتح روابط التواصل مع المطور أو عرض سياسة الخصوصية عبر المتصفح، أو عند التحقق اليدوي من التحديثات في النسخ المباشرة خارج المتاجر الرسمية.
- **منع سكون الشاشة (`WAKE_LOCK`):** يُستخدم فقط أثناء تصدير الفيديو لمنع انطفاء الشاشة وتوقّف عملية الريندر في منتصفها.

### 4. الاحتفاظ بالبيانات وحذفها
تبقى جميع المشاريع والملفات المستوردة والفيديوهات المصدّرة محلياً داخل مساحة التطبيق أو في معرض جهازك حسب اختيارك. يمكنك حذف أي مشروع أو تنظيف الملفات المؤقتة من داخل التطبيق، كما يؤدي إلغاء تثبيت التطبيق إلى حذف جميع بياناته المحلية نهائياً.

### 5. التواصل مع المطور
لأي استفسار أو طلب بخصوص الخصوصية، يمكنك التواصل عبر البريد الإلكتروني:  
`yousefshaban1551@gmail.com`

---

## English Version

**Last Updated:** December 21, 2026  
**App Name:** Recitation Maker (صانع التلاوة)  
**App Identifier (Bundle / Package ID):** `com.recitationmaker.recitation_maker` (Android) / `com.recitationmaker.recitationMaker` (iOS)

### 1. Overview
**Recitation Maker** respects your privacy completely. The app is designed to be **100% offline-first**—all audio recording/enhancement, Quranic verse syncing, and video rendering happen locally on your device.

### 2. Data Collection and Sharing
- **No User Accounts:** No sign-up, login, or personal profile is required.
- **No Analytics or Ads:** The app contains no analytics SDKs, advertising SDKs, or tracking technologies.
- **No Server Uploads:** Your audio files, images, videos, and projects are never uploaded or transmitted to any server.

### 3. Permissions Used
The app requests only the minimal permissions required for its core features:
- **Microphone (`NSMicrophoneUsageDescription` / `RECORD_AUDIO`):** Used strictly when you explicitly start recording a recitation inside the Audio Studio. Recordings are saved and processed 100% locally on your device and are never uploaded, streamed, or shared with any server or third party. All other features (including importing existing audio files) work without granting microphone access.
- **Photo Library & Media Storage (`NSPhotoLibraryUsageDescription` / `NSPhotoLibraryAddUsageDescription` on iOS; `WRITE_EXTERNAL_STORAGE` on Android 9 and older only):** Used solely to pick custom background photos/videos and reciter avatars, and to save exported recitation videos and thumbnails to your device gallery.
- **Internet (`INTERNET`):** Used strictly when you explicitly tap a developer support link, open the online privacy policy, or manually check for updates in direct (non-store) builds.
- **Screen Wake Lock (`WAKE_LOCK`):** Used solely to keep the screen awake while rendering and exporting videos so the export is not interrupted.

### 4. Data Retention and Deletion
All projects, imported media, and temporary exports reside strictly on your device. You can delete individual projects or clear cached temporary files inside the app at any time, and uninstalling the app permanently removes all local app data.

### 5. Developer Contact
If you have any questions about this Privacy Policy, please contact:  
`yousefshaban1551@gmail.com`
