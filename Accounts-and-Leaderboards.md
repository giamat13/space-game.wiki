# חשבונות ולוחות תוצאות

> התחברות שומרת את ההתקדמות בענן ומעלה את התוצאות ללוחות התוצאות. כל שמירה נכנסת קודם לתור במכשיר, כך ששום דבר לא הולך לאיבוד גם בלי אינטרנט.

| פרט | ערך |
|---|---|
| דרכי התחברות | Google, או אימייל וסיסמה |
| שמירה בענן | Firebase Realtime Database, נתיב `users/{uid}` |
| תור שמירות | `cloudOutbox_v2` ב-localStorage, ניסיון חוזר כל 2 דקות |
| מטמון לוח תוצאות | 60 שניות |
| שם משתמש | ייחודי, `names/{name}` |
| מחיקה | כפתור **מחק חשבון ונתונים** בפרופיל |

## איך זה עובד
- התחברות טוענת את ההתקדמות מהענן למכשיר, בקריאה אחת.
- התקדמות שנצברה לפני ההתחברות מתווספת לחשבון.
- בכל כניסה למשחק עם חשבון נסרקים השיאים האישיים במכשיר (טבלאות השיאים המקומיות והיסטוריית המשחקים). אם שיא אישי טוב מהרשומה של החשבון בלוח התוצאות (כללי או של החללית), הוא מתווסף ללוח. הוא לא נכנס ל-`runs` ולא נספר כמשחק.
- התנתקות מנקה מהמכשיר את ההתקדמות של החשבון ומרעננת את המשחק. ההתקדמות נשארת בענן.
- אם חשבון אחר מתחבר באותו מכשיר, ההתקדמות של החשבון הקודם נמחקת מהמכשיר לפני הסנכרון.

## שמירה בלי אינטרנט
- כל שמירה (תוצאה, מטבעות, חנות, הישגים, הגדרות) נכנסת לתור `cloudOutbox_v2` ונשלחת בבקשה אחת.
- שינויים שנוספו לשמירה בזמן שהיא כבר נשלחת (למשל ספינה שנפתחת מיד אחרי פרס בוס) לא נמחקים מהתור: הם נשארים ונשלחים בשליחה הבאה.
- אם אין חיבור או שהשרת מסרב, השמירה נשארת בתור. היא נשלחת שוב כשהחיבור חוזר, כל 2 דקות, וכשחוזרים ללשונית.
- התור נשאר גם אחרי התנתקות, ונשלח בהתחברות הבאה של אותו חשבון.

## שיא עולם
- תוצאה שעוקפת את השיא הכללי (`top/overall`) או את השיא של החללית (`top/{skin}`) מציגה אנימציית **שיא עולם**: קרניים, קונפטי, החללית, הרמה והניקוד, ושם מי שהשיא שלו נשבר.
- סוגרים בלחיצה, במקש, או אחרי 7 שניות.
- הסדר: רמה קודם, אחר כך ניקוד.

## שם משתמש ייחודי
- לכל שם יכול להיות רק חשבון אחד (בלי הבדל בין אותיות גדולות לקטנות).
- שם תפוס מציג הודעה ולא נשמר. בהרשמה עם אימייל השם נבדק לפני יצירת החשבון.
- בהעברה מהמערכת הישנה, החשבון שהשתמש בשם ראשון שמר אותו.

## העברת מטבעות
- אפשר לכתוב **שם משתמש** או **אימייל** של החבר.
- המטבעות מחכים בענן ונכנסים לחשבון של החבר בהתחברות הבאה שלו.

## Replay
- כל משחק מוקלט (תמונה כל 200 מילישניות). אחרי 1800 תמונות נמחקת כל תמונה שנייה והמרווח מוכפל, כך שגם משחק ארוך נשמר עד הסוף.
- כל Replay נשמר בנפרד ב-IndexedDB (מסד `spaceGameReplays`, מפתח `gameReplay_v1_<זמן>`), עד 3MB. נשמרים ה-Replays החדשים ביותר עד 60MB בסך הכול. Replays ישנים מ-localStorage עוברים לשם לבד.
- טבלאות השיאים המקומיות (`leaderboard_*`) נשמרות ב-localStorage ולא בקוקיז, כי קוקי מוגבל ל-4KB והטבלאות נמחקו כשגדלו.

