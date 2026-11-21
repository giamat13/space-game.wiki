# ספידראן (Speedrun)

משימות זמן עם לוח תוצאות משלהן. המשחק מודד את הזמן מתחילת המשחק עד שמגיעים ליעד.

## יעדים מובנים (`SPEEDRUN_GOALS` ב-`js/data.js`)

| מפתח | יעד | סוג |
|---|---|---|
| `score_10k` | 10,000 נקודות | ניקוד |
| `score_100k` | 100,000 נקודות | ניקוד |
| `score_1m` | 1,000,000 נקודות | ניקוד |
| `level_10` | שלב 10 | שלב |
| `level_50` | שלב 50 | שלב |
| `level_100` | שלב 100 | שלב |
| `bosses_1` | בוס אחד | בוסים |
| `bosses_5` | 5 בוסים | בוסים |
| `bosses_10` | 10 בוסים | בוסים |

> בוס שהובס ביכולת המיוחדת שהורגת בפגיעה אחת (ראו [בוסים: דילוג, מכה אחת וקנייה](Mech-Boss-Skip-OneHit)) **לא נספר** ביעדי הבוסים. אם קבעת שיא עם הריגה כזו, הבוס לא נחשב והספירה ממשיכה לבוס הבא שתהרוג בדרך רגילה.

## יעדים מותאמים אישית

- אפשר להוסיף יעד משלכם: ניקוד או שלב, עם מספר כלשהו.
- נשמר בעוגיה ומסתנכרן לענן.
- מפתח היעד: `custom_<סוג>_<יעד>`. כפילות נדחית.

## לוח תוצאות

- **מקומי**: 10 הטובים ביותר ליעד. שחקן מופיע פעם אחת, ותוצאה מהירה יותר מחליפה את הישנה.
- **ענן**: `speedrun/{goal}/entries`, שמור בקולקציה של Firestore ([Accounts-and-Leaderboards](Accounts-and-Leaderboards)).

## קשר לשאר המשחק

- ריצות דיבוג (`startLvl`) לא נשמרות לספידראן ([Developer-Debug](Developer-Debug)).
- ספידראן לא משנה את הניקוד או השלבים, רק מודד זמן.

## קישורים

[Scoring](Scoring) · [Accounts-and-Leaderboards](Accounts-and-Leaderboards) · [Developer-Debug](Developer-Debug)

---

# Speedrun

Time challenges with their own leaderboards. The game measures the time from the start of the game until the goal is reached.

## Built-in goals (`SPEEDRUN_GOALS` in `js/data.js`)

| Key | Goal | Type |
|---|---|---|
| `score_10k` | 10,000 points | Score |
| `score_100k` | 100,000 points | Score |
| `score_1m` | 1,000,000 points | Score |
| `level_10` | Level 10 | Level |
| `level_50` | Level 50 | Level |
| `level_100` | Level 100 | Level |
| `bosses_1` | One boss | Bosses |
| `bosses_5` | 5 bosses | Bosses |
| `bosses_10` | 10 bosses | Bosses |

> A boss killed with the one-hit special power (see [Bosses: skip, one-hit kill and buying](Mech-Boss-Skip-OneHit)) **does not count** toward the boss goals. If a run would set a record with such a kill, that boss is ignored and the count waits for the next boss you kill normally.

## Custom goals

- You can add your own goal: a score or a level, with any number.
- Saved in a cookie and synced to the cloud.
- Goal key: `custom_<type>_<goal>`. Duplicates are rejected.

## Leaderboards

- **Local**: the top 10 for each goal. A player appears once, and a faster result replaces the old one.
- **Cloud**: `speedrun/{goal}/entries`, stored in a Firestore collection ([Accounts-and-Leaderboards](Accounts-and-Leaderboards)).

## Relation to the rest of the game

- Debug runs (`startLvl`) are not saved to speedrun ([Developer-Debug](Developer-Debug)).
- Speedrun does not change the score or the levels. It only measures time.

## Links

[Scoring](Scoring) · [Accounts-and-Leaderboards](Accounts-and-Leaderboards) · [Developer-Debug](Developer-Debug)

---

# السباق بالزمن (Speedrun)

