# CLAUDE.md — Leads CRM (טופס לידים + דאשבורד אדמין)

## מה הפרויקט
מערכת לידים לעסק קטן: טופס יצירת קשר ציבורי באתר, ומאחוריו דאשבורד פנימי שבו בעל העסק מנהל את הלידים ב-pipeline ‏(new → contacted → won/lost) עם הערות. הפרויקט מלמד את הצומת הכי נפוץ בעולם האמיתי: **קצה ציבורי אחד חשוף לספאם + אזור אדמין אחד שחייב להיות סגור**. ‏spec.md הוא מקור האמת — milestone אחד בכל פעם.

## סטאק (לא סוטים בלי לעדכן קובץ זה)
- Next.js (App Router) + TypeScript
- Supabase — DB, Auth (לאדמין בלבד), RLS
- Tailwind CSS; Vitest + Playwright
- דיפלוי: Vercel

## סקילים מחייבים בפרויקט הזה
- `app-security` — הליבה: טופס ציבורי (rate limit, honeypot), הפרדת אדמין, אין דליפת קיום נתונים.
- `backend-api-design` — ולידציה בגבול, pagination, response mapping.
- `database-design` — pipeline כ-status עם CHECK, הערות כטבלה נפרדת, אינדקסים לחיפוש.
- `testing-strategy` — auth trio על כל ה-API של האדמין; טסט שהקצה הציבורי לא מחזיר נתונים.
- `ship-and-deploy` — דיפלוי + ניטור; טופס לידים שנופל בשקט = לקוחות אבודים.

## סדר עבודה מחייב לכל milestone
1. צטט את ה-acceptance criteria מ-spec.md.
2. מידול נתונים → אישור → מיגרציה + RLS.
3. בקאנד → UI → טסטים → פלט מוצג.

## כללי ברזל
- הקצה הציבורי היחיד הוא POST של הטופס. הוא **כותב בלבד** — לעולם לא מחזיר נתוני לידים, לא מאשר אם אימייל כבר קיים.
- כל route אחר: אדמין מאומת בלבד. אנונימי = 401, מודגם בטסט.
- הטופס הציבורי: ולידציית שדות בשרת (אורך, פורמט), honeypot, rate limit לפי IP. CAPTCHA רק אם יש ספאם בפועל.
- מעברי סטטוס חוקיים בלבד (למשל אסור new→won בלי contacted? — להחליט ולתעד ב-spec) ונאכפים בשכבת service.
- לידים לא נמחקים — `archived_at` (soft delete). כל שאילתת רשימה מסננת אותו מבנית (view או scope), לא ידנית.
- אין `SELECT *` שנשלח ללקוח — mapping מפורש; שדות פנימיים לא זולגים.

## פקודות
```bash
npm run dev
supabase start
npm test && npm run test:e2e
npm run build
```

## Definition of Done ל-milestone
- כל acceptance criteria הודגמו; auth trio על כל route אדמין
- הטופס הציבורי נבדק גם כ"תוקף": בלי שדות, שדות ענקיים, הצפה — והתנהג נכון
- מיגרציות בקבצים; RLS פעיל; `npm run build` נקי
- דיווח: מה נבנה, מה נבדק, מה לא כוסה
