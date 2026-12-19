# menus

صفحات منيو موبايل لمقاهي ومطاعم، كل مكان في مجلد لوحده.

- `oh-my/` — OH MY! Specialty Coffee
- `jc-cafe/` — JC CAFE
- `vittorios/` — Vittorio's
- `stay/` — The Stay Pyramids Inn
- `cairo1905/` — Cairo 1905
- `acacia/` — Acacia — Villa Belle Époque

الموقع: https://ghv7gc.github.io/menus/

**آخر نسخة:** مفيش إصدارات — الصفحات بتتحدّث مباشرة من `main` على GitHub Pages.

## إزاي تعدّل

كل مكان في مجلد، وصفحته `index.html` (ملف واحد فيه كل حاجة: التصميم والبيانات). تعدّل الملف، تعمل commit وpush على `main`، والـGitHub Pages بينشر لوحده في أقل من دقيقة.

```bash
git add <المكان>/index.html && git commit -m "..." && git push origin main
```

بعد الرفع اتأكد إن اللينك رجع 200 والمحتوى مطابق للملف اللي على جهازك (مش بس إن الصفحة فتحت).
