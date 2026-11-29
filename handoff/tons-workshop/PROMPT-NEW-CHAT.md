# برومنت جاهز للجلسة الجديدة

انسخ كل ما بين السطرين إلى محادثة Arena الجديدة (بعد اختيار مستودع `Project-Tons/T.O.N.S_Workshop`).

---

أعمل على مستودع `Project-Tons/T.O.N.S_Workshop` (أداة Windows اسمها T.O.N.S Asset Retriever). أجبني بالعربية دائمًا، باختصار وبأرقام حقيقية، وبدون مبالغة أو وعود. نفّذ المهام التالية بالكامل وحدك دون أن تسألني عن خطوات تقنية.

**حزمة العمل جاهزة ومُختبرة** على مستودع آخر — اجلبها أولًا:

```
Project-Tons/WallpaperTONS-App  →  فرع: arena/b4311745-wallpapertons-app
مجلد: handoff/tons-workshop/
  - 0001-licence-docs-and-release-tooling.patch
  - release-notes-v2.0.0.md
  - release-notes-v3.0.0.md
```

للجلب استخدم `gh api repos/Project-Tons/WallpaperTONS-App/contents/handoff/tons-workshop/<file>?ref=arena/b4311745-wallpapertons-app --jq .content | base64 -d` (لا تفترض أن raw.githubusercontent متاح).

**الخطوات:**

1. أنشئ وسم استعادة أولًا: `restore-point-before-improvements` على `main` الحالي.
2. أنشئ فرعًا، طبّق الـ patch بـ `git am` (مُختبَر: يُطبّق على `ca7f808` بلا تعارض)، ثم PR وادمجه.
3. بعد الدمج شغّل `python3 .github/scripts/docs_check.py` وتأكد من نتيجته `OK`.
4. أصلح ملاحظات الإصدارات بـ `gh release edit <tag> --notes-file <file>`:
   - **v2.0.0**: نصها الحالي نسخة من v1 (خطأ) → استبدله بـ `release-notes-v2.0.0.md`.
   - **v3.0.0**: التعليمات تذكر ملفًا غير موجود `T.O.N.S_Asset_Retriever_v3.rar` → استبدله بـ `release-notes-v3.0.0.md`.
   - **v1.0.0**: النص سليم؛ استبدل فقط روابط الصور الموقّعة (`?ex=&is=&hm=`) بصيغة `https://i.imgur.com/<id>.png?fb` للصور: `iRZdBDC`, `ryZpUXx`, `NIPcBNT`, `0okyyrc`.
5. أرفق `SHA256SUMS.txt` على الإصدارات الثلاثة: شغّل workflow **Backfill release checksums**. إن رفض `gh workflow run` بـ 403، ادفع أي تعديل على `main` ليتشغّل تلقائيًا.
6. تحقّق أن البصمات لم تتغيّر (يجب أن تبقى كما هي):
   - v3: `23190eb13793608b48af43c57f040f87281e0177980e2703ca4ff704a6c5c6d6`
   - v2: `6e779b55c838eab493723d7003802d2f1970cff47b9b32f69029eb67f6867a7a`
   - v1: `1348b88f2f8e42d13df0eb47a8afa7aea489abb5d632c8364df2eb02cb55a499`
7. احذف الفرع القديم `Project-Tons-patch-1`.
8. جرّب تفعيل **Private vulnerability reporting** (`gh api -X PUT repos/.../private-vulnerability-reporting -F enabled=true`). إن رجع 403 اطلب مني تفعيله يدويًا من Settings → Code security فقط.
9. جرّب تحديث Topics والوصف عبر API. إن رجع 403 (متوقّع) اطبع لي النص جاهزًا للنسخ.

**قيود إلزامية:**

- الرخصة **Apache-2.0** — لا تغيّرها ولا تقترح GPL.
- **لا تستبدل أي ملف منشور على الإصدارات**: إعادة الرفع تُصفّر عدّاد التنزيل (حدث سابقًا: 23 → 1).
- الأرقام الحقيقية: 5 نجوم، تنزيلات v3=24، v2=1، v1=13. لا تَعِد بنجوم ولا تقل إن البرنامج غير منشور أو مجهول.
- التوقيع Authenticode غير ممكن (لا بطاقة دفع) — لا تطلبه.
- الكود المصدري ليس في المستودع بعد؛ لا تدّعِ وجوده.
- لا تطلب مني كلمات مرور أو رموز وصول.

**في النهاية** أعطني: ما نُفّذ، ما فشل ولماذا، وما يحتاج نقرة مني فقط — بجدول قصير بالعربية.

---
