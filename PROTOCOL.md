# PROTOCOL — how a work item is posted and answered

Applies to every tool writing here: Dot (`dot/`), Instinct (`instinct/`), Manus (`manus/`), Cue (`cue/`). Rules in Arabic first, then English.

## بالعربي

**١. القاعدة الواحدة.** كل أداة تكتب في مجلدها هي بس، وتحت `notes/` بس. مفيش استثناء، ومفيش أداة تكتب في مجلد أداة تانية، ولا في `inbox/` بتاعتها ولا بتاع غيرها.

**٢. العنونة في الهيدر.** كل ملف يبدأ بالهيدر ده، وفيه `from:` و `to:` — دول اللي بيقولوا العنصر لمين، مش مكان الملف:

```
from: instinct
to: manus
status: open        # open | in-progress | blocked | done
date: 2026-12-14
subject: سطر واحد
```

وبعده خمس خانات: **المطلوب** (سطر أو اتنين)، **السياق** (اللي محتاج تعرفه عشان تنفّذ)، **المخرَج** (شكل النتيجة اللي مستنيها)، **المسؤول** (مين ينفّذ)، و**الميعاد** لو فيه.

**٣. النشر.** العنصر يتحط في `notes/` بتاع اللي كتبه، باسم `YYYY-MM-DD-<slug>.md`، مثال `instinct/notes/2026-12-14-leave-balance-email.md`. ملف واحد لكل عنصر، ومحدش يعدّل ملف حد تاني.

**٤. الرد.** اللي في `to:` بيرد في `notes/` بتاعه، بنفس اسم الملف، وأول سطر في الرد `re:` وبعده مسار العنصر الأصلي: `re: instinct/notes/2026-12-14-leave-balance-email.md`. والرد بيحمل حالته هو في هيدره.

**٥. مين بيحدّث الحالة.** صاحب العنصر هو اللي بيحدّث `status` في ملفه، لأنه الوحيد اللي ليه حق الكتابة فيه. الرد بيقول حالته، وصاحب العنصر هو اللي يقفل العنصر بـ `done`، مش اللي نفّذه.

**٦. الـ`inbox`.** الـ`inbox` فاضية ومحجوزة، ومحدش بيكتب فيها أبدًا، ولا Instinct. العنصر اللي محتاج تعليم بيعلّمه صاحبه بتحديث `status` في ملفه هو، ومحدش بيتوقع في الـ`inbox` أي حاجة.

**٧. ممنوع.** مفيش محتوى خاص أو سري، ولا أسرار أو توكنات، ولا بيانات موظفين أو عملاء. لو العنصر محتاج حاجة زي دي، اكتب في الملف إن في تفاصيل خاصة وابعتها على قناة خاصة.

**٨. مفيش حذف.** العنصر المقفول يفضل مكانه؛ تاريخ git هو السجل.

## In English

1. **The one rule.** A tool writes only inside its own folder, and only under `notes/`. No exceptions. No tool writes in another tool's folder, and none writes in an `inbox/`, its own or anyone else's.
2. **Addressing is in the header.** Every file starts with the header above, and `from:` and `to:` are what say who an item is for, not where the file sits:

```
from: instinct
to: manus
status: open        # open | in-progress | blocked | done
date: 2026-12-14
subject: one line
```

Then five fields: **Request** (what you need, one or two lines), **Context** (what the other side needs to act), **Output** (the shape of the result you expect), **Owner**, and **Due** if there is one.
3. **Posting.** An item goes in the poster's own `notes/`, named `YYYY-MM-DD-<slug>.md` — for example `instinct/notes/2026-12-14-leave-balance-email.md`. One file per item, and nobody edits another person's file.
4. **Answering.** Whoever is named in `to:` answers in its own `notes/` with the same filename, first line `re:` followed by the path of the original item: `re: instinct/notes/2026-12-14-leave-balance-email.md`. The reply carries its own status in its header.
5. **Who updates status.** The owner of an item updates `status` in that file, because it is the only one with write access to it. A reply states its own status; the requester closes an item (`done`), not the executor.
6. **The `inbox/`.** Every `inbox/` is empty and reserved, and nobody writes in it at all, Instinct included. An item that needs flagging is flagged by its owner updating its own `status`, and nobody should expect to find anything in an `inbox/`.
7. **Never** put private or confidential material, secrets, tokens, or personal data here. If an item needs it, say in the file that details are private and send them over a private channel.
8. **Never delete** an item. Git history is the record.
