# מכניקה: בורגר והשמנה (Burger and Fat)

![מכניקה: בורגר והשמנה (Burger and Fat)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/art-burger.png)

**מוגדר ב:** `js/updates.js` (`updateBurgers`), `js/systems.js` (`spawnIngredients`, `handleSpawning`).

## מה זה

- **הופעה**: 10% מהספאונים (ראו [Damage-and-Difficulty](Damage-and-Difficulty)).
- **HP**: 4. נע למטה במהירות `1.2 × mult`.
- **נוגעים בבורגר** (בתוך מלבן הספינה): נרפא 15% מה-HP המרבי, והבורגר נעלם.
- **יורים בבורגר** (4 פגיעות): +75 נקודות, ריפוי 15%, נופלים 4 [רכיבי המבורגר](Mech-Ingredients).
- אם הבורגר יורד מחוץ למסך, הוא נעלם בלי כלום.

## השמנה (Fat)

- כל בורגר שנאכל **כשה-HP מלא** מגדיל את מונה "אכילה במלוא HP".
- אחרי **3** כאלה הספינה מתנפחת: `scale(1.5)`, והודעה "msgFat".
- **ירידה במשקל**: כל נזק שמוריד את ה-HP מתחת למקסימום פחות 1, מחזיר את הספינה לגודל רגיל ומאפס את המונה.
- ההשמנה משפיעה על המראה בלבד: לא על נזק ולא על מהירות.

## טיפים

- בורגר שנאכל כשה-HP מלא לא מרפא דבר, אבל נספר להשמנה. אם רוצים להשמין, אוכלים בורגרים בזמן שה-HP מלא.
- יריה בבורגר נותנת 75 נקודות ו-4 רכיבים, בלי השמנה. ריפוי מלא דורש לתפוס אותו לפני שהוא מגיע לספינה.

## קישורים

[Pickups](Pickups) · [Mech-Ingredients](Mech-Ingredients) · [Scoring](Scoring)

---

# Mechanic: Burger and Fat

![Mechanic: Burger and Fat](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/art-burger.png)

**Defined in:** `js/updates.js` (`updateBurgers`), `js/systems.js` (`spawnIngredients`, `handleSpawning`).

## What it is

