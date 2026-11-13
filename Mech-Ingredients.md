# מכניקה: רכיבי המבורגר (Ingredients)

**מוגדר ב:** `js/systems.js` (`spawnIngredients`), `js/updates.js` (`updateIngredients`).

## מה זה

כשיורים בבורגר ומורידים אותו ל-0 HP, נופלים **4 רכיבים**, אחד מכל סוג:

| רכיב | צבע |
|---|---|
| Cheese (גבינה) | `#f1c40f` |
| Tomato (עגבנייה) | `#e74c3c` |
| Lettuce (חסה) | `#27ae60` |
| Patty (קציצה) | `#6d4c41` |

- נופלים עם מהירות אופקית אקראית קטנה ומהירות אנכית של 2 עד 4.
- **נאספים** על ידי מגע עם הספינה: **+5 HP** לכל רכיב (עד ה-HP המרבי).
- רכיב שיורד מתחתית המסך נעלם בלי אפקט.

## קשר לשאר המשחק

- ה-4 רכיבים נותנים ריפוי קטן, אבל הערך המשמעותי הוא שהם מבטיחים שהבורגר עצמו נשאר רווחי: מהירייה נקבל 75 נקודות, ריפוי של 15%, ו-20 HP מהרכיבים (4 × 5).
- ריפוי הרכיבים לא משפיע על ההשמנה ([Mech-Burgers-and-Fat](Mech-Burgers-and-Fat)).

## קישורים

[Pickups](Pickups) · [Mech-Burgers-and-Fat](Mech-Burgers-and-Fat) · [Scoring](Scoring)

---

# Mechanic: Burger Ingredients (Ingredients)

**Defined in:** `js/systems.js` (`spawnIngredients`), `js/updates.js` (`updateIngredients`).

## What it is

When a burger is shot down to 0 HP, **4 ingredients** fall, one of each kind:

| Ingredient | Colour |
|---|---|
| Cheese | `#f1c40f` |
| Tomato | `#e74c3c` |
| Lettuce | `#27ae60` |
| Patty | `#6d4c41` |

- They fall with a small random horizontal speed and a vertical speed of 2 to 4.
- **Collected** by touching the ship: **+5 HP** per ingredient (up to max HP).
- An ingredient that falls off the bottom of the screen disappears with no effect.

## Link to the rest of the game

- The 4 ingredients give a small heal, but the important part is that they make the burger itself worthwhile: from the shot we get 75 points, a 15% heal, and 20 HP from the ingredients (4 × 5).
- Ingredient healing does not affect fat ([Mech-Burgers-and-Fat](Mech-Burgers-and-Fat)).

## Links

[Pickups](Pickups) · [Mech-Burgers-and-Fat](Mech-Burgers-and-Fat) · [Scoring](Scoring)

---

# الميكانيكا: مكونات البرغر (Ingredients)

**معرّف في:** `js/systems.js` (`spawnIngredients`)، `js/updates.js` (`updateIngredients`).

## ما هو

عند إطلاق النار على البرغر حتى يصل إلى 0 صحة، تسقط **4 مكونات**، واحد من كل نوع:

| المكوّن | اللون |
|---|---|
| Cheese (جبن) | `#f1c40f` |
| Tomato (طماطم) | `#e74c3c` |
| Lettuce (خس) | `#27ae60` |
| Patty (قرص اللحم) | `#6d4c41` |

- تسقط بسرعة أفقية عشوائية صغيرة وسرعة عمودية من 2 إلى 4.
- **تُجمع** بلمس السفينة: **+5 HP** لكل مكوّن (حتى أقصى صحة).
- المكوّن الذي ينزل إلى أسفل الشاشة يختفي دون أثر.

## علاقته بباقي اللعبة

- المكونات الأربعة تعطي شفاءً صغيرًا، لكن الأهم أنها تجعل البرغر نفسه مجديًا: من الإطلاق نحصل على 75 نقطة، وشفاء 15%، و20 HP من المكونات (4 × 5).
- شفاء المكونات لا يؤثر في السمنة ([Mech-Burgers-and-Fat](Mech-Burgers-and-Fat)).

## الروابط

[التقاطات](Pickups) · [Mech-Burgers-and-Fat](Mech-Burgers-and-Fat) · [Scoring](Scoring)

