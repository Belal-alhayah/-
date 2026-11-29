# رسالة سرية 🤍 (نسخة Firebase) — خطوة بخطوة

## الملفات
- index.html → الموقع
- firebase-config.js → هنا بتحط إعدادات Firebase وإيميل المالك
- firestore.rules → قواعد الحماية (هتنسخها في Firebase)

## ١) إنشاء مشروع Firebase
1. ادخل على console.firebase.google.com بحساب جوجل.
2. Add project ← اكتب اسم (مثلاً thankyou-site) ← Continue ← (Google Analytics تقدر تقفله) ← Create project.

## ٢) قاعدة البيانات
1. من القايمة: Build ← Firestore Database ← Create database.
2. اختار **Production mode** ← اختار أقرب مكان ← Enable.

## ٣) حساب المالك
1. Build ← Authentication ← Get started.
2. Sign-in method ← Email/Password ← فعّله ← Save.
3. تبويب Users ← Add user.
   - Email: أي إيميل بصيغة صحيحة (مثلاً admin@example.com). **اكتبه بالظبط، هتحتاجه تاني.**
   - Password: كلمة سر قوية من اختيارك (٨ حروف على الأقل، الأفضل حروف وأرقام ورموز).

## ٤) إعدادات الموقع
1. ⚙️ ← Project settings ← انزل لـ Your apps ← أيقونة `</>` ← اكتب اسم ← Register app.
2. هتلاقي كود فيه firebaseConfig. انسخ القيم.
3. افتح firebase-config.js بأي محرر نصوص (Notepad يكفي) والصق القيم مكان YOUR_...
4. في نفس الملف غيّر ADMIN_EMAIL لإيميل المالك.

## ٥) قواعد الحماية
1. Firestore Database ← تبويب Rules.
2. امسح الموجود والصق محتوى firestore.rules.
3. غيّر `admin@example.com` جوه الملف لإيميل المالك (نفس اللي فوق) ← Publish.

## ٦) النشر على GitHub Pages (من غير أوامر)
1. اعمل حساب على github.com ← New repository ← اسم (مثلاً secret-site) ← Public ← Create.
2. اضغط "uploading an existing file" واسحب: index.html و firebase-config.js و manifest.webmanifest و icon.svg ← Commit changes.
3. Settings ← Pages ← Source: Deploy from a branch ← Branch: main ، فولدر: / (root) ← Save.
4. بعد دقيقة هتلاقي الرابط: https://USERNAME.github.io/secret-site/
5. **مهم:** ارجع Firebase ← Authentication ← Settings ← Authorized domains ← Add domain ← اكتب `USERNAME.github.io`.

## ٧) اختبار
- افتح الرابط، اكتب رسالة، وانسخ اللينك وافتحه في تبويب جديد.
- ادخل "دخول المالك" بإيميل وكلمة السر، وتأكد إن الرسالة ظاهرة.
- اكتب كلمة سر غلط وتأكد إنها بترفض.

## لو حصلت مشكلة
- "Missing or insufficient permissions": القواعد مش متنشرة، أو إيميل المالك في القواعد مش مطابق.
- لوحة المالك مش بتحمل الرسائل: نفس السبب اللي فوق.
- الموقع بيقول "Firebase لسه متضبطش": firebase-config.js لسه فيه YOUR_.
- تسجيل دخول المالك بيفشل: تأكد من الإيميل وكلمة السر في Authentication ← Users.

## ملاحظات
- الرسائل بتتخزن بنص واضح، والمالك يشوفها. الصفحة بتوضح ده للمرسل.
- مفيش حذف من الموقع. لمسح رسالة ادخل Firebase Console.
- إعدادات firebaseConfig (apiKey) مش سرية، الحماية الحقيقية من القواعد.
- الموقع بيحفظ البريد بس ومبيبعتش إيميل تلقائي. الإرسال بيتم باللينك (واتساب أو تطبيق البريد).