تحديات زمنية بلوحات متصدرين خاصة بها. تقيس اللعبة الزمن من بداية اللعبة حتى الوصول إلى الهدف.

## الأهداف المدمجة (`SPEEDRUN_GOALS` في `js/data.js`)

| المفتاح | الهدف | النوع |
|---|---|---|
| `score_10k` | 10,000 نقطة | نقاط |
| `score_100k` | 100,000 نقطة | نقاط |
| `score_1m` | 1,000,000 نقطة | نقاط |
| `level_10` | المرحلة 10 | مرحلة |
| `level_50` | المرحلة 50 | مرحلة |
| `level_100` | المرحلة 100 | مرحلة |
| `bosses_1` | زعيم واحد | زعماء |
| `bosses_5` | 5 زعماء | زعماء |
| `bosses_10` | 10 زعماء | زعماء |

> الزعيم الذي يُقتل بالقدرة الخاصة ذات الضربة الواحدة (انظر [الزعماء: التخطي والضربة الواحدة والشراء](Mech-Boss-Skip-OneHit)) **لا يُحتسب** في أهداف الزعماء. ينتظر العد الزعيم التالي الذي تقتله بالطريقة العادية.

## أهداف مخصصة

- يمكنك إضافة هدف خاص بك: نقاط أو مرحلة، بأي رقم.
- يُحفظ في ملف تعريف (Cookie) ويتزامن مع السحابة.
- مفتاح الهدف: `custom_<النوع>_<الهدف>`. التكرار مرفوض.

## لوحات المتصدرين

- **محلية**: أفضل 10 لكل هدف. يظهر اللاعب مرة واحدة، والنتيجة الأسرع تستبدل القديمة.
- **السحابة**: `speedrun/{goal}/entries`، محفوظة في مجموعة Firestore ([الحساب والمتصدرون](Accounts-and-Leaderboards)).

## علاقته بباقي اللعبة

- لا تُحفظ جولات التصحيح (`startLvl`) في السباق بالزمن ([Developer-Debug](Developer-Debug)).
- السباق بالزمن لا يغيّر النقاط أو المراحل، بل يقيس الزمن فقط.

## الروابط

[Scoring](Scoring) · [الحساب والمتصدرون](Accounts-and-Leaderboards) · [Developer-Debug](Developer-Debug)

---

# Спидран (Speedrun)

Гонки на время с собственными таблицами лидеров. Игра измеряет время от начала игры до достижения цели.

## Встроенные цели (`SPEEDRUN_GOALS` в `js/data.js`)

| Ключ | Цель | Тип |
|---|---|---|
| `score_10k` | 10,000 очков | Очки |
| `score_100k` | 100,000 очков | Очки |
| `score_1m` | 1,000,000 очков | Очки |
| `level_10` | Уровень 10 | Уровень |
| `level_50` | Уровень 50 | Уровень |
| `level_100` | Уровень 100 | Уровень |
| `bosses_1` | Один босс | Боссы |
| `bosses_5` | 5 боссов | Боссы |
| `bosses_10` | 10 боссов | Боссы |

> Босс, убитый специальной силой одним ударом (см. [Боссы: пропуск, убийство одним ударом и покупка](Mech-Boss-Skip-OneHit)), **не засчитывается** в целях по боссам. Счёт ждёт следующего босса, убитого обычным способом.

## Свои цели

- Можно добавить собственную цель: очки или уровень, с любым числом.
- Сохраняется в cookie и синхронизируется с облаком.
- Ключ цели: `custom_<тип>_<цель>`. Дубликаты отклоняются.

## Таблицы лидеров

- **Локальная**: топ-10 для каждой цели. Игрок появляется один раз, а более быстрый результат заменяет старый.
- **Облачная**: `speedrun/{goal}/entries`, хранится в коллекции Firestore ([Аккаунт и таблицы лидеров](Accounts-and-Leaderboards)).

## Связь с остальной игрой

- Отладочные запуски (`startLvl`) не сохраняются в спидране ([Developer-Debug](Developer-Debug)).
- Спидран не меняет очки и уровни, он только измеряет время.

## Ссылки

[Scoring](Scoring) · [Аккаунт и таблицы лидеров](Accounts-and-Leaderboards) · [Developer-Debug](Developer-Debug)

