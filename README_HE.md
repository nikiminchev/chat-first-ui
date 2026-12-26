# Chat-first UI — v0.1.0

25 בדצמבר 2026 | ערכת מסמכי היסוד | © האיחוד האירופי (2026)

**Chat-first UI** הוא מיזם ממשק המשתמש של [AI-OS](https://github.com/nikiminchev/AI-OS) — מיזם נפרד, המפותח תחת אותה ארכיטקטורה ואותם כללים, אך עצמאי: מפרט פתוח אחד, הטמעות מתחרות (עקרון ARM), לרבות הטמעות ממשק משתמש עצמאיות.

העיקרון המנחה שלו הוא **קודם צ׳אט, לא קודם ממשק**: אם הבינה המלאכותית יכולה לספק זאת בצ׳אט, שום ממשק אחר אינו נחוץ. הממשק העיקרי הוא שיחה; ממשק גרפי נבנה רק למה שהצ׳אט אינו יכול לטפל בו.

שפות: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

חבילה זו היא מועמדת לפרסום, לא הטמעה מאושרת.

## עקרונות

ראו [עקרונות](PRINCIPLES_HE.md). בקצרה:

- **קודם צ׳אט, לא קודם ממשק.** השיחה היא הממשק העיקרי.
- **מסך אחד, משימה אחת.** צורך → תוצאות → בחירה, לא קטלוג של הכול.
- **חשיפה הדרגתית.** הנתיב הפשוט ביותר הוא ברירת המחדל וגלוי; כל השאר נפתח לפי דרישה.
- **שכבות, לא אחידות.** שכבת משתמש, שכבת משלב, שכבת מטמיע.
- **בירוקרטיה של תוספת.** כל תכונה חדשה חייבת להיות ניתנת לגילוי ללא הדרכה.
- **UX הוא הטמעה, לא תקן.** המפרט מגדיר את מה שהמשתמש חייב להיות מסוגל לעשות; ההטמעות מתחרות על המראה.
- **נגישות אוניברסלית.** נישא יחד עם [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — עצמאות ממערכת הפעלה, סביבה גרפית, מכשירים, יכולות חושיות, מיקום ופרוטוקולים.
- **נעילת יישומים.** ניתן לנעול ולפתוח יישומים; הכלל מוספית בהחלט ואינו מבטל שום כלל אחר. כברירת מחדל זה מתרחש בצ׳אט, ועובר דרך שער האימות של AI-OS כמו כל הצעה אחרת.

## מיזמים קשורים

- [AI-OS](https://github.com/nikiminchev/AI-OS) — מערכת ההפעלה בבינה מלאכותית שמיזם זה מספק לה ממשק.
- [UII — יכולת פעולה הדדית של אינטראקציה אוניברסלית](https://github.com/nikiminchev/universal-interaction-interoperability) — מיזם קשור ועצמאי על אינטראקציה אוניברסלית, נגישה, מאובטחת וסובלנית לשגיאות.

## מחברים

מחבר ויוזם המיזם: ניקולאי מרינוב מינצ׳ב.
פותח בסיוע Vibe (Mistral AI, GLM). ראו [AUTHORS.md](AUTHORS.md).

## רישוי וזכויות

תיעוד: CC BY-SA 4.0. מוקדש לאיחוד האירופי — © האיחוד האירופי (2026), בציון מחבר חובה. ראו [LICENSE.md](LICENSE.md).

היסטוריית שינויים: [CHANGELOG.md](CHANGELOG.md).

נעילה (מוספית בהחלט): יישומים; סביבות עבודה — מטרה עיקרית הגנה מפני שינוי (הקפאה ניתנת לאימות בשרשרת ההאש); נעילות נקשרות לחפצים, לא לפיקסלים. ראו העקרונות: [PRINCIPLES_HE.md](PRINCIPLES_HE.md).

**אם לא אני — מי? אם לא היום — מתי?**
