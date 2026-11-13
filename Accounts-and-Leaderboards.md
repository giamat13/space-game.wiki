# חשבונות ולוחות תוצאות

> התחברות שומרת את ההתקדמות בענן ומעלה את התוצאות ללוחות התוצאות. אפשר גם למחוק את החשבון ואת כל הנתונים.

| פרט | ערך |
|---|---|
| דרכי התחברות | Google, או אימייל וסיסמה |
| שמירה בענן | מסמך `users/{uid}` ב-Firestore |
| מחיקה | כפתור **מחק חשבון ונתונים** בפרופיל |

## איך זה עובד
- התחברות טוענת את ההתקדמות מהענן למכשיר.
- התקדמות שנצברה לפני ההתחברות מתווספת לחשבון.
- התנתקות מנקה מהמכשיר את ההתקדמות של החשבון ומרעננת את המשחק. ההתקדמות נשארת בענן.
- אם חשבון אחר מתחבר באותו מכשיר, ההתקדמות של החשבון הקודם נמחקת מהמכשיר לפני הסנכרון.

## מה נשמר במכשיר
- קוקיז: `playerCoins`, `ownedUpgrades`, `disabledUpgrades`, `hpLevels`, `unlockedSkins`, `maxLevel`, `keyBindings`, `gameRules`, `deviceMode`, `customSpeedrunGoals`, `leaderboard_*`
- localStorage: `achievements_v1`, `gameHistory`, `gameHistory_v2`, `bossTrophies_v1`, `pendingCloudSaves_v1`, `sr_lb_*`
- `localDataOwner_v1` — מזהה החשבון שההתקדמות במכשיר שייכת לו
- כל הרשימה נמחקת בהתנתקות ואחרי מחיקת החשבון.

## מחיקת חשבון
- פותחים את מסך הפרופיל (הכפתור עם השם בתפריט הראשי) ולוחצים על **מחק חשבון ונתונים**.
- מאשרים, ואז מתחברים מחדש (חלון Google, או הזנת סיסמה).
- המשחק מוחק מהענן: `users`, `userStats`, `moneyLeaderboard`, `leaderboard`, רשומות `scores`, רשומות `speedrun`, רשומות `runs` ו-`speedrunRuns`, `game_sessions`, `gameSessions` ו-`userAnalytics`.
- אחר כך נמחק חשבון Firebase וההתקדמות במכשיר נמחקת.
- אם חלק מהרשומות בענן לא נמחק, המשחק מציג הודעה. החשבון נמחק בכל מקרה.

## מגבלות
- העברות מטבעות (`coinTransfers`) ו-`eduSessions` של מצב חינוכי לא נמחקות במחיקה הזו.
- מחיקת `runs`, `speedrunRuns`, `game_sessions` ו-`gameSessions` דורשת פריסה של הכללים המעודכנים ב-`firestore.ruls.json`.

## קישורים
[Home](Home) · [Speedrun](Speedrun) · [Achievements](Achievements) · [Scoring](Scoring)

---

# Accounts and leaderboards

> Signing in keeps your progress in the cloud and puts your scores on the leaderboards. You can also delete your account and all of its data.

| Item | Value |
|---|---|
| Sign-in | Google, or email and password |
| Cloud save | `users/{uid}` document in Firestore |
| Deletion | **Delete account and data** button in the profile |

## How it works
- Signing in loads your cloud progress onto this device.
- Progress earned before signing in is added to the account.
- Signing out clears the account's progress from this device and reloads the game. Your progress stays in the cloud.
- If another account signs in on the same device, the previous account's progress is cleared from the device before the sync.

## What stays on the device
- Cookies: `playerCoins`, `ownedUpgrades`, `disabledUpgrades`, `hpLevels`, `unlockedSkins`, `maxLevel`, `keyBindings`, `gameRules`, `deviceMode`, `customSpeedrunGoals`, `leaderboard_*`
- localStorage: `achievements_v1`, `gameHistory`, `gameHistory_v2`, `bossTrophies_v1`, `pendingCloudSaves_v1`, `sr_lb_*`
- `localDataOwner_v1` — the account ID that owns the progress on this device
- Everything in this list is cleared on sign-out and after account deletion.

