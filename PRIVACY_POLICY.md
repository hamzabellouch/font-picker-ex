# Privacy Policy - Font Picker

Last Updated: December 4, 2026


### 0. Rule 0: Disclaimer on Modified Builds, External Packages & Unofficial Forks:

- **Original Source Integrity:** This privacy policy, safety guarantees, and security features apply strictly and exclusively to the official, unmodified extension binaries and source code distributed directly through this official repository ([hamzabellouch/font-picker-ex](https://github.com/hamzabellouch/font-picker-ex)) and its verified official releases.
- **Zero Liability for Modified / External Builds:** We (the publisher and maintainer) assume **no responsibility or liability whatsoever** for any modified extensions, third-party forks, repackaged `.crx` / `.xpi` / `.zip` archives, unofficial distribution channels, or altered projects not originating directly from this official repository. Any installation or use of modified, tampered, or third-party builds is entirely at your own risk, and the publisher assumes no responsibility for any consequences, damages, security compromises, or data breaches that may occur.


### 1. Executive Summary & Overview:

Font Picker is a lightweight browser extension engineered to help designers and developers inspect, identify, and analyze typography and font families across webpages seamlessly. The extension operates with a strict focus on digital privacy, local control, and minimal data exposure.

#### Core Privacy Commitment:
Font Picker processes webpage typography **locally inside your browser**. We do **not** collect, store, log, share, or sell your browsing history, personal data, form inputs, IP addresses, or device fingerprints to analytics providers, advertising networks, or data brokers.


### 2. Information Processed On-Device:

To deliver its typography inspection capabilities, Font Picker performs operations locally within your browser:

- **Local DOM & Font Analysis:** When activated on a webpage, the extension reads computed CSS font properties and parses font file metadata (`TTF`, `OTF`, `WOFF`, `WOFF2`) in volatile browser memory to identify font families, weights, and styles.
- **Local Settings Persistence:** Any extension preferences and state are stored strictly locally in your browser via `chrome.storage`.
- **Immediate In-Memory Buffer Cleanup:** Ephemeral inspection coordinates, parsed font tables, and overlay states exist in volatile browser RAM and are cleared when the inspector is closed or the tab is navigated/closed.
- **No Browsing Activity Monitoring:** Font Picker does not monitor, record, or track your general browsing history, search queries, or form entries.


### 3. Permissions Used & Their Purposes:

Font Picker requests only the permissions required to inspect fonts and stylesheets on pages you choose to analyze:

**A. Active Tab & Tabs (`activeTab`, `tabs`)**
- **Purpose:** Enables the extension to detect the active tab state and activate the font inspector when you click the extension icon.

**B. Scripting (`scripting`)**
- **Purpose:** Allows on-demand injection of the typography inspector into the active tab.

**C. Storage (`storage`)**
- **Purpose:** Saves your local extension preferences and state inside your browser's sandboxed storage.

**D. Declarative Net Request & Web Navigation (`declarativeNetRequest`, `webNavigation`)**
- **Purpose:** Supports safe handling of font/CSS resource inspection and tab navigation lifecycle updates while the inspector is active.

**E. Host Permissions (`http://*/*`, `https://*/*`)**
- **Purpose:** Allows inspecting fonts and fetching referenced CSS/font resources on standard webpages you visit when using the inspector.

**F. Browser Specific Settings (Firefox Gecko ID: `font-picker@extension.local`)**
- **Purpose:** Required by Mozilla Firefox for add-on identification, sandboxing, and Manifest V3 compliance.


### 4. Safety & Content Handling Policy:

Font Picker complies with modern web extension security, sandbox, and Content Security Policy standards:

- **Bundled Core Code:** Core runtime scripts (`background.js`, `content.js`) and icons are packaged locally within the extension archive.
- **Zero Third-Party Analytics:** The extension contains no telemetry SDKs, Google Analytics, Firebase, or tracking beacons.
- **Non-Intrusive DOM Inspection:** Inspection overlays are mounted cleanly without modifying your persistent page data or interfering with forms.


### 5. Data Sharing, Analytics & Advertising:

- **No Data Sharing:** Your personal data and browsing history are never sold, rented, or shared with third parties.
- **No Third-Party Analytics / Telemetry:** Font Picker contains zero behavioral tracking or advertising SDKs.
- **No Advertisements:** Font Picker is entirely ad-free and non-commercial.


### 6. Data Retention & Lifecycle:

- **Zero External Retention:** No browsing history or personal data is retained on external servers.
- **Complete Local Removal:** Uninstalling or removing Font Picker from your browser immediately stops all script execution and removes all locally stored extension preferences.


### 7. Managing Permissions & User Rights:

You maintain total control over Font Picker. You may review, disable, or remove the extension at any time:

- **Chromium Browsers (Chrome, Edge, Brave, Opera, Vivaldi):** Navigate to `chrome://extensions/` (or `edge://extensions/`), locate **Font Picker**, and toggle it off or click **Remove**.
- **Mozilla Firefox:** Navigate to `about:addons` > **Extensions**, locate **Font Picker**, and choose **Disable** or **Remove**.


### 8. Contact & Support:

If you have any questions, feedback, or concerns regarding this Privacy Policy or the security of Font Picker, please contact:  
**Email:** hamzabellouchcontact@gmail.com  
**GitHub:** [https://github.com/hamzabellouch/font-picker-ex](https://github.com/hamzabellouch/font-picker-ex)


-------------------------------------------



# سياسة الخصوصية - Font Picker

آخر تحديث: ٤ ديسمبر ٢٠٢٦


### ٠. القاعدة رقم ٠: إخلاء المسؤولية عن الإضافات المعدلة والحزم الخارجية والمشاريع المشتقة:

* **سلامة المصدر الأصلي:** تنطبق سياسة الخصوصية، وضمانات الأمان، والميزات المذكورة في هذه الوثيقة حصرياً وصراحةً على الإصدارات الرسمية غير المعدلة من الإضافة والشفرة المصدرية المنشورة مباشرة عبر هذا المستودع الأصلي المعتمد ([hamzabellouch/font-picker-ex](https://github.com/hamzabellouch/font-picker-ex)) وصفحة إصداراته الرسمية فقط.
* **إخلاء المسؤولية التام عن الحزم المشتقة أو المعدلة:** نحن (الناشر والمطور) **لا نتحمل أي مسؤولية أو التزام قانوني من أي نوع** عن أي نسخ معدلة، أو حزم خارجية غير رسمية بصيغ (`.crx` / `.xpi` / `.zip`)، أو مشاريع مشتقة تم التلاعب بها ولم تصدر مباشرة من هذا المستودع. استخدامك لأي نسخ خارجية يكون بالكامل على مسؤوليتك الشخصية دون أي مسؤولية على الناشر عن أي أضرار أو انتهاكات قد تنشأ عن ذلك.


### ١. الملخص التنفيذي ونطاق العمل:

إضافة Font Picker هي أداة رقمية خفيفة مصممة لمساعدة المصممين والمطورين على فحص، وتحديد، وتحليل الخطوط المستخدمة في صفحات الويب بكل سهولة وسرعة، مع الالتزام الصارم بمبادئ حماية الخصوصية.

#### التزام الخصوصية الجوهري:
تعالج إضافة Font Picker بيانات الخطوط **محلياً داخل متصفحك**. نحن **لا نجمع**، ولا نخزن، ولا نسجل، ولا نشارك، ولا نبيع سجل تصفحك، أو بياناتك الشخصية، أو مدخلات النماذج، أو عناوين IP لأي جهات تحليلية أو شبكات إعلانية أو أطراف ثالثة.


### ٢. البيانات والمعالجة المحلية داخل الجهاز:

لتقديم خدمة فحص الخطوط، تقوم الإضافة بالعمليات التالية داخل متصفحك:

* **تحليل الخطوط وبنية الصفحة محلياً:** عند تفعيل الإضافة على صفحة ويب، تقرأ خصائص الخطوط المحسوبة (CSS) وتحلل بيانات ملفات الخطوط (`TTF`, `OTF`, `WOFF`, `WOFF2`) في الذاكرة المؤقتة للمتصفح لتحديد عائلة الخط والوزن والنمط.
* **حفظ الإعدادات محلياً:** يتم تخزين تفضيلات المستخدم وحالة الإضافة محلياً فقط داخل مساحة التخزين المعزولة للمتصفح عبر `chrome.storage`.
* **التخلص الفوري من الذاكرة المؤقتة:** بيانات الفحص وإحداثيات الواجهة تبقى في الذاكرة العشوائية الحية (RAM) ويتم مسحها فور إغلاق أداة الفحص أو إغلاق التبويب.
* **عدم مراقبة نشاط التصفح:** لا تراقب الإضافة سجل تصفحك أو استعلامات البحث أو البيانات المدخلة في النماذج.


### ٣. الأذونات المستخدمة وأسبابها:

تطلب الإضافة الأذونات اللازمة فقط لفحص الخطوط في الصفحات التي تختار تحليلها:

**أ. التبويب النشط والتبويبات (`activeTab`, `tabs`)**
* **الغرض:** تمكين الإضافة من معرفة حالة التبويب النشط وتفعيل أداة فحص الخطوط عند النقر على أيقونة الإضافة.

**ب. حقن السكربتات (`scripting`)**
* **الغرض:** إتاحة تشغيل أداة فحص الخطوط عند الطلب داخل التبويب النشط.

**ج. التخزين (`storage`)**
* **الغرض:** حفظ تفضيلات الإضافة محلياً داخل متصفحك.

**د. طلبات الشبكة والتنقل (`declarativeNetRequest`, `webNavigation`)**
* **الغرض:** دعم فحص موارد الخطوط وملفات CSS بأمان ومتابعة حالة تحميل التبويب أثناء عمل الأداة.

**هـ. أذونات المضيف (`http://*/*`, `https://*/*`)**
* **الغرض:** السماح بفحص الخطوط وقراءة موارد CSS والخطوط المرتبطة بصفحات الويب التي تزورها عند استخدام الأداة.

**و. معرف موزيلا فايرفوكس (`font-picker@extension.local`)**
* **الغرض:** مطلوب من قبل متصفح فايرفوكس لتعريف الإضافة وضمان توافقها الكامل مع بيئة ومعايير Manifest V3.


### ٤. سياسة الأمان ومحاصرة البيانات:

* **حزمة برمجية محلية:** جميع ملفات الشفرة الأساسية (`background.js`, `content.js`) والأيقونات محزمة محلياً داخل الإضافة.
* **انعدام التتبع والتحليلات:** لا تحتوي الإضافة على أي أدوات تحليلات أو تتبع سلوكي.
* **تكامل آمن مع الصفحة:** يتم عرض واجهة فحص الخطوط دون تعديل بيانات الصفحة الدائمة أو التعارض مع النماذج.


### ٥. مشاركة البيانات والإعلانات:

* **انعدام المشاركة:** لا يتم بيع أو تأجير أو مشاركة بياناتك أو سجل تصفحك مع أي طرف ثالث.
* **انعدام التتبع والتحليلات:** خالية تماماً من أي برمجيات إحصاء أو تتبع.
* **انعدام الإعلانات:** أداة مجانية ونظيفة تماماً من أي إعلانات أو روابط ترويجية.


### ٦. دورة حياة البيانات والحذف:

* **انعدام الاحتفاظ الخارجي بالبيانات:** لا يتم الاحتفاظ بأي سجل تصفح أو بيانات شخصية على خوادم خارجية.
* **الحذف الكامل والفوري:** إزالة الإضافة من المتصفح توقف تنفيذها فوراً وتمسح كافة التفضيلات المخزنة محلياً.


### ٧. إدارة الأذونات وحقوق المستخدم:

يمكنك تعطيل أو حذف الإضافة في أي وقت عبر إعدادات المتصفح:
* **متصفحات كروم وإيدج وبريف وأوبرا:** اذهب إلى `chrome://extensions/` (أو `edge://extensions/`)، وابحث عن **Font Picker** واختر إزالة (Remove).
* **متصفح فايرفوكس:** اذهب إلى `about:addons` > **Extensions**، وابحث عن **Font Picker** واختر إزالة (Remove).


### ٨. التواصل والدعم:

لأي استفسارات أو بلاغات تخص الخصوصية وأمان الإضافة، يرجى التواصل عبر:  
**البريد الإلكتروني:** hamzabellouchcontact@gmail.com  
**GitHub:** [https://github.com/hamzabellouch/font-picker-ex](https://github.com/hamzabellouch/font-picker-ex)
