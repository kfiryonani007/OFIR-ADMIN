# David Balaish Architecture — מסמך העברה

עודכן: 15/12/2026

> ⚠️ **הרפו הזה ציבורי.** אין לכתוב במסמך הזה — ולא בשום קובץ אחר ברפו —
> ערכי סודות: קוד כניסה, מפתחות, טוקנים. כולם חיים רק ב-`server/.env`,
> שמוחרג ב-`.gitignore` ומועבר ידנית בין מחשבים.

---

## 1. מה זה הפרויקט

אתר תדמית סטטי בעברית (RTL) למשרד אדריכלות "David Balaish Architecture",
עם שרת Node/Express שמגיש אותו ומספק API, ולוח ניהול מותאם אישית מוגן בקוד PIN.
כל הנתונים ב-Supabase (Postgres מאוחסן).

**קהל היעד:** האתר מוגש ללקוח סופי (דוד בלאיש). לוח הניהול נועד לשימוש שלו —
הדגש על פשטות, בלי שייגע בקוד או בשירותים חיצוניים.

---

## 2. תיקיות

| נתיב | תפקיד |
|---|---|
| `…\Desktop\david-website` | **תיקיית העבודה** — כאן עורכים |
| `…\Desktop\David-Site-Final` | עותק נקי למסירה + **זו התיקייה עם ה-git repo** |

במחשב המשרד תחת `C:\Users\Callisto\`, במחשב הבית תחת `C:\Users\user\`.

### ⚠️ כלל עבודה קריטי — שתי התיקיות חייבות להישאר זהות

עורכים ב-`david-website`, מסנכרנים ל-`David-Site-Final`, ורק ממנה עושים
commit/push. לפני כל push:

```bash
diff -rq "<...>/david-website" "<...>/David-Site-Final" -x node_modules -x data -x logs -x .git -x .claude -x .env
```

פלט ריק = זהות.

> 🔴 **מלכודת שנפלנו בה ב-15/12/2026:** אם תיקיית העבודה נוצרה מ-checkout ישן
> יותר מ-`David-Site-Final`, העתקה עיוורת שלה **משחזרת קומיטים שכבר נדחפו**.
> כך בוטל בטעות `43d2ca6`. אחרי כל סנכרון חובה להריץ `git diff --stat` ולוודא
> שכל קובץ ברשימה הוא קובץ שבאמת נגעת בו.

---

## 3. פריסה

| מה | איפה |
|---|---|
| **GitHub** | https://github.com/kfiryonani007/OFIR-ADMIN (branch `main`) — **ציבורי** |
| **Vercel project** | `ofir-admin-vu24` |
| **Vercel project ID** | `prj_pEe7KpXJOIVm8MvE05jRrECCX0sW` |
| **Vercel team ID** | `team_xbRDuB1zWiQPzByHGMwVwdod` (slug: `kfir3`) |
| **כתובת חיה** | https://www.db-arch.co.il |
| **לוח ניהול** | https://www.db-arch.co.il/admin.html |

**הדומיין הוא `db-arch.co.il`** — לא `davidbalaish.co.il` שהופיע בתכנון מוקדם.
`db-arch.co.il` בלי `www` מחזיר 308 ומפנה ל-`www`. הסאב-דומיין
`admin.db-arch.co.il` מוגדר אך **מגיש את עמוד הבית, לא את מסך הניהול** —
להשתמש רק ב-`www.db-arch.co.il/admin.html`.

**Vercel מפרסם אוטומטית** בכל push ל-`main` (~40-60 שניות). ה-CLI לא מותקן.

### משתני סביבה ב-Vercel
4 משתנים (Settings → Environment Variables): `SUPABASE_URL`,
`SUPABASE_SECRET_KEY`, `ADMIN_PIN`, `SESSION_SECRET`.
**שינוי משתנה מחייב Redeploy ידני** (Deployments → ⋯ → Redeploy).

---

## 4. סודות

`server/.env` **לא ב-git** — להעתיק ידנית בין מחשבים, אחרת השרת לא יעלה מקומית.
מכיל 4 מפתחות: `SUPABASE_URL`, `SUPABASE_SECRET_KEY`, `ADMIN_PIN`, `SESSION_SECRET`.
`SESSION_SECRET` חייב להיות זהה בין הסביבות, אחרת קוקי קיים נפסל.

### ⚠️ כלל אבטחה
`SUPABASE_SECRET_KEY` עוקף Row Level Security ונותן גישה לכל הלידים
(שמות, טלפונים, מיילים של לקוחות אמיתיים). לפני כל push:

```bash
git status --porcelain | grep -i "\.env"
```

פלט ריק = בטוח. (נבדק ב-15/12/2026: `.env` מעולם לא נדחף, ואין סוד בהיסטוריה.)

---

## 5. ארכיטקטורה

### Stack
- Node 24 + Express 4 (CommonJS), `server/server.js` — קובץ יחיד
- תלויות: `@supabase/supabase-js`, `express`, `compression`, `dotenv`, `multer`
- Frontend: HTML/CSS/JS סטטי **בלי framework** (אין React/build step)
- `vercel.json` מנתב את **כל** הבקשות ל-`server/server.js`

### `server/server.js` — תבנית קריטית
```js
if (require.main === module) { app.listen(PORT, ...); }   // ריצה מקומית
module.exports = app;                                      // Vercel serverless
```
Vercel מייבא את ה-app ולא מרשה להאזין לפורט. אסור לשבור את זה.

### טבלאות Supabase
`leads`, `analytics_events`, `projects`, `stories`, `settings`, `page_meta`
(סכימה: `supabase/schema.sql`, כבר הורצה)

### Supabase Storage
bucket `project-images` (public) — לתמונות שמעלים דרך לוח הניהול.

### אימות לוח הניהול
קוקי `dba_admin` חתום ב-HMAC-SHA256, HttpOnly, SameSite=Strict, תוקף 12 שעות.
השוואת PIN ב-constant-time. חסימה של 15 דקות אחרי 3 ניסיונות כושלים לפי IP.

### קבצי לוח הניהול
`admin.html` (כניסה) · `admin-dashboard.html` (דשבורד) ·
`assets/admin-login.js` · `assets/admin.js` · `assets/admin.css` ·
`assets/admin-guard.js` (מגן מפני `file://`, ראה §7)