## Deleting the account
- Open the profile screen (the button with your name in the main menu) and press **Delete account and data**.
- Confirm, then sign in again (Google window, or type your password).
- The game deletes these cloud records: `users`, `userStats`, `moneyLeaderboard`, `leaderboard`, `scores` entries, `speedrun` entries, `runs` and `speedrunRuns` records, `game_sessions`, `gameSessions` and `userAnalytics`.
- Then the Firebase account is deleted and the progress on this device is cleared.
- If some cloud records cannot be removed, the game says so. The account is deleted anyway.

## Limits
- Coin transfers (`coinTransfers`) and classroom sessions (`eduSessions`) are not removed by this feature.
- Deleting `runs`, `speedrunRuns`, `game_sessions` and `gameSessions` needs the updated rules in `firestore.ruls.json` to be deployed.

## Links
[Home](Home) · [Speedrun](Speedrun) · [Achievements](Achievements) · [Scoring](Scoring)

---

# الحسابات ولوحات الصدارة

> يحفظ تسجيل الدخول تقدّمك في السحابة ويضع نتائجك في لوحات الصدارة. ويمكنك أيضًا حذف حسابك وكل بياناته.

| البند | القيمة |
|---|---|
| تسجيل الدخول | Google، أو البريد الإلكتروني وكلمة المرور |
| الحفظ السحابي | مستند `users/{uid}` في Firestore |
| الحذف | زر **حذف الحساب والبيانات** في الملف الشخصي |

## كيف تعمل
- يحمّل تسجيل الدخول تقدّمك السحابي إلى هذا الجهاز.
- يُضاف التقدّم الذي حققته قبل تسجيل الدخول إلى الحساب.
- يؤدي تسجيل الخروج إلى مسح تقدّم الحساب من هذا الجهاز وإعادة تحميل اللعبة. يبقى تقدّمك في السحابة.
- إذا سجّل حساب آخر الدخول على الجهاز نفسه، يُمسح تقدّم الحساب السابق من الجهاز قبل المزامنة.

## ما يُحفظ على الجهاز
- ملفات الكوكيز: `playerCoins`, `ownedUpgrades`, `disabledUpgrades`, `hpLevels`, `unlockedSkins`, `maxLevel`, `keyBindings`, `gameRules`, `deviceMode`, `customSpeedrunGoals`, `leaderboard_*`
- localStorage: `achievements_v1`, `gameHistory`, `gameHistory_v2`, `bossTrophies_v1`, `pendingCloudSaves_v1`, `sr_lb_*`
- `localDataOwner_v1` — معرّف الحساب الذي يملك التقدّم على هذا الجهاز
- كل ما في هذه القائمة يُمسح عند تسجيل الخروج وبعد حذف الحساب.

## حذف الحساب
- افتح شاشة الملف الشخصي (الزر الذي يحمل اسمك في القائمة الرئيسية) واضغط **حذف الحساب والبيانات**.
- أكّد، ثم سجّل الدخول مجددًا (نافذة Google، أو اكتب كلمة المرور).
- تحذف اللعبة من السحابة: `users`، و`userStats`، و`moneyLeaderboard`، و`leaderboard`، وسجلات `scores`، وسجلات `speedrun`، وسجلات `runs` و`speedrunRuns`، و`game_sessions`، و`gameSessions`، و`userAnalytics`.
- ثم يُحذف حساب Firebase ويُمسح التقدّم على هذا الجهاز.
- إذا تعذّر حذف بعض السجلات السحابية، تعرض اللعبة رسالة بذلك. يُحذف الحساب في كل الأحوال.

## القيود
- لا تُحذف تحويلات العملات (`coinTransfers`) ولا جلسات الفصل الدراسي (`eduSessions`) بهذه الميزة.
- يتطلب حذف `runs` و`speedrunRuns` و`game_sessions` و`gameSessions` نشر القواعد المحدّثة في `firestore.ruls.json`.

