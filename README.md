# 🎱 POOL LEGENDS – أساطير البلياردو

لعبة بلياردو 8-Ball بالعربية ضد منافس كمبيوتر (AI موسوم بوضوح) بخمس صعوبات، كود مستقل يشتغل من ملف واحد في المتصفح، من غير أي مكتبات خارجية.

> ملحوظة بصراحة: دي **إعادة بناء ككود مستقل** من نسخة Muse Space الأصلية بنفس الفكرة والمميزات، لأن كود الـSpaces مش بيتصدّر. النسخة الأصلية كان فيها لعب أونلاين بغرف خاصة، والنسخة المستقلة دي **من غير أونلاين أو حسابات**: المنافس دايمًا AI موسوم، والحفظ محلي بـ`localStorage` على جهازك، والرسومات Canvas 2D مرسومة برمجيًا بدل الـ3D الأصلية.

## المميزات

- **ماتش 8-Ball كامل ضد AI** بخمس صعوبات (مبتدئ → أسطورة)، والـAI بيختار الكورة والجيب وبيغلط حسب صعوبته.
- **قوانين أساسية حقيقية:** طاولة مفتوحة لحد أول كورة تقع، بعدها سادة/مخططة، الـ8 آخر كورة، فاول عند السكراتش أو لمس كورة الخصم الأول أو عدم لمس حافة، والبيضا في الإيد بعد الفاول.
- **وضع تدريب حر** ووضع **ضد الوقت** (دقيقتين، وقّع أكبر عدد كور).
- **تصويب بالسحب** مع خط دليل، وتحكم في القوة، و**إنجليش/سبين** (فولو/درو/يمين/شمال) من الدايرة البيضا.
- **اقتصاد عملات:** اكسب ماتشات ومهام واشتري عصيان أقوى (دليل تصويب أطول) وطاولات بأشكال مختلفة.
- **مهام بمكافآت** و**لوحة شرف محلية** بتقارن انتصاراتك بسجلات الـAI.
- فيزياء كور حقيقية (تصادمات، حواف، احتكاك، جيوب)، صوت مولّد بالكود مع كتم، واجهة عربية RTL باللهجة المصرية، موبايل وكمبيوتر.

## التشغيل

افتح `index.html` في أي متصفح، أو انشر الريبو على GitHub Pages / Vercel.

## التقنيات

HTML + CSS + JavaScript + Canvas 2D — ملف واحد مكتمل ذاتيًا، صفر مراجع خارجية.

---

# POOL LEGENDS (English)

Arabic 8-ball pool vs a clearly-labelled AI opponent at five difficulties, in one self-contained HTML file with no external libraries.

> Honest note: this is a **standalone rebuild** of the original Muse Space version (Space code cannot be exported). The original had online private-room play; this standalone edition has **no online multiplayer or accounts** — the opponent is always a labelled AI, progress is saved locally via `localStorage`, and graphics are programmatic Canvas 2D instead of the original 3D.

Features: full 8-ball rules (open table, solids/stripes, 8-ball last, fouls, ball-in-hand), practice and timed modes, drag-aim with guide line, power control, spin/english, coin economy with cue/table shop, missions, and a local leaderboard versus AI records.

Run it by opening `index.html`, or deploy the repo to GitHub Pages / Vercel.

## Author

Kareem Mohamed Fawzy — MIT License.