---

## 6. פיצ'רים שנבנו

1. **לוח ניהול מלא** — לידים, פרויקטים, סיפורי הצלחה, אנליטיקה, הגדרות, META
2. **העלאת תמונות** — כיווץ בצד הלקוח (canvas, מקס 2000px, JPEG q0.85)
   → `POST /api/admin/upload` → Supabase Storage → URL ציבורי
3. **פניות מהטופס → WhatsApp** — הטופס פותח WhatsApp עם הודעה מוכנה
   למספר `972503851111`. הפנייה **גם** נשמרת ב-DB.
4. **שדה פיקסלים** — "הגדרות אתר" → "קוד מעקב (פיקסלים)". מזריק HTML גולמי
   לפני `</head>` בכל עמוד ציבורי. דפי admin מוחרגים בכוונה.
5. **סיורים וירטואליים** (15/12/2026) — קישור בתפריט הראשי ובתפריט המובייל
   בכל 21 העמודים הציבוריים, וכפתור בולט בדף הפרויקטים, אל
   `https://tours.davidbalaish1.chatgpt.site/`. פתיחה בלשונית חדשה עם
   `rel="noopener noreferrer"`. **הסיורים מתארחים אצל ספק צד-שלישי שהמשרד
   לא שולט בו** (`chatgpt.site`) — אם הסאב-דומיין יפוג, הקישור יישבר.

---

## 7. לקחים ומלכודות — לקרוא לפני שנוגעים בקוד

### 🔴 עברית ב-curl נשברת
Git Bash/curl ב-Windows הורס UTF-8 והופך עברית ל-`?????` **בתוך ה-DB**.
**לעולם לא** להעביר עברית ב-curl inline לכתיבה ל-DB. במקום — סקריפט Node
עם `fetch()`. הוא הדין לעריכת קבצים: עדיף סקריפט Node על `sed` עם עברית inline.

### 🔴 סקריפטי Node חייבים לרוץ מ-`server/`
`dotenv` ו-`@supabase/supabase-js` מותקנים רק שם. סקריפט זמני יש ליצור
בתוך `server/`, להריץ, ו**למחוק מיד**. עדיף: לכתוב אותו מחוץ לפרויקט
(תיקיית scratch) כדי שלא יסתנכרן ולא ייפול ל-git בכלל.

### 🔴 `admin*.js` / `admin*.css` חייבים `Cache-Control: no-cache`
יש כלל ייעודי ב-`express.static`. אם נשבר — גרסה ישנה בקאש זורקת שגיאה,
מאזין ההתחברות לא נרשם, וכפתור הכניסה "לא עושה כלום" — נראה בדיוק
כמו סיסמה שגויה. **נשבר פעמיים בעבר.**

### 🔴 `file://` — פתיחת `admin.html` בלחיצה כפולה
אין שרת מאחורה, כל קריאות ה-API נכשלות, וזה נראה כמו סיסמה שגויה.
`assets/admin-guard.js` מזהה ומסביר. **הדרך הנכונה: `start-server.bat`.**

### 🔴 formsubmit.co לא עובד מהשרת
Cloudflare חוסם IP של Vercel (403), ונכשל **בשקט** (HTTP 200 עם
`{"success":"false"}` בגוף). כרגע אין שליחת מייל בכלל — הכל דרך WhatsApp.

