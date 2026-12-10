<div dir="rtl">

חוזה ממשק משותף — פרויקט MindArcade
1. שמות קבצים ונתיבים מוסכמים
pages/auth.html — עמוד כניסה והרשמה (שותפה 1)

pages/lobby.html — עמוד יישומים, נתוני משתמש, דירוג/שאר המשתמשים והפעלות (שותפה 2)

pages/game-speed.html — משחק 1: Speed Tap (שותפה 1)

pages/game-logic.html — משחק 2: Logic Code (שותפה 2)

js/storage.js — שכבת localStorage ו־Cookie (שותפה 1, בשימוש של שתיהן)

js/auth.js — לוגיקת כניסה, הרשמה, חסימה ו־Cookie (שותפה 1)

js/lobby.js — לוגיקת עמוד היישומים וטבלאות המשתמשים/המשחקים (שותפה 2)

js/speed-game.js — לוגיקת משחק 1 (שותפה 1)

js/logic-game.js — לוגיקת משחק 2 (שותפה 2)

css/auth.css, css/game-speed.css (שותפה 1) | css/lobby.css, css/game-logic.css (שותפה 2)

2. מפתחות ומבנה נתונים ב־localStorage ו־Cookie
מפתח המשתמשים ב־localStorage: 'mindarcade_users_v1' (מערך של אובייקטי משתמש).

שם ה־Cookie לסשן פעיל: 'mindarcade_session' (מחזיקה את ה־username של המשתמש המחובר עם זמן תפוגה מוגדר).

מבנה אובייקט משתמש (מינימום מוסכם):

username: מחרוזת ייחודית (למשל 'shira_a')

fullName: מחרוזת

email: מחרוזת

password: מחרוזת

failedLoginAttempts: מספר (0 כברירת מחדל)

isLocked: בוליאני (false כברירת מחדל)

loginCount: מספר (0 כברירת מחדל)

lastLoginAt: מחרוזת תאריך/שעה (או null)

totalScore: מספר (0 כברירת מחדל)

activities: מערך של אובייקטים במבנה:{ gameId, gameName, difficulty, score, durationSec, timestamp }

לדוגמה עבור gameId: 'speed-tap' ו־'logic-code' (אפשר לקרוא לזה גם ב־gameName בצורה ברורה).

3. פונקציות גלובליות ב־js/storage.js (ללא import/export של מודולים אם פותחים קבצים ישירות בדפדפן, אלא פונקציות גלובליות שנטענות ב־<script> לפי הסדר)
getUsers() -> מחזירה מערך משתמשים מ־localStorage (או [] אם ריק).

saveUsers(users) -> שומרת את מערך המשתמשים ל־localStorage.

getSessionCookie() -> מחזירה את ה־username הפעיל אם קיימת cookie תקינה, אחרת null.

setSessionCookie(username, maxAgeSeconds) -> יוצרת cookie עם max-age ותאריך תפוגה (expires).

clearSessionCookie() -> מוחקת את ה־cookie.

getCurrentUser() -> מחזירה את אובייקט המשתמש המלא לפי getSessionCookie() (או null אם אין משתמש מחובר).

recordGameActivity(activityData) -> מקבלת { gameId, gameName, difficulty, score, durationSec }, מוצאת את המשתמש המחובר הנוכחי, מוסיפה רשומה ל־activities עם timestamp נוכחי, מעדכנת totalScore (+= score), ושומרת ב־localStorage.

</div>