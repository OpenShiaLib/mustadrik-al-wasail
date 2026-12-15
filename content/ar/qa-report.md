# Source QA — mustadrik-al-wasail (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 494 |
| blocks | 169890 |
| source → extracted chars | 19,005,937 → 19,211,183 (0.0% lost) |
| print page markers | 13960 |
| footnote refs / bodies | 70558 / 70117 |

## Blocking (0)

- none

## Warnings (8)

- duplicate chapter title x30: تعريف مرکز
- duplicate chapter title x3: تتمة كتاب الصلاة
- duplicate chapter title x2: ل
- 10025 paragraph(s) shorter than 12 chars — check for fragments
- 148 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: فهرست كتاب الطهارة القسم الأوّل; تعريف مرکز; فهرست كتاب الطهارة- القسم الثاني
- 930 footnote reference(s) with no body (first: ch-005: ['3'])
- 577 orphan footnote body(ies) (first: ch-005: ['3'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
