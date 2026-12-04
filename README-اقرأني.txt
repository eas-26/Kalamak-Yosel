كلامك يوصل — خطوات التشغيل (مرة واحدة فقط)

أولاً: ربط الخدمة (Firebase) — مجاني
1) افتح console.firebase.google.com وسجّل بحساب Google، واضغط "Add project" وسمّه أي اسم (عطّل Analytics).
2) من القائمة: Build ثم Authentication ثم Get started ثم تبويب Sign-in method ثم Anonymous ثم فعّله واحفظ.
3) من القائمة: Build ثم Realtime Database ثم Create Database، اختر أقرب موقع، واختر "Locked mode".
   - افتح تبويب Rules، امسح اللي فيه، وألصق محتوى ملف database.rules.json، ثم Publish.
4) اضغط ⚙️ (Project settings) ثم انزل لـ Your apps ثم أيقونة الويب </> ثم سمّه أي اسم ثم Register app.
   - راح يعرض لك firebaseConfig فيه: apiKey و authDomain و databaseURL و projectId و appId.
   - إذا ما ظهر databaseURL، انسخه من أعلى صفحة Realtime Database.
5) افتح ملف index.html بأي تطبيق نصوص، وابحث عن كلمة PASTE، وبدّل كل قيمة بالقيمة المقابلة لها. احفظ.

ثانياً: النشر برابط (الأسهل من الآيباد: GitHub Pages)
1) سجّل في github.com، واضغط New repository، سمّه أي اسم، واجعله Public.
2) اضغط "uploading an existing file" وارفع كل ملفات هذا المجلد، ثم Commit.
3) من Settings ثم Pages: اختر Branch: main وFolder: /root ثم Save. بعد دقيقة يظهر الرابط.
   (بدائل: Netlify أو Cloudflare Pages، ترفع المجلد وتطلع لك رابط.)
4) إذا ظهرت رسالة خطأ اتصال: في Firebase ثم Authentication ثم Settings ثم Authorized domains، أضف نطاق الرابط.

ثالثاً: الاستخدام
- افتح الرابط في Safari، واضغط مشاركة ثم "إضافة إلى الشاشة الرئيسية" ليصير له أيقونة مثل التطبيق.
- الجهاز الأول: "أنا اللي أكتب" ويعطيك رمز من 6 خانات.
- الجهاز الثاني: "هذا جهاز القراءة" ثم أدخل الرمز والاسم.
- للخروج من شاشة القراءة: اضغط طرف الشاشة من فوق ثانيتين.
- كل من يعرف الرمز يقدر يدخل الغرفة، فلا تشاركه إلا مع أهلك.
