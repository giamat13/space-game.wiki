# עליית שלב (Level-Up)

עליית שלב נבדקת בכל פריים בפונקציה `handleLevelUp()` (`js/main.js`).

## הסף לעלייה

הסף תלוי אם השלב הנוכחי קטן מ-`startingLevel` של הספינה:

| מצב | ניקוד נדרש לשלב הבא |
|---|---|
| שלב נמוך מ-`startingLevel` ("שלבי חימום") | **100** נקודות |
| מעל `startingLevel` | **1000** נקודות |

`startingLevel` = `max(1, unlockLevel − ceil(unlockLevel / 3))`. לכל ספינה:

| ספינה | `unlockLevel` | `startingLevel` |
|---|---|---|
| [Classic](Ship-Classic) / [Interceptor](Ship-Interceptor) / [Tanker](Ship-Tanker) | 0 | 1 |
| [Phoenix](Ship-Phoenix) | 3 | 2 |
| [Vortex](Ship-Vortex) | 5 | 3 |
| [Joker](Ship-Joker) | 10 | 6 |
| [Baby Dragon](Ship-Dragon) | 25 | 16 |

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

The threshold depends on whether the current level is below the ship's `startingLevel`:

| Mode | Points needed for the next level |
|---|---|
| Level below `startingLevel` ("warm-up levels") | **100** points |
| Above `startingLevel` | **1000** points |

`startingLevel` = `max(1, unlockLevel − ceil(unlockLevel / 3))`. For each ship:

| Ship | `unlockLevel` | `startingLevel` |
|---|---|---|
| [Classic](Ship-Classic) / [Interceptor](Ship-Interceptor) / [Tanker](Ship-Tanker) | 0 | 1 |
| [Phoenix](Ship-Phoenix) | 3 | 2 |
| [Vortex](Ship-Vortex) | 5 | 3 |
| [Joker](Ship-Joker) | 10 | 6 |
| [Baby Dragon](Ship-Dragon) | 25 | 16 |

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

تعتمد العتبة على كون المستوى الحالي أقل من `startingLevel` الخاص بالسفينة أم لا:

| الوضع | النقاط المطلوبة للمستوى التالي |
|---|---|
| مستوى أدنى من `startingLevel` ("مستويات الإحماء") | **100** نقطة |
| أعلى من `startingLevel` | **1000** نقطة |

`startingLevel` = `max(1, unlockLevel − ceil(unlockLevel / 3))`. لكل سفينة:

| السفينة | `unlockLevel` | `startingLevel` |
|---|---|---|
| [Classic](Ship-Classic) / [Interceptor](Ship-Interceptor) / [Tanker](Ship-Tanker) | 0 | 1 |
| [Phoenix](Ship-Phoenix) | 3 | 2 |
| [Vortex](Ship-Vortex) | 5 | 3 |
| [Joker](Ship-Joker) | 10 | 6 |
| [Baby Dragon](Ship-Dragon) | 25 | 16 |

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

Порог зависит от того, ниже ли текущий уровень `startingLevel` корабля:

| Режим | Очки для следующего уровня |
|---|---|
| Уровень ниже `startingLevel` («разминочные уровни») | **100** очков |
| Выше `startingLevel` | **1000** очков |

`startingLevel` = `max(1, unlockLevel − ceil(unlockLevel / 3))`. Для каждого корабля:

| Корабль | `unlockLevel` | `startingLevel` |
|---|---|---|
| [Classic](Ship-Classic) / [Interceptor](Ship-Interceptor) / [Tanker](Ship-Tanker) | 0 | 1 |
| [Phoenix](Ship-Phoenix) | 3 | 2 |
| [Vortex](Ship-Vortex) | 5 | 3 |
| [Joker](Ship-Joker) | 10 | 6 |
| [Baby Dragon](Ship-Dragon) | 25 | 16 |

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

Le seuil dépend de la question de savoir si le niveau actuel est inférieur au `startingLevel` du vaisseau :

| Mode | Points nécessaires pour le niveau suivant |
|---|---|
| Niveau inférieur au `startingLevel` (« niveaux d'échauffement ») | **100** points |
| Au-dessus du `startingLevel` | **1000** points |

`startingLevel` = `max(1, unlockLevel − ceil(unlockLevel / 3))`. Pour chaque vaisseau :

| Vaisseau | `unlockLevel` | `startingLevel` |
|---|---|---|
| [Classic](Ship-Classic) / [Interceptor](Ship-Interceptor) / [Tanker](Ship-Tanker) | 0 | 1 |
| [Phoenix](Ship-Phoenix) | 3 | 2 |
| [Vortex](Ship-Vortex) | 5 | 3 |
| [Joker](Ship-Joker) | 10 | 6 |
| [Baby Dragon](Ship-Dragon) | 25 | 16 |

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

El umbral depende de si el nivel actual es menor que el `startingLevel` de la nave:

| Modo | Puntos necesarios para el siguiente nivel |
|---|---|
| Nivel menor que `startingLevel` ("niveles de calentamiento") | **100** puntos |
| Por encima de `startingLevel` | **1000** puntos |

`startingLevel` = `max(1, unlockLevel − ceil(unlockLevel / 3))`. Para cada nave:

| Nave | `unlockLevel` | `startingLevel` |
|---|---|---|
| [Classic](Ship-Classic) / [Interceptor](Ship-Interceptor) / [Tanker](Ship-Tanker) | 0 | 1 |
| [Phoenix](Ship-Phoenix) | 3 | 2 |
| [Vortex](Ship-Vortex) | 5 | 3 |
| [Joker](Ship-Joker) | 10 | 6 |
| [Baby Dragon](Ship-Dragon) | 25 | 16 |

Los puntos necesarios se calculan como `lastLevelScore + threshold`, así que ningún nivel se salta. Los puntos de un jefe no cuentan para la subida de nivel ([Mech-Boss-Rewards](Mech-Boss-Rewards)).

## Qué pasa al subir de nivel

- El HP se rellena por completo.
- **Monedas**: en los niveles de calentamiento = número del nivel; por encima = `level × 10`.
- La fuerza de los enemigos y la frecuencia de aparición se actualizan con `difficultyForLevel` ([Damage-and-Difficulty](Damage-and-Difficulty)).
- Aparece un mensaje flotante "¡SUBES DE NIVEL! VIDA RECUPERADA" (clave `levelUpRefill`) con el efecto `levelUpFx`, y después un mensaje con las monedas ganadas.
- **En modo educativo**: una pregunta en cada subida de nivel. Una respuesta incorrecta quita el 15 % del HP máximo, sin bajar de 1 HP ([Education-Mode](Education-Mode)).

## Enlaces

[Fundamentos](Gameplay-Basics) · [Puntuación](Scoring) · [Damage-and-Difficulty](Damage-and-Difficulty)
