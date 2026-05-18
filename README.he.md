# Career-Ops

[English](README.md) | [Español](README.es.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko-KR.md) | [日本語](README.ja.md) | [Русский](README.ru.md) | [简体中文](README.cn.md) | [繁體中文](README.zh-TW.md) | [עברית](README.he.md)

<p align="center">
  <a href="https://x.com/santifer"><img src="docs/hero-banner.jpg" alt="Career-Ops — מערכת חיפוש עבודה מבוססת Multi-Agent" width="800"></a>
</p>

<div dir="rtl">

<p align="center">
  <em>בזבזתי חודשים על חיפוש עבודה בדרך הקשה. אז הנדסתי את המערכת שהייתי רוצה להחזיק.</em><br>
  חברות משתמשות ב-AI כדי לסנן מועמדים. <strong>פשוט נתתי למועמדים AI כדי <em>לבחור</em> חברות.</strong><br>
  <em>עכשיו זה open source.</em>
</p>

</div>

<p align="center">
  <a href="https://career-ops.bizup.dev"><img src="https://img.shields.io/badge/Homepage-career--ops.bizup.dev-000?style=flat&logo=googlechrome&logoColor=white" alt="Homepage"></a>
  <img src="https://img.shields.io/badge/Claude_Code-000?style=flat&logo=anthropic&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/OpenCode-111827?style=flat&logo=terminal&logoColor=white" alt="OpenCode">
  <img src="https://img.shields.io/badge/Gemini_CLI-4285F4?style=flat&logo=google&logoColor=white" alt="Gemini CLI">
  <img src="https://img.shields.io/badge/Codex_(soon)-6B7280?style=flat&logo=openai&logoColor=white" alt="Codex">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white" alt="Playwright">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT">
  <a href="TRADEMARK.md"><img src="https://img.shields.io/badge/Trademark-Policy-blue.svg" alt="Trademark Policy"></a>
  <a href="https://discord.gg/8pRpHETxa4"><img src="https://img.shields.io/badge/Discord-5865F2?style=flat&logo=discord&logoColor=white" alt="Discord"></a>
  <br>
  <img src="https://img.shields.io/badge/EN-blue?style=flat" alt="EN">
  <img src="https://img.shields.io/badge/ES-red?style=flat" alt="ES">
  <img src="https://img.shields.io/badge/DE-grey?style=flat" alt="DE">
  <img src="https://img.shields.io/badge/FR-blue?style=flat" alt="FR">
  <img src="https://img.shields.io/badge/PT--BR-green?style=flat" alt="PT-BR">
  <img src="https://img.shields.io/badge/KO-white?style=flat" alt="KO">
  <img src="https://img.shields.io/badge/JA-red?style=flat" alt="JA">
  <img src="https://img.shields.io/badge/ZH--CN-red?style=flat" alt="ZH-CN">
  <img src="https://img.shields.io/badge/ZH--TW-blue?style=flat" alt="ZH-TW">
  <img src="https://img.shields.io/badge/HE-blue?style=flat" alt="HE">
</p>

---

<p align="center">
  <img src="docs/demo.gif" alt="Career-Ops Demo" width="800">
</p>

<p align="center"><strong>740+ משרות הוערכו · 100+ קורות חיים מותאמים אישית · משרת חלום אחת הושגה</strong></p>

<p align="center"><a href="https://discord.gg/8pRpHETxa4"><img src="https://img.shields.io/badge/הצטרפו_לקהילה-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a></p>

<div dir="rtl">

## מה זה?

Career-Ops הופך כל CLI לקידוד מבוסס-AI למרכז שליטה מלא לחיפוש עבודה. במקום לעקוב אחרי הגשות ידנית בגיליון, אתה מקבל pipeline מבוסס-AI ש:

- **מעריך משרות** עם מערכת ניקוד מובנית A-F (10 ממדים משוקללים)
- **מייצר PDFים מותאמים** -- קורות חיים מותאמי ATS לכל תיאור משרה
- **סורק פורטלים** אוטומטית (Greenhouse, Ashby, Lever, עמודי חברות)
- **מעבד ב-batch** -- מעריך 10+ משרות במקביל עם sub-agents
- **עוקב אחרי הכל** במקור אמת אחד עם בדיקות אמינות

