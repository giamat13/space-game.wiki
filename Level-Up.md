# עליית שלב (Level-Up)

עליית שלב נבדקת בכל פריים בפונקציה `handleLevelUp()` (`js/main.js`).

## הסף לעלייה

הסף תלוי אם השלב הנוכחי קטן מ-`unlockLevel` של הספינה (שלב הפתיחה שלה):

| מצב | ניקוד נדרש לשלב הבא |
|---|---|
| שלב נמוך מ-`unlockLevel` ("שלבי חימום") | **50** נקודות |
| מ-`unlockLevel` ומעלה | **1000** נקודות |

שלבי החימום של כל ספינה:

| ספינה | `unlockLevel` (שלבי החימום מסתיימים בו) |
|---|---|
| [Classic](Ship-Classic) / [Interceptor](Ship-Interceptor) / [Tanker](Ship-Tanker) | 0 (אין שלבי חימום) |
| [Phoenix](Ship-Phoenix) | 3 (בוס עוף החול המאפיר) |
| [Vortex](Ship-Vortex) | 5 (בוס מערבולת הזעם) |
| [Joker](Ship-Joker) | 10 |
| [Baby Dragon](Ship-Dragon) | 25 |

הניקוד הנדרש מחושב כ-`lastLevelScore + threshold`, כך שאין "פספוס" של שלבים. ניקוד שמגיע מבוס לא נספר לעליית שלב (ראו [Mech-Boss-Rewards](Mech-Boss-Rewards)).

## מה קורה בעלייה

- ה-HP מתמלא במלואו.
- **מטבעות**: בשלבי חימום = מספר השלב; מעל זה = `level × 10`.
- עוצמת האויבים ותדירות הספאון מתעדכנות לפי `difficultyForLevel` ([Damage-and-Difficulty](Damage-and-Difficulty)).
- מופיעה הודעה צפה "עלית שלב! HP מלא" (המפתח `levelUpRefill`) והאפקט `levelUpFx`, ואחריה הודעה עם מספר המטבעות שהתקבלו.
- **במצב חינוך**: שאלה בכל עליית שלב. תשובה שגויה מורידה 15% מה-HP המרבי, ולא מתחת ל-1 HP ([Education-Mode](Education-Mode)).

## קישורים

[Gameplay-Basics](Gameplay-Basics) · [Scoring](Scoring) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Level Up

Level-up is checked every frame in the function `handleLevelUp()` (`js/main.js`).

## The threshold

The threshold depends on whether the current level is below the ship's `unlockLevel` (its unlock level):

| Mode | Points needed for the next level |
|---|---|
| Level below `unlockLevel` ("warm-up levels") | **50** points |
| From `unlockLevel` up | **1000** points |

Warm-up levels for each ship:

| Ship | `unlockLevel` (warm-up levels end at it) |
|---|---|
| [Classic](Ship-Classic) / [Interceptor](Ship-Interceptor) / [Tanker](Ship-Tanker) | 0 (no warm-up levels) |
| [Phoenix](Ship-Phoenix) | 3 (Ashen Phoenix boss) |
| [Vortex](Ship-Vortex) | 5 (Maelstrom boss) |
| [Joker](Ship-Joker) | 10 |
| [Baby Dragon](Ship-Dragon) | 25 |

The points needed are computed as `lastLevelScore + threshold`, so no level is ever skipped. Points from a boss do not count towards a level-up ([Mech-Boss-Rewards](Mech-Boss-Rewards)).

## What happens on a level-up

- The HP is fully refilled.
- **Coins**: in warm-up levels = the level number; above that = `level × 10`.
- Enemy strength and spawn rate are updated by `difficultyForLevel` ([Damage-and-Difficulty](Damage-and-Difficulty)).
- A floating message "LEVEL UP! HP REFILL" appears (key `levelUpRefill`), with the `levelUpFx` effect, followed by a message showing the coins gained.
- **In education mode**: a question on every level-up. A wrong answer removes 15% of max HP, never going below 1 HP ([Education-Mode](Education-Mode)).

## Links

[Gameplay-Basics](Gameplay-Basics) · [Scoring](Scoring) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# رفع المستوى (Level-Up)

يُفحص رفع المستوى في كل إطار داخل الدالة `handleLevelUp()` (`js/main.js`).

## عتبة الرفع