- **Spawn**: 10% of spawns ([Damage-and-Difficulty](Damage-and-Difficulty)).
- **HP**: 4. Moves down at speed `1.2 × mult`.
- **Touching the burger** (inside the ship's rectangle): heals 15% of max HP, and the burger disappears.
- **Shooting the burger** (4 hits): +75 points, 15% heal, and 4 [burger ingredients](Mech-Ingredients) fall.
- If the burger goes off screen, it disappears with nothing.

## Fat

- Every burger eaten **at full HP** increases the counter "eaten at full HP".
- After **3** of these the ship swells: `scale(1.5)`, with the message `msgFat`.
- **Losing weight**: any damage that takes HP below max minus 1 returns the ship to normal size and resets the counter.
- Fat affects the look only: not damage and not speed.

## Tips

- A burger eaten at full HP heals nothing, but counts towards fat. To get fat, eat burgers while HP is full.
- Shooting a burger gives 75 points and 4 ingredients, without fat. A full heal requires catching it before it reaches the ship.

## Links

[Pickups](Pickups) · [Mech-Ingredients](Mech-Ingredients) · [Scoring](Scoring)

---

# الميكانيكا: البرغر والسمنة (Burger and Fat)

![الميكانيكا: البرغر والسمنة (Burger and Fat)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/art-burger.png)

**معرّف في:** `js/updates.js` (`updateBurgers`)، `js/systems.js` (`spawnIngredients`، `handleSpawning`).

## ما هو

- **الظهور**: 10% من الظهورات ([Damage-and-Difficulty](Damage-and-Difficulty)).
- **الصحة**: 4. يتحرك للأسفل بسرعة `1.2 × mult`.
- **لمس البرغر** (داخل مستطيل السفينة): يُشفى 15% من أقصى صحة، ويختفي البرغر.
- **إطلاق النار على البرغر** (4 إصابات): +75 نقطة، وشفاء 15%، وتسقط 4 [مكونات البرغر](Mech-Ingredients).
- إذا نزل البرغر خارج الشاشة، يختفي دون أي شيء.

## السمنة (Fat)

- كل برغر يُؤكل **وصحة اللاعب ممتلئة** يزيد عداد "أكل عند الصحة الكاملة".
- بعد **3** من هذه تنتفخ السفينة: `scale(1.5)`، مع الرسالة `msgFat`.
- **إنقاص الوزن**: أي ضرر يُنزل الصحة إلى ما دون الحد الأقصى ناقص 1 يعيد السفينة إلى حجمها العادي ويصفّر العداد.
- السمنة تؤثر في المظهر فقط: لا تؤثر في الضرر ولا في السرعة.

## نصائح

- برغر يُؤكل والصحة ممتلئة لا يشفي شيئًا، لكنه يُحسب للسمنة. إذا أردت أن تسمن، كُل البرغر وصحتك ممتلئة.
- إطلاق النار على البرغر يعطي 75 نقطة و4 مكونات دون سمنة. الشفاء الكامل يتطلب التقاطه قبل أن يصل إلى السفينة.

## الروابط

[التقاطات](Pickups) · [Mech-Ingredients](Mech-Ingredients) · [Scoring](Scoring)

---

# Механика: бургер и полнота (Burger and Fat)

![Механика: бургер и полнота (Burger and Fat)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/art-burger.png)

**Определено в:** `js/updates.js` (`updateBurgers`), `js/systems.js` (`spawnIngredients`, `handleSpawning`).

## Что это

- **Появление**: 10% появлений ([Damage-and-Difficulty](Damage-and-Difficulty)).
- **HP**: 4. Движется вниз со скоростью `1.2 × mult`.
- **Касание бургера** (внутри прямоугольника корабля): лечит 15% макс. HP, бургер исчезает.
- **Выстрел в бургер** (4 попадания): +75 очков, лечение 15%, падают 4 [ингредиента бургера](Mech-Ingredients).
- Если бургер уходит за экран, он исчезает ни с чем.

## Полнота (Fat)

- Каждый бургер, съеденный **при полном HP**, увеличивает счётчик «съедено при полном HP».
- После **3** таких корабль раздувается: `scale(1.5)`, появляется сообщение `msgFat`.
- **Похудение**: любой урон, который опускает HP ниже максимума минус 1, возвращает корабль к обычному размеру и обнуляет счётчик.
- Полнота влияет только на внешний вид: не на урон и не на скорость.

## Советы

- Бургер, съеденный при полном HP, ничего не лечит, но засчитывается в полноту. Чтобы набрать полноту, ешьте бургеры при полном HP.
- Выстрел в бургер даёт 75 очков и 4 ингредиента, без полноты. Полное лечение требует поймать его до того, как он дойдёт до корабля.

## Ссылки

[Бонусы и опасности](Pickups) · [Mech-Ingredients](Mech-Ingredients) · [Scoring](Scoring)

---

# Mécanique : burger et embonpoint (Burger and Fat)

![Mécanique : burger et embonpoint (Burger and Fat)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/art-burger.png)

**Défini dans :** `js/updates.js` (`updateBurgers`), `js/systems.js` (`spawnIngredients`, `handleSpawning`).

## Ce que c'est

- **Apparition** : 10 % des apparitions ([Damage-and-Difficulty](Damage-and-Difficulty)).
- **PV** : 4. Descend à la vitesse `1.2 × mult`.
- **Toucher le burger** (à l'intérieur du rectangle du vaisseau) : soigne 15 % des PV max, et le burger disparaît.
- **Tirer sur le burger** (4 impacts) : +75 points, soin de 15 %, et 4 [ingrédients du burger](Mech-Ingredients) tombent.
- Si le burger sort de l'écran, il disparaît sans rien.

## Embonpoint (Fat)

- Chaque burger mangé **à PV pleins** augmente le compteur « mangé à PV pleins ».
- Après **3** de ces burgers, le vaisseau gonfle : `scale(1.5)`, avec le message `msgFat`.
- **Perte de poids** : tout dégât qui fait descendre les PV sous le maximum moins 1 remet le vaisseau à sa taille normale et remet le compteur à zéro.
- L'embonpoint n'affecte que l'apparence : ni les dégâts, ni la vitesse.

## Conseils

- Un burger mangé à PV pleins ne soigne rien, mais compte pour l'embonpoint. Pour grossir, mangez des burgers quand vos PV sont pleins.
- Tirer sur un burger donne 75 points et 4 ingrédients, sans embonpoint. Un soin complet exige de l'attraper avant qu'il n'atteigne le vaisseau.

## Liens

[Bonus](Pickups) · [Mech-Ingredients](Mech-Ingredients) · [Scoring](Scoring)

---

# Mecánica: hamburguesa y grasa (Burger and Fat)

![Mecánica: hamburguesa y grasa (Burger and Fat)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/art-burger.png)

**Definido en:** `js/updates.js` (`updateBurgers`), `js/systems.js` (`spawnIngredients`, `handleSpawning`).

## Qué es

- **Aparición**: 10 % de las apariciones ([Damage-and-Difficulty](Damage-and-Difficulty)).
- **HP**: 4. Baja a una velocidad de `1.2 × mult`.
- **Tocar la hamburguesa** (dentro del rectángulo de la nave): cura el 15 % del HP máximo, y la hamburguesa desaparece.
- **Disparar a la hamburguesa** (4 impactos): +75 puntos, curación del 15 %, y caen 4 [ingredientes de la hamburguesa](Mech-Ingredients).
- Si la hamburguesa sale de la pantalla, desaparece sin nada.

## Grasa (Fat)

- Cada hamburguesa comida **con el HP lleno** aumenta el contador "comida con HP lleno".
- Después de **3** de estas, la nave se hincha: `scale(1.5)`, con el mensaje `msgFat`.
- **Perder peso**: cualquier daño que deje el HP por debajo del máximo menos 1 devuelve la nave a su tamaño normal y reinicia el contador.
- La grasa solo afecta al aspecto: ni al daño ni a la velocidad.

## Consejos

- Una hamburguesa comida con el HP lleno no cura nada, pero cuenta para la grasa. Para engordar, come hamburguesas con el HP lleno.
- Disparar a una hamburguesa da 75 puntos y 4 ingredientes, sin grasa. Una curación completa requiere atraparla antes de que llegue a la nave.

## Enlaces

[Objetos](Pickups) · [Mech-Ingredients](Mech-Ingredients) · [Scoring](Scoring)