## מה נשמר במכשיר
- קוקיז: `playerCoins`, `ownedUpgrades`, `disabledUpgrades`, `hpLevels`, `unlockedSkins`, `maxLevel`, `keyBindings`, `gameRules`, `deviceMode`, `customSpeedrunGoals`
- localStorage: `achievements_v1`, `gameHistory`, `gameHistory_v2`, `leaderboard_*`, `bossTrophies_v1`, `sr_lb_*`
- `localDataOwner_v1` — מזהה החשבון שההתקדמות במכשיר שייכת לו
- כל הרשימה נמחקת בהתנתקות ואחרי מחיקת החשבון. `cloudOutbox_v2` לא נמחק.
- היסטוריית המשחקים נשמרת גם בענן (`users/{uid}/history/{זמן}`), בלי ה-Replay שנשאר במכשיר. בהתחברות ההיסטוריה מהענן והמקומית מתמזגות, ו-50 המשחקים האחרונים נשמרים בשני המקומות. משחקי בדיקה (`startLvl`) לא נשלחים.
- כניסת החשבון (מפתחות `firebase:`) נשמרת תמיד ב-localStorage האמיתי ולא עוברת דרך `firebase-ls-proxy.js`, כדי שהשחקן לא ינותק בלי שלחץ על התנתקות.
- שאר המפתחות נקראים קודם מה-localStorage של המכשיר. העותק של `firebase-ls-proxy.js` משמש רק כשאין ערך במכשיר, כדי שעותק ישן מהענן של WARP לא ידרוס משחקים חדשים.
- בסוף משחק כל שלב נשמר בנפרד: היסטוריה (קודם), לוח תוצאות, זמני Speedrun, הישגים. כישלון של שלב אחד לא עוצר את השאר.
- בכל כניסה עם חשבון נבדקים גם זמני ה-Speedrun (הריגת בוסים, שלבים, נקודות): זמן מקומי מהיר מהזמן בענן נשלח.
- כתיבה שהשרת דוחה לתמיד (שגיאת 4xx, או 50 ניסיונות) נמחקת מהתור, כדי שלא תחסום את השמירות שאחריה.

## מחיקת חשבון
- פותחים את מסך הפרופיל ולוחצים על **מחק חשבון ונתונים**, מאשרים ומתחברים מחדש.
- המשחק מוחק מהענן: `users`, `lb`, `runs`, `money`, `speedrun`, `speedrunRuns`, `names`, `emails`, `transfers`, `analytics`, ואת הנתונים הישנים בארכיון Firestore. שיא עולם של החשבון מחושב מחדש.
- אחר כך נמחק חשבון Firebase וההתקדמות במכשיר נמחקת.

## הערות
- הנתונים הישנים ב-Firestore נשמרים כארכיון לקריאה בלבד.
- החללית שנקראה `dragon` נקראת עכשיו `baby_dragon` בכל הנתונים.

## קישורים
[Home](Home) · [Speedrun](Speedrun) · [Achievements](Achievements) · [Scoring](Scoring) · [Deployment](Deployment)

---

# Accounts and leaderboards

> Signing in keeps your progress in the cloud and puts your scores on the leaderboards. Every save goes into a queue on the device first, so nothing is lost without internet.

| Item | Value |
|---|---|
| Sign-in | Google, or email and password |
| Cloud save | Firebase Realtime Database, path `users/{uid}` |
| Save queue | `cloudOutbox_v2` in localStorage, retried every 2 minutes |
| Leaderboard cache | 60 seconds |
| Username | unique, `names/{name}` |
| Deletion | **Delete account and data** button in the profile |

## How it works
- Signing in loads your cloud progress onto this device in one read.
- Progress earned before signing in is added to the account.
- Every time the game is opened signed in, the personal bests on the device (the local best tables and the game history) are checked. If a personal best beats the account's entry on a leaderboard (overall or the ship's), it is added to that leaderboard. It does not go into `runs` and is not counted as a game.
- Signing out clears the account's progress from this device and reloads the game. Your progress stays in the cloud.
- If another account signs in on the same device, the previous account's progress is cleared from the device before the sync.

## Saving without internet
- Every save (score, coins, shop, achievements, settings) goes into the `cloudOutbox_v2` queue and is sent in one request.
- Changes added to a save while it is already being sent (for example a ship unlocked right after a boss reward) are not removed from the queue: they stay and go out in the next send.
- With no connection, or if the server refuses, the save stays in the queue. It is sent again when the connection returns, every 2 minutes, and when you return to the tab.
- The queue survives signing out and is sent the next time the same account signs in.

## World record
- A score that beats the overall record (`top/overall`) or the ship's record (`top/{skin}`) shows a **World record** animation: rays, confetti, the ship, level and score, and the name of the player whose record was broken.
- Close it with a click, a key, or after 7 seconds.
- Order: level first, then score.

## Unique username
- Each name can belong to one account only (upper and lower case count as the same).
- A taken name shows a message and is not saved. With email sign-up the name is checked before the account is created.
- In the move from the old system, the account that used a name first kept it.

## Coin transfer
- You can type the friend's **username** or **email**.
- The coins wait in the cloud and reach the friend's account the next time they sign in.

## Replay
- Every game is recorded (one snapshot every 200 ms). After 1800 snapshots every other one is dropped and the interval doubles, so a long game is kept to the end.
- Each replay is stored on its own in IndexedDB (database `spaceGameReplays`, key `gameReplay_v1_<time>`), up to 3MB. The newest replays are kept, up to 60MB in total. Old replays in localStorage move there by themselves.
- The local best tables (`leaderboard_*`) are kept in localStorage, not cookies: a cookie holds at most 4KB and the tables were dropped when they grew.

