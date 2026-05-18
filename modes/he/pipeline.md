# מצב: pipeline — Inbox URL (מוח שני)

<div dir="rtl">

עבד URLs של משרות שמאוחסנים ב-`data/pipeline.md`. המשתמש מוסיף URLs בכל זמן ואז מבצע `/career-ops pipeline` כדי לעבד את כולם.

## תהליך עבודה

1. **קרא** `data/pipeline.md` ← חפש פריטי `- [ ]` בקטע "Pending"
2. **עבור כל URL ממתין**:
   א. חשב את ה-`REPORT_NUM` הסידורי הבא (קרא `reports/`, קח את המספר הגבוה ביותר + 1)
   ב. **חלץ JD** באמצעות Playwright (browser_navigate + browser_snapshot) ← WebFetch ← WebSearch
   ג. אם ה-URL לא נגיש ← סמן כ-`- [!]` עם הערה והמשך
   ד. **בצע auto-pipeline מלא**: הערכה A-F ← דוח .md ← PDF (אם ציון >= 3.0) ← Tracker
   ה. **העבר מ-"Pending" ל-"Processed"**: `- [x] #NNN | URL | Company | Role | Score/5 | PDF ✅/❌`
3. **אם יש 3+ URLs ממתינים**, השק agents במקביל (כלי Agent עם `run_in_background`) למקסום מהירות.
4. **בסוף**, הצג טבלת סיכום:

</div>

```
| # | Company | Role | Score | PDF | Recommended action |
```

<div dir="rtl">

## פורמט של pipeline.md

</div>

```markdown
## Pending
- [ ] https://jobs.example.com/posting/123
- [ ] https://boards.greenhouse.io/company/jobs/456 | Company Inc | Senior PM
- [!] https://private.url/job — Error: login required

## Processed
- [x] #143 | https://jobs.example.com/posting/789 | Acme Corp | AI PM | 4.2/5 | PDF ✅
- [x] #144 | https://boards.greenhouse.io/xyz/jobs/012 | BigCo | SA | 2.1/5 | PDF ❌
```

<div dir="rtl">

## זיהוי JD חכם מ-URL

1. **Playwright (מועדף):** `browser_navigate` + `browser_snapshot`. עובד עם כל ה-SPAs.
2. **WebFetch (גיבוי):** לדפים סטטיים או כאשר Playwright לא זמין.
3. **WebSearch (מוצא אחרון):** חפש בפורטלים משניים שמאנדקסים את ה-JD.

**מקרים מיוחדים:**
- **LinkedIn**: עשוי לדרוש התחברות ← סמן `[!]` ובקש מהמשתמש להדביק את הטקסט
- **PDF**: אם ה-URL מצביע ל-PDF, קרא אותו ישירות עם כלי Read
- **קידומת `local:`**: קרא את הקובץ המקומי. דוגמה: `local:jds/linkedin-pm-ai.md` ← קרא `jds/linkedin-pm-ai.md`

## מספור אוטומטי

1. רשום את כל הקבצים ב-`reports/`
2. חלץ את המספר מהקידומת (למשל, `142-medispend...` ← 142)
3. מספר חדש = מקסימום שנמצא + 1

## סנכרון מקורות

לפני עיבוד כל URL, אמת סנכרון:

</div>

```bash
node cv-sync-check.mjs
```

<div dir="rtl">

אם יש חוסר סנכרון, הזהר את המשתמש לפני שתמשיך.

</div>
