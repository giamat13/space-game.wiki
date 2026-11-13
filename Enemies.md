# יריבים (Enemies)

כל היריבים במשחק, לפי סדר ההופעה. נתוני הבסיס נלקחים מ-`js/systems.js` (ארבעת הקלאסיים) ומ-`js/enemy-types.js` (כל השאר).

## ארבעת הקלאסיים (מהשלב הראשון)

- [Red](Enemy-Red) (אדום)
- [Orange](Enemy-Orange) (כתום)
- [Green](Enemy-Green) (ירוק)
- [Blue](Enemy-Blue) (כחול)

## 14 סוגים חדשים (משלב 30 עד 850)

| שלב | יריב | | שלב | יריב |
|---|---|---|---|---|
| 30 | [Wasp](Enemy-Wasp) | | 340 | [Carrier](Enemy-Carrier) |
| 60 | [Splitter](Enemy-Splitter) | | 400 | [Orbiter](Enemy-Orbiter) |
| 90 | [Warden](Enemy-Warden) | | 480 | [Leech](Enemy-Leech) |
| 120 | [Sniper](Enemy-Sniper) | | 600 | [Juggernaut](Enemy-Juggernaut) |
| 150 | [Diver](Enemy-Diver) | | 720 | [Swarm](Enemy-Swarm) |
| 190 | [Medic](Enemy-Medic) | | 850 | [Wraith](Enemy-Wraith) |
| 230 | [Layer](Enemy-Layer) | | | |
| 280 | [Phase](Enemy-Phase) | | | |

יריבים נוספים שנוצרים רק על ידי יריבים אחרים: [Shard](Enemy-Shard) (מ-Splitter) ו-[Fighter](Enemy-Fighter) (מ-Carrier).

## ELITE

מעל שלב 500 כל יריב חדש יכול להופיע כ-[Elite](Enemy-Elite).

## איך נבחר יריב בספאון

- מעל שלב 30: 15% מהספאונים הם סוגים חדשים בשלב 30, ו-75% בשלב 1000. ראו [Damage-and-Difficulty](Damage-and-Difficulty).
- מבין הסוגים שזמינים לשלב, הסוגים החדשים מקבלים משקל גבוה יותר לזמן קצר, כדי שכל סוג יקבל את הרגע שלו.
- יריבים בקבוצה: [Swarm](Enemy-Swarm) (5 יחד) ו-Carrier (משגר קרב).

## קישורים

[Bosses](Bosses) · [Scoring](Scoring) · [Enemy-Elite](Enemy-Elite)

---

# Enemies (Enemies)

Every enemy in the game, in order of appearance. The base data comes from `js/systems.js` (the four classics) and `js/enemy-types.js` (all the others).

## The four classics (from the first level)

- [Red](Enemy-Red)
- [Orange](Enemy-Orange)
- [Green](Enemy-Green)
- [Blue](Enemy-Blue)

## 14 new types (from level 30 to 850)

| Level | Enemy | | Level | Enemy |
|---|---|---|---|---|
| 30 | [Wasp](Enemy-Wasp) | | 340 | [Carrier](Enemy-Carrier) |
| 60 | [Splitter](Enemy-Splitter) | | 400 | [Orbiter](Enemy-Orbiter) |
| 90 | [Warden](Enemy-Warden) | | 480 | [Leech](Enemy-Leech) |
| 120 | [Sniper](Enemy-Sniper) | | 600 | [Juggernaut](Enemy-Juggernaut) |
| 150 | [Diver](Enemy-Diver) | | 720 | [Swarm](Enemy-Swarm) |
| 190 | [Medic](Enemy-Medic) | | 850 | [Wraith](Enemy-Wraith) |
| 230 | [Layer](Enemy-Layer) | | | |
| 280 | [Phase](Enemy-Phase) | | | |

Additional enemies that are created only by other enemies: [Shard](Enemy-Shard) (from Splitter) and [Fighter](Enemy-Fighter) (from Carrier).

## ELITE

Above level 500, every new enemy can appear as an [Elite](Enemy-Elite).

## How an enemy is chosen at spawn

- Above level 30: 15% of spawns are new types at level 30, and 75% at level 1000. See [Damage-and-Difficulty](Damage-and-Difficulty).
- Among the types available at the level, the new types get a higher weight for a short time, so every type gets its moment.
- Enemies that come in groups: [Swarm](Enemy-Swarm) (5 together) and Carrier (launches fighters).

## Links

[Bosses](Bosses) · [Scoring](Scoring) · [Enemy-Elite](Enemy-Elite)

---

# الأعداء (Enemies)