## What stays on the device
- Cookies: `playerCoins`, `ownedUpgrades`, `disabledUpgrades`, `hpLevels`, `unlockedSkins`, `maxLevel`, `keyBindings`, `gameRules`, `deviceMode`, `customSpeedrunGoals`
- localStorage: `achievements_v1`, `gameHistory`, `gameHistory_v2`, `leaderboard_*`, `bossTrophies_v1`, `sr_lb_*`
- `localDataOwner_v1` — the account ID that owns the progress on this device
- Everything in this list is cleared on sign-out and after account deletion. `cloudOutbox_v2` is not cleared.
- Game history is also kept in the cloud (`users/{uid}/history/{time}`), without the Replay, which stays on the device. On sign-in the cloud history and the local one are merged, and the latest 50 games are kept in both places. Test games (`startLvl`) are not sent.
- The sign-in (keys starting with `firebase:`) is always kept in the real localStorage and does not go through `firebase-ls-proxy.js`, so a player is not signed out without pressing Logout.
- Other keys are read from the device's localStorage first. The copy kept by `firebase-ls-proxy.js` is used only when the device has no value, so an older copy from the WARP cloud cannot overwrite new games.
- At game over each step is saved on its own: history (first), leaderboard, Speedrun times, achievements. One failing step does not stop the others.
- Every sign-in also checks the Speedrun times (boss kills, levels, points): a local time faster than the cloud's is sent.
- A write the server refuses for good (a 4xx error, or 50 tries) is dropped from the queue, so it cannot block the saves after it.

## Deleting the account
- Open the profile screen, press **Delete account and data**, confirm and sign in again.
- The game deletes from the cloud: `users`, `lb`, `runs`, `money`, `speedrun`, `speedrunRuns`, `names`, `emails`, `transfers`, `analytics`, and the old data in the Firestore archive. A world record held by the account is recalculated.
- Then the Firebase account is deleted and the progress on this device is cleared.

## Notes
- The old Firestore data is kept as a read-only archive.
- The ship once called `dragon` is now `baby_dragon` in all data.

## Links
[Home](Home) · [Speedrun](Speedrun) · [Achievements](Achievements) · [Scoring](Scoring) · [Deployment](Deployment)

---

# الحسابات ولوحات الصدارة

> يحفظ تسجيل الدخول تقدّمك في السحابة ويضع نتائجك في لوحات الصدارة. يدخل كل حفظ أولًا إلى طابور على الجهاز، فلا يضيع شيء حتى بدون إنترنت.

| البند | القيمة |
|---|---|
| تسجيل الدخول | Google، أو البريد الإلكتروني وكلمة المرور |
| الحفظ السحابي | Firebase Realtime Database، المسار `users/{uid}` |
| طابور الحفظ | `cloudOutbox_v2` في localStorage، إعادة المحاولة كل 2 دقيقة |
| ذاكرة لوحة الصدارة المؤقتة | 60 ثانية |
| اسم المستخدم | فريد، `names/{name}` |
| الحذف | زر **حذف الحساب والبيانات** في الملف الشخصي |

## كيف تعمل
- يحمّل تسجيل الدخول تقدّمك السحابي إلى هذا الجهاز بقراءة واحدة.
- يُضاف التقدّم الذي حققته قبل تسجيل الدخول إلى الحساب.
- في كل دخول إلى اللعبة بحساب، تُفحص الأرقام الشخصية على الجهاز (جداول الأرقام المحلية وسجل الألعاب). إذا تفوّق رقم شخصي على سجل الحساب في لوحة الصدارة (العامة أو الخاصة بالمركبة)، يُضاف إليها. لا يدخل `runs` ولا يُحسب كلعبة.
- يؤدي تسجيل الخروج إلى مسح تقدّم الحساب من هذا الجهاز وإعادة تحميل اللعبة. يبقى تقدّمك في السحابة.
- إذا سجّل حساب آخر الدخول على الجهاز نفسه، يُمسح تقدّم الحساب السابق من الجهاز قبل المزامنة.

## الحفظ بدون إنترنت
- يدخل كل حفظ (النتيجة، العملات، المتجر، الإنجازات، الإعدادات) إلى طابور `cloudOutbox_v2` ويُرسل في طلب واحد.
- التغييرات التي تُضاف إلى حفظ أثناء إرساله (مثل سفينة تُفتح مباشرة بعد مكافأة زعيم) لا تُحذف من الطابور: تبقى وتُرسل في الإرسال التالي.
- إذا لم يوجد اتصال أو رفض الخادم، يبقى الحفظ في الطابور. يُرسل مجددًا عند عودة الاتصال، وكل 2 دقيقة، وعند العودة إلى التبويب.
- يبقى الطابور بعد تسجيل الخروج ويُرسل عند تسجيل دخول الحساب نفسه مرة أخرى.

