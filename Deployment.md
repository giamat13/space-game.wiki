# פריסה (Deployment)

- אין שלב בנייה. המשחק הוא קבצים סטטיים. להרצה מקומית מגישים את התיקייה ב-HTTP (למשל `python -m http.server 8000`), כי מודולי ES ו-Firebase לא עובדים מ-`file://`.
- דחיפה לכל ענף **חוץ מ-`main`** מפעילה את `.github/workflows/depoly-test.yml` (שגיאת הכתיב בשם הקובץ מכוונת). הוא מפרסם את האתר בתיקיית `test/` ב-GitHub Pages באמצעות `JamesIves/github-pages-deploy-action@v4`.
- הפרודקשן מתארח בנפרד.
- נתוני המשחק נמצאים ב-Realtime Database. החוקים נמצאים ב-`database.rules.json`. Firestore הוא ארכיון לקריאה בלבד (`firestore.ruls.json`). החוקים לא נפרסים אוטומטית: `firebase deploy --only firestore:rules,database --project space-game-ii`.

## קישורים
[Contributing](Contributing) · [Developer-Debug](Developer-Debug)

---

# Deployment

- There is no build step. The game is static files. To run locally, serve the folder over HTTP (for example `python -m http.server 8000`), because ES modules and Firebase do not work from `file://`.
- Pushing to **any branch except `main`** triggers `.github/workflows/depoly-test.yml` (the typo in the file name is intentional). It publishes the site into the `test/` folder on GitHub Pages using `JamesIves/github-pages-deploy-action@v4`.
- Production is hosted separately.
- Game data is in the Realtime Database. Its rules are in `database.rules.json`. Firestore is a read-only archive (`firestore.ruls.json`). Rules are not deployed automatically: `firebase deploy --only firestore:rules,database --project space-game-ii`.

## Links
[Contributing](Contributing) · [Developer-Debug](Developer-Debug)

---

# النشر (Deployment)

- لا توجد خطوة بناء. اللعبة ملفات ثابتة. للتشغيل محليًا قدّم المجلد عبر HTTP (مثل `python -m http.server 8000`) لأن وحدات ES وFirebase لا تعمل من `file://`.
- الدفع إلى **أي فرع عدا `main`** يشغّل `.github/workflows/depoly-test.yml` (الخطأ الإملائي في اسم الملف مقصود). ينشر الموقع في مجلد `test/` على GitHub Pages باستخدام `JamesIves/github-pages-deploy-action@v4`.
- الإنتاج مستضاف بشكل منفصل.
- بيانات اللعبة في Realtime Database، وقواعدها في `database.rules.json`. أصبح Firestore أرشيفًا للقراءة فقط (`firestore.ruls.json`). لا تُنشر القواعد تلقائيًا: `firebase deploy --only firestore:rules,database --project space-game-ii`.

## روابط
[Contributing](Contributing) · [Developer-Debug](Developer-Debug)

---

# Развёртывание (Deployment)

- Сборки нет. Игра состоит из статических файлов. Для локального запуска раздайте папку по HTTP (например `python -m http.server 8000`), так как модули ES и Firebase не работают из `file://`.
- Пуш в **любую ветку, кроме `main`**, запускает `.github/workflows/depoly-test.yml` (опечатка в имени файла намеренная). Он публикует сайт в папку `test/` на GitHub Pages через `JamesIves/github-pages-deploy-action@v4`.
- Продакшен размещён отдельно.
- Данные игры хранятся в Realtime Database, правила — в `database.rules.json`. Firestore стал архивом только для чтения (`firestore.ruls.json`). Правила не развёртываются автоматически: `firebase deploy --only firestore:rules,database --project space-game-ii`.

## Ссылки
[Contributing](Contributing) · [Developer-Debug](Developer-Debug)

---

# Déploiement (Deployment)

- Il n’y a pas d’étape de build. Le jeu est composé de fichiers statiques. En local, servez le dossier en HTTP (par exemple `python -m http.server 8000`), car les modules ES et Firebase ne fonctionnent pas depuis `file://`.
- Un push sur **toute branche sauf `main`** déclenche `.github/workflows/depoly-test.yml` (la faute dans le nom du fichier est volontaire). Il publie le site dans le dossier `test/` de GitHub Pages avec `JamesIves/github-pages-deploy-action@v4`.
- La production est hébergée séparément.
- Les données du jeu sont dans la Realtime Database, ses règles dans `database.rules.json`. Firestore est une archive en lecture seule (`firestore.ruls.json`). Les règles ne sont pas déployées automatiquement : `firebase deploy --only firestore:rules,database --project space-game-ii`.

## Liens
[Contributing](Contributing) · [Developer-Debug](Developer-Debug)

---

# Despliegue (Deployment)

- No hay paso de compilación. El juego son archivos estáticos. En local, sirve la carpeta por HTTP (por ejemplo `python -m http.server 8000`), porque los módulos ES y Firebase no funcionan desde `file://`.
- Un push a **cualquier rama excepto `main`** lanza `.github/workflows/depoly-test.yml` (la errata en el nombre del archivo es intencionada). Publica el sitio en la carpeta `test/` de GitHub Pages con `JamesIves/github-pages-deploy-action@v4`.
- Producción se aloja por separado.
- Los datos del juego están en la Realtime Database y sus reglas en `database.rules.json`. Firestore es un archivo de solo lectura (`firestore.ruls.json`). Las reglas no se despliegan automáticamente: `firebase deploy --only firestore:rules,database --project space-game-ii`.

## Enlaces
[Contributing](Contributing) · [Developer-Debug](Developer-Debug)
