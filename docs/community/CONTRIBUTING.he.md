<!--
SPDX-License-Identifier: CC-BY-4.0
SPDX-FileCopyrightText: 2026 Carlos Ulisses Flores (Codex Hash Ltda.)
-->

# תרומה למאגר

[English](../../CONTRIBUTING.md) · [Português (Brasil)](CONTRIBUTING.pt-BR.md) · [Español](CONTRIBUTING.es.md) · [Italiano](CONTRIBUTING.it.md) · **עברית**

מאגר זה הוא חבילת המחקר של מאמר שפורסם. התרומה המועילה ביותר היא בדיקה: מספר שאינו תואם, קריאה שהנתונים אינם תומכים בה, מקור שאומר דבר אחר. כל שינוי לאחר הפרסום הופך לתיקון מתוארך ([ADR 0005](../adr/0005-corrections-as-dated-errata-not-rewritten-tags.md)).

## דיווח על טעות במספר או בקריאה

יש לפתוח issue ובו:

- המספר או המשפט, והמקום שבו הוא מופיע (מהדורת המאמר והסעיף, או הקובץ והשורה);
- הקובץ במאגר זה שהפיק אותו (היכן נמצאת כל תוצאה:
  [`docs/reproducibility-and-result-locations.md`](../reproducibility-and-result-locations.md));
- מה ציפית לקבל ואת הפקודה שהרצת.

אם הטעות מאושרת, היא נרשמת ב-[`docs/corrections.md`](../corrections.md) יחד עם מה שהיה שגוי, מדוע זה חשוב, מה לא השתנה והתיקון, והבדיקה שננעלת על המספר מתעדכנת.

בעיות פרטיות אינן issues: ראו [`SECURITY.md`](../../SECURITY.md).

## בדיקת העותק שלך לפני הדיווח

```bash
python3 -I make_provenance.py --verify   # your files are the published files
python3 -I run_all.py --rapido           # integrity, tests and seal (seconds)
python3 -I run_all.py                    # also recomputes the derived results (minutes)
```

מה אפשר להריץ מחדש ומה אי אפשר מפורט ב-[`REPRODUCIBILITY.md`](../../REPRODUCIBILITY.md).

## בקשות משיכה (Pull requests)

מתקבלות בברכה עבור התיעוד, תרגומים של קובצי ה-`README` בידי דוברי שפת אם, וקוד התשתית
(`run_all.py`, `make_provenance.py`, `scripts/`). לפני פתיחת בקשה:

- `ruff check` ו-`ruff format --check` עוברים, ו-`interrogate` נשאר על 100% בקוד התשתית
  (ההגדרות ב-`pyproject.toml`);
- `python3 -m pytest -q` עובר (הבדיקות קוראות רק את הנתונים הנגזרים המופצים). `run_all.py` נעצר בבדיקת השלמות לאחר כל עריכה, בכוונה: החותם נבנה מחדש פעם אחת בכל גרסה בידי המחבר;
- פונקציונליות חדשה (סקריפט, בדיקת אימות, ניתוח) מגיעה עם בדיקה ב-`tests/`, שנוספה באותו pull request;
- הקוד, ההערות ועמודות הנתונים נשארים בפורטוגזית של המחקר
  ([ADR 0006](../adr/0006-code-and-data-in-portuguese-documentation-in-english.md)).

אינם מתקבלים: שינויים בהרשמות המקדימות (הן נעולות באמצעות גיבוב,
[ADR 0003](../adr/0003-pre-registrations-kept-byte-for-byte-and-locked-by-hash.md)), נתונים שמיים מכל סוג, ומיקרו-נתונים רשמיים גולמיים ([ADR 0002](../adr/0002-official-microdata-and-nominal-data-are-not-redistributed.md)).

התרומות מורשות בתנאים המפורטים ב-[`NOTICE`](../../NOTICE): Apache-2.0 לקוד, CC BY 4.0 לנתונים ולטקסט.

ההשתתפות כפופה ל[קוד ההתנהגות](../../CODE_OF_CONDUCT.md).