## رقم قياسي عالمي
- النتيجة التي تتجاوز الرقم القياسي العام (`top/overall`) أو رقم المركبة (`top/{skin}`) تعرض رسمًا متحركًا **رقم قياسي عالمي**: أشعة، وقصاصات ملونة، والمركبة، والمستوى والنقاط، واسم صاحب الرقم الذي كُسر.
- يُغلق بنقرة، أو بمفتاح، أو بعد 7 ثوانٍ.
- الترتيب: المستوى أولًا، ثم النقاط.

## اسم مستخدم فريد
- يمكن أن يكون لكل اسم حساب واحد فقط (الأحرف الكبيرة والصغيرة سواء).
- الاسم المحجوز يعرض رسالة ولا يُحفظ. عند التسجيل بالبريد يُفحص الاسم قبل إنشاء الحساب.
- عند النقل من النظام القديم، احتفظ بالاسم الحساب الذي استخدمه أولًا.

## تحويل العملات
- يمكنك كتابة **اسم المستخدم** أو **البريد الإلكتروني** للصديق.
- تنتظر العملات في السحابة وتصل إلى حساب الصديق عند تسجيل دخوله التالي.

## Replay
- تُسجَّل كل لعبة (لقطة كل 200 ملي ثانية). بعد 1800 لقطة تُحذف لقطة من كل اثنتين ويتضاعف الفاصل، فتُحفظ اللعبة الطويلة حتى نهايتها.
- يُحفظ كل Replay وحده في IndexedDB (قاعدة `spaceGameReplays`، المفتاح `gameReplay_v1_<الوقت>`)، حتى 3MB. تُحفظ أحدث الإعادات حتى 60MB إجمالًا. الإعادات القديمة في localStorage تنتقل إليها تلقائيًا.
- جداول الأرقام المحلية (`leaderboard_*`) تُحفظ في localStorage وليس في الكوكيز، لأن الكوكي يتسع لـ 4KB فقط وكانت الجداول تُفقد عندما تكبر.

## ما يُحفظ على الجهاز
- ملفات الكوكيز: `playerCoins`, `ownedUpgrades`, `disabledUpgrades`, `hpLevels`, `unlockedSkins`, `maxLevel`, `keyBindings`, `gameRules`, `deviceMode`, `customSpeedrunGoals`
- localStorage: `achievements_v1`, `gameHistory`, `gameHistory_v2`, `leaderboard_*`, `bossTrophies_v1`, `sr_lb_*`
- `localDataOwner_v1` — معرّف الحساب الذي يملك التقدّم على هذا الجهاز
- كل ما في هذه القائمة يُمسح عند تسجيل الخروج وبعد حذف الحساب. لا يُمسح `cloudOutbox_v2`.
- سجل الألعاب يُحفظ أيضاً في السحابة (`users/{uid}/history/{الوقت}`)، بدون الـ Replay الذي يبقى على الجهاز. عند تسجيل الدخول يُدمج سجل السحابة مع السجل المحلي، وتُحفظ آخر 50 لعبة في المكانين. ألعاب الاختبار (`startLvl`) لا تُرسل.
- تسجيل الدخول (المفاتيح التي تبدأ بـ `firebase:`) يُحفظ دائماً في localStorage الحقيقي ولا يمر عبر `firebase-ls-proxy.js`، حتى لا يخرج اللاعب من حسابه دون أن يضغط على تسجيل الخروج.
- تُقرأ بقية المفاتيح أولًا من localStorage الجهاز. تُستخدم نسخة `firebase-ls-proxy.js` فقط عندما لا توجد قيمة على الجهاز، حتى لا تكتب نسخة أقدم من سحابة WARP فوق ألعاب جديدة.
- عند نهاية اللعبة تُحفظ كل خطوة وحدها: السجل (أولًا)، لوحة الصدارة، أوقات Speedrun، الإنجازات. فشل خطوة لا يوقف البقية.
- في كل تسجيل دخول تُفحص أيضًا أوقات Speedrun (قتل الزعماء، المراحل، النقاط): يُرسل الوقت المحلي الأسرع من وقت السحابة.
- الكتابة التي يرفضها الخادم نهائيًا (خطأ 4xx، أو 50 محاولة) تُحذف من الطابور حتى لا تمنع الحفظ بعدها.

## حذف الحساب
- افتح شاشة الملف الشخصي، واضغط **حذف الحساب والبيانات**، وأكّد ثم سجّل الدخول مجددًا.
- تحذف اللعبة من السحابة: `users`، و`lb`، و`runs`، و`money`، و`speedrun`، و`speedrunRuns`، و`names`، و`emails`، و`transfers`، و`analytics`، والبيانات القديمة في أرشيف Firestore. ويُعاد حساب الرقم القياسي العالمي الذي يملكه الحساب.
- ثم يُحذف حساب Firebase ويُمسح التقدّم على هذا الجهاز.