> **חשוב: זה לא כלי spray-and-pray.** Career-ops הוא מסנן -- הוא עוזר לך למצוא את המעטות הזדמנויות ששוות את הזמן שלך מתוך מאות. המערכת ממליצה בחום שלא להגיש למשהו עם ציון מתחת ל-4.0/5. הזמן שלך יקר, וכך גם הזמן של ה-recruiter. תמיד בדוק לפני הגשה.

Career-ops הוא agentic: Claude Code מנווט בעמודי קריירה עם Playwright, מעריך התאמה בעזרת חשיבה על קורות החיים מול תיאור המשרה (לא התאמת keywords), ומתאים את קורות החיים שלך לכל משרה.

> **שים לב: ההערכות הראשונות לא יהיו מצוינות.** המערכת עוד לא מכירה אותך. תזין אותה בהקשר -- קורות החיים שלך, סיפור הקריירה שלך, proof points, העדפות, במה אתה טוב, ממה אתה רוצה להתרחק. ככל שתטפח אותה יותר, כך היא תשתפר. תחשוב על זה כמו onboarding ל-recruiter חדש: בשבוע הראשון הוא צריך ללמוד עליך, ואז הוא הופך לבלתי-מתפשר.

נבנה ע"י מי שהשתמש בה כדי להעריך 740+ משרות, לייצר 100+ קורות חיים מותאמים, ולהשיג תפקיד Head of Applied AI. [קרא את ה-case study המלא](https://santifer.io/career-ops-system).

## פיצ'רים

</div>

| פיצ'ר | תיאור |
|-------|-------|
| **Auto-Pipeline** | הדבק URL, קבל הערכה מלאה + PDF + רישום ב-tracker |
| **הערכה ב-6 בלוקים** | תקציר תפקיד, התאמת CV, אסטרטגיית רמה, מחקר שכר, התאמה אישית, הכנה לראיון (STAR+R) |
| **Interview Story Bank** | אוסף סיפורי STAR+Reflection בין הערכות -- 5-10 סיפורי-אב שעונים על כל שאלה התנהגותית |
| **תסריטי משא ומתן** | מסגרות למשא ומתן על שכר, התמודדות עם הנחה גיאוגרפית, מינוף הצעה מתחרה |
| **יצירת PDF ל-ATS** | קורות חיים מוזרקי keywords עם עיצוב Space Grotesk + DM Sans |
| **Portal Scanner** | 45+ חברות מוגדרות מראש (Anthropic, OpenAI, ElevenLabs, Retool, n8n...) + שאילתות מותאמות ב-Ashby, Greenhouse, Lever, Wellfound |
| **עיבוד Batch** | הערכה במקביל עם workers של `claude -p` |
| **Dashboard TUI** | ממשק טרמינל לסקירה, סינון ומיון של ה-pipeline |
| **Human-in-the-Loop** | AI מעריך וממליץ, אתה מחליט ופועל. המערכת לעולם לא מגישה הגשה -- אתה תמיד הקובע האחרון |
| **Pipeline Integrity** | merge אוטומטי, dedup, נרמול סטטוסים, בדיקות אמינות |

<div dir="rtl">

## התחלה מהירה

</div>

```bash
# 1. שיבוט והתקנה
git clone https://github.com/santifer/career-ops.git
cd career-ops && npm install
npx playwright install chromium   # נדרש ליצירת PDF

# 2. בדיקת התקנה
npm run doctor                     # מאמת את כל הדרישות

# 3. הגדרה
cp config/profile.example.yml config/profile.yml  # ערוך עם הפרטים שלך
cp templates/portals.example.yml portals.yml       # התאם חברות

# 4. הוסף את קורות החיים שלך
# צור cv.md בשורש הפרויקט עם קורות החיים שלך ב-markdown

# 5. התאם אישית עם Claude
claude   # פתח Claude Code בתיקייה זו

# ואז בקש מ-Claude להתאים את המערכת אליך:
# "שנה את הארכיטיפים לתפקידי backend engineering"
# "תרגם את המצבים לעברית"
# "הוסף את 5 החברות האלה ל-portals.yml"
# "עדכן את הפרופיל שלי עם קורות החיים האלה שאני מדביק"

# 6. התחל להשתמש
# הדבק URL של משרה או הרץ /career-ops
```

