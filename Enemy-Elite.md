# Elite (וריאנט ELITE)

![Elite (וריאנט ELITE)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-elite-juggernaut.png)

וריאנט זהוב של יריבי ה-KINDS. מופיע מ-**שלב 500**.

## מי יכול להיות Elite

- כל יריב חדש מ-Wasp עד Wraith, חוץ מ-Shard ו-Fighter (שמופיעים רק כתוצאה מ-Splitter ו-Carrier).
- Swarm יכול להיות Elite. כל אחד מהחמישה נקבע בנפרד.
- היריבים הקלאסיים (Red, Orange, Green ו-Blue) לא יכולים להיות Elite.

## הסיכוי

- הסיכוי לכל יריב הוא `min(0.35, (שלב − 500) / 1400)`. בשלב 500 הסיכוי 0, בשלב 850 כ-25%, ומעל 0.35 אי אפשר לעלות.

## מה משתנה

| מאפיין | רגיל | Elite |
|---|---|---|
| HP | בסיס | ×2.5 |
| מרווח בין ירי | בסיס | מחולק ב-1.5 (יורה מהר יותר) |
| נזק כדורי אויב | בסיס | ×1.4 |
| כדורים בטבעת Orbiter | 8 | 12 |
| מראה | רגיל | מחלקת CSS `elite` (הילה זהובה) |

## טיפים

- היריב נראה דומה לרגיל, אבל מזוהה לפי ההילה הזהובה.
- Elite של [Juggernaut](Enemy-Juggernaut) מסוכן במיוחד: ה-HP ×2.5 מתווסף לשריון.
- אצל [Warden](Enemy-Warden) המגן גדל יחד עם ה-HP: מספר הפגיעות שצריך כדי לשבור אותו הוא `ceil(5 × מכפיל ה-HP)`.

## קישורים

[אויבים](Enemies) · [נזק וקושי](Damage-and-Difficulty) · [Wraith](Enemy-Wraith)

---

# Elite

![Elite](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-elite-juggernaut.png)

A golden variant of the new enemy kinds. Appears from level 500.

## Which enemies can be Elite

- Every new kind from Wasp to Wraith, except Shard and Fighter (they only come from Splitter and Carrier).
- Swarm can be Elite. Each of the five rolls separately.
- Classic enemies (Red, Orange, Green and Blue) cannot be Elite.

## Chance

- Each enemy's chance is `min(0.35, (level − 500) / 1400)`. At level 500 the chance is 0, at level 850 it is about 25%, and it never goes above 0.35.

## What changes

| Feature | Normal | Elite |
|---|---|---|
| HP | base | ×2.5 |
| Gap between shots | base | divided by 1.5 (fires faster) |
| Enemy bullet damage | base | ×1.4 |
| Bullets in the Orbiter ring | 8 | 12 |
| Look | normal | CSS class `elite` (golden aura) |

## Tips

- An Elite looks like the normal version, but you recognise it by its golden aura.
- The Elite [Juggernaut](Enemy-Juggernaut) is especially dangerous: the ×2.5 HP stacks on top of its armour.
- On the [Warden](Enemy-Warden), the shield grows with HP: the number of hits needed to break it is `ceil(5 × HP multiplier)`.

## Links

[Enemies](Enemies) · [Damage and difficulty](Damage-and-Difficulty) · [Wraith](Enemy-Wraith)

---

# النخبة (Elite)

![النخبة (Elite)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-elite-juggernaut.png)

نسخة ذهبية من أنواع الأعداء الجديدة. تظهر من المرحلة 500.

## من يمكن أن يكون نخبة

- كل نوع جديد من Wasp إلى Wraith، ما عدا Shard وFighter (يأتيان فقط من Splitter وCarrier).
- يمكن أن يكون Swarm نخبة. كل واحد من الخمسة يُحسب بشكل منفصل.
- الأعداء الكلاسيكيون (Red وOrange وGreen وBlue) لا يمكن أن يكونوا نخبة.

## الفرصة

- فرصة كل عدو هي `min(0.35, (المرحلة − 500) / 1400)`. في المرحلة 500 تكون 0، وفي المرحلة 850 نحو 25%، ولا تتجاوز 0.35 أبدًا.

## ما الذي يتغير

| الخاصية | عادي | نخبة |
|---|---|---|
| نقاط الصحة | الأساسية | ×2.5 |
| الفاصل بين الطلقات | الأساسي | مقسوم على 1.5 (يطلق أسرع) |
| ضرر طلقات العدو | الأساسي | ×1.4 |
| طلقات حلقة Orbiter | 8 | 12 |
| المظهر | عادي | صنف CSS `elite` (هالة ذهبية) |

## نصائح

- يبدو النخبة مشابهًا للعادي، لكن تعرّف عليه من الهالة الذهبية.
- النخبة من [Juggernaut](Enemy-Juggernaut) خطير بشكل خاص: مضاعف الصحة ×2.5 يضاف إلى درعه.
- عند [Warden](Enemy-Warden) يكبر الدرع مع نقاط الصحة: عدد الإصابات اللازمة لكسره هو `ceil(5 × مضاعف الصحة)`.