## ملاحظات
- تبقى بيانات Firestore القديمة أرشيفًا للقراءة فقط.
- المركبة التي كان اسمها `dragon` أصبحت `baby_dragon` في كل البيانات.

## روابط
[Home](Home) · [Speedrun](Speedrun) · [Achievements](Achievements) · [Scoring](Scoring) · [Deployment](Deployment)

---

# Аккаунты и таблицы рекордов

> Вход сохраняет ваш прогресс в облаке и выводит результаты в таблицы рекордов. Каждое сохранение сначала попадает в очередь на устройстве, поэтому без интернета ничего не теряется.

| Параметр | Значение |
|---|---|
| Вход | Google или e-mail и пароль |
| Облачное сохранение | Firebase Realtime Database, путь `users/{uid}` |
| Очередь сохранений | `cloudOutbox_v2` в localStorage, повтор каждые 2 минуты |
| Кэш таблицы рекордов | 60 секунд |
| Имя пользователя | уникальное, `names/{name}` |
| Удаление | кнопка **Удалить аккаунт и данные** в профиле |

## Как это работает
- Вход загружает облачный прогресс на это устройство одним чтением.
- Прогресс, накопленный до входа, добавляется к аккаунту.
- При каждом входе в игру с аккаунтом проверяются личные рекорды на устройстве (локальные таблицы рекордов и история игр). Если личный рекорд лучше записи аккаунта в таблице рекордов (общей или корабля), он добавляется в неё. Он не попадает в `runs` и не считается игрой.
- Выход очищает прогресс аккаунта на этом устройстве и перезагружает игру. Прогресс остаётся в облаке.
- Если на этом же устройстве входит другой аккаунт, прогресс предыдущего аккаунта очищается с устройства до синхронизации.

## Сохранение без интернета
- Каждое сохранение (результат, монеты, магазин, достижения, настройки) попадает в очередь `cloudOutbox_v2` и отправляется одним запросом.
- Изменения, добавленные в сохранение, пока оно уже отправляется (например, корабль, открытый сразу после награды за босса), не удаляются из очереди: они остаются и уходят при следующей отправке.
- Если связи нет или сервер отказывает, сохранение остаётся в очереди. Оно отправляется снова, когда связь вернётся, каждые 2 минуты и при возврате на вкладку.
- Очередь сохраняется после выхода и отправляется при следующем входе того же аккаунта.

## Мировой рекорд
- Результат, превзошедший общий рекорд (`top/overall`) или рекорд корабля (`top/{skin}`), показывает анимацию **Мировой рекорд**: лучи, конфетти, корабль, уровень и очки, а также имя игрока, чей рекорд побит.
- Закрывается щелчком, клавишей или через 7 секунд.
- Порядок: сначала уровень, затем очки.

## Уникальное имя пользователя
- Каждое имя может принадлежать только одному аккаунту (заглавные и строчные буквы не различаются).
- Занятое имя вызывает сообщение и не сохраняется. При регистрации по e-mail имя проверяется до создания аккаунта.
- При переносе из старой системы имя осталось за аккаунтом, который использовал его первым.

## Перевод монет
- Можно ввести **имя пользователя** или **e-mail** друга.
- Монеты ждут в облаке и поступают на аккаунт друга при его следующем входе.

## Replay
- Каждая игра записывается (снимок каждые 200 мс). После 1800 снимков удаляется каждый второй, а интервал удваивается, поэтому длинная игра сохраняется до конца.
- Каждый Replay хранится отдельно в IndexedDB (база `spaceGameReplays`, ключ `gameReplay_v1_<время>`), до 3MB. Хранятся самые новые повторы, всего до 60MB. Старые повторы из localStorage переносятся туда сами.
- Локальные таблицы рекордов (`leaderboard_*`) хранятся в localStorage, а не в cookie: cookie вмещает только 4KB, и таблицы терялись, когда вырастали.

## Что хранится на устройстве
- Cookie: `playerCoins`, `ownedUpgrades`, `disabledUpgrades`, `hpLevels`, `unlockedSkins`, `maxLevel`, `keyBindings`, `gameRules`, `deviceMode`, `customSpeedrunGoals`
- localStorage: `achievements_v1`, `gameHistory`, `gameHistory_v2`, `leaderboard_*`, `bossTrophies_v1`, `sr_lb_*`
- `localDataOwner_v1` — ID аккаунта, которому принадлежит прогресс на этом устройстве
- Всё перечисленное очищается при выходе и после удаления аккаунта. `cloudOutbox_v2` не очищается.
- История игр хранится и в облаке (`users/{uid}/history/{время}`), без Replay, который остаётся на устройстве. При входе облачная и локальная история объединяются, и последние 50 игр хранятся в обоих местах. Тестовые игры (`startLvl`) не отправляются.
- Вход в аккаунт (ключи, начинающиеся с `firebase:`) всегда хранится в настоящем localStorage и не проходит через `firebase-ls-proxy.js`, чтобы игрок не выходил из аккаунта без нажатия «Выйти».
- Остальные ключи сначала читаются из localStorage устройства. Копия `firebase-ls-proxy.js` используется только если на устройстве значения нет, чтобы старая копия из облака WARP не затирала новые игры.
- В конце игры каждый шаг сохраняется отдельно: история (первой), таблица рекордов, времена Speedrun, достижения. Ошибка одного шага не останавливает остальные.
- При каждом входе проверяются и времена Speedrun (убийство боссов, уровни, очки): локальное время быстрее облачного отправляется.
- Запись, которую сервер отклоняет навсегда (ошибка 4xx или 50 попыток), удаляется из очереди, чтобы не блокировать следующие сохранения.

