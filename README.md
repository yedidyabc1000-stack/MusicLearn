# MusicLearn

אפליקציית לימוד תיאוריה מוזיקלית אופליין, המיועדת בראש ובראשונה ל־Qin S1+ (Android 4.4.4 / API 19).

## מצב הפרויקט

שלב 1 כולל שלד Android ב־Java: מסך ראשי, ניווט בין פרקי הקורס והשיעורים, מפת לימוד מקומית ו־SQLite לשמירת התקדמות. התוכן הראשוני נמצא ב־JSON מקומי בתוך האפליקציה.

## הוספת קוד המקור למאגר

יש להעלות את הקובץ `MusicBasics-stage1.zip` (הקובץ המצורף בשיחה) לשורש המאגר. הארכיון מכיל את תיקיית הפרויקט `MusicBasics/`.

לאחר העלאתו, GitHub Actions יפעיל אוטומטית את תהליך הבנייה. אפשר גם להפעיל ידנית דרך Actions → Build installable Android APK → Run workflow.

## בנייה ב־GitHub Actions

ה־workflow משתמש ב־JDK 11, ב־Gradle 7.5.1 וב־Android SDK Platform 33 / Build Tools 33.0.2. הפקודה היא:

```bash
cd MusicBasics
gradle --no-daemon assembleDebug
```

קובץ הפלט:
`MusicBasics/app/build/outputs/apk/debug/app-debug.apk`

ה־APK מסוג debug נחתם אוטומטית במפתח debug של Android Gradle Plugin, ונבדק באמצעות `apksigner`. זהו APK חתום ומוכן להתקנת בדיקה במכשיר; הוא אינו חתימת release קבועה לחנות. לשחרור production נדרש מפתח חתימה פרטי וקבוע, שיש לשמור מחוץ למאגר ולהעביר ל־GitHub Secrets.

## תאימות

- `minSdk 19` – Android 4.4.4 ומעלה.
- `targetSdk 28`.
- אין הרשאת INTERNET; התוכן המקומי אינו דורש חיבור לרשת.
- ממשק מותאם לניווט במקשים פיזיים.

## שלבים שטרם הושלמו

מנוע פסנתר/השמעת צלילים, אימון שמיעה, הרחבת תוכן השיעורים, בדיקות התקנה בפועל על Qin S1+, וחתימת release ייעודית.
