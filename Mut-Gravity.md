# גרביטציה

> טריק שמחזירים בוסים מדורגים: משיכה צדדית של הספינה לכיוון הבוס.

| פרט | ערך |
|---|---|
| מפתח | `gravity` |
| משך המשיכה | 2600 ms |
| עוצמת המשיכה | 2.0 |
| הפסקה אחרי הטריק | 2600 ms |
| בוסים שלא לוקחים אותו | מגנטר, קיסר הריק |

## איך זה עובד
- מהמפגש השני עם בוס (tier 2 ומעלה) הוא לוקח עד min(3, tier−1) טריקים מושאלים, ו`gravity` הוא אחד מעשרת הטריקים האפשריים.
- הטריק מפעיל משיכה לכיוון מרכז הבוס, וגבול הזירה זוהר בתכלת כל עוד היא פעילה.
- הטריק הראשון מופעל 6000 ms אחרי תחילת הקרב, ואחר כך כל (משך הטריק + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. הטריקים מתחלפים לפי הסדר.

## מספרים
- משיכה: 2600 ms, עוצמה 2.0.
- ההתקפות הרגילות של הבוס ממשיכות לרוץ בזמן המשיכה.

## איך מתמודדים
- המשיכה נמשכת 2600 ms בלבד; הזוהר התכלת בקצה הזירה מסמן שהיא פעילה.
- מגנטר וקיסר הריק לא לוקחים את הטריק הזה.

## קישורים
[Bosses](Bosses) · [Boss-Magnetar](Boss-Magnetar) · [Mut-Dusk](Mut-Dusk) · [Mut-Orbs](Mut-Orbs) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# Gravity

> A trick that ascended bosses borrow: a sideways pull that drags your ship toward the boss.

| Item | Value |
|---|---|
| Key | `gravity` |
| Pull duration | 2600 ms |
| Pull strength | 2.0 |
| Pause after the trick | 2600 ms |
| Bosses that never borrow it | Magnetar, Void Emperor |

## How it works
- From a boss's second appearance (tier 2 and up) it borrows up to min(3, tier−1) tricks, and `gravity` is one of the ten possible tricks.
- The trick starts a pull toward the boss's centre, and the arena border glows cyan while it is active.
- The first trick fires 6000 ms after the fight starts, then every (trick duration + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. Tricks rotate in order.

## Numbers
- Pull: 2600 ms, strength 2.0.
- The boss's normal attacks keep running during the pull.

## How to deal with it
- The pull lasts only 2600 ms; the cyan glow at the arena edge shows it is active.
- Magnetar and Void Emperor never borrow this trick.

## Links
[Bosses](Bosses) · [Boss-Magnetar](Boss-Magnetar) · [Mut-Dusk](Mut-Dusk) · [Mut-Orbs](Mut-Orbs) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# الجاذبية

> حيلة يستعيرها الزعماء المترقّون: سحب جانبي يجرّ سفينتك نحو الزعيم.

| البند | القيمة |
|---|---|
| المفتاح | `gravity` |
| مدة السحب | 2600 ms |
| قوة السحب | 2.0 |
| الوقفة بعد الحيلة | 2600 ms |
| زعماء لا يستعيرونها | ماغنيتار، إمبراطور الفراغ |

## كيف تعمل
- منذ المواجهة الثانية مع الزعيم (tier 2 فأكثر) يستعير حتى min(3, tier−1) حيل، و`gravity` واحدة من عشر حيل ممكنة.
- تبدأ الحيلة سحباً نحو مركز الزعيم، ويتوهّج حدّ الساحة بالسماوي ما دام السحب فعّالاً.
- تُنفَّذ أول حيلة بعد 6000 ms من بدء المعركة، ثم كل (مدة الحيلة + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. تتناوب الحيل بالترتيب.

## الأرقام
- السحب: 2600 ms، القوة 2.0.
- تستمر هجمات الزعيم العادية أثناء السحب.

## كيف تتعامل معها
- يدوم السحب 2600 ms فقط؛ والتوهّج السماوي عند حافة الساحة يدلّ على أنه فعّال.
- ماغنيتار وإمبراطور الفراغ لا يستعيران هذه الحيلة.

## روابط
[Bosses](Bosses) · [Boss-Magnetar](Boss-Magnetar) · [Mut-Dusk](Mut-Dusk) · [Mut-Orbs](Mut-Orbs) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# Гравитация

> Приём, который заимствуют возвышенные боссы: боковое притяжение, тянущее корабль к боссу.

| Параметр | Значение |
|---|---|
| Ключ | `gravity` |
| Длительность притяжения | 2600 ms |
| Сила притяжения | 2.0 |
| Пауза после приёма | 2600 ms |
| Боссы, которые его не берут | Магнетар, Император Пустоты |

## Как работает
- Со второй встречи с боссом (tier 2 и выше) он берёт до min(3, tier−1) приёмов, и `gravity` — один из десяти возможных.
- Приём включает притяжение к центру босса, а граница арены светится голубым, пока оно активно.
- Первый приём срабатывает через 6000 ms после начала боя, затем каждые (длительность приёма + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. Приёмы чередуются по порядку.

## Числа
- Притяжение: 2600 ms, сила 2.0.
- Обычные атаки босса продолжаются во время притяжения.

## Как с этим справиться
- Притяжение длится всего 2600 ms; голубое свечение у края арены показывает, что оно активно.
- Магнетар и Император Пустоты этот приём не берут.

## Ссылки
[Bosses](Bosses) · [Boss-Magnetar](Boss-Magnetar) · [Mut-Dusk](Mut-Dusk) · [Mut-Orbs](Mut-Orbs) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# Gravité

> Une technique empruntée par les boss élevés : une attraction latérale qui tire votre vaisseau vers le boss.

| Élément | Valeur |
|---|---|
| Clé | `gravity` |
| Durée de l’attraction | 2600 ms |
| Force de l’attraction | 2.0 |
| Pause après la technique | 2600 ms |
| Boss qui ne l’empruntent jamais | Magnétar, Empereur du Vide |

## Fonctionnement
- Dès la deuxième rencontre avec un boss (tier 2 et plus), il emprunte jusqu’à min(3, tier−1) techniques, et `gravity` est l’une des dix possibles.
- La technique lance une attraction vers le centre du boss, et le bord de l’arène brille en cyan tant qu’elle est active.
- La première technique se déclenche 6000 ms après le début du combat, puis toutes les (durée de la technique + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. Les techniques tournent dans l’ordre.

## Chiffres
- Attraction : 2600 ms, force 2.0.
- Les attaques normales du boss continuent pendant l’attraction.

## Comment s'en sortir
- L’attraction ne dure que 2600 ms ; la lueur cyan au bord de l’arène indique qu’elle est active.
- Magnétar et Empereur du Vide n’empruntent jamais cette technique.

## Liens
[Bosses](Bosses) · [Boss-Magnetar](Boss-Magnetar) · [Mut-Dusk](Mut-Dusk) · [Mut-Orbs](Mut-Orbs) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# Gravedad

> Un truco que toman prestado los jefes ascendidos: una atracción lateral que arrastra tu nave hacia el jefe.

| Elemento | Valor |
|---|---|
| Clave | `gravity` |
| Duración de la atracción | 2600 ms |
| Fuerza de la atracción | 2.0 |
| Pausa tras el truco | 2600 ms |
| Jefes que nunca lo toman prestado | Magnetar, Emperador del Vacío |

## Cómo funciona
- Desde el segundo encuentro con un jefe (tier 2 o más) toma prestados hasta min(3, tier−1) trucos, y `gravity` es uno de los diez posibles.
- El truco inicia una atracción hacia el centro del jefe, y el borde de la arena brilla en cian mientras está activa.
- El primer truco se activa 6000 ms después de empezar el combate, y luego cada (duración del truco + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. Los trucos rotan en orden.

## Números
- Atracción: 2600 ms, fuerza 2.0.
- Los ataques normales del jefe siguen durante la atracción.

## Cómo afrontarlo
- La atracción dura solo 2600 ms; el brillo cian en el borde de la arena indica que está activa.
- Magnetar y Emperador del Vacío nunca toman prestado este truco.

## Enlaces
[Bosses](Bosses) · [Boss-Magnetar](Boss-Magnetar) · [Mut-Dusk](Mut-Dusk) · [Mut-Orbs](Mut-Orbs) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)