## Удаление аккаунта
- Откройте экран профиля, нажмите **Удалить аккаунт и данные**, подтвердите и войдите снова.
- Игра удаляет из облака: `users`, `lb`, `runs`, `money`, `speedrun`, `speedrunRuns`, `names`, `emails`, `transfers`, `analytics` и старые данные в архиве Firestore. Мировой рекорд аккаунта пересчитывается.
- Затем удаляется аккаунт Firebase и очищается прогресс на этом устройстве.

## Примечания
- Старые данные Firestore хранятся как архив только для чтения.
- Корабль, который назывался `dragon`, теперь называется `baby_dragon` во всех данных.

## Ссылки
[Home](Home) · [Speedrun](Speedrun) · [Achievements](Achievements) · [Scoring](Scoring) · [Deployment](Deployment)

---

# Comptes et classements

> La connexion sauvegarde votre progression dans le cloud et place vos scores dans les classements. Chaque sauvegarde passe d'abord par une file sur l'appareil, donc rien n'est perdu sans internet.

| Élément | Valeur |
|---|---|
| Connexion | Google, ou e-mail et mot de passe |
| Sauvegarde cloud | Firebase Realtime Database, chemin `users/{uid}` |
| File de sauvegarde | `cloudOutbox_v2` dans localStorage, nouvel essai toutes les 2 minutes |
| Cache des classements | 60 secondes |
| Nom d'utilisateur | unique, `names/{name}` |
| Suppression | bouton **Supprimer le compte et les données** dans le profil |

## Fonctionnement
- La connexion charge votre progression du cloud sur cet appareil en une seule lecture.
- La progression faite avant la connexion est ajoutée au compte.
- À chaque ouverture du jeu connecté, les meilleurs scores personnels de l'appareil (tableaux locaux et historique des parties) sont vérifiés. Si un meilleur score personnel bat l'entrée du compte dans un classement (général ou du vaisseau), il y est ajouté. Il n'entre pas dans `runs` et n'est pas compté comme une partie.
- La déconnexion efface de cet appareil la progression du compte et recharge le jeu. La progression reste dans le cloud.
- Si un autre compte se connecte sur le même appareil, la progression du compte précédent est effacée de l'appareil avant la synchronisation.

## Sauvegarde sans internet
- Chaque sauvegarde (score, pièces, boutique, succès, réglages) entre dans la file `cloudOutbox_v2` et part en une seule requête.
- Les changements ajoutés à une sauvegarde pendant qu’elle est déjà envoyée (par exemple un vaisseau débloqué juste après la récompense d’un boss) ne sont pas retirés de la file : ils restent et partent à l’envoi suivant.
- Sans connexion, ou si le serveur refuse, la sauvegarde reste dans la file. Elle est renvoyée au retour de la connexion, toutes les 2 minutes, et quand vous revenez sur l'onglet.
- La file survit à la déconnexion et part à la prochaine connexion du même compte.

## Record du monde
- Un score qui bat le record général (`top/overall`) ou celui du vaisseau (`top/{skin}`) affiche une animation **Record du monde** : rayons, confettis, le vaisseau, le niveau et le score, et le nom du joueur dont le record est battu.
- Elle se ferme d'un clic, d'une touche, ou après 7 secondes.
- Ordre : le niveau d'abord, puis le score.

## Nom d'utilisateur unique
- Chaque nom ne peut appartenir qu'à un seul compte (majuscules et minuscules comptent pareil).
- Un nom déjà pris affiche un message et n'est pas enregistré. À l'inscription par e-mail, le nom est vérifié avant la création du compte.
- Lors du passage depuis l'ancien système, le compte qui utilisait un nom en premier l'a gardé.

## Transfert de pièces
- Vous pouvez saisir le **nom d'utilisateur** ou l'**e-mail** de l'ami.
- Les pièces attendent dans le cloud et arrivent sur le compte de l'ami à sa prochaine connexion.