تعتمد العتبة على كون المستوى الحالي أقل من `unlockLevel` الخاص بالسفينة (مستوى فتحها) أم لا:

| الوضع | النقاط المطلوبة للمستوى التالي |
|---|---|
| مستوى أدنى من `unlockLevel` ("مستويات الإحماء") | **50** نقطة |
| من `unlockLevel` فما فوق | **1000** نقطة |

مستويات الإحماء لكل سفينة:

| السفينة | `unlockLevel` (تنتهي عنده مستويات الإحماء) |
|---|---|
| [Classic](Ship-Classic) / [Interceptor](Ship-Interceptor) / [Tanker](Ship-Tanker) | 0 (لا توجد مستويات إحماء) |
| [Phoenix](Ship-Phoenix) | 3 (زعيم العنقاء الرمادية) |
| [Vortex](Ship-Vortex) | 5 (زعيم الدوامة الهائجة) |
| [Joker](Ship-Joker) | 10 |
| [Baby Dragon](Ship-Dragon) | 25 |

تُحسب النقاط المطلوبة كـ `lastLevelScore + threshold`، لذا لا يُفوَّت أي مستوى. لا تُحتسب النقاط القادمة من الزعيم نحو رفع المستوى ([Mech-Boss-Rewards](Mech-Boss-Rewards)).

## ماذا يحدث عند الرفع

- تُملأ الصحة بالكامل.
- **العملات**: في مستويات الإحماء = رقم المستوى؛ وفوق ذلك = `level × 10`.
- تُحدَّث قوة الأعداء ومعدل الظهور بواسطة `difficultyForLevel` ([Damage-and-Difficulty](Damage-and-Difficulty)).
- تظهر رسالة عائمة "ارتفع المستوى! صحة كاملة" (المفتاح `levelUpRefill`) مع التأثير `levelUpFx`، ثم رسالة بعدد العملات المكتسبة.
- **في الوضع التعليمي**: سؤال عند كل رفع مستوى. الإجابة الخاطئة تُنقص 15% من الصحة القصوى، دون أن تنزل عن 1 صحة ([Education-Mode](Education-Mode)).

## الروابط

[أساسيات اللعب](Gameplay-Basics) · [النقاط](Scoring) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Повышение уровня (Level-Up)

Повышение уровня проверяется в каждом кадре в функции `handleLevelUp()` (`js/main.js`).

## Порог

Порог зависит от того, ниже ли текущий уровень `unlockLevel` корабля (уровень его открытия):

| Режим | Очки для следующего уровня |
|---|---|
| Уровень ниже `unlockLevel` («разминочные уровни») | **50** очков |
| С `unlockLevel` и выше | **1000** очков |

Разминочные уровни каждого корабля:

| Корабль | `unlockLevel` (на нём заканчиваются разминочные уровни) |
|---|---|
| [Classic](Ship-Classic) / [Interceptor](Ship-Interceptor) / [Tanker](Ship-Tanker) | 0 (разминочных уровней нет) |
| [Phoenix](Ship-Phoenix) | 3 (босс Пепельный Феникс) |
| [Vortex](Ship-Vortex) | 5 (босс Мальстрём) |
| [Joker](Ship-Joker) | 10 |
| [Baby Dragon](Ship-Dragon) | 25 |

Нужные очки считаются как `lastLevelScore + threshold`, поэтому ни один уровень не «пропускается». Очки от босса не учитываются для повышения уровня ([Mech-Boss-Rewards](Mech-Boss-Rewards)).

## Что происходит при повышении

- HP полностью восстанавливается.
- **Монеты**: на разминочных уровнях = номер уровня; выше = `level × 10`.
- Сила врагов и частота появления обновляются через `difficultyForLevel` ([Damage-and-Difficulty](Damage-and-Difficulty)).
- Появляется всплывающее сообщение «НОВЫЙ УРОВЕНЬ! HP ВОССТАНОВЛЕНО» (ключ `levelUpRefill`) с эффектом `levelUpFx`, затем сообщение с полученными монетами.
- **В режиме обучения**: вопрос при каждом повышении уровня. Неправильный ответ отнимает 15% максимального HP, но не ниже 1 HP ([Education-Mode](Education-Mode)).

## Ссылки

[Основы игры](Gameplay-Basics) · [Очки](Scoring) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Passage de niveau (Level-Up)

Le passage de niveau est vérifié à chaque image dans la fonction `handleLevelUp()` (`js/main.js`).

