# נזק וקושי (Damage and Difficulty)

הקושי עולה לאורך כל המשחק בשלוש דרכים: מהירות וספאון, נזק, וחיי יריבים. הפונקציות ב-`js/data.js`.

## מהירות וספאון: `difficultyForLevel(level)`

| שלבים | מכפיל מהירות (`mult`) | זמן בין ספאונים (`spawn`, מ"ש) |
|---|---|---|
| 1 עד 20 | `1 + (L−1) × 0.05` | `1500 − (L−1) × 40` |
| 20 עד 30 | מעבר חלק בין שני הקצוות | מעבר חלק |
| מ-30 ומעלה | `1 + (L−1) × 0.2` עד 6.8 בשלב 30, ואז `6.8 + 2.4 × (1 − e^(−(L−30)/260))` | `max(250, 1400 − (L−1) × 200)` |

מעל שלב 30 המהירות כמעט נעצרת (אסימפטוטה ~9.2), כדי שירי לא ידלגו על הספינה. הלחץ עובר לנזק.

## נזק: `dangerForLevel(level)`

- עד שלב 30: ×1.
- מעבר לכך: `1 + (L − 30) / 130`.
- דוגמאות: ~2× בשלב 150, ~4.6× בשלב 500, ~8.5× בשלב 1000.
- חל על **כל** נזק שהשחקן מקבל.

## חיי יריבים: `enemyHpScale(level)`

- עד שלב 30: ×1.
- מעבר לכך: `1 + (L − 30) / 220`.
- יריבים ב-HP בסיסי נמוך יותר בשלבים 1 עד 20 (×0.9), ורגילים מ-20 (×1.5).

## הקבוצה "מי יופיע"

ספאון במשחק:

| הגרלה | מה נוצר |
|---|---|
| 5% | [ברק](Mech-Lightning) |
| 10% | [בורגר](Mech-Burgers-and-Fat) |
| 40% | [אסטרואיד](Mech-Asteroids) |
| 45% | יריב (ראו למטה) |

- **יריבים קלאסיים** (Red, Orange, Green, Blue): משקל כל סוג תלוי בשלב. Green מופיע מהשלב המחושב 5, Blue מ-10, ו-Red נעלם מההגרלה מהשלב המחושב 10. בשלבים 1 עד 20 השלב המחושב הוא `שלב × 0.6`. ראו [Enemy-Red](Enemy-Red).
- **מעל שלב 30**: מתחילים להופיע סוגי יריבים חדשים, ב-15% מהספאונים בשלב 30 ועד 75% בשלב 1000. ראו [Enemy-Wasp](Enemy-Wasp) ואילך.
- **תקרת יריבים על המסך**: 70 במחשב, 35 בטלפון.

## התנגשויות

- יריב שנוגע בספינה: נזק 18 (שלבים עד 20) או 30, והיריב נעלם.
- אסטרואיד שנוגע בספינה: נזק 40 והאסטרואיד נעלם.
- כדור של יריב: לפי הערך שלו (ברירת מחדל 18).

## קישורים

[Gameplay-Basics](Gameplay-Basics) · [Level-Up](Level-Up) · [Bosses](Bosses)

---

# Damage and Difficulty (Damage and Difficulty)

Difficulty rises through the whole game in three ways: speed and spawn rate, damage, and enemy HP. The functions are in `js/data.js`.

## Speed and spawn: `difficultyForLevel(level)`

| Levels | Speed multiplier (`mult`) | Time between spawns (`spawn`, ms) |
|---|---|---|
| 1 to 20 | `1 + (L−1) × 0.05` | `1500 − (L−1) × 40` |
| 20 to 30 | smooth transition between the two ends | smooth transition |
| 30 and up | `1 + (L−1) × 0.2` up to 6.8 at level 30, then `6.8 + 2.4 × (1 − e^(−(L−30)/260))` | `max(250, 1400 − (L−1) × 200)` |

Above level 30 the speed almost stops growing (asymptote ~9.2), so bullets do not skip over the ship. From there the pressure moves to damage.

## Damage: `dangerForLevel(level)`

- Up to level 30: ×1.
- Beyond that: `1 + (L − 30) / 130`.
- Examples: ~2× at level 150, ~4.6× at level 500, ~8.5× at level 1000.
- Applies to **all** damage the player takes.

## Enemy HP: `enemyHpScale(level)`

- Up to level 30: ×1.
- Beyond that: `1 + (L − 30) / 220`.
- Enemies have lower base HP in levels 1 to 20 (×0.9), and normal HP from level 20 (×1.5).

## Who appears: the draw

Spawns in the game:

| Chance | What is created |
|---|---|
| 5% | [Lightning](Mech-Lightning) |
| 10% | [Burger](Mech-Burgers-and-Fat) |
| 40% | [Asteroid](Mech-Asteroids) |
| 45% | An enemy (see below) |

- **Classic enemies** (Red, Orange, Green, Blue): the weight of each type depends on the level. Green appears from the computed level 5, Blue from 10, and Red leaves the draw from the computed level 10. In levels 1 to 20 the computed level is `level × 0.6`. See [Enemy-Red](Enemy-Red).
- **Above level 30**: new enemy types start appearing, in 15% of spawns at level 30 and up to 75% at level 1000. See [Enemy-Wasp](Enemy-Wasp) and onward.
- **Enemy cap on screen**: 70 on a computer, 35 on a phone.

## Collisions

- An enemy that touches the ship: 18 damage (levels up to 20) or 30, and the enemy disappears.
- An asteroid that touches the ship: 40 damage, and the asteroid disappears.
- An enemy bullet: its own value (default 18).

## Links

[Gameplay-Basics](Gameplay-Basics) · [Level-Up](Level-Up) · [Bosses](Bosses)

---

# الصعوبة والضرر (Damage and Difficulty)

تزداد الصعوبة طوال اللعبة بثلاث طرق: السرعة ومعدل الظهور، والضرر، وصحة الأعداء. الدوال موجودة في `js/data.js`.

## السرعة ومعدل الظهور: `difficultyForLevel(level)`

| المراحل | مضاعف السرعة (`mult`) | الزمن بين الظهورات (`spawn`، ms) |
|---|---|---|
| 1 إلى 20 | `1 + (L−1) × 0.05` | `1500 − (L−1) × 40` |
| 20 إلى 30 | انتقال سلس بين الطرفين | انتقال سلس |
| 30 فما فوق | `1 + (L−1) × 0.2` حتى 6.8 عند المرحلة 30، ثم `6.8 + 2.4 × (1 − e^(−(L−30)/260))` | `max(250, 1400 − (L−1) × 200)` |

فوق المرحلة 30 تكاد السرعة تتوقف عن الزيادة (حد ثابت نحو 9.2)، حتى لا تتخطى الرصاصات السفينة. من تلك النقطة ينتقل الضغط إلى الضرر.

## الضرر: `dangerForLevel(level)`

- حتى المرحلة 30: ×1.
- بعد ذلك: `1 + (L − 30) / 130`.
- أمثلة: نحو ×2 في المرحلة 150، ونحو ×4.6 في المرحلة 500، ونحو ×8.5 في المرحلة 1000.
- يسري على **كل** ضرر يتلقاه اللاعب.

## صحة الأعداء: `enemyHpScale(level)`

- حتى المرحلة 30: ×1.
- بعد ذلك: `1 + (L − 30) / 220`.
- للأعداء صحة أساسية أقل في المراحل 1 إلى 20 (×0.9)، وعادية من المرحلة 20 (×1.5).

## من يظهر: القرعة

الظهور في اللعبة:

| الاحتمال | ما الذي يُنشأ |
|---|---|
| 5% | [البرق](Mech-Lightning) |
| 10% | [البرغر](Mech-Burgers-and-Fat) |
| 40% | [كويكب](Mech-Asteroids) |
| 45% | عدو (انظر أدناه) |

- **الأعداء الكلاسيكيون** (Red، Orange، Green، Blue): وزن كل نوع يعتمد على المرحلة. يظهر Green من المرحلة المحسوبة 5، ويظهر Blue من 10، ويخرج Red من القرعة من المرحلة المحسوبة 10. في المراحل 1 إلى 20 تكون المرحلة المحسوبة `المرحلة × 0.6`. انظر [Enemy-Red](Enemy-Red).
- **فوق المرحلة 30**: تبدأ أنواع أعداء جديدة بالظهور، في 15% من الظهورات عند المرحلة 30 وحتى 75% عند المرحلة 1000. انظر [Enemy-Wasp](Enemy-Wasp) وما بعده.
- **حد الأعداء على الشاشة**: 70 على الحاسوب، و35 على الهاتف.

## الاصطدامات

- عدو يلمس السفينة: ضرر 18 (حتى المرحلة 20) أو 30، ويختفي العدو.
- كويكب يلمس السفينة: ضرر 40، ويختفي الكويكب.
- رصاصة عدو: قيمتها الخاصة (الافتراضي 18).

## الروابط

[أساسيات اللعب](Gameplay-Basics) · [رفع المستوى](Level-Up) · [الزعماء](Bosses)

---

# Урон и сложность (Damage and Difficulty)

Сложность растёт на протяжении всей игры тремя способами: скорость и частота появления, урон и здоровье врагов. Функции находятся в `js/data.js`.

## Скорость и появление: `difficultyForLevel(level)`

| Уровни | Множитель скорости (`mult`) | Время между появлениями (`spawn`, мс) |
|---|---|---|
| с 1 по 20 | `1 + (L−1) × 0.05` | `1500 − (L−1) × 40` |
| с 20 по 30 | плавный переход между двумя границами | плавный переход |
| от 30 и выше | `1 + (L−1) × 0.2` до 6.8 на уровне 30, затем `6.8 + 2.4 × (1 − e^(−(L−30)/260))` | `max(250, 1400 − (L−1) × 200)` |

Выше уровня 30 скорость почти перестаёт расти (асимптота ~9.2), чтобы пули не пролетали мимо корабля. Дальше давление переходит на урон.

## Урон: `dangerForLevel(level)`

- До уровня 30: ×1.
- Дальше: `1 + (L − 30) / 130`.
- Примеры: ~2× на уровне 150, ~4.6× на уровне 500, ~8.5× на уровне 1000.
- Действует на **весь** урон, который получает игрок.

## Здоровье врагов: `enemyHpScale(level)`

- До уровня 30: ×1.
- Дальше: `1 + (L − 30) / 220`.
- На уровнях 1–20 у врагов меньше базового HP (×0.9), а с уровня 20 — обычное (×1.5).

## Кто появится: жеребьёвка

Появления в игре:

| Шанс | Что создаётся |
|---|---|
| 5% | [Молния](Mech-Lightning) |
| 10% | [Бургер](Mech-Burgers-and-Fat) |
| 40% | [Астероид](Mech-Asteroids) |
| 45% | Враг (см. ниже) |

- **Классические враги** (Red, Orange, Green, Blue): вес каждого типа зависит от уровня. Green появляется с расчётного уровня 5, Blue — с 10, а Red выходит из жеребьёвки с расчётного уровня 10. На уровнях 1–20 расчётный уровень равен `уровень × 0.6`. См. [Enemy-Red](Enemy-Red).
- **Выше уровня 30**: начинают появляться новые типы врагов — в 15% появлений на уровне 30 и до 75% на уровне 1000. См. [Enemy-Wasp](Enemy-Wasp) и далее.
- **Лимит врагов на экране**: 70 на компьютере, 35 на телефоне.

## Столкновения

- Враг касается корабля: урон 18 (до уровня 20) или 30, враг исчезает.
- Астероид касается корабля: урон 40, астероид исчезает.
- Пуля врага: её собственное значение (по умолчанию 18).

## Ссылки

[Основы игры](Gameplay-Basics) · [Повышение уровня](Level-Up) · [Боссы](Bosses)

---

# Dégâts et difficulté (Damage and Difficulty)

La difficulté augmente tout au long de la partie de trois façons : vitesse et fréquence d'apparition, dégâts et PV des ennemis. Les fonctions se trouvent dans `js/data.js`.

## Vitesse et apparition : `difficultyForLevel(level)`

| Niveaux | Multiplicateur de vitesse (`mult`) | Délai entre apparitions (`spawn`, ms) |
|---|---|---|
| 1 à 20 | `1 + (L−1) × 0.05` | `1500 − (L−1) × 40` |
| 20 à 30 | transition douce entre les deux bornes | transition douce |
| 30 et plus | `1 + (L−1) × 0.2` jusqu'à 6.8 au niveau 30, puis `6.8 + 2.4 × (1 − e^(−(L−30)/260))` | `max(250, 1400 − (L−1) × 200)` |

Au-delà du niveau 30, la vitesse n'augmente presque plus (asymptote ~9.2), afin que les balles ne sautent pas par-dessus le vaisseau. La pression passe alors aux dégâts.

## Dégâts : `dangerForLevel(level)`

- Jusqu'au niveau 30 : ×1.
- Au-delà : `1 + (L − 30) / 130`.
- Exemples : ~2× au niveau 150, ~4.6× au niveau 500, ~8.5× au niveau 1000.
- S'applique à **tous** les dégâts subis par le joueur.

## PV des ennemis : `enemyHpScale(level)`

- Jusqu'au niveau 30 : ×1.
- Au-delà : `1 + (L − 30) / 220`.
- Les ennemis ont des PV de base plus faibles aux niveaux 1 à 20 (×0.9), puis normaux à partir du niveau 20 (×1.5).

## Qui apparaît : le tirage

Apparitions dans le jeu :

| Probabilité | Ce qui est créé |
|---|---|
| 5 % | [Éclair](Mech-Lightning) |
| 10 % | [Burger](Mech-Burgers-and-Fat) |
| 40 % | [Astéroïde](Mech-Asteroids) |
| 45 % | Un ennemi (voir ci-dessous) |

- **Ennemis classiques** (Red, Orange, Green, Blue) : le poids de chaque type dépend du niveau. Green apparaît à partir du niveau calculé 5, Blue à partir de 10, et Red sort du tirage à partir du niveau calculé 10. Aux niveaux 1 à 20, le niveau calculé vaut `niveau × 0.6`. Voir [Enemy-Red](Enemy-Red).
- **Au-delà du niveau 30** : de nouveaux types d'ennemis apparaissent, dans 15 % des apparitions au niveau 30, jusqu'à 75 % au niveau 1000. Voir [Enemy-Wasp](Enemy-Wasp) et suivants.
- **Limite d'ennemis à l'écran** : 70 sur ordinateur, 35 sur téléphone.

## Collisions

- Un ennemi touche le vaisseau : 18 dégâts (jusqu'au niveau 20) ou 30, et l'ennemi disparaît.
- Un astéroïde touche le vaisseau : 40 dégâts, et l'astéroïde disparaît.
- Une balle ennemie : sa valeur propre (par défaut 18).

## Liens

[Bases du jeu](Gameplay-Basics) · [Passage de niveau](Level-Up) · [Boss](Bosses)

---

# Daño y dificultad (Damage and Difficulty)

La dificultad sube durante todo el juego de tres formas: velocidad y frecuencia de aparición, daño y vida de los enemigos. Las funciones están en `js/data.js`.

## Velocidad y aparición: `difficultyForLevel(level)`

| Niveles | Multiplicador de velocidad (`mult`) | Tiempo entre apariciones (`spawn`, ms) |
|---|---|---|
| 1 a 20 | `1 + (L−1) × 0.05` | `1500 − (L−1) × 40` |
| 20 a 30 | transición suave entre los dos extremos | transición suave |
| 30 en adelante | `1 + (L−1) × 0.2` hasta 6.8 en el nivel 30, y luego `6.8 + 2.4 × (1 − e^(−(L−30)/260))` | `max(250, 1400 − (L−1) × 200)` |

Por encima del nivel 30 la velocidad casi deja de crecer (asíntota ~9.2), para que las balas no salten por encima de la nave. A partir de ahí la presión pasa al daño.

## Daño: `dangerForLevel(level)`

- Hasta el nivel 30: ×1.
- A partir de ahí: `1 + (L − 30) / 130`.
- Ejemplos: ~2× en el nivel 150, ~4.6× en el nivel 500, ~8.5× en el nivel 1000.
- Se aplica a **todo** el daño que recibe el jugador.

## Vida de los enemigos: `enemyHpScale(level)`

- Hasta el nivel 30: ×1.
- A partir de ahí: `1 + (L − 30) / 220`.
- Los enemigos tienen menos vida base en los niveles 1 a 20 (×0.9), y normal desde el nivel 20 (×1.5).

## Quién aparece: el sorteo

Apariciones en el juego:

| Probabilidad | Qué se crea |
|---|---|
| 5 % | [Rayo](Mech-Lightning) |
| 10 % | [Hamburguesa](Mech-Burgers-and-Fat) |
| 40 % | [Asteroide](Mech-Asteroids) |
| 45 % | Un enemigo (ver abajo) |

- **Enemigos clásicos** (Red, Orange, Green, Blue): el peso de cada tipo depende del nivel. Green aparece desde el nivel calculado 5, Blue desde el 10, y Red sale del sorteo desde el nivel calculado 10. En los niveles 1 a 20 el nivel calculado es `nivel × 0.6`. Ver [Enemy-Red](Enemy-Red).
- **Por encima del nivel 30**: empiezan a aparecer nuevos tipos de enemigos, en el 15 % de las apariciones en el nivel 30 y hasta el 75 % en el nivel 1000. Ver [Enemy-Wasp](Enemy-Wasp) y siguientes.
- **Límite de enemigos en pantalla**: 70 en ordenador, 35 en teléfono.

## Colisiones

- Un enemigo toca la nave: 18 de daño (hasta el nivel 20) o 30, y el enemigo desaparece.
- Un asteroide toca la nave: 40 de daño, y el asteroide desaparece.
- Una bala enemiga: su valor propio (predeterminado 18).

## Enlaces

[Fundamentos](Gameplay-Basics) · [Subida de nivel](Level-Up) · [Jefes](Bosses)
