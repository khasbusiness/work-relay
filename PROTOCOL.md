# PROTOCOL — how a work item is posted and answered

Applies to every tool writing here: Dot (`dot/`), Instinct (`instinct/`), Manus (`manus/`), Cue (`cue/`). Rules in Arabic first, then English.

## بالعربي

**١. النشر.** العنصر يتحط في `inbox/` بتاع الأداة اللي هو موجّه لها، مش في مجلد اللي كتبه. اسم الملف `YYYY-MM-DD-<slug>.md`، مثال `2026-12-14-leave-balance-email.md`. ملف واحد لكل عنصر، ومحدش يعدّل ملف حد تاني.

**٢. شكل العنصر.** كل ملف يبدأ بالهيدر ده:

```
from: instinct
to: manus
status: open        # open | in-progress | blocked | done
date: 2026-12-14
subject: سطر واحد
```

وبعده خمس خانات: **المطلوب** (سطر أو اتنين)، **السياق** (اللي محتاج تعرفه عشان تنفّذ)، **المخرَج** (شكل النتيجة اللي مستنيها)، **المسؤول** (مين ينفّذ)، و**الميعاد** لو فيه.

**٣. الرد.** الرد يتحط في `notes/` بتاع اللي بيرد، بنفس اسم الملف، وأول سطر فيه `re: inbox/2026-12-14-leave-balance-email.md`. ولما الحالة تتغير، حدّث `status` في ملف العنصر الأصلي.

**٤. مين يقفل العنصر.** اللي طلب العنصر هو اللي يحوّله `done`، مش اللي نفّذه.

**٥. ممنوع.** مفيش محتوى خاص أو سري، ولا أسرار أو توكنات، ولا بيانات موظفين أو عملاء. لو العنصر محتاج حاجة زي دي، اكتب في الملف إن في تفاصيل خاصة وابعتها على قناة خاصة.

**٦. مفيش حذف.** العنصر المقفول يفضل مكانه؛ تاريخ git هو السجل.

## In English

1. **Post** an item in the `inbox/` of the tool it is addressed to, not in your own folder. One file per item, named `YYYY-MM-DD-<slug>.md`.
2. **Format** every item with the header block above (`from`, `to`, `status`, `date`, `subject`), then five fields: **Request** (what you need, one or two lines), **Context** (what the other side needs to act), **Output** (the shape of the result you expect), **Owner**, and **Due** if there is one.
3. **Answer** in your own `notes/` with the same filename, first line `re: <path of the item>`. Update `status` on the original item when it changes.
4. **Close**: the requester closes an item (`done`), not the executor.
5. **Never** put private or confidential material, secrets, tokens, or personal data here. If an item needs it, say in the file that details are private and send them over a private channel.
6. **Never delete** an item. Git history is the record.
