# 🚀 הוראות העלאה ל-GitHub

## שלב 1: הכנת הקבצים

כל הקבצים שאתה צריך נמצאים בתיקייה `safit-project`.

## שלב 2: יצירת ריפוזיטורי ב-GitHub

1. היכנס ל-GitHub.com
2. לחץ על כפתור ה-"+" בפינה הימנית העליונה
3. בחר "New repository"
4. תן שם לריפוזיטורי: `safit-app`
5. הוסף תיאור: "אפליקציה לבטיחות הולכי רגל בישראל"
6. בחר Public או Private
7. **אל תסמן** "Add a README file" (כבר יש לנו)
8. לחץ "Create repository"

## שלב 3: העלאת הקבצים (דרך Terminal/CMD)

פתח Terminal/CMD בתיקיית הפרויקט והרץ את הפקודות הבאות:

```bash
# אתחול Git
git init

# הוספת כל הקבצים
git add .

# יצירת commit ראשון
git commit -m "Initial commit: Safit - pedestrian safety app"

# קישור לריפוזיטורי ב-GitHub (החלף USERNAME בשם המשתמש שלך)
git remote add origin https://github.com/USERNAME/safit-app.git

# דחיפת הקוד ל-GitHub
git branch -M main
git push -u origin main
```

## שלב 4: התקנת התלויות והרצת הפרויקט

לאחר שהעלית ל-GitHub, כל מי שירצה להריץ את הפרויקט יצטרך:

```bash
# שכפול הפרויקט
git clone https://github.com/USERNAME/safit-app.git

# כניסה לתיקיית הפרויקט
cd safit-app

# התקנת כל התלויות
npm install

# הרצת שרת הפיתוח
npm run dev
```

האתר יהיה זמין בכתובת: http://localhost:5173

## פקודות שימושיות

- `npm run dev` - הרצת שרת פיתוח
- `npm run build` - בניית הפרויקט לפרודקשן
- `npm run preview` - תצוגה מקדימה של הבילד

## פריסה (Deployment)

### Vercel (מומלץ):
1. היכנס ל-vercel.com
2. קשר את חשבון GitHub שלך
3. לחץ "Import Project"
4. בחר את הריפוזיטורי `safit-app`
5. Vercel יזהה אוטומטית את Vite
6. לחץ "Deploy"

### Netlify:
1. היכנס ל-netlify.com
2. גרור את תיקיית `dist` (לאחר `npm run build`)
3. האתר יהיה אונליין תוך כמה שניות

## מבנה הפרויקט

```
safit-project/
├── public/              # קבצים סטטיים
│   └── favicon.svg
├── src/
│   ├── components/      # קומפוננטות
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   └── ReportModal.jsx
│   ├── pages/          # דפי האפליקציה
│   │   ├── HomePage.jsx
│   │   ├── ReportsPage.jsx
│   │   ├── TipsPage.jsx
│   │   └── AboutPage.jsx
│   ├── App.jsx         # קומפוננטה ראשית
│   ├── main.jsx        # נקודת כניסה
│   └── index.css       # סטיילים
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
└── README.md

```

## טיפים

✅ ודא שיש לך Node.js מותקן (גרסה 18+)
✅ השתמש ב-npm או yarn
✅ אם יש בעיות, נסה למחוק את `node_modules` ולהריץ `npm install` שוב

---

**זקוק לעזרה?** פתח issue ב-GitHub או שלח מייל ל-info@safit.co.il

בהצלחה! 🎉