### 🔴 שגיאות DB נבלעו בלי תיעוד — תוקן ב-15/12/2026
כל ה-handlers החזירו `500 {"error":"query_failed"}` בלי `console.error`,
כך ש-Vercel logs היו **ריקים לגמרי** בזמן שכל ה-API היה מושבת. אובחן רק
דרך `nslookup`. עכשיו כל 16 מסלולי השגיאה מתעדים את שגיאת Supabase האמיתית.
**לא להחזיר שגיאת DB בלי ללוג אותה.**

### 🔴 Supabase בתוכנית חינמית מושהה מעצמו
אחרי חוסר פעילות ממושך Supabase משהה את הפרויקט, **והסאב-דומיין מפסיק
להיפתר ב-DNS** (`NXDOMAIN`). זה בדיוק מה שקרה בין אוגוסט לדצמבר 2026 והפיל
את `/api/projects`, `/api/settings` ו-`/api/stories` יחד. בדיקה מהירה:

```bash
nslookup <project-ref>.supabase.co
```

אם לא נפתר — הפרויקט מושהה או נמחק, וזו לא באג בקוד.

### 🟡 לוגים של Vercel = כלי הדיבוג הכי טוב
יש MCP tool של Vercel. רק אם הקוד באמת כותב ללוג (ראה למעלה).

### 🟡 לנקות נתוני בדיקה
כל בדיקה שיוצרת ליד/פרויקט/תמונה — למחוק מיד, כולל קבצים מה-Storage.
פעם אחת לולאת בדיקה שגויה הציפה את טבלת הלידים ב-~20 שורות ריקות.

### 🟡 שדות חובה בטופס
`name`, `phone`, **`email`**, `consent` — כולם חובה. קל לשכוח את email בבדיקות.

---

## 8. פקודות שימושיות

### הפעלה מקומית
```bash
cd "<...>/david-website/server" && node server.js
```
האתר: http://localhost:5500 · ניהול: http://localhost:5500/admin.html

### עצירת שרת תקוע על 5500
```bash
netstat -ano | grep LISTENING | grep ":5500 " | head -1 | awk '{print $NF}' | xargs -r -I{} taskkill //F //PID {}
```

### בדיקת תחביר לפני push
```bash
node -c "<...>/david-website/server/server.js"
```

### בדיקה שהפריסה עלתה
```bash
curl -s https://www.db-arch.co.il/assets/main.js | grep -c "מחרוזת_ייחודית_מהשינוי"
```

---

## 9. מצב נוכחי (15/12/2026)

🔴 **ה-API מושבת.** פרויקט ה-Supabase לא נפתר ב-DNS — מושהה או נמחק.
`/api/projects`, `/api/settings`, `/api/stories` מחזירים 500.
העמודים הסטטיים עולים תקין (200), אבל רשת הפרויקטים באתר ובלוח הניהול ריקה.
**חייב שחזור מלוח הבקרה של Supabase.** אם הפרויקט נמחק — יש לשחזר מגיבוי
ולהריץ מחדש את `supabase/schema.sql`.

✅ נבנה ומוכן, **טרם נדחף**: סיורים וירטואליים (תפריט, מובייל, כפתור),
תיעוד שגיאות DB.

---

## 10. משימות פתוחות

1. **לשחזר את פרויקט ה-Supabase** — חוסם הכל.
2. **קוד הכניסה לניהול הוא ספרות הטלפון הציבורי של המשרד**, שמופיע בכל עמוד,
   והרפו ציבורי כך ששיטת האימות גלויה. בנוסף, חסימת 3-הניסיונות שמורה
   בזיכרון התהליך — ב-Vercel serverless המופעים קצרי-חיים ומרובים, כך
   שהחסימה כמעט לא אפקטיבית. **להחליף את ה-PIN ולעבור לחסימה מתמידה.**
3. להחליף שאר תמונות הסטוק בצילומים אמיתיים.
4. לעדכן קישורי רשתות חברתיות בפוטר (כרגע גנריים).
5. **עמודים משפטיים הם שלד בלבד — לא ייעוץ משפטי, חובה עורך/ת דין**
   (הצהרת נגישות היא חובה חוקית בישראל).
6. תמונת OG — כרגע SVG, מומלץ PNG/JPG 1200×630.
7. לשקול לסגור או לנתב את `admin.db-arch.co.il` (כרגע מגיש את עמוד הבית).

---

## 11. העדפות עבודה שכדאי לשמר

לאמת בפועל (דפדפן/DB אמיתי) לפני שמכריזים שמשהו עובד · לנקות נתוני בדיקה ·
לשמור על שתי התיקיות מסונכרנות · לא לדחוף סודות ·
לא להסתמך על HTTP 200 בלבד כהוכחה שמשהו עבד.
