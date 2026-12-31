# Git Command Deep-Dive

### 1. `git squash`
دمج عدة Commits في Commit واحدة لتجميع التعديلات في سجل Git.

### 2. `git merge vs git rebase`
- **Merge:** دمج تاريخ فرع مع فرع آخر.
- **Rebase:** إعادة تطبيق Commits فرع فوق نقطة بداية جديدة (Base)، مما يؤدي إلى تغيير تاريخ الفرع.

### 3. `git help`
عرض التوثيق الخاص بـ Git أو المساعدة الخاصة بأي أمر.

### 4. `git cherry-pick`
نقل تأثير Commit محددة من Branch إلى Branch آخر دون دمج الـ Branch بالكامل.

### 5. `git clean`
حذف الملفات غير المتتبعة (Untracked Files).

### 6. `git grep`
البحث عن كلمة أو نص داخل الملفات الموجودة في الـ Repository.

### 7. `git blame`
معرفة من قام بتعديل كل سطر في ملف معين، ومعرفة الـ Commit المرتبطة بهذا التعديل.

### 8. `git bisect`
عند وجود Bug في المشروع وعدم معرفة الـ Commit التي تسببت فيه، نستخدم Binary Search لتحديد الـ Commit المسؤولة.

### 9. `git shortlog`
عرض ملخص للـ Commits وتجميعها حسب اسم الـ Author.

### 10. `git prune`
تنظيف Git من الـ Commits القديمة التي لم تعد مرتبطة بأي Branch أو Tag ويمكن حذفها.

### 11. `git worktree`
إمكانية فتح نفس الـ Repository في فولدرات مختلفة للعمل على أكثر من Branch في نفس الوقت.

### 12. `git verify-commit`
التحقق من التوقيع الرقمي (Digital Signature) الخاص بـ Commit معينة.

### 13. `git filter-repo`
تعديل تاريخ Git بالكامل، مثل إعادة كتابة أو إزالة أجزاء من تاريخ الـ Repository.