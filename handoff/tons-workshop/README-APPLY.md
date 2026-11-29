# تسليم مستودع T.O.N.S_Workshop — كل شيء جاهز، ناقص صلاحية واحدة

**التاريخ:** 2026-11-28

## ما حدث

جهّزت كل التعديلات في مجلد مؤقت، لكن GitHub رفض الكتابة في `Project-Tons/T.O.N.S_Workshop`:

```
remote: Permission to Project-Tons/T.O.N.S_Workshop.git denied to Project-Tons.
fatal: unable to access '...': The requested URL returned error: 403
```

السبب: اتصال GitHub في Arena ممنوح له مستودع **WallpaperTONS-App فقط**. القراءة تعمل، الكتابة لا.

## الحل (اختر واحدًا)

### الخيار 1 — الأعطِ الصلاحية ثم أُكمل أنا (أفضل)

1. افتح: <https://github.com/settings/installations>
2. اضغط **Configure** أمام تطبيق Arena (أو اسم التطبيق المتصل).
3. في **Repository access** اختر **Only select repositories** وأضف `T.O.N.S_Workshop` (أو اختر **All repositories**).
4. اضغط **Save**.
5. اكتب لي: «تم».

بعدها أنفّذ الباقي كاملًا: الـ patch + إصلاح ملاحظات الإصدارات الثلاثة + ضمّ `SHA256SUMS.txt` + وسم نقطة الاستعادة.

### الخيار 2 — طبّق الـ patch بنفسك

الملف `0001-licence-docs-and-release-tooling.patch` في هذا المجلد. مُختبَر: يُطبّق على `main` الحالي (`ca7f808`) و`docs_check.py` يخرج بـ OK.

```bash
git clone https://github.com/Project-Tons/T.O.N.S_Workshop.git
cd T.O.N.S_Workshop
git tag restore-point-before-improvements    # نقطة استعادة
git am 0001-licence-docs-and-release-tooling.patch
git push origin main --tags
```

للتراجع: `git reset --hard restore-point-before-improvements` أو `git revert <sha>`.

## ما يحتويه الـ patch

| الملف | الغرض |
| :--- | :--- |
| `LICENSE` | Apache-2.0 (كان المستودع بلا رخصة) |
| `NOTICE` | بيان الملكية ونطاق الرخصة |
| `README.md` | إعادة كتابة كاملة: وصف صادق، متطلبات، تثبيت v3، التحقق من الملف، الخصوصية، الاستخدام المسؤول، استكشاف الأخطاء |
| `CHANGELOG.md` | سجل التغييرات 1.0.0 → 3.0.0 بتواريخ حقيقية |
| `CONTRIBUTING.md` · `SECURITY.md` · `PRIVACY.md` | ملفات المجتمع الثلاثة |
| `docs/MAINTAINING.md` | ملاحظات للصيانة والإصدار |
| `.github/` | نماذج Issues وPR، Dependabot، 3 workflows، فحص الروابط |
| `scripts/New-Checksums.ps1` | توليد والتحقق من `SHA256SUMS.txt` |
| `.editorconfig` · `.gitignore` | ضبط المحرر وتجاهل الملفات |

**إصلاحات داخلية:** روابط الصور المنتهية الصلاحية في README صارت بلا توقيع، ومنها استُبدلت بصور v3 الحديثة؛ و`docs_check.py` صار يتجاهل `?v=3` قبل التحقق من وجود الملف.

## بعده — ثلاث مهام في واجهة GitHub (لا تحتاج كودًا)

### 1. ملاحظات الإصدارات

- **v2.0.0**: استبدل النص بالكامل بمحتوى `release-notes-v2.0.0.md`. المشكلة الحالية: نصها نسخة من v1 («Initial Release» + «Extract» لأصل هو مثبّت + باكتيك زائد في اسم الملف).
- **v3.0.0**: استبدل بمحتوى `release-notes-v3.0.0.md`. الخطأ الحالي: التعليمات تذكر ملفًا غير موجود `T.O.N.S_Asset_Retriever_v3.rar`، والصحيح `T.O.N.S_Workshop.rar`.
- **v1.0.0**: النص سليم، فقط استبدل روابط الصور المنتهية: `iRZdBDC`, `ryZpUXx`, `NIPcBNT`, `0okyyrc` بصيغة `https://i.imgur.com/<id>.png?fb`.

### 2. `SHA256SUMS.txt` للإصدارات الثلاثة

بعد الـ patch: **Actions → Backfill release checksums → Run workflow**. سيرفع البصمات الثلاث على الإصدارات الثلاثة.

### 3. About panel (⚙️)

**Topics:**
```
media-downloader, video-downloader, download-manager, bulk-download, url-downloader, asset-retriever, steam-workshop, fluent, wpf, csharp, dotnet, windows-11, open-source, desktop-app
```

**Description:**
```
A Windows utility that resolves a media URL and retrieves the file behind it — queue, live progress, pause/resume, and a local library. Free, open source (Apache-2.0).
```

### 4. اختياري

- **Security → Report a vulnerability**: تأكد أنه مُفعّل (حاليًا مُعطَّل).
- احذف الفرع القديم `Project-Tons-patch-1`.