## روابط
[Home](Home) · [Speedrun](Speedrun) · [Achievements](Achievements) · [Scoring](Scoring)

---

# Аккаунты и таблицы рекордов

> Вход сохраняет ваш прогресс в облаке и выводит результаты в таблицы рекордов. Также можно удалить аккаунт и все его данные.

| Параметр | Значение |
|---|---|
| Вход | Google или e-mail и пароль |
| Облачное сохранение | документ `users/{uid}` в Firestore |
| Удаление | кнопка **Удалить аккаунт и данные** в профиле |

## Как это работает
- Вход загружает облачный прогресс на это устройство.
- Прогресс, накопленный до входа, добавляется к аккаунту.
- Выход очищает прогресс аккаунта на этом устройстве и перезагружает игру. Прогресс остаётся в облаке.
- Если на этом же устройстве входит другой аккаунт, прогресс предыдущего аккаунта очищается с устройства до синхронизации.

## Что хранится на устройстве
- Cookie: `playerCoins`, `ownedUpgrades`, `disabledUpgrades`, `hpLevels`, `unlockedSkins`, `maxLevel`, `keyBindings`, `gameRules`, `deviceMode`, `customSpeedrunGoals`, `leaderboard_*`
- localStorage: `achievements_v1`, `gameHistory`, `gameHistory_v2`, `bossTrophies_v1`, `pendingCloudSaves_v1`, `sr_lb_*`
- `localDataOwner_v1` — ID аккаунта, которому принадлежит прогресс на этом устройстве
- Всё перечисленное очищается при выходе и после удаления аккаунта.

## Удаление аккаунта
- Откройте экран профиля (кнопка с вашим именем в главном меню) и нажмите **Удалить аккаунт и данные**.
- Подтвердите и войдите снова (окно Google или ввод пароля).
- Игра удаляет из облака: `users`, `userStats`, `moneyLeaderboard`, `leaderboard`, записи `scores`, записи `speedrun`, записи `runs` и `speedrunRuns`, `game_sessions`, `gameSessions` и `userAnalytics`.
- Затем удаляется аккаунт Firebase и очищается прогресс на этом устройстве.
- Если некоторые облачные записи не удалось стереть, игра сообщит об этом. Аккаунт всё равно удаляется.

## Ограничения
- Переводы монет (`coinTransfers`) и сессии учебного режима (`eduSessions`) этой функцией не удаляются.
- Удаление `runs`, `speedrunRuns`, `game_sessions` и `gameSessions` требует развёртывания обновлённых правил из `firestore.ruls.json`.

## Ссылки
[Home](Home) · [Speedrun](Speedrun) · [Achievements](Achievements) · [Scoring](Scoring)

---

# Comptes et classements

> La connexion sauvegarde votre progression dans le cloud et place vos scores dans les classements. Vous pouvez aussi supprimer votre compte et toutes ses données.

| Élément | Valeur |
|---|---|
| Connexion | Google, ou e-mail et mot de passe |
| Sauvegarde cloud | document `users/{uid}` dans Firestore |
| Suppression | bouton **Supprimer le compte et les données** dans le profil |

## Fonctionnement
- La connexion charge votre progression du cloud sur cet appareil.
- La progression faite avant la connexion est ajoutée au compte.
- La déconnexion efface de cet appareil la progression du compte et recharge le jeu. La progression reste dans le cloud.
- Si un autre compte se connecte sur le même appareil, la progression du compte précédent est effacée de l'appareil avant la synchronisation.

## Ce qui reste sur l'appareil
- Cookies : `playerCoins`, `ownedUpgrades`, `disabledUpgrades`, `hpLevels`, `unlockedSkins`, `maxLevel`, `keyBindings`, `gameRules`, `deviceMode`, `customSpeedrunGoals`, `leaderboard_*`
- localStorage : `achievements_v1`, `gameHistory`, `gameHistory_v2`, `bossTrophies_v1`, `pendingCloudSaves_v1`, `sr_lb_*`
- `localDataOwner_v1` — l'identifiant du compte propriétaire de la progression sur cet appareil
- Tout ce qui précède est effacé à la déconnexion et après la suppression du compte.

