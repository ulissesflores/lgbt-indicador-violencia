<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/banner-he-dark.svg">
  <img src="assets/brand/banner-he-light.svg" width="100%" alt="מה הנתונים הציבוריים מאפשרים לנו לטעון: תמותה ואלימות כלפי אנשים להט״ב+ בברזיל, ביקורת של מקורות ומדדים, 2010–2026">
</picture>

<h3>אותה מידה לשני צדי הוויכוח: מה הנתונים הציבוריים בברזיל מודדים על אלימות כלפי אנשים להט״ב+, ומה הם אינם יכולים למדוד.</h3>

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23873858.svg)](https://doi.org/10.5281/zenodo.23873858)
[![Code: Apache-2.0](https://img.shields.io/badge/code-Apache--2.0-blue.svg)](LICENSE)
[![Data and text: CC BY 4.0](https://img.shields.io/badge/data%20%26%20text-CC%20BY%204.0-lightgrey.svg)](LICENSES/CC-BY-4.0.txt)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue.svg)](pyproject.toml)
[![pytest: 195 passing](https://img.shields.io/badge/pytest-195_passing-brightgreen.svg)](https://github.com/ulissesflores/lgbt-indicador-violencia/actions/workflows/verify.yml)
[![verify](https://github.com/ulissesflores/lgbt-indicador-violencia/actions/workflows/verify.yml/badge.svg)](https://github.com/ulissesflores/lgbt-indicador-violencia/actions/workflows/verify.yml)
[![REUSE compliant](https://img.shields.io/badge/REUSE-compliant-green.svg)](REUSE.toml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/ulissesflores/lgbt-indicador-violencia/badge)](https://scorecard.dev/viewer/?uri=github.com/ulissesflores/lgbt-indicador-violencia)
[![reproducible](https://img.shields.io/badge/reproducible-SHA--256_chain-blueviolet.svg)](output/hash-chain.md)
[![pre-registered](https://img.shields.io/badge/pre--registered-8_components-8250DF.svg)](REPRODUCIBILITY.md#pre-registrations)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ulissesflores/lgbt-indicador-violencia/blob/main/colab/replication.ipynb)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/18538/badge)](https://www.bestpractices.dev/projects/18538)

[English](README.md) · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md) · [Italiano](README.it.md) · **עברית**

</div>

<div dir="rtl">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/findings-he-dark.svg">
  <img src="assets/brand/findings-he-light.svg" width="100%" alt="ארבעה ממצאים. סקר הבריאות הלאומי של 2019: אלימות פיזית ב־12 החודשים האחרונים, 14.70% מהמבוגרים LGB+‎ לעומת 3.82% מההטרוסקסואלים, יחס מתוקן 2.82 (רווח של 95%, 2.16 עד 3.68). רישומי פטירה: הם אינם נותנים שיעור תמותה של אנשים להט״ב+, כי תעודת הפטירה אינה רושמת לא נטייה מינית ולא זהות מגדרית. רשימת Grupo Gay da Bahia, מדגם 2019: מתוך 160 המקרים שנדגמו, ב־106 נמצא המקור המצוטט, 88 תאמו באופן מלא או חלקי; המקורות תמכו ב־74 מקרי מוות אלים, 50 מהם עם קורבן להט״ב+ מזוהה; לא שיעור ולא סך כולל. תלונות במשטרה שסווגו כגזענות בשל הומופוביה או טרנספוביה: 783 ב־2022, 1,633 ב־2023, 2,567 ב־2024 ו־3,481 ב־2025; אותה סדרה מתיישבת עם אלימות יציבה, עולה או יורדת; רישומים, לא היארעות.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/demo/verify-dark.gif">
  <img src="assets/demo/verify-light.gif" width="100%" alt="הקלטת מסוף: make_provenance.py --verify מדפיס את ערך הגיבוב של השרשרת של גרסה v1.3.0; אחר כך run_all.py --rapido מריץ את הבדיקות המהירות ומאמת שוב את החותם">
</picture>
<p align="center"><sub>בדיקת החותם והבדיקות המהירות, ללא רשת. תסריט ב־<a href="https://github.com/charmbracelet/vhs">vhs</a> ב־<a href="assets/demo/">assets/demo/</a>. הוקלט עם החותם של גרסה v1.3.0; ההערות באנגלית והסקריפטים מדפיסים בפורטוגזית.</sub></p>

</div>

> [!IMPORTANT]
> **ממצא.** בסקר הבריאות הלאומי של 2019 דיווחו 14.70% מהמבוגרים הלסביות, ההומואים, הביסקסואלים או בעלי נטייה לא־הטרוסקסואלית
> אחרת (LGB+‎) על אלימות פיזית בשנה הקודמת, לעומת 3.82% מהמבוגרים ההטרוסקסואלים; היחס המתוקנן הוא 2.82. תעודת הפטירה
> הברזילאית אינה רושמת לא נטייה מינית ולא זהות מגדרית, והמקורות הציבוריים שנבדקו לא סיפקו שיעור תמותה לאומי של אנשים
> להט״ב+. רשימת Grupo Gay da Bahia אינה שיעור ואינה סך כולל: המקור שהיא מצטטת תמך במעט פחות משליש ממדגם אקראי, ואי־הצלחה
> לאמת מקרה אינה מוכיחה שהוא מומצא. השוואת שיעורי הרצח אחרי החלפות של מפלגת המושל היא גישושית ומראה צירוף מקרים, לא השפעה
> של הממשלה. המספרים והרווחים מופיעים בתוצאות, בהמשך.

<div dir="rtl">

## המאמר

קוראי עברית יכולים להיעזר במהדורה האנגלית:

| מהדורה | קובץ |
|---|---|
| אנגלית | [`docs/paper/paper-final-en.pdf`](docs/paper/paper-final-en.pdf) · DOI [10.5281/zenodo.24487060](https://doi.org/10.5281/zenodo.24487060) |
| פורטוגזית (ברזיל), מקור | [`docs/paper/paper-final.pdf`](docs/paper/paper-final.pdf) · DOI [10.5281/zenodo.24487045](https://doi.org/10.5281/zenodo.24487045) |

לכל מהדורה DOI משלה, והתוויות באיורים שלה כתובות בשפתה; קוד האיורים ב־`figures/` שומר על התוויות בפורטוגזית של
המחקר. המהדורות בספרדית ובאיטלקית של גרסה v1.2.0 אינן חלק מגרסה זו, והן ישובו, כל אחת עם DOI משלה.

## מה העבודה הזו תורמת

1. **מידה אחת לשני צדי הוויכוח.** עשרים וחמש טענות שמסתובבות בוויכוח הברזילאי, משני הצדדים, נבדקות מול אותם מקורות
   ציבוריים בעזרת אוצר מילים קבוע של פסקי דין, שבו "לא ניתן לבדיקה" הוא תשובה ואילו "שקר" אינו משמש לעולם לטענה על
   מניע או על תמותה. שמונה רכיבים של הניתוח נרשמו מראש, כל אחד עם חותמת הזמן שלו וערך ה־SHA-256 שלו.
2. **ניתוח חוזר של סקר הבריאות הלאומי של 2019.** המיקרו־נתונים שלו, בתכנון הדגימה המורכב:
   מבוגרים LGB+‎ מדווחים על אלימות פיזית פי 3.84 ממבוגרים הטרוסקסואלים ללא תיקון ופי 2.82 לאחר התיקון, והפער נשמר
   בתיקונים נפרדים לפי מצב משפחתי, בן או בת זוג במשק הבית ואופן הראיון.
3. **ביקורת של הספירה של Grupo Gay da Bahia באמצעות מדגם אקראי.** 160 מקרים שנדגמו מהרשימה לשנת 2019. המקור
   שהרשימה מצטטת אותר ב־106 מהם. ב־50, עשרה מהם בהתאמה חלקית, הוא תמך במוות אלים ובקורבן להט״ב+. אי־הצלחה לאמת מקרה
   אינה מוכיחה שהוא מומצא.
4. **מספרים שפורסמו כבדיקות.** המאמת משווה 5,058 ערכים רשומים מהמאמר לקבצים של המאגר הזה, ומדווח לפי קטגוריה על עוד 403 ערכים שהוא אינו
   בודק. ערך גיבוב של שרשרת SHA-256 חותם קוד, בדיקות, נתונים ותוצאות נגזרות. המיקרו־נתונים הרשמיים אינם מופצים מחדש:
   הסקריפטים של PNS, SIM, Sinan ו־TSE בודקים את ה־SHA-256 הצפוי של כל הורדה, וזה של Disque 100 בודק רק את הגודל.

## במבט אחד

| | |
|---|---|
| מה זה | חבילת המחקר של המאמר: נתונים נגזרים, קוד, רישומים מוקדמים, בדיקות והמאמר בשתי מהדורות |
| תקופה | 2010–2026 |
| מקורות | סקר הבריאות הלאומי של 2019 (PNS), רישומי פטירה (SIM), דיווחי בריאות (Sinan), תלונות במשטרה (Anuário של FBSP), קו הפניות Disque 100, רשימת Grupo Gay da Bahia, נתוני בחירות (TSE) |
| נרשם מראש | 8 רכיבים (טבלה B2 במאמר) והניתוח של Disque 100, כל אחד עם חותמת הזמן שלו וערך ה־SHA-256 שלו, ב־[`preregistrations/`](preregistrations/) ולצד הניתוח שהוא מקבע ([רשימה](REPRODUCIBILITY.md#pre-registrations)); הניתוח החוזר של ה־PNS והגרלת 160 המקרים מהרשימה לא נרשמו מראש |
| בדיקת החותם | ספריית הסטנדרט של Python בלבד; שניות |
| חישוב מחדש | Python 3.12+ ו־[`requirements.txt`](requirements.txt); דקות |
| לא מופץ | שמות של קורבנות, קובצי PDF וטקסטים חדשותיים של צדדים שלישיים, מיקרו־נתונים רשמיים גולמיים (פרטיות או רישיון) |

## התקנה, הרצה ובדיקה

<div dir="ltr">

```bash
python3 -m venv .venv && . .venv/bin/activate   # Python 3.12 or newer
python3 -m pip install -r requirements.txt
python3 -I make_provenance.py --verify     # SHA-256 of the sealed files and the chain hash
python3 -I run_all.py --rapido             # integrity, tests and seal (seconds)
python3 -I run_all.py                      # also recomputes the derived results in a separate copy (minutes)
shasum -a 256 -c docs/paper/SHA256SUMS.txt # the paper PDF
```

</div>

הפלט הצפוי של שתי פקודות הבדיקה (הסקריפטים מדפיסים בפורטוגזית של המחקר):

<div dir="ltr">

```text
provenance verified: <chain hash> (<n> arquivos)
...
testes: <n>/<n> passaram (2 pulados)
provenance verified: <chain hash> (<n> arquivos)
```

</div>

ערך הגיבוב של השרשרת בגרסה זו נמצא ב־[`output/hash-chain.md`](output/hash-chain.md). מה ניתן ומה לא ניתן להריץ מחדש,
ומדוע, מפורט ב־[`REPRODUCIBILITY.md`](REPRODUCIBILITY.md).

ללא התקנה מקומית: [`colab/replication.ipynb`](colab/replication.ipynb) ([פתיחה ב־Colab](https://colab.research.google.com/github/ulissesflores/lgbt-indicador-violencia/blob/main/colab/replication.ipynb)) משכפל את המאגר, מאמת את החותם, מריץ את `run_all.py` ומשווה את 5,058 הערכים הרשומים לקבצים שמחזיקים אותם; אפשר גם להוריד מה־IBGE את נתוני המיקרו של PNS 2019 ולהריץ מחדש חמישה סקריפטים שקוראים אותם.

## תוצאות

שמונה מתוך עשרים וחמש הטענות שנבדקו במאמר (טבלה 2 במהדורה האנגלית), בתמצית מתוך ניסוחו. ארבעת המספרים המרכזיים מצוירים בכרטיסים
בראש הדף הזה.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/results-he-dark.svg">
  <img src="assets/brand/results-he-light.svg" width="100%" alt="סקר הבריאות הלאומי של 2019, אלימות שדווחה ב־12 החודשים האחרונים לפי סוג: פיזית 14.70% מהמבוגרים LGB+ לעומת 3.82% מההטרוסקסואלים; מינית 4.86% לעומת 0.68%; פסיכולוגית 40.03% לעומת 16.73%">
</picture>

| הטענה בוויכוח | מה הנתונים מראים | מה הם אינם מראים |
|---|---|---|
| מבוגרים LGB+‎ מדווחים על יותר אלימות פיזית ממבוגרים הטרוסקסואלים | 14.70% לעומת 3.82% ב־12 חודשים, יחס מתוקן 2.82 (רווח של 95%, 2.16 עד 3.68) | את המניע; המאמר מנתח בנפרד את סוג התוקף |
| הם מדווחים גם על יותר אלימות מינית ופסיכולוגית | מינית 4.86% לעומת 0.68%; פסיכולוגית 40.03% לעומת 16.73% | את המניע; אנשים טרנסים אינם מזוהים |
| התלונות במשטרה על הומופוביה וטרנספוביה זינקו, ולכן האלימות זינקה | התלונות עלו מ־783 (2022) ל־3,481 (2025), ואותה סדרה מתיישבת עם אלימות יציבה, עולה או יורדת | שהאלימות נשארה יציבה |
| אנשים להט״ב+ מתים יותר בברזיל | תעודת הפטירה אינה רושמת לא נטייה מינית ולא זהות מגדרית, ולכן רישומי הפטירה אינם נותנים שיעור לאומי | שהם מתים באותו יחס |
| אנשים LGB+‎ מתים יותר מחוץ לברזיל | באנגליה ובוויילס, מי שהצהירו במפקד על עצמם כ־LGB+‎ היו בעלי תמותה כללית גבוהה ב־31% (יחס 1.31) | זה אינו רצח, ואינו חל על ברזיל |
| המספרים של Grupo Gay da Bahia מומצאים | ב־50 מתוך 160 המקרים שנדגמו אקראית מ־2019, המקור המצוטט תמך במוות אלים ובקורבן להט״ב+ (48 בדיווחים חדשותיים; עשרה בהתאמה חלקית) | שהרשימה שלמה |
| ממשלת ימין (או שמאל) משנה את רמות הרצח | לא נמצא קשר בין הזזה של חמש נקודות בציון האידאולוגי של מפלגת המושל לבין הרצח הכללי (רווח של 95%, ‎−12.3%‎ עד ‎+12.4%‎). גישושי: אחרי 67 החלפות של מפלגה ושל ציון אידאולוגי במדינות ובמחוז הפדרלי, שיעור הרצח ביחס לשיעור הארצי השתנה ב־‎−0.7%‎ (חציון), לעומת ‎+4.6%‎ בקבוצת ייחוס שנדגמה מחדש, ללא החלפה כזו; ב־21 ההחלפות שאין בקרבתן החלפה אחרת ושיש להן חלונות מלאים (שלוש שנים לפני; שלוש החל משנת ההחלפה) החציון היה ‎−10.2%‎, לעומת ‎+6.7%‎ באותו סוג של קבוצת ייחוס | שהממשלה חסרת חשיבות |
| ברזיל היא המדינה שהורגת הכי הרבה אנשים להט״ב+ | החיפוש מצא רק השוואות של מקרי מוות מדווחים של אנשים טרנסים, ללא כיסוי משותף בין מדינות; מתוך 49 התבטאויות בפרלמנט עם הטענה הזו או טענה דומה על מקרי מוות של להט״ב+, אחת ציטטה מקור ראשוני לפי כלל הקידוד המילולי | שברזיל הורגת מעט |

היכן נמצאת כל תוצאה במאגר, קובץ אחר קובץ:
[`docs/reproducibility-and-result-locations.md`](docs/reproducibility-and-result-locations.md).

## מה נטען ומה אינו נטען

| נטען | לא נטען |
|---|---|
| מבוגרים LGB+‎ מדווחים על יותר אלימות פיזית, מינית ופסיכולוגית ממבוגרים הטרוסקסואלים (2019) | שהפער הזה מודד אפליה או אורח חיים: הנתונים אינם מפרידים בין השניים |
| המקורות הציבוריים שנבדקו לא סיפקו שיעור תמותה לאומי של אנשים להט״ב+ | שאנשים להט״ב+ נהרגים, או אינם נהרגים, לעתים קרובות יותר מאחרים |
| תלונות במשטרה, פניות לקו הפניות ודיווחים מודדים רישום | שהאלימות נגד אנשים להט״ב+ עלתה או ירדה תחת ממשלה כלשהי |
| ב־21 ההחלפות של מפלגת המושל ושל הציון האידאולוגי שלה שאין בקרבתן החלפה אחרת ושיש להן חלונות מלאים, במדינות ובמחוז הפדרלי, השינוי החציוני בשיעור הרצח ביחס לשיעור הארצי היה ‎−10.2%‎ (8 עלו, 13 ירדו), לעומת ‎+6.7%‎ בקבוצת ייחוס שנדגמה מחדש, ללא החלפה כזו; השוואה גישושית | שההבדל הזה הוא השפעה של הממשלה |
| 50 מתוך 160 המקרים שנדגמו מרשימת 2019 (31.3%) נתמכו על ידי המקור שהרשימה עצמה מצטטת | שהרשימה שלמה, או שהיא מומצאת |

## שלמות

[`output/hash-chain.md`](output/hash-chain.md) מחזיק ערך גיבוב יחיד של שרשרת SHA-256 על הקבצים החתומים: קוד, בדיקות,
נתונים, רישומים מוקדמים ותוצאות נגזרות. כדי להשוות את הקבצים אליו:

<div dir="ltr">

```bash
python3 -I make_provenance.py --verify
shasum -a 256 -c manifest/SHA256SUMS.txt
```

</div>

הפקודה הראשונה דורשת רק את ספריית הסטנדרט; השנייה בודקת את המניפסט, שהראשונה עשויה לדווח שהוא שונה ועדיין לצאת עם 0. ארבע תיקיות נשארות מחוץ לחותם בכוונה, נוסף על שני הקבצים שמחזיקים את תוצאתו: `docs/paper/`, שנבדקת על ידי
[`SHA256SUMS.txt`](docs/paper/SHA256SUMS.txt) משלה; `assets/demo/`, שההקלטה בה מציגה את ערך הגיבוב של השרשרת ונעשית
אחרי החותם; `runs/`, התיעוד של ההרצה החתומה; ו־`timestamps/`, חותמות הזמן של החותם.

שלוש בדיקות משתמשות בכלים או בשירותים מחוץ לפרויקט הזה. לקובצי החותם של ה־commit `e68396f` יש חותמת זמן בביטקוין (OpenTimestamps)
וחותמת זמן של רשות לפי RFC 3161 ([`timestamps/`](timestamps/README.md)). ב־push ל־`main` שעובר את הבדיקות הנדרשות, GitHub Actions חותם
על הצהרת מקור (attestation) של הבנייה עבור קובצי החותם
(`gh attestation verify manifest/SHA256SUMS.txt -R ulissesflores/lgbt-indicador-violencia`). הרישיון של כל קובץ מופיע
בפורמט קריא למכונה ב־[`REUSE.toml`](REUSE.toml) ונבדק על ידי `reuse lint` באותו workflow.

## מה יש במאגר הזה

| תיקייה או קובץ | תוכן |
|---|---|
| `data/` | נתונים נגזרים והקוד שמפיק אותם: ניתוח חוזר של הסקר (`pns/`), שיעורי תמותה (`sim/`), דיווחים על אלימות (`sinan/`), תלונות במשטרה (`anuario/`), קו הפניות Disque 100 (`disque100/`), פאנל המושלים (`painel/`, `presidencia/`, `exposicao/`) |
| `analysis/` | שאר הניתוחים שהמאמר נשען עליהם: ביקורת על רשימת Grupo Gay da Bahia (`ggb-audit/`, `ggb-series/`, `counterpoint/`), עוצמה סטטיסטית ועלות של הסקר (`survey-cost/`), סימולציה של יכולת הזיהוי (`simulation/`), שיח ציבורי (`discourse/`), בדיקות חוסן (`robustness/`), ציוני אידאולוגיה (`ideology/`), ספרות (`literature/`, `full-text/`) |
| `figures/` | קוד ונתונים לכל איור (`make_figures.py`, `fontes/` עם הערכים המוצגים) והאיורים של המאמר (`article/`) |
| `preregistrations/` | רישומים מוקדמים עם חותמות הזמן וערכי ה־SHA-256 שלהם, כפי שהם מצוטטים במאמר |
| `timestamps/` | חותמות זמן עצמאיות של הרישומים המוקדמים ושל החותם (OpenTimestamps ו־RFC 3161), עם הפקודות לבדוק אותן |
| `sources/` | עותקים של מקורות ציבוריים שהסקריפטים משתמשים בהם (`public/`), פנקסי המקורות (`ledgers/`) ורבעוני כתבי העת |
| `manifest/` | מניפסט המקורות (URL, תאריך גישה, וכאשר נשמר קובץ, SHA-256), המלאי הציבורי וסכומי הביקורת של החותם |
| `docs/` | שחזוריות ומיקום כל תוצאה (`reproducibility-and-result-locations.md`), שימוש במודלי שפה (`language-model-use.md`) ותיקונים (`corrections.md`), באנגלית ובפורטוגזית (`.pt-BR.md`); המאמר (`paper/`) |
| `assets/` | האמנות של ה־README הזה, מצוירת בקוד מהנתונים החתומים (`brand/make_brand.py`), סימן המעבדה, והקלטת המסוף עם תסריטי ה־vhs שלה (`demo/`) |
| `tests/` | בדיקות שמשוות מספרים שפורסמו לקבצים שמחזיקים אותם |
| `scripts/` | הורדת המיקרו־נתונים הרשמיים, מריץ השחזור והביקורות |
| `colab/` | מחברת השחזור: החותם, `run_all.py` ובדיקת המספרים, ב־Google Colab וללא התקנה מקומית |
| `run_all.py`, `make_provenance.py`, `output/` | בדיקת שלמות, חישוב מחדש ושרשרת ה־SHA-256 |

המלאי הציבורי (`manifest/INVENTARIO-PUBLICO.md`) מונה 1022 מזהים מתוך 20 פנקסים ו־182 סקריפטים. הקוד, ההערות ועמודות הנתונים שומרים על הפורטוגזית המקורית של המחקר.

## מחבר

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/brand/lab-lockup-dark.png">
  <img src="assets/brand/lab-lockup-light.png" width="300" alt="Codex Hash Research Laboratory">
</picture>

**Carlos Ulisses Flores** — CTO וחוקר ראשי, Codex Hash Research Laboratory; סטודנט לתואר שני בבינה מלאכותית, American Global Tech University.

[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--6034--7765-a6ce39.svg)](https://orcid.org/0000-0002-6034-7765)
[![Website](https://img.shields.io/badge/web-ulissesflores.com-black.svg)](https://ulissesflores.com) ·
[העמוד של מאגר זה](https://ulissesflores.com/he/repositorios/lgbt-indicador-violencia)
[![Lattes](https://img.shields.io/badge/Lattes-6905246706890561-blue.svg)](https://lattes.cnpq.br/6905246706890561)

כיצד נעשה שימוש במודלי שפה, והיכן לא נעשה בהם שימוש, מפורט ב־[`docs/language-model-use.md`](docs/language-model-use.md).

## ציטוט

יש לצטט את ה־DOI שלהלן כדי להפנות למחקר; הוא מפנה תמיד לגרסה העדכנית ביותר. לכל גרסה ולכל מהדורה של המאמר יש גם DOI
משלה ב־Zenodo.

<div dir="ltr">

```bibtex
@dataset{flores_lgbt_indicador_violencia,
  author    = {Flores, Carlos Ulisses},
  title     = {Mortality and violence against LGBT+ people in Brazil: what public data allow us to claim --- an audit of sources and indicators, 2010--2026},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.23873858},
  url       = {https://doi.org/10.5281/zenodo.23873858}
}
```

</div>

הכפתור "Cite this repository" של GitHub קורא את [`CITATION.cff`](CITATION.cff).

## רישיון

קוד: Apache-2.0 ([`LICENSE`](LICENSE), [`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt)). נתונים נגזרים, טקסט
ואיורים: CC BY 4.0 ([`LICENSES/CC-BY-4.0.txt`](LICENSES/CC-BY-4.0.txt)). סימן Codex Hash Research Laboratory
(`assets/brand/lab-lockup-*.png`) אינו מכוסה באף אחד משני הרישיונות. המיקרו־נתונים הרשמיים של IBGE, DATASUS ו־TSE
כפופים לתנאים שלהם ואינם מופצים מחדש. ראו [`NOTICE`](NOTICE). הרישיון של כל קובץ, כולל הנתונים והתעודות של
צד שלישי, מופיע ב־[`REUSE.toml`](REUSE.toml).

## מקורות עוגן

היצירות שמולן נבנתה החבילה הזאת: בעיית המדד שהיא בודקת, המקורות הרשמיים שהיא מבקרת וספירות החברה
האזרחית שהיא קוראת. הרשימה המלאה נמצאת במאמר.

- Campbell, D. T. (1979). Assessing the impact of planned social change. *Evaluation and Program Planning*, 2(1), 67–90. Reprinted in *Journal of MultiDisciplinary Evaluation*, 7(15), 3–43, 2011. https://doi.org/10.56645/jmde.v7i15.297
- Grupo Gay da Bahia. (2020). *Mortes violentas de LGBT+ no Brasil, 2019: Relatório do Grupo Gay da Bahia*. https://grupogaydabahia.com.br/wp-content/uploads/bsk-pdf-manager/2024/02/relatorio-2019.pdf
- Instituto Brasileiro de Geografia e Estatística. (2022). *Pesquisa Nacional de Saúde 2019: Orientação sexual autoidentificada da população adulta*. https://biblioteca.ibge.gov.br/visualizacao/livros/liv101934.pdf
- Instituto de Pesquisa Econômica Aplicada & Fórum Brasileiro de Segurança Pública. (2025). *Atlas da Violência 2025*. https://repositorio.ipea.gov.br/handle/11058/17165
- Fórum Brasileiro de Segurança Pública. (2025). *Anuário Brasileiro de Segurança Pública 2025*. https://forumseguranca.org.br/wp-content/uploads/2025/07/anuario-2025.pdf
- Benevides, B. G. (2026). *Dossiê: Assassinatos e violências contra travestis e transexuais brasileiras em 2025*. Associação Nacional de Travestis e Transexuais. https://antrabrasil.org/wp-content/uploads/2026/01/dossie-antra-2026.pdf

---

מהדורות קודמות ותיקונים: [`docs/corrections.md`](docs/corrections.md).

</div>
