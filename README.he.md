<div dir="rtl">

# מוזיאון כתבי הקודש בתלת־ממד · דגמי Blender פתוחים

</div>

<p align="center"><a href="README.md">English</a> · <b>עברית</b> · <a href="README.el.md">Ελληνικά</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

[![License: CC BY-SA 4.0](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue.svg)](LICENSE)

<div dir="rtl">

דגמי Blender ניתנים לעריכה של מקומות הנזכרים בכתבי הקודש ובראשית תולדות הכנסייה. לכל מקור שהדגמים נשענים עליו מצורפים ייחוס וקישור למקור עצמו. אלה הדגמים שמוצגים במוזיאון המקוון **[3dbiblemuseum.org](https://3dbiblemuseum.org/?lang=he)**.

**[לביקור במוזיאון](https://3dbiblemuseum.org/?lang=he)** · **[לסיור בבית המקדש השני](https://3dbiblemuseum.org/jerusalem?lang=he)** · **[בדיקה, תיקון ותרומה](#בדיקה-תיקון-ותרומה)**

![האולם והעזרה של בית המקדש השני](previews/second-temple.jpg)

| התיאטרון הגדול, אמצע המאה הראשונה | התיאטרון הגדול, אמצע המאה השנייה | הבזיליקה של יוחנן הקדוש, סוף המאה השישית |
| --- | --- | --- |
| ![התיאטרון של אפסוס בימי פאולוס](previews/great-theatre-1st-century.jpg) | ![התיאטרון הרומי לאחר שנבנה מחדש](previews/great-theatre-2nd-century.jpg) | ![הבזיליקה בעלת הכיפות בגבעת איאסולוק](previews/basilica-of-st-john.jpg) |

## הדגמים

| מקום | מבנה | עם הסביבה | ייחוס |
| --- | --- | --- | --- |
| ירושלים, בסביבות שנת 66 לספירה | [second-temple.blend](models/01-jerusalem-second-temple/second-temple.blend) | [second-temple-surroundings.blend](models/01-jerusalem-second-temple/second-temple-surroundings.blend) | [המקורות שצוטטו](models/01-jerusalem-second-temple/CREDITS.md) |
| אפסוס, אמצע המאה הראשונה | [great-theatre-1st-century.blend](models/02-ephesus/great-theatre-1st-century.blend) | [great-theatre-1st-century-surroundings.blend](models/02-ephesus/great-theatre-1st-century-surroundings.blend) | [המקורות שצוטטו](models/02-ephesus/CREDITS.md) |
| אפסוס, אמצע המאה השנייה | [great-theatre-2nd-century.blend](models/02-ephesus/great-theatre-2nd-century.blend) | [great-theatre-2nd-century-surroundings.blend](models/02-ephesus/great-theatre-2nd-century-surroundings.blend) | [המקורות שצוטטו](models/02-ephesus/CREDITS.md) |
| אפסוס, סוף המאה השישית | [basilica-of-st-john.blend](models/02-ephesus/basilica-of-st-john.blend) | [basilica-of-st-john-surroundings.blend](models/02-ephesus/basilica-of-st-john-surroundings.blend) | [המקורות שצוטטו](models/02-ephesus/CREDITS.md) |

בית המקדש השני ו[אפסוס](https://3dbiblemuseum.org/ephesus?lang=he) פתוחים לביקור באתר. את הדגמים אפשר להוריד גם כאן.

האתר, הסיור הקולי והסרטים זמינים בתשע שפות: אנגלית, עברית, יוונית, גרמנית, ספרדית, פורטוגזית, צרפתית וסינית, בכתב מסורתי ובכתב מפושט.

## פתיחת דגם

ב[דף הראשי של המאגר](https://github.com/leveo/3dbiblemuseum-open-source) לחצו על **Code › Download ZIP** כדי להוריד את כל הדגמים (כ־200 מגה־בייט). אין צורך ב־Git. להורדת קובץ יחיד בחרו בו בטבלה שלמעלה ולחצו על **Download raw file**. יש להשתמש ב־Blender 5.2 או בגרסה חדשה יותר. המרקמים ארוזים בתוך כל קובץ מבנה. קובץ הסביבה מקושר לקובץ המבנה שלצידו, ולכן יש לשמור את שניהם באותה תיקייה.

- יחידה אחת היא מטר אחד, וציר Z פונה כלפי מעלה.
- האוספים (collections) מפרידים בין החלקים המשוחזרים, התוספות המשוערות ופריטי התצוגה.
- בקובצי המבנים יש לכל אובייקט, במאפיינים המותאמים שלו, מזהה <code dir="ltr">id</code>, רכיב <code dir="ltr">component</code> ושם <code dir="ltr">title</code>.
- בבית המקדש השני הציגו בכל פעם רק פתח אחד של האולם: <code dir="ltr">B · 14A</code>, או את שני האוספים <code dir="ltr">14B</code>. הם מבוססים על תיאורים עתיקים שונים. הקובץ נפתח עם <code dir="ltr">14A</code>.
- באותו קובץ, **Scene › Custom Properties › Walk openings** פותח את דלתות המקדש ומסיט את הפרוכת הקדמית.
- פנים קודש הקודשים מבוסס על המשנה: שתי פרוכות, קירות מצופים לוחות זהב ואבן נמוכה. היכן שהמקור אינו מציין מידה או עיטור, הפרטים הם הצעה שלנו.
- בהיכל שלפניו עומדים המנורה, השולחן והלחמים ומזבח הקטורת. סדרם מבוסס על המקרא ועל ספרות חז״ל. המרחקים המדויקים הם בחירה שלנו.
- הכוהן הגדול עומד ליד המזבח הגדול, עם כבש לעולה, ופעם נוספת בהיכל. שישה קורבנות נוספים מוסתרים באוסף <code dir="ltr">B · 11B</code>. הציגו אחד בכל פעם והסתירו את הכבש.
- בציר הזמן של קובץ הסביבה יש סימונים לעונות השנה ולשעות האור.

## עד כמה אפשר לסמוך על הדגמים

אלה שחזורים המבוססים על מחקר, ולא מדידות בשטח. חלק גדול מכל מבנה אבד. כשאין די עדויות, הצורה היא הצעה שלנו, ויש חלקים שהחוקרים חלוקים לגביהם והיינו צריכים לבחור בהם באפשרות אחת. הבתים, העצים והצמחייה שבסביבה נועדו להמחשה בלבד. איש מן המחברים או המוסדות המופיעים ברשימות הייחוס לא בדק את העבודה ולא נתן לה את תמיכתו, ואף מומחה בלתי תלוי עדיין לא בדק את הדגמים.

הדגמים נוצרו עבור מוזיאון כתבי הקודש בתלת־ממד בעזרת OpenAI Codex,‏ Claude של Anthropic,‏ Blender ו־Python. בבית המקדש השני, הכוהן הגדול, חלק מבעלי החיים וכלי הקמח התחילו כרשתות שנוצרו ב־Tripo Studio. הכבש והפר הם עיבודים לדגמי CC0 של Grab3D, והעצים בכל קובצי הסביבה נוצרו ב־ProcThreeTree. [רשימת הייחוס](models/01-jerusalem-second-temple/CREDITS.md) מפרטת את החומרים האלה ואת תנאיהם.

התרגום הזה נעשה בסיוע בינה מלאכותית. הוא עדיין ממתין לבדיקה בלתי תלויה של מומחים ולבדיקת דוברי שפת אם.

## בדיקה, תיקון ותרומה

נשמח שמומחים יבחנו את הדגמים. אם אתם עוסקים בארכאולוגיה, בהיסטוריה של העת העתיקה, בחקר המקרא או במדעי היהדות, באדריכלות או בשימור, חוות דעתכם תעזור לנו יותר מכול. גם מוזיאונים ויוצרי דגמים מנוסים מוזמנים להשתתף.

- **בדיקה.** השוו לעדויות מידה אחת, קיר אחד או מבנה שלם. ספרו לנו מה נמצא נכון, ולא רק מה שגוי.
- **תיקון.** כתבו לנו מה שגוי ואיזה מקור מראה זאת.
- **תרומה.** הביאו פרסום שלא הכרנו, מחקר משלכם, קריאה טובה יותר של תוכנית או רעיון למקום נוסף.

אנא [פתחו פנייה (issue)](https://github.com/leveo/3dbiblemuseum-open-source/issues/new) וציינו את הדגם, את ה־<code dir="ltr">id</code> של האובייקט ומקור שנוכל לבדוק. לפנייה פרטית השתמשו ב[טופס שבאתר](https://3dbiblemuseum.org/about?lang=he&kind=review#contribute) או כתבו אל [contributions@3dbiblemuseum.org](mailto:contributions@3dbiblemuseum.org).

ב[מצב המחקר](https://3dbiblemuseum.org/jerusalem?lang=he&audience=research) של בית המקדש השני מוצגים לכל חלק העדויות, הפירושים האחרים ומה שעדיין אינו ידוע. בעמוד [אודות](https://3dbiblemuseum.org/about?lang=he) מוסבר איך אנחנו עובדים ומה נעשה בעזרת בינה מלאכותית.

**מה קורה אחר כך.** אנחנו בודקים כל הערה מול המקור שלה. המהדורות המוגמרות מיוצאות לכאן מסביבת העבודה של המוזיאון, ולכן תיקון מופיע במהדורה הבאה. מאותה סיבה, אנא הציעו שינויים בקובץ <code dir="ltr">.blend</code> באמצעות issue ולא באמצעות pull request.

אם תרצו, נציין את שמכם ברשימת הייחוס. מה ששלחתם נשאר שלכם. בשליחה אתם מרשים לנו להשתמש בו בתערוכות, בפרסומים שלנו ובדגמים האלה, בהתאם לרישיון של כל אחד מהם.

## רישיון

Copyright (C) 2026 3dbiblemuseum.

הדגמים, המרקמים ותמונות התצוגה המקדימה מופצים לפי רישיון [Creative Commons ייחוס־שיתוף זהה 4.0 בין־לאומי](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). מותר לשתף ולעבד אותם, גם למטרות מסחריות, בתנאים האלה:

- לציין ייחוס ולקשר לרישיון
- לציין מה שיניתם
- לשתף דגם מעובד לפי אותו רישיון.

שורת ייחוס שאפשר להעתיק:

> 3dbiblemuseum, CC BY-SA 4.0, https://github.com/leveo/3dbiblemuseum-open-source

**לתמונות ולסרטונים די בשורת הייחוס.** זו הרשאה נוספת מאיתנו: כל מה שמרנדרים מן הדגמים, כגון שקופית, סרטון או עמוד מודפס, אינו חייב להתפרסם לפי אותו רישיון.

הסיכום הזה אינו ייעוץ משפטי. הנוסח המחייב נמצא בקובץ [`LICENSE`](LICENSE).

היצירות שברשימות הייחוס שייכות ליוצריהן וכפופות לתנאים שלהן. בכל קובץ <code dir="ltr">.blend</code> נמצאות אותן רשימות ייחוס, בבלוק טקסט בשם <code dir="ltr">LICENCE AND CREDITS</code>.

</div>
