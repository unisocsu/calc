# מחשבון פשוט ב-C

מחשבון שורת פקודה פשוט ל-Windows שנכתב בשפת C.

## מה התוכנית עושה

- קולטת שני מספרים מהמשתמש
- מבצעת פעולה חשבונית בסיסית: חיבור, חיסור, כפל או חילוק
- מציגה את התוצאה במסך

## הרצה

הריפו כולל קובץ הרצה מוכן (`calculator.exe`) שנבנה אוטומטית על ידי GitHub Actions.
אפשר גם לקמפל מהמקור:

```bash
gcc main.c -o calculator.exe
calculator.exe
```

## בנייה אוטומטית

ה-workflow `.github/workflows/build.yml` רץ בכל push ובכל תגית `v*`:

1. מקמפל את `main.c` בעזרת `gcc` על runner של Windows
2. מעלה את `calculator.exe` כ-Artifact
3. בעת יצירת תגית (Release) מצרף את קובץ ההרצה ל-Release

## קבצים

| קובץ | תיאור |
|---|---|
| `main.c` | קוד המקור של המחשבון |
| `calculator.exe` | קובץ הרצה מוכן (נבנה אוטומטית) |
| `.github/workflows/build.yml` | תהליך הבנייה וההפצה |