## روابط

[الأعداء](Enemies) · [الصعوبة والضرر](Damage-and-Difficulty) · [الشبح](Enemy-Wraith)

---

# Элита (Elite)

![Элита (Elite)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-elite-juggernaut.png)

Золотой вариант новых типов врагов. Появляется с уровня 500.

## Кто может быть элитой

- Каждый новый тип от Wasp до Wraith, кроме Shard и Fighter (они появляются только от Splitter и Carrier).
- Swarm может быть элитой. Каждый из пяти определяется отдельно.
- Классические враги (Red, Orange, Green и Blue) элитой быть не могут.

## Шанс

- Шанс каждого врага: `min(0.35, (уровень − 500) / 1400)`. На уровне 500 шанс 0, на уровне 850 около 25%, выше 0.35 не поднимается.

## Что меняется

| Параметр | Обычный | Элита |
|---|---|---|
| HP | базовое | ×2.5 |
| Интервал между выстрелами | базовый | делится на 1.5 (стреляет быстрее) |
| Урон пуль врага | базовый | ×1.4 |
| Пули в кольце Orbiter | 8 | 12 |
| Вид | обычный | класс CSS `elite` (золотая аура) |

## Советы

- Элита выглядит как обычный враг, но его можно узнать по золотой ауре.
- Элитный [Juggernaut](Enemy-Juggernaut) особенно опасен: ×2.5 к HP добавляется к его броне.
- У [Warden](Enemy-Warden) щит растёт вместе с HP: число попаданий, нужных чтобы его сломать, равно `ceil(5 × множитель HP)`.

## Ссылки

[Враги](Enemies) · [Сложность и урон](Damage-and-Difficulty) · [Призрак](Enemy-Wraith)

---

# Élite (Elite)

![Élite (Elite)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-elite-juggernaut.png)

Variante dorée des nouveaux types d'ennemis. Apparaît à partir du niveau 500.

## Quels ennemis peuvent être élite

- Chaque nouveau type, de Wasp à Wraith, sauf Shard et Fighter (ils n'arrivent que par Splitter et Carrier).
- Swarm peut être élite. Chacun des cinq tire sa chance séparément.
- Les ennemis classiques (Red, Orange, Green et Blue) ne peuvent pas être élite.

## Chance

- La chance de chaque ennemi est `min(0.35, (niveau − 500) / 1400)`. Au niveau 500 elle est de 0, au niveau 850 d'environ 25 %, et elle ne dépasse jamais 0,35.

## Ce qui change

| Caractéristique | Normal | Élite |
|---|---|---|
| PV | de base | ×2.5 |
| Intervalle entre les tirs | de base | divisé par 1.5 (tire plus vite) |
| Dégâts des projectiles ennemis | de base | ×1.4 |
| Projectiles de l'anneau d'Orbiter | 8 | 12 |
| Apparence | normale | classe CSS `elite` (aura dorée) |

## Conseils

- Un élite ressemble à la version normale, mais se reconnaît à son aura dorée.
- L'élite [Juggernaut](Enemy-Juggernaut) est particulièrement dangereux : le ×2.5 de PV s'ajoute à son blindage.
- Chez le [Warden](Enemy-Warden), le bouclier grandit avec les PV : le nombre de coups nécessaires pour le briser est `ceil(5 × multiplicateur de PV)`.

## Liens

[Ennemis](Enemies) · [Difficulté et dégâts](Damage-and-Difficulty) · [Spectre](Enemy-Wraith)

---

# Élite (Elite)

![Élite (Elite)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-elite-juggernaut.png)

Variante dorada de los nuevos tipos de enemigos. Aparece desde el nivel 500.

## Qué enemigos pueden ser élite

- Cada tipo nuevo, de Wasp a Wraith, excepto Shard y Fighter (solo llegan desde Splitter y Carrier).
- Swarm puede ser élite. Cada uno de los cinco se determina por separado.
- Los enemigos clásicos (Red, Orange, Green y Blue) no pueden ser élite.

## Probabilidad

- La probabilidad de cada enemigo es `min(0.35, (nivel − 500) / 1400)`. En el nivel 500 es 0, en el 850 es de unos 25 %, y nunca supera 0,35.

## Qué cambia

| Característica | Normal | Élite |
|---|---|---|
| HP | base | ×2.5 |
| Intervalo entre disparos | base | dividido entre 1.5 (dispara más rápido) |
| Daño de las balas enemigas | base | ×1.4 |
| Balas del anillo de Orbiter | 8 | 12 |
| Aspecto | normal | clase CSS `elite` (aura dorada) |

## Consejos

- El élite se parece a la versión normal, pero se reconoce por su aura dorada.
- El élite de [Juggernaut](Enemy-Juggernaut) es especialmente peligroso: el ×2.5 de HP se suma a su blindaje.
- En el [Warden](Enemy-Warden), el escudo crece con el HP: los impactos necesarios para romperlo son `ceil(5 × multiplicador de HP)`.

## Enlaces

[Enemigos](Enemies) · [Dificultad y daño](Damage-and-Difficulty) · [Espectro](Enemy-Wraith)