كل الأعداء في اللعبة، بحسب ترتيب ظهورهم. البيانات الأساسية مأخوذة من `js/systems.js` (الأربعة الكلاسيكيون) ومن `js/enemy-types.js` (كل الباقين).

## الأربعة الكلاسيكيون (من المرحلة الأولى)

- [Red](Enemy-Red) (أحمر)
- [Orange](Enemy-Orange) (برتقالي)
- [Green](Enemy-Green) (أخضر)
- [Blue](Enemy-Blue) (أزرق)

## 14 نوعًا جديدًا (من المرحلة 30 حتى 850)

| المرحلة | العدو | | المرحلة | العدو |
|---|---|---|---|---|
| 30 | [Wasp](Enemy-Wasp) | | 340 | [Carrier](Enemy-Carrier) |
| 60 | [Splitter](Enemy-Splitter) | | 400 | [Orbiter](Enemy-Orbiter) |
| 90 | [Warden](Enemy-Warden) | | 480 | [Leech](Enemy-Leech) |
| 120 | [Sniper](Enemy-Sniper) | | 600 | [Juggernaut](Enemy-Juggernaut) |
| 150 | [Diver](Enemy-Diver) | | 720 | [Swarm](Enemy-Swarm) |
| 190 | [Medic](Enemy-Medic) | | 850 | [Wraith](Enemy-Wraith) |
| 230 | [Layer](Enemy-Layer) | | | |
| 280 | [Phase](Enemy-Phase) | | | |

أعداء إضافيون لا يُنشئهم إلا أعداء آخرون: [Shard](Enemy-Shard) (من Splitter) و[Fighter](Enemy-Fighter) (من Carrier).

## ELITE

فوق المرحلة 500 يمكن أن يظهر كل عدو جديد كـ[Elite](Enemy-Elite).

## كيف يُختار العدو عند الظهور

- فوق المرحلة 30: 15% من الظهورات أنواع جديدة عند المرحلة 30، و75% عند المرحلة 1000. انظر [Damage-and-Difficulty](Damage-and-Difficulty).
- من بين الأنواع المتاحة للمرحلة، تحصل الأنواع الجديدة على وزن أعلى لفترة قصيرة، حتى يحصل كل نوع على لحظته.
- أعداء يظهرون في مجموعات: [Swarm](Enemy-Swarm) (5 معًا) و Carrier (يطلق مقاتلين).

## الروابط

[الزعماء](Bosses) · [Scoring](Scoring) · [Enemy-Elite](Enemy-Elite)

---

# Враги (Enemies)

Все враги игры в порядке появления. Базовые данные берутся из `js/systems.js` (четыре классических) и `js/enemy-types.js` (все остальные).

## Четыре классических (с первого уровня)

- [Red](Enemy-Red) (красный)
- [Orange](Enemy-Orange) (оранжевый)
- [Green](Enemy-Green) (зелёный)
- [Blue](Enemy-Blue) (синий)

## 14 новых типов (с уровня 30 по 850)

| Уровень | Враг | | Уровень | Враг |
|---|---|---|---|---|
| 30 | [Wasp](Enemy-Wasp) | | 340 | [Carrier](Enemy-Carrier) |
| 60 | [Splitter](Enemy-Splitter) | | 400 | [Orbiter](Enemy-Orbiter) |
| 90 | [Warden](Enemy-Warden) | | 480 | [Leech](Enemy-Leech) |
| 120 | [Sniper](Enemy-Sniper) | | 600 | [Juggernaut](Enemy-Juggernaut) |
| 150 | [Diver](Enemy-Diver) | | 720 | [Swarm](Enemy-Swarm) |
| 190 | [Medic](Enemy-Medic) | | 850 | [Wraith](Enemy-Wraith) |
| 230 | [Layer](Enemy-Layer) | | | |
| 280 | [Phase](Enemy-Phase) | | | |

Дополнительные враги, которых создают только другие враги: [Shard](Enemy-Shard) (от Splitter) и [Fighter](Enemy-Fighter) (от Carrier).

## ELITE

Выше уровня 500 любой новый враг может появиться как [Elite](Enemy-Elite).

## Как выбирается враг при появлении

- Выше уровня 30: 15% появлений — новые типы на уровне 30, и 75% — на уровне 1000. См. [Damage-and-Difficulty](Damage-and-Difficulty).
- Среди типов, доступных на уровне, новые получают больший вес на короткое время, чтобы у каждого типа был свой момент.
- Враги, которые появляются группами: [Swarm](Enemy-Swarm) (5 вместе) и Carrier (запускает истребители).

## Ссылки

[Боссы](Bosses) · [Очки](Scoring) · [Enemy-Elite](Enemy-Elite)

---

# Ennemis (Enemies)