## Replay
- Chaque partie est enregistrée (une image toutes les 200 ms). Après 1800 images, une sur deux est supprimée et l'intervalle double, donc une longue partie est gardée jusqu'au bout.
- Chaque Replay est stocké à part dans IndexedDB (base `spaceGameReplays`, clé `gameReplay_v1_<heure>`), jusqu'à 3MB. Les replays les plus récents sont gardés, jusqu'à 60MB au total. Les anciens replays de localStorage y sont déplacés automatiquement.
- Les tableaux locaux des meilleurs scores (`leaderboard_*`) sont dans localStorage, pas dans des cookies : un cookie contient au plus 4KB et les tableaux étaient perdus en grandissant.

## Ce qui reste sur l'appareil
- Cookies : `playerCoins`, `ownedUpgrades`, `disabledUpgrades`, `hpLevels`, `unlockedSkins`, `maxLevel`, `keyBindings`, `gameRules`, `deviceMode`, `customSpeedrunGoals`
- localStorage : `achievements_v1`, `gameHistory`, `gameHistory_v2`, `leaderboard_*`, `bossTrophies_v1`, `sr_lb_*`
- `localDataOwner_v1` — l'identifiant du compte propriétaire de la progression sur cet appareil
- Tout ce qui précède est effacé à la déconnexion et après la suppression du compte. `cloudOutbox_v2` n'est pas effacé.
- L'historique des parties est aussi gardé dans le cloud (`users/{uid}/history/{heure}`), sans le Replay, qui reste sur l'appareil. À la connexion, l'historique du cloud et l'historique local sont fusionnés, et les 50 dernières parties sont gardées aux deux endroits. Les parties de test (`startLvl`) ne sont pas envoyées.
- La connexion (clés commençant par `firebase:`) est toujours gardée dans le vrai localStorage et ne passe pas par `firebase-ls-proxy.js`, pour qu'un joueur ne soit pas déconnecté sans avoir appuyé sur Déconnexion.
- Les autres clés sont lues d'abord dans le localStorage de l'appareil. La copie de `firebase-ls-proxy.js` ne sert que si l'appareil n'a pas de valeur, pour qu'une copie plus ancienne du cloud WARP n'écrase pas de nouvelles parties.
- En fin de partie, chaque étape est sauvegardée à part : historique (d'abord), classement, temps Speedrun, succès. L'échec d'une étape n'arrête pas les autres.
- À chaque connexion, les temps Speedrun (boss tués, niveaux, points) sont aussi vérifiés : un temps local plus rapide que celui du cloud est envoyé.
- Une écriture refusée pour de bon par le serveur (erreur 4xx, ou 50 essais) est retirée de la file, pour ne pas bloquer les sauvegardes suivantes.

## Supprimer le compte
- Ouvrez l'écran du profil, appuyez sur **Supprimer le compte et les données**, confirmez et reconnectez-vous.
- Le jeu supprime du cloud : `users`, `lb`, `runs`, `money`, `speedrun`, `speedrunRuns`, `names`, `emails`, `transfers`, `analytics`, et les anciennes données de l'archive Firestore. Un record du monde détenu par le compte est recalculé.
- Le compte Firebase est ensuite supprimé et la progression de cet appareil est effacée.

## Remarques
- Les anciennes données Firestore sont gardées comme archive en lecture seule.
- Le vaisseau appelé `dragon` s'appelle maintenant `baby_dragon` dans toutes les données.

## Liens
[Home](Home) · [Speedrun](Speedrun) · [Achievements](Achievements) · [Scoring](Scoring) · [Deployment](Deployment)

---

# Cuentas y clasificaciones

> Iniciar sesión guarda tu progreso en la nube y lleva tus puntuaciones a las clasificaciones. Cada guardado entra primero en una cola del dispositivo, así que nada se pierde sin internet.

| Elemento | Valor |
|---|---|
| Inicio de sesión | Google, o correo y contraseña |
| Guardado en la nube | Firebase Realtime Database, ruta `users/{uid}` |
| Cola de guardado | `cloudOutbox_v2` en localStorage, reintento cada 2 minutos |
| Caché de clasificaciones | 60 segundos |
| Nombre de usuario | único, `names/{name}` |
| Eliminación | botón **Eliminar cuenta y datos** en el perfil |

## Cómo funciona
- Iniciar sesión carga tu progreso de la nube en este dispositivo con una sola lectura.
- El progreso obtenido antes de iniciar sesión se añade a la cuenta.
- Cada vez que se abre el juego con la sesión iniciada, se revisan las mejores puntuaciones personales del dispositivo (tablas locales e historial de partidas). Si una supera la entrada de la cuenta en una clasificación (general o de la nave), se añade a ella. No entra en `runs` y no cuenta como partida.
- Cerrar sesión borra de este dispositivo el progreso de la cuenta y recarga el juego. El progreso se mantiene en la nube.
- Si otra cuenta inicia sesión en el mismo dispositivo, el progreso de la cuenta anterior se borra del dispositivo antes de sincronizar.

## Guardar sin internet
- Cada guardado (puntuación, monedas, tienda, logros, ajustes) entra en la cola `cloudOutbox_v2` y se envía en una sola petición.
- Los cambios añadidos a un guardado mientras ya se está enviando (por ejemplo una nave desbloqueada justo después de la recompensa de un jefe) no se quitan de la cola: se quedan y salen en el siguiente envío.
- Sin conexión, o si el servidor lo rechaza, el guardado se queda en la cola. Se envía de nuevo al volver la conexión, cada 2 minutos y al volver a la pestaña.
- La cola se mantiene tras cerrar sesión y se envía la próxima vez que entra la misma cuenta.

## Récord mundial
- Una puntuación que supera el récord general (`top/overall`) o el de la nave (`top/{skin}`) muestra una animación de **Récord mundial**: rayos, confeti, la nave, el nivel y la puntuación, y el nombre del jugador cuyo récord se batió.
- Se cierra con un clic, una tecla o tras 7 segundos.
- Orden: primero el nivel, luego la puntuación.

## Nombre de usuario único
- Cada nombre solo puede pertenecer a una cuenta (mayúsculas y minúsculas cuentan igual).
- Un nombre ocupado muestra un mensaje y no se guarda. Al registrarse con correo, el nombre se comprueba antes de crear la cuenta.
- En el paso desde el sistema antiguo, la cuenta que usó un nombre primero lo conservó.

## Transferencia de monedas
- Puedes escribir el **nombre de usuario** o el **correo** del amigo.
- Las monedas esperan en la nube y llegan a la cuenta del amigo la próxima vez que inicie sesión.

## Replay
- Cada partida se graba (una captura cada 200 ms). Tras 1800 capturas se borra una de cada dos y el intervalo se duplica, así que una partida larga se guarda hasta el final.
- Cada Replay se guarda aparte en IndexedDB (base `spaceGameReplays`, clave `gameReplay_v1_<hora>`), hasta 3MB. Se conservan las repeticiones más nuevas, hasta 60MB en total. Las repeticiones antiguas de localStorage se mueven allí solas.
- Las tablas locales de mejores puntuaciones (`leaderboard_*`) se guardan en localStorage, no en cookies: una cookie admite como máximo 4KB y las tablas se perdían al crecer.

## Qué se guarda en el dispositivo
- Cookies: `playerCoins`, `ownedUpgrades`, `disabledUpgrades`, `hpLevels`, `unlockedSkins`, `maxLevel`, `keyBindings`, `gameRules`, `deviceMode`, `customSpeedrunGoals`
- localStorage: `achievements_v1`, `gameHistory`, `gameHistory_v2`, `leaderboard_*`, `bossTrophies_v1`, `sr_lb_*`
- `localDataOwner_v1`: el ID de la cuenta dueña del progreso en este dispositivo
- Todo lo anterior se borra al cerrar sesión y tras eliminar la cuenta. `cloudOutbox_v2` no se borra.
- El historial de partidas también se guarda en la nube (`users/{uid}/history/{hora}`), sin el Replay, que queda en el dispositivo. Al iniciar sesión se combinan el historial de la nube y el local, y las últimas 50 partidas se guardan en los dos lugares. Las partidas de prueba (`startLvl`) no se envían.
- El inicio de sesión (claves que empiezan con `firebase:`) se guarda siempre en el localStorage real y no pasa por `firebase-ls-proxy.js`, para que un jugador no salga de su cuenta sin pulsar Cerrar sesión.
- Las demás claves se leen primero del localStorage del dispositivo. La copia de `firebase-ls-proxy.js` solo se usa si el dispositivo no tiene valor, para que una copia más antigua de la nube de WARP no sobrescriba partidas nuevas.
- Al terminar la partida cada paso se guarda por separado: historial (primero), clasificación, tiempos Speedrun, logros. El fallo de un paso no detiene los demás.
- En cada inicio de sesión también se revisan los tiempos Speedrun (jefes derrotados, niveles, puntos): un tiempo local más rápido que el de la nube se envía.
- Una escritura que el servidor rechaza para siempre (error 4xx, o 50 intentos) se quita de la cola, para que no bloquee los guardados siguientes.

## Eliminar la cuenta
- Abre la pantalla de perfil, pulsa **Eliminar cuenta y datos**, confirma y vuelve a iniciar sesión.
- El juego elimina de la nube: `users`, `lb`, `runs`, `money`, `speedrun`, `speedrunRuns`, `names`, `emails`, `transfers`, `analytics` y los datos antiguos del archivo de Firestore. Un récord mundial de la cuenta se vuelve a calcular.
- Después se elimina la cuenta de Firebase y se borra el progreso de este dispositivo.

## Notas
- Los datos antiguos de Firestore se guardan como archivo de solo lectura.
- La nave que se llamaba `dragon` ahora se llama `baby_dragon` en todos los datos.

## Enlaces
[Home](Home) · [Speedrun](Speedrun) · [Achievements](Achievements) · [Scoring](Scoring) · [Deployment](Deployment)