---

# Механика: ингредиенты бургера (Ingredients)

**Определено в:** `js/systems.js` (`spawnIngredients`), `js/updates.js` (`updateIngredients`).

## Что это

Когда бургер сбивают до 0 HP, падают **4 ингредиента**, по одному каждого вида:

| Ингредиент | Цвет |
|---|---|
| Cheese (сыр) | `#f1c40f` |
| Tomato (помидор) | `#e74c3c` |
| Lettuce (салат) | `#27ae60` |
| Patty (котлета) | `#6d4c41` |

- Падают с небольшой случайной горизонтальной скоростью и вертикальной скоростью от 2 до 4.
- **Собираются** касанием корабля: **+5 HP** за каждый ингредиент (до макс. HP).
- Ингредиент, упавший за нижний край экрана, исчезает без эффекта.

## Связь с остальной игрой

- 4 ингредиента дают небольшое лечение, но главное, что они делают бургер выгодным: за выстрел мы получаем 75 очков, лечение 15% и 20 HP от ингредиентов (4 × 5).
- Лечение от ингредиентов не влияет на полноту ([Mech-Burgers-and-Fat](Mech-Burgers-and-Fat)).

## Ссылки

[Бонусы и опасности](Pickups) · [Mech-Burgers-and-Fat](Mech-Burgers-and-Fat) · [Scoring](Scoring)

---

# Mécanique : ingrédients du burger (Ingredients)

**Défini dans :** `js/systems.js` (`spawnIngredients`), `js/updates.js` (`updateIngredients`).

## Ce que c'est

Quand un burger est abattu jusqu'à 0 PV, **4 ingrédients** tombent, un de chaque sorte :

| Ingrédient | Couleur |
|---|---|
| Cheese (fromage) | `#f1c40f` |
| Tomato (tomate) | `#e74c3c` |
| Lettuce (laitue) | `#27ae60` |
| Patty (steak haché) | `#6d4c41` |

- Ils tombent avec une petite vitesse horizontale aléatoire et une vitesse verticale de 2 à 4.
- **Ramassés** au contact du vaisseau : **+5 PV** par ingrédient (jusqu'au maximum).
- Un ingrédient qui sort par le bas de l'écran disparaît sans effet.

## Lien avec le reste du jeu

- Les 4 ingrédients donnent un petit soin, mais l'essentiel est qu'ils rendent le burger lui-même intéressant : en le touchant, on gagne 75 points, un soin de 15 % et 20 PV grâce aux ingrédients (4 × 5).
- Le soin des ingrédients n'influence pas l'embonpoint ([Mech-Burgers-and-Fat](Mech-Burgers-and-Fat)).

## Liens

[Bonus](Pickups) · [Mech-Burgers-and-Fat](Mech-Burgers-and-Fat) · [Score](Scoring)

---

# Mecánica: ingredientes de la hamburguesa (Ingredients)

**Definido en:** `js/systems.js` (`spawnIngredients`), `js/updates.js` (`updateIngredients`).

## Qué es

Cuando se dispara a una hamburguesa hasta dejarla en 0 HP, caen **4 ingredientes**, uno de cada tipo:

| Ingrediente | Color |
|---|---|
| Cheese (queso) | `#f1c40f` |
| Tomato (tomate) | `#e74c3c` |
| Lettuce (lechuga) | `#27ae60` |
| Patty (carne) | `#6d4c41` |

- Caen con una pequeña velocidad horizontal aleatoria y una velocidad vertical de 2 a 4.
- Se **recogen** al tocar la nave: **+5 HP** por ingrediente (hasta el HP máximo).
- Un ingrediente que cae por la parte inferior de la pantalla desaparece sin efecto.

## Relación con el resto del juego

- Los 4 ingredientes dan una pequeña curación, pero lo importante es que hacen que la hamburguesa en sí merezca la pena: al dispararla obtenemos 75 puntos, una curación del 15 % y 20 HP de los ingredientes (4 × 5).
- La curación de los ingredientes no afecta a la grasa ([Mech-Burgers-and-Fat](Mech-Burgers-and-Fat)).

## Enlaces

[Objetos](Pickups) · [Mech-Burgers-and-Fat](Mech-Burgers-and-Fat) · [Scoring](Scoring)