---

# Speedrun (Speedrun)

Défis de temps avec leur propre classement. Le jeu mesure le temps depuis le début de la partie jusqu'à l'atteinte de l'objectif.

## Objectifs intégrés (`SPEEDRUN_GOALS` dans `js/data.js`)

| Clé | Objectif | Type |
|---|---|---|
| `score_10k` | 10 000 points | Score |
| `score_100k` | 100 000 points | Score |
| `score_1m` | 1 000 000 points | Score |
| `level_10` | Niveau 10 | Niveau |
| `level_50` | Niveau 50 | Niveau |
| `level_100` | Niveau 100 | Niveau |
| `bosses_1` | Un boss | Boss |
| `bosses_5` | 5 boss | Boss |
| `bosses_10` | 10 boss | Boss |

> Un boss tué avec le pouvoir spécial en un coup (voir [Boss : saut, mort en un coup et achat](Mech-Boss-Skip-OneHit)) **ne compte pas** pour les objectifs de boss. Le compte attend le prochain boss tué normalement.

## Objectifs personnalisés

- Vous pouvez ajouter votre propre objectif : un score ou un niveau, avec le nombre de votre choix.
- Sauvegardé dans un cookie et synchronisé avec le cloud.
- Clé de l'objectif : `custom_<type>_<objectif>`. Les doublons sont refusés.

## Classements

- **Local** : les 10 meilleurs pour chaque objectif. Un joueur n'apparaît qu'une fois, et un résultat plus rapide remplace l'ancien.
- **Cloud** : `speedrun/{goal}/entries`, stocké dans une collection Firestore ([Compte et classements](Accounts-and-Leaderboards)).

## Lien avec le reste du jeu

- Les parties de débogage (`startLvl`) ne sont pas enregistrées dans le speedrun ([Developer-Debug](Developer-Debug)).
- Le speedrun ne modifie ni le score ni les niveaux : il mesure seulement le temps.

## Liens

[Score](Scoring) · [Compte et classements](Accounts-and-Leaderboards) · [Developer-Debug](Developer-Debug)

---

# Speedrun (Speedrun)

Desafíos de tiempo con su propia clasificación. El juego mide el tiempo desde el inicio de la partida hasta que se alcanza el objetivo.

## Objetivos integrados (`SPEEDRUN_GOALS` en `js/data.js`)

| Clave | Objetivo | Tipo |
|---|---|---|
| `score_10k` | 10,000 puntos | Puntuación |
| `score_100k` | 100,000 puntos | Puntuación |
| `score_1m` | 1,000,000 puntos | Puntuación |
| `level_10` | Nivel 10 | Nivel |
| `level_50` | Nivel 50 | Nivel |
| `level_100` | Nivel 100 | Nivel |
| `bosses_1` | Un jefe | Jefes |
| `bosses_5` | 5 jefes | Jefes |
| `bosses_10` | 10 jefes | Jefes |

> Un jefe eliminado con el poder especial de un golpe (ver [Jefes: saltar, muerte de un golpe y compra](Mech-Boss-Skip-OneHit)) **no cuenta** para los objetivos de jefes. El conteo espera al siguiente jefe que mates de forma normal.

## Objetivos personalizados

- Puedes añadir tu propio objetivo: puntuación o nivel, con el número que quieras.
- Se guarda en una cookie y se sincroniza con la nube.
- Clave del objetivo: `custom_<tipo>_<objetivo>`. Los duplicados se rechazan.

## Clasificaciones

- **Local**: los 10 mejores de cada objetivo. Un jugador aparece una vez, y un resultado más rápido reemplaza al anterior.
- **Nube**: `speedrun/{goal}/entries`, guardado en una colección de Firestore ([Cuenta y clasificaciones](Accounts-and-Leaderboards)).

## Relación con el resto del juego

- Las partidas de depuración (`startLvl`) no se guardan en speedrun ([Developer-Debug](Developer-Debug)).
- Speedrun no cambia la puntuación ni los niveles; solo mide el tiempo.

## Enlaces

[Puntuación](Scoring) · [Cuenta y clasificaciones](Accounts-and-Leaderboards) · [Developer-Debug](Developer-Debug)