<div dir="rtl">

> **המערכת מתוכננת להתאמה אישית ע"י Claude עצמו.** מצבים, ארכיטיפים, משקלי ניקוד, תסריטי משא ומתן -- פשוט בקש מ-Claude לשנות אותם. הוא קורא את אותם קבצים שהוא משתמש בהם, אז הוא יודע בדיוק מה לערוך.

ראה [docs/SETUP.md](docs/SETUP.md) למדריך התקנה מלא.

## אינטגרציה עם Gemini CLI

Career-ops תומך ב-[Gemini CLI](https://github.com/google-gemini/gemini-cli) באופן מובנה — באותה דרך שבה הוא תומך ב-Claude Code וב-OpenCode. כל 15 פקודות ה-slash זמינות, באמצעות אותה לוגיקת הערכה של `modes/*.md`.

### אפשרות A — Gemini CLI מובנה (מומלץ)

</div>

```bash
# 1. התקן את Gemini CLI
npm install -g @google/gemini-cli
# או: npx @google/gemini-cli --version

# 2. אימות (חינם — משתמש בחשבון Google שלך)
gemini auth

# 3. הרץ בתיקיית career-ops
cd career-ops
gemini

# 4. השתמש בפקודות slash בדיוק כמו ב-Claude Code
/career-ops "Senior AI Engineer at Anthropic..."
/career-ops-evaluate --file ./jds/openai.txt
/career-ops-scan
/career-ops-pdf
/career-ops-tracker
```

<div dir="rtl">

הקובץ `GEMINI.md` נטען אוטומטית כהקשר. כל 15 הפקודות מוגדרות ב-`.gemini/commands/*.toml`.

### אפשרות B — סקריפט API עצמאי (לא צריך להתקין CLI)

</div>

```bash
# 1. קבל מפתח API חינמי ב-https://aistudio.google.com/apikey
cp .env.example .env
# ערוך את .env → קבע GEMINI_API_KEY=your_key_here

# 2. התקן תלויות
npm install

# 3. הערך תיאור משרה
node gemini-eval.mjs "We are looking for a Senior AI Engineer..."
node gemini-eval.mjs --file ./jds/my-job.txt
npm run gemini:eval -- "JD text here"
```

<div dir="rtl">

> **שכבת חינם:** שתי האפשרויות עובדות ללא חיוב. ה-CLI המובנה משתמש ב-Google OAuth; סקריפט ה-API משתמש ב-`gemini-2.5-flash` (15 RPM, מיליון tokens/יום חינם).

## שימוש

Career-ops הוא פקודת slash אחת עם מצבים מרובים:

</div>

```
/career-ops                → הצג את כל הפקודות הזמינות
/career-ops {paste a JD}   → auto-pipeline מלא (הערכה + PDF + tracker)
/career-ops scan           → סרוק פורטלים למשרות חדשות
/career-ops pdf            → צור CV מותאם ATS
/career-ops batch          → הערך משרות מרובות ב-batch
/career-ops tracker        → צפה בסטטוס הגשות
/career-ops apply          → מלא טופסי הגשה עם AI
/career-ops pipeline       → עבד URLs ממתינים
/career-ops contacto       → הודעת פנייה ב-LinkedIn
/career-ops deep           → מחקר חברה מעמיק
/career-ops training       → הערך קורס/הסמכה
/career-ops project        → הערך פרויקט portfolio
```

<div dir="rtl">

או פשוט הדבק URL או תיאור של משרה ישירות -- career-ops מזהה אוטומטית ומריץ את ה-pipeline המלא.

## איך זה עובד

</div>

```
You paste a job URL or description
        │
        ▼
┌──────────────────┐
│  Archetype       │  Classifies: LLMOps / Agentic / PM / SA / FDE / Transformation
│  Detection       │
└────────┬─────────┘
         │
┌────────▼─────────┐
│  A-F Evaluation  │  Match, gaps, comp research, STAR stories
│  (reads cv.md)   │
└────────┬─────────┘
         │
    ┌────┼────┐
    ▼    ▼    ▼
 Report  PDF  Tracker
  .md   .pdf   .tsv
```

<div dir="rtl">

## פורטלים מוגדרים מראש

ה-scanner מגיע עם **45+ חברות** מוכנות לסריקה ו-**19 שאילתות חיפוש** על פני לוחות משרות גדולים. העתק `templates/portals.example.yml` ל-`portals.yml` והוסף משלך:

**מעבדות AI:** Anthropic, OpenAI, Mistral, Cohere, LangChain, Pinecone
**Voice AI:** ElevenLabs, PolyAI, Parloa, Hume AI, Deepgram, Vapi, Bland AI
**פלטפורמות AI:** Retool, Airtable, Vercel, Temporal, Glean, Arize AI
**מוקדי שירות:** Ada, LivePerson, Sierra, Decagon, Talkdesk, Genesys
**Enterprise:** Salesforce, Twilio, Gong, Dialpad
**LLMOps:** Langfuse, Weights & Biases, Lindy, Cognigy, Speechmatics
**אוטומציה:** n8n, Zapier, Make.com
**אירופי:** Factorial, Attio, Tinybird, Clarity AI, Travelperk

**לוחות משרות שנסרקים:** Ashby, Greenhouse, Lever, Wellfound, Workable, RemoteFront

## Dashboard TUI

ה-dashboard הטרמינלי המובנה מאפשר לך לעיין ב-pipeline שלך באופן ויזואלי:

</div>

```bash
cd dashboard
go build -o career-dashboard .
./career-dashboard --path ..
```

<div dir="rtl">

תכונות: 6 טאבי סינון, 4 מצבי מיון, תצוגה מקובצת/שטוחה, previews ב-lazy-loaded, שינויי סטטוס inline.

## מבנה הפרויקט

</div>

```
career-ops/
├── AGENTS.md                    # הוראות agent קנוניות (כל ה-CLIs)
├── CLAUDE.md                    # wrapper ל-Claude Code (מייבא את AGENTS.md)
├── cv.md                        # קורות החיים שלך (צור)
├── article-digest.md            # ה-proof points שלך (אופציונלי)
├── config/
│   └── profile.example.yml      # תבנית לפרופיל
├── modes/                       # 14 מצבי skill
│   ├── _shared.md               # הקשר משותף (התאם)
│   ├── oferta.md                # הערכה בודדת
│   ├── pdf.md                   # יצירת PDF
│   ├── scan.md                  # portal scanner
│   ├── batch.md                 # עיבוד batch
│   └── ...
├── templates/
│   ├── cv-template.html         # תבנית CV מותאמת ATS
│   ├── portals.example.yml      # תבנית הגדרת scanner
│   └── states.yml               # סטטוסים קנוניים
├── batch/
│   ├── batch-prompt.md          # prompt עצמאי ל-worker
│   └── batch-runner.sh          # סקריפט מנהל
├── dashboard/                   # Go TUI לצפייה ב-pipeline
├── data/                        # נתוני המעקב שלך (gitignored)
├── reports/                     # דוחות הערכה (gitignored)
├── output/                      # PDFים שנוצרו (gitignored)
├── fonts/                       # Space Grotesk + DM Sans
├── docs/                        # התקנה, התאמה אישית, ארכיטקטורה
└── examples/                    # CV לדוגמה, דוח, proof points
```

<div dir="rtl">

## Tech Stack

</div>

![Claude Code](https://img.shields.io/badge/Claude_Code-000?style=flat&logo=anthropic&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Bubble Tea](https://img.shields.io/badge/Bubble_Tea-FF75B5?style=flat&logo=go&logoColor=white)

<div dir="rtl">

- **Agent**: Claude Code עם skills ומצבים מותאמים
- **PDF**: Playwright/Puppeteer + תבנית HTML
- **Scanner**: Playwright + Greenhouse API + WebSearch
- **Dashboard**: Go + Bubble Tea + Lipgloss (ערכת Catppuccin Mocha)
- **נתונים**: טבלאות Markdown + הגדרת YAML + קבצי TSV ל-batch

## גם Open Source

- **[cv-santiago](https://github.com/santifer/cv-santiago)** -- אתר ה-portfolio (santifer.io) עם chatbot AI, dashboard ל-LLMOps, ו-case studies. אם אתה צריך portfolio להציג לצד חיפוש העבודה שלך, fork וקח לעצמך.

## על המחבר

אני סנטיאגו -- Head of Applied AI, מייסד לשעבר (בניתי ומכרתי עסק שעדיין רץ עם השם שלי). בניתי את career-ops כדי לנהל את חיפוש העבודה האישי שלי. זה עבד: השתמשתי בו כדי להשיג את התפקיד הנוכחי שלי.

ה-portfolio שלי ופרויקטי open source נוספים ← [santifer.io](https://santifer.io)

## Star History

</div>

<a href="https://www.star-history.com/?repos=santifer%2Fcareer-ops&type=timeline&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=santifer/career-ops&type=timeline&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=santifer/career-ops&type=timeline&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=santifer/career-ops&type=timeline&legend=top-left" />
 </picture>
</a>

<div dir="rtl">

## הסתייגות

**career-ops הוא כלי מקומי, open-source -- ולא שירות מתארח.** בשימוש בתוכנה זו אתה מאשר:

1. **אתה שולט בנתונים שלך.** קורות החיים, פרטי הקשר והנתונים האישיים שלך נשארים על המכונה שלך ונשלחים ישירות לספק ה-AI שאתה בוחר (Anthropic, OpenAI וכו'). אנחנו לא אוספים, מאחסנים, או ניגשים לאף אחד מהנתונים שלך.
2. **אתה שולט ב-AI.** ה-prompts ברירת המחדל מורים ל-AI לא להגיש הגשות אוטומטית, אבל מודלי AI יכולים להתנהג באופן לא צפוי. אם אתה משנה את ה-prompts או משתמש במודלים אחרים, אתה עושה זאת על אחריותך. **תמיד בדוק תוכן שנוצר ע"י AI לדיוק לפני הגשה.**
3. **אתה עומד בתנאי שימוש של צד שלישי.** עליך להשתמש בכלי זה בהתאם לתנאי השימוש של פורטלי הקריירה שאתה אינטראקציה איתם (Greenhouse, Lever, Workday, LinkedIn וכו'). אל תשתמש בכלי זה כדי לספם מעסיקים או להעמיס על מערכות ATS.
4. **ללא ערבויות.** הערכות הן המלצות, לא אמת. מודלי AI עלולים להזות מיומנויות או ניסיון. המחברים לא אחראים לתוצאות תעסוקה, הגשות שנדחו, הגבלות חשבון או כל השלכה אחרת.

ראה [LEGAL_DISCLAIMER.md](LEGAL_DISCLAIMER.md) לפרטים מלאים. תוכנה זו מסופקת תחת רישיון [MIT License](LICENSE) "כפי שהיא", ללא אחריות מכל סוג.

## תורמים

</div>

<a href="https://github.com/santifer/career-ops/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=santifer/career-ops" />
</a>

<div dir="rtl">

התקבלת לעבודה באמצעות career-ops? [שתף את הסיפור שלך!](https://github.com/santifer/career-ops/issues/new?template=i-got-hired.yml)

## רישיון וסימן מסחרי

הקוד מורשה תחת [MIT](LICENSE). השם והמותג "career-ops" כפופים ל-[מדיניות הסימן המסחרי](TRADEMARK.md) — מתירני לשימוש קהילתי, שמור לשימוש מסחרי ולתמיכה במוצרים.

## בואו נתחבר

</div>

[![Website](https://img.shields.io/badge/santifer.io-000?style=for-the-badge&logo=safari&logoColor=white)](https://santifer.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/santifer)
[![X](https://img.shields.io/badge/X-000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/santifer)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/8pRpHETxa4)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hi@santifer.io)