## Le seuil

Le seuil dépend de la question de savoir si le niveau actuel est inférieur à l'`unlockLevel` du vaisseau (son niveau de déblocage) :

| Mode | Points nécessaires pour le niveau suivant |
|---|---|
| Niveau inférieur à `unlockLevel` (« niveaux d'échauffement ») | **50** points |
| À partir de `unlockLevel` | **1000** points |

Niveaux d'échauffement de chaque vaisseau :

| Vaisseau | `unlockLevel` (où s'arrêtent les niveaux d'échauffement) |
|---|---|
| [Classic](Ship-Classic) / [Interceptor](Ship-Interceptor) / [Tanker](Ship-Tanker) | 0 (aucun niveau d'échauffement) |
| [Phoenix](Ship-Phoenix) | 3 (boss Phénix de Cendre) |
| [Vortex](Ship-Vortex) | 5 (boss Maelström) |
| [Joker](Ship-Joker) | 10 |
| [Baby Dragon](Ship-Dragon) | 25 |

Les points nécessaires sont calculés comme `lastLevelScore + threshold`, donc aucun niveau n'est sauté. Les points venant d'un boss ne comptent pas pour le passage de niveau ([Mech-Boss-Rewards](Mech-Boss-Rewards)).

## Ce qui se passe au passage

- Les PV sont entièrement restaurés.
- **Pièces** : sur les niveaux d'échauffement = numéro du niveau ; au-delà = `level × 10`.
- La force des ennemis et la fréquence d'apparition sont mises à jour par `difficultyForLevel` ([Damage-and-Difficulty](Damage-and-Difficulty)).
- Un message flottant « NIVEAU SUPÉRIEUR ! PV RESTAURÉS » apparaît (clé `levelUpRefill`), avec l'effet `levelUpFx`, puis un message indiquant les pièces gagnées.
- **En mode éducation** : une question à chaque passage de niveau. Une mauvaise réponse retire 15 % des PV max, sans descendre sous 1 PV ([Education-Mode](Education-Mode)).

## Liens

[Bases du jeu](Gameplay-Basics) · [Score](Scoring) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Subida de nivel (Level-Up)

La subida de nivel se comprueba en cada fotograma en la función `handleLevelUp()` (`js/main.js`).

## El umbral

El umbral depende de si el nivel actual es menor que el `unlockLevel` de la nave (su nivel de desbloqueo):

| Modo | Puntos necesarios para el siguiente nivel |
|---|---|
| Nivel menor que `unlockLevel` ("niveles de calentamiento") | **50** puntos |
| Desde `unlockLevel` en adelante | **1000** puntos |

Niveles de calentamiento de cada nave:

| Nave | `unlockLevel` (donde terminan los niveles de calentamiento) |
|---|---|
| [Classic](Ship-Classic) / [Interceptor](Ship-Interceptor) / [Tanker](Ship-Tanker) | 0 (sin niveles de calentamiento) |
| [Phoenix](Ship-Phoenix) | 3 (jefe Fénix de Ceniza) |
| [Vortex](Ship-Vortex) | 5 (jefe Maelstrom) |
| [Joker](Ship-Joker) | 10 |
| [Baby Dragon](Ship-Dragon) | 25 |

Los puntos necesarios se calculan como `lastLevelScore + threshold`, así que ningún nivel se salta. Los puntos de un jefe no cuentan para la subida de nivel ([Mech-Boss-Rewards](Mech-Boss-Rewards)).

## Qué pasa al subir de nivel

- El HP se rellena por completo.
- **Monedas**: en los niveles de calentamiento = número del nivel; por encima = `level × 10`.
- La fuerza de los enemigos y la frecuencia de aparición se actualizan con `difficultyForLevel` ([Damage-and-Difficulty](Damage-and-Difficulty)).
- Aparece un mensaje flotante "¡SUBES DE NIVEL! VIDA RECUPERADA" (clave `levelUpRefill`) con el efecto `levelUpFx`, y después un mensaje con las monedas ganadas.
- **En modo educativo**: una pregunta en cada subida de nivel. Una respuesta incorrecta quita el 15 % del HP máximo, sin bajar de 1 HP ([Education-Mode](Education-Mode)).

## Enlaces

[Fundamentos](Gameplay-Basics) · [Puntuación](Scoring) · [Damage-and-Difficulty](Damage-and-Difficulty)