## Supprimer le compte
- Ouvrez l'écran du profil (le bouton avec votre nom dans le menu principal) et appuyez sur **Supprimer le compte et les données**.
- Confirmez, puis reconnectez-vous (fenêtre Google, ou saisie du mot de passe).
- Le jeu supprime du cloud : `users`, `userStats`, `moneyLeaderboard`, `leaderboard`, les entrées `scores`, les entrées `speedrun`, les enregistrements `runs` et `speedrunRuns`, `game_sessions`, `gameSessions` et `userAnalytics`.
- Le compte Firebase est ensuite supprimé et la progression de cet appareil est effacée.
- Si certains enregistrements cloud ne peuvent pas être supprimés, le jeu l'indique. Le compte est supprimé malgré tout.

## Limites
- Les transferts de pièces (`coinTransfers`) et les sessions éducatives (`eduSessions`) ne sont pas supprimés par cette fonction.
- Supprimer `runs`, `speedrunRuns`, `game_sessions` et `gameSessions` nécessite le déploiement des règles mises à jour de `firestore.ruls.json`.

## Liens
[Home](Home) · [Speedrun](Speedrun) · [Achievements](Achievements) · [Scoring](Scoring)

---

# Cuentas y clasificaciones

> Iniciar sesión guarda tu progreso en la nube y lleva tus puntuaciones a las clasificaciones. También puedes eliminar tu cuenta y todos sus datos.

| Elemento | Valor |
|---|---|
| Inicio de sesión | Google, o correo y contraseña |
| Guardado en la nube | documento `users/{uid}` en Firestore |
| Eliminación | botón **Eliminar cuenta y datos** en el perfil |

## Cómo funciona
- Iniciar sesión carga tu progreso de la nube en este dispositivo.
- El progreso obtenido antes de iniciar sesión se añade a la cuenta.
- Cerrar sesión borra de este dispositivo el progreso de la cuenta y recarga el juego. El progreso se mantiene en la nube.
- Si otra cuenta inicia sesión en el mismo dispositivo, el progreso de la cuenta anterior se borra del dispositivo antes de sincronizar.

## Qué se guarda en el dispositivo
- Cookies: `playerCoins`, `ownedUpgrades`, `disabledUpgrades`, `hpLevels`, `unlockedSkins`, `maxLevel`, `keyBindings`, `gameRules`, `deviceMode`, `customSpeedrunGoals`, `leaderboard_*`
- localStorage: `achievements_v1`, `gameHistory`, `gameHistory_v2`, `bossTrophies_v1`, `pendingCloudSaves_v1`, `sr_lb_*`
- `localDataOwner_v1`: el ID de la cuenta dueña del progreso en este dispositivo
- Todo lo anterior se borra al cerrar sesión y tras eliminar la cuenta.

## Eliminar la cuenta
- Abre la pantalla de perfil (el botón con tu nombre en el menú principal) y pulsa **Eliminar cuenta y datos**.
- Confirma y vuelve a iniciar sesión (ventana de Google, o escribe tu contraseña).
- El juego elimina de la nube: `users`, `userStats`, `moneyLeaderboard`, `leaderboard`, las entradas de `scores`, las entradas de `speedrun`, los registros `runs` y `speedrunRuns`, `game_sessions`, `gameSessions` y `userAnalytics`.
- Después se elimina la cuenta de Firebase y se borra el progreso de este dispositivo.
- Si algunos registros de la nube no se pueden borrar, el juego lo indica. La cuenta se elimina de todos modos.

## Límites
- Las transferencias de monedas (`coinTransfers`) y las sesiones de clase (`eduSessions`) no se borran con esta función.
- Borrar `runs`, `speedrunRuns`, `game_sessions` y `gameSessions` requiere desplegar las reglas actualizadas de `firestore.ruls.json`.

## Enlaces
[Home](Home) · [Speedrun](Speedrun) · [Achievements](Achievements) · [Scoring](Scoring)
