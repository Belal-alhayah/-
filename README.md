# همسة 🤍 — رسايل مجهولة على GitHub Pages

## الفكرة
- كل واحد يعمل صفحة باسم مستخدم، ويشارك لينكها: `.../#u=اسمك`
- أي حد يفتح اللينك يبعت له رسالة مجهولة (من غير تسجيل).
- صاحب الصفحة يدخل ويقرا رسايله في صندوقه، ويقدر يخفيها.
- المالك (kingofegypt08@gmail.com) يشوف كل الرسايل في لوحة خاصة.
- الموقع ملفات ثابتة على GitHub، والرسايل بتتخزن في Firebase (مجاني).

## الملفات
index.html — الموقع | firebase-config.js — إعداداتك | firestore.rules — قواعد الحماية | manifest + icon

## ١) مشروع Firebase
1. console.firebase.google.com ← Add project ← اكتب اسم ← Create project.
2. Build ← Firestore Database ← Create database ← **Production mode** ← أقرب مكان ← Enable.
3. Build ← Authentication ← Get started ← Sign-in method ← **Email/Password** ← فعّله ← Save.

## ٢) حساب المالك (اعمله قبل ما تنشر الموقع!)
Authentication ← Users ← Add user:
- Email: `kingofegypt08@gmail.com` (بالظبط كده)
- Password: كلمة سر المالك (الأفضل جملة طويلة، مش كلمة قصيرة معروفة)

بعد كده تدخل من الموقع: "عندي حساب" ← اكتب في خانة اسم المستخدم `belal` (مش الإيميل) وكلمة السر دي.

## ٣) القواعد
Firestore Database ← Rules ← امسح اللي موجود والصق محتوى firestore.rules ← Publish.

## ٤) إعدادات الموقع
⚙️ Project settings ← Your apps ← أيقونة `</>` ← Register app ← انسخ القيم والصقها في firebase-config.js.

## ٥) النشر على GitHub
1. github.com ← New repository (Public) ← Create.
2. "uploading an existing file" ← ارفع: index.html و firebase-config.js و manifest.webmanifest و icon.svg ← Commit.
3. Settings ← Pages ← Deploy from a branch ← main / (root) ← Save. استنى دقيقة.
4. رابطك: `https://USERNAME.github.io/REPO/`
5. Firebase ← Authentication ← Settings ← Authorized domains ← Add domain ← `USERNAME.github.io`.

## ٦) اختبار
1. سجّل حساب جديد (مثلاً test1) ← هتلاقي لينك صفحتك.
2. افتح اللينك في تبويب خفي وابعت رسالة.
3. ارجع صندوقك وشوفها.
4. اخرج وادخل بـ belal وتأكد إنك شايف كل الرسايل.

## ملاحظات
- مفيش استرجاع كلمة سر (الحسابات باسم مستخدم من غير إيميل). حاجة لازم تحفظها.
- المالك يقدر يقرا كل الرسايل، والمرسل بيشوف ده مكتوب قبل ما يبعت.
- الرسايل مبتتمسحش من الموقع. الإخفاء بيخفيها من صندوق صاحبها بس، وللحذف النهائي ادخل Firebase Console.
- أي حد يقدر يبعت رسايل، فلو حصل إزعاج فعّل Firebase App Check.
- إعدادات firebaseConfig مش سرية، الحماية من القواعد.
