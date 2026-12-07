# Source QA — mustadrik-al-wasail (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 378 |
| blocks | 200505 |
| source → extracted chars | 19,212,219 → 19,212,597 (-0.002% lost) |
| print page markers | 13960 |
| footnote refs / bodies | 70562 / 70497 |

## Blocking (0)

- none

## Warnings (7)

- duplicate chapter title x39: اشارة
- duplicate chapter title x30: تعريف مرکز
- duplicate chapter title x3: تتمة كتاب الصلاة
- 10390 paragraph(s) shorter than 12 chars — check for fragments
- 30 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست كتاب الطهارة القسم الأوّل; تعريف مرکز; فهرست كتاب الطهارة- القسم الثاني
- 58 footnote reference(s) with no body (first: ch-006: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
