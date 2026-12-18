# Source QA — mustadrik-al-wasail (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 494 |
| blocks | 99127 |
| source → extracted chars | 16,481,569 → 16,482,630 (0.0% lost) |
| print page markers | 13960 |
| footnote refs / bodies | 70521 / 70497 |

## Blocking (0)

- none

## Warnings (7)

- duplicate chapter title x30: تعريف مرکز
- duplicate chapter title x3: تتمة كتاب الصلاة
- duplicate chapter title x2: ل
- 5844 paragraph(s) shorter than 12 chars — check for fragments
- 63 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست كتاب الطهارة القسم الأوّل; تعريف مرکز; فهرست كتاب الطهارة- القسم الثاني
- 22 footnote reference(s) with no body (first: ch-059: ['2'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