Tous les ennemis du jeu, dans l'ordre d'apparition. Les données de base proviennent de `js/systems.js` (les quatre classiques) et de `js/enemy-types.js` (tous les autres).

## Les quatre classiques (dès le premier niveau)

- [Red](Enemy-Red) (rouge)
- [Orange](Enemy-Orange) (orange)
- [Green](Enemy-Green) (vert)
- [Blue](Enemy-Blue) (bleu)

## 14 nouveaux types (du niveau 30 au niveau 850)

| Niveau | Ennemi | | Niveau | Ennemi |
|---|---|---|---|---|
| 30 | [Wasp](Enemy-Wasp) | | 340 | [Carrier](Enemy-Carrier) |
| 60 | [Splitter](Enemy-Splitter) | | 400 | [Orbiter](Enemy-Orbiter) |
| 90 | [Warden](Enemy-Warden) | | 480 | [Leech](Enemy-Leech) |
| 120 | [Sniper](Enemy-Sniper) | | 600 | [Juggernaut](Enemy-Juggernaut) |
| 150 | [Diver](Enemy-Diver) | | 720 | [Swarm](Enemy-Swarm) |
| 190 | [Medic](Enemy-Medic) | | 850 | [Wraith](Enemy-Wraith) |
| 230 | [Layer](Enemy-Layer) | | | |
| 280 | [Phase](Enemy-Phase) | | | |

Ennemis supplémentaires créés uniquement par d'autres ennemis : [Shard](Enemy-Shard) (issu du Splitter) et [Fighter](Enemy-Fighter) (issu du Carrier).

## ELITE

Au-delà du niveau 500, chaque nouvel ennemi peut apparaître en [Elite](Enemy-Elite).

## Comment un ennemi est choisi à l'apparition

- Au-delà du niveau 30 : 15 % des apparitions sont des nouveaux types au niveau 30, et 75 % au niveau 1000. Voir [Damage-and-Difficulty](Damage-and-Difficulty).
- Parmi les types disponibles au niveau, les nouveaux types reçoivent un poids plus élevé pendant un court moment, pour que chaque type ait son heure.
- Ennemis qui arrivent en groupe : [Swarm](Enemy-Swarm) (5 ensemble) et Carrier (lance des chasseurs).

## Liens

[Boss](Bosses) · [Score](Scoring) · [Enemy-Elite](Enemy-Elite)

---

# Enemigos (Enemies)

Todos los enemigos del juego, en orden de aparición. Los datos base proceden de `js/systems.js` (los cuatro clásicos) y de `js/enemy-types.js` (todos los demás).

## Los cuatro clásicos (desde el primer nivel)

- [Red](Enemy-Red) (rojo)
- [Orange](Enemy-Orange) (naranja)
- [Green](Enemy-Green) (verde)
- [Blue](Enemy-Blue) (azul)

## 14 tipos nuevos (del nivel 30 al 850)

| Nivel | Enemigo | | Nivel | Enemigo |
|---|---|---|---|---|
| 30 | [Wasp](Enemy-Wasp) | | 340 | [Carrier](Enemy-Carrier) |
| 60 | [Splitter](Enemy-Splitter) | | 400 | [Orbiter](Enemy-Orbiter) |
| 90 | [Warden](Enemy-Warden) | | 480 | [Leech](Enemy-Leech) |
| 120 | [Sniper](Enemy-Sniper) | | 600 | [Juggernaut](Enemy-Juggernaut) |
| 150 | [Diver](Enemy-Diver) | | 720 | [Swarm](Enemy-Swarm) |
| 190 | [Medic](Enemy-Medic) | | 850 | [Wraith](Enemy-Wraith) |
| 230 | [Layer](Enemy-Layer) | | | |
| 280 | [Phase](Enemy-Phase) | | | |

Enemigos adicionales que solo crean otros enemigos: [Shard](Enemy-Shard) (desde Splitter) y [Fighter](Enemy-Fighter) (desde Carrier).

## ELITE

Por encima del nivel 500, cualquier enemigo nuevo puede aparecer como [Elite](Enemy-Elite).

## Cómo se elige un enemigo al aparecer

- Por encima del nivel 30: el 15 % de las apariciones son tipos nuevos en el nivel 30, y el 75 % en el nivel 1000. Ver [Damage-and-Difficulty](Damage-and-Difficulty).
- Entre los tipos disponibles en el nivel, los nuevos tienen un peso mayor durante un tiempo corto, para que cada tipo tenga su momento.
- Enemigos que aparecen en grupo: [Swarm](Enemy-Swarm) (5 juntos) y Carrier (lanza cazas).

## Enlaces

[Jefes](Bosses) · [Puntuación](Scoring) · [Enemy-Elite](Enemy-Elite)
