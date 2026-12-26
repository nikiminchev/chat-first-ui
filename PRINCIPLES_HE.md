# עקרונות — Chat-first UI

שפות: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

גרסה 0.2.0 — 25 בדצמבר 2026. מועמדת לפרסום; כל עקרון להלן נושא את מקורו ופתוח להפרכה עצמאית.

## 1. קודם צ׳אט, לא קודם ממשק

אם הבינה המלאכותית יכולה לספק זאת בשיחה, שום ממשק אחר אינו נחוץ. הממשק העיקרי הוא השיחה; ממשק גרפי נבנה רק למה שהשיחה אינה יכולה לטפל בו. מבחן הישרדות: אם בעוד שנה ניתן לתאר את הכניסה הראשית במשפט אחד בשפה טבעית, העקרון שרד.

## 2. מסך אחד, משימה אחת

המשתמש מגיע עם צורך; הממשק משיב בזרימת צורך → תוצאות → בחירה, לא בקטלוג של הכול. לעולם אין להציג אפשרויות „ליתר ביטחון".

## 3. חשיפה הדרגתית

הנתיב הפשוט ביותר הוא ברירת המחדל וגלוי; כל השאר נפתח רק לפי דרישה. פונקציונליות מתקדמת לעולם אינה מתחילה את המסע.

## 4. שכבות, לא אחידות

- שכבת משתמש: בחירה פשוטה.
- שכבת משלב: API ותצורה.
- שכבת מטמיע: מפרט.

## 5. בירוקרטיה של תוספת

תכונה חדשה חייבת לעבור את המבחן „האם המשתמש מגלה אותה בלי הדרכה?" תכונות הדורשות הדרכה אינן נכנסות למסך הראשי.

## 6. UX הוא הטמעה, לא תקן

כמו ARM: המפרט מגדיר את מה שהמשתמש חייב להיות מסוגל לעשות; הטמעות מתחרות מחליטות כיצד זה נראה. התחרות היא הברירה הטבעית ל־UX טוב. היציאה תמיד פתוחה.

## 7. נגישות אוניברסלית (עם UII)

נישא יחד עם [UII](https://github.com/nikiminchev/universal-interaction-interoperability): עצמאות ממערכות הפעלה, סביבות גרפיות, מכשירים, יכולות חושיות, מקום פיזי ופרוטוקולי תקשורת. אוניברסליות כברירת מחדל, ולא על פי הוראה מפורשת.

## 8. נעילת יישומים

ניתן לנעול ולפתוח יישומים. הכלל מוספית בהחלט: אינו מבטל אף כלל אחר של AI-OS או Chat-first UI (שער האימות, מעבר שכבת הערכים, שער היציאה וסמנטיקת fail-closed נותרים בתוקף; יישום נעול אינו יישום פטור).

סמנטיקה:

- נעילה/פתיחה מתבצעת כברירת מחדל בשיחה (עקרון 1); פקד גרפי נבנה רק אם השיחה אינה יכולה לטפל בזה.
- פקודה בשיחה לנעול או לפתוח היא הצעה כמו כל הצעה אחרת ועוברת דרך שער האימות של AI-OS.
- עמימות = פעולה נדחית (fail-closed), כמו בכל מקום ב־AI-OS.

שאלות פתוחות: תנאי פתיחה לפי יישום; אינטראקציה של מצבי נעילה עם שער האימות ועם מצב מוסדר.

## 9. נעילת סביבות עבודה

אם לממשק יש סביבות עבודה (הקשרי משימות מתמשכים), ניתן לנעול סביבות עבודה ספציפיות — בנפרד או כמה יחד. הכלל מוספית בהחלט: אינו מבטל אף כלל אחר של AI-OS או Chat-first UI (שער האימות, מעבר שכבת הערכים, שער היציאה וסמנטיקת fail-closed נותרים בתוקף; סביבה נעולה אינה סביבה פטורה).

סמנטיקה:

- **מטרה עיקרית: הגנה מפני שינוי.** סביבת עבודה נעולה דוחה שינויים; מצבה נשמר כתמונת מצב במחסן החפצים שרשרת־ההאש של AI-OS, כך שנעילה היא הקפאה ניתנת לאימות, לא הבטחה.
- **מטרה משנית: גישה בלעדית.** סביבה נעולה יכולה להתפרש גם כמפעיל אחד בכל פעם; שני הפירושים תקפים, ההגנה מפני שינוי היא העיקרית.
- **ירושה זורמת רק כלפי מטה:** נעילת יישום נועלת את כל סביבות העבודה שבו; נעילת סביבת עבודה אינה נועלת את היישום (סמנטיקה מוצעת כברירת מחדל, ניתנת להפרכה).
- נעילה/פתיחה מתבצעת כברירת מחדל בשיחה (עקרון 1); פקד גרפי נבנה רק אם השיחה אינה יכולה לטפל בזה.
- פקודה בשיחה היא הצעה כמו כל הצעה אחרת ועוברת דרך שער האימות של AI-OS.
- עמימות = פעולה נדחית (fail-closed), כמו בכל מקום ב־AI-OS.
- נעילות נקשרות לחפצים, לא לפיקסלים. אלמנט חזותי הוא תַּצְלִיל, לא חומר: ניתן לנעול רק מה שיש לו זהות ואימות — חפץ במחסן שרשרת־ההאש. „נעל את זה" בשיחה מתורגם על ידי הממשק לחפץ המוצג כרגע מאחוריו; הצורך מכוסה על ידי נעילת סביבת עבודה/חפץ, ואין מוסיפים כלל נפרד לאלמנטים חזותיים (לפי הבירוקרטיה של התוספת). תצורת ממשק שהמשתמש רוצה לשמר נשמרת אף היא כחפץ ונכנסת לאותו מחסן. חיפוי הממשק (כפתורים, לוחות, פריסה) הוא הטמעה, לא תקן (עקרון 6), ואינו לעולם יעד נעילה של המפרט.

שאלות פתוחות: גרעיניות נעילה מתחת לסביבת העבודה; תנאי פתיחה לפי סביבה; אינטראקציה של מצבי נעילה עם שער האימות ועם מצב מוסדר.

## יחסים עם AI-OS

Chat-first UI הוא מיזם נפרד, המפותח תחת אותה ארכיטקטורה ואותם כללים כמו [AI-OS](https://github.com/nikiminchev/AI-OS), אך עצמאי: מפרט פתוח אחד, הטמעות מתחרות, היציאה תמיד פתוחה. שום דבר במסמך זה אינו גובר על שום כלל של AI-OS.
