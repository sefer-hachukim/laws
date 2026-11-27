<div dir="rtl">

![ספר החוקים של מדינת ישראל](https://knesset.live/static/lawbook-cover.png)

החוקים שסטטוסם תקף או טרם נכנס לתוקף, קובץ Markdown לכל חוק בתיקייה `laws/`, והצעות החוק של הכנסת ה־26 כבקשות משיכה (pull requests).
המאגר נבנה אוטומטית. תוכן החוקים והצעות החוק מגיע רק מהרשומות הרשמיות של הכנסת ומספר החוקים הפתוח,
בלי ניסוח, עריכה או סיכום בידי אדם או מודל.

[![המאגר במספרים](https://knesset.live/lawbook/cards/inventory.svg)](https://knesset.live/lawbook/#activity)

## יומן החקיקה

[![רשומת ועדה אחרונה](https://knesset.live/lawbook/cards/recent.svg)](https://knesset.live/lawbook/records/recent)

[![דיון מתוכנן](https://knesset.live/lawbook/cards/upcoming.svg)](https://knesset.live/lawbook/records/upcoming)

[![מצב המאגר](https://knesset.live/lawbook/cards/status.svg)](https://knesset.live/lawbook/#activity)

[![מהצעה לחוק](https://knesset.live/lawbook/cards/flow.svg)](https://knesset.live/lawbook/#journey)

[![חברי הכנסת בהצבעה האחרונה](https://knesset.live/lawbook/cards/vote.svg)](https://knesset.live/lawbook/#votes)

[![ח״כ במוקד](https://knesset.live/lawbook/cards/spot.svg)](https://knesset.live/mk/index.html)

## מה יש כאן

| בכנסת | במאגר |
| ---: | ---: |
| חוק תקף או שטרם נכנס לתוקף | <code dir="ltr">laws/&lt;מספר החוק&gt;-&lt;שם&gt;.md</code>: הנוסח מספר החוקים הפתוח, ובכותרת הקובץ הנתונים הרשמיים והתיקונים |
| יום 0 (2026-11-23) | הקומיט הראשון ב־<code dir="ltr">main</code>: החוקים שסטטוסם תקף או טרם נכנס לתוקף באותו יום |
| הצעת חוק | ענף <code dir="ltr">bill/&lt;מספר ההצעה&gt;</code> ובקשת משיכה; טיוטה עד הקריאה הטרומית (הצעה פרטית) או הקריאה הראשונה |
| יוזמי ההצעה | מחבר הקומיט הוא היוזם הראשון, ושאר היוזמים בשורות <code dir="ltr">Co-authored-by</code> |
| דיון בוועדה | סקירה (review) עם הקישור לרשומת הישיבה ולפרוטוקול |
| הצבעה במליאה | סטטוס על הקומיט: הקריאה, מספר ההצבעה והתוצאה, עם קישור לרשומת ההצבעה |
| קבלה בקריאה שלישית | מיזוג ל־<code dir="ltr">main</code> עם השינוי בנוסח החוק, בתאריך ההצבעה |
| הצעה שנעצרה, מוזגה או הוסבה | הערה עם הסטטוס הרשמי, ובקשת המשיכה נסגרת |
| פרסום ברשומות | תג <code dir="ltr">published/&lt;מספר ההצעה&gt;</code> |

## חשוב לדעת

- זה אינו הנוסח הרשמי. הנוסח המחייב הוא זה שפורסם ברשומות; כל קובץ מקשר לפרסומים.
- בדיקת עדכניות הנוסח היא בדיקת אסמכתאות ותאריכים בלבד; היא אינה מאשרת שהטקסט המשולב כולל את כל התיקונים.
- התיקונים מוחלים על הנוסח אוטומטית מתוך נוסח ה־Word של החוק המתקן. הוראה שלא פוענחה בוודאות אינה מוחלת:
  קובץ ההצעה ב־`bills/` מסמן `manual_apply: needed` ומפרט אותה.
- חברי הכנסת מופיעים כמחברי קומיטים רק כהעתקה של הרשומה הרשמית. הכתובות שלהם הן תחת הדומיין השמור `.invalid`,
  אינן שייכות לאיש ואינן חתומות.
- בקשות המשיכה, הסקירות והסטטוסים נוצרים כשהמאגר מתעדכן, בדרך כלל יום אחרי הרשומה הרשמית; תאריכי הקומיטים
  הם תאריכי הרשומה.

## מקורות ורישיון

- נוסחי החוקים: ספר החוקים הפתוח בוויקיטקסט, https://he.wikisource.org/wiki/ויקיטקסט:ספר_החוקים_הפתוח ,
  ברישיון CC BY-SA 4.0. קובץ שיש לו נוסח מקושר מציין את עמוד המקור ואת גרסתו;
  כשאין התאמה ודאית מוצגים נתוני הכנסת ללא נוסח.
- הנתונים: שירות המידע הפרלמנטרי של הכנסת, https://knesset.gov.il/OdataV4/ParliamentInfo , והמסמכים
  ב־https://fs.knesset.gov.il .
- המאגר כולו ברישיון CC BY-SA 4.0 (`LICENSE`).

## יצירת קשר

אתר הפרויקט: [knesset.live](https://knesset.live) · לפניות ולתיקונים: [corrections@knesset.live](mailto:corrections@knesset.live).

</div>
