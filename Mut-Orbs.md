# כדורים כבדים

> טריק שמחזירים בוסים מדורגים: כדור כבד נסחף אל הספינה, ואם יורים בו מספיק הוא חוזר ופוצע את הבוס.

| פרט | ערך |
|---|---|
| מפתח | `orbs` |
| גודל הכדור | 54 px |
| נזק לספינה | 80 |
| פציעת הבוס כשהכדור חוזר | 4% מה-HP המרבי |
| הפסקה אחרי הטריק | 900 ms |
| בוסים שלא לוקחים אותו | טיטאן הריבאונד, קיסר הריק |

## איך זה עובד
- מהמפגש השני עם בוס (tier 2 ומעלה) הוא לוקח עד min(3, tier−1) טריקים מושאלים, ו`orbs` הוא אחד מעשרת הטריקים האפשריים.
- הכדור יוצא מפי הבוס ויורד לאט לעבר הספינה. הוא סופג את כל היריות שפוגעות בו.
- כל ירייה מורידה לכדור min(נזק הירייה, 9) נקודות. כשהחיים שלו נגמרים הוא הופך לירוק, עובר דרך היריות וטס אל מרכז הבוס. כשהוא מגיע, הבוס נפצע ב-4% מה-HP המרבי (בלי חשיפה, כלומר בלי נזק כפול).
- אם הכדור מגיע לתחתית הזירה (גובה מעל התחתית: 78 px) הוא מתפוצץ, ואם הספינה במרחק אופקי של פחות מ-92 px ממרכזו היא מקבלת 80 נזק.
- הטריק הראשון מופעל 6000 ms אחרי תחילת הקרב, ואחר כך כל (משך הטריק + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. הטריקים מתחלפים לפי הסדר.

## מספרים
- חיי הכדור: round(3 × עוצמת הספינה), לפחות 1. עוצמת הספינה = max(1, נזק ירייה × קצב אש).
- מהירות ירידה: 1.7 px לצעד (60 צעדים בשנייה); תזוזה צדדית לעבר הספינה: 0.55 × 1.7 px לצעד.
- מהירות חזרה לבוס: 7 px לצעד.
- מעבר פאזה (66% ו-33% HP) מעלים כדורים שעדיין באוויר.

## איך מתמודדים
- ירו בכדור לפני שהוא מגיע לתחתית: כשהוא ירוק הוא פוצע את הבוס ב-4%.
- אם אי אפשר להשמיד אותו בזמן, צאו מהטווח האופקי של 92 px ממרכזו.
- טיטאן הריבאונד וקיסר הריק לא לוקחים את הטריק הזה.

## קישורים
[Bosses](Bosses) · [Boss-Rebound](Boss-Rebound) · [Boss-Emperor](Boss-Emperor) · [Mut-Escort](Mut-Escort) · [Mut-Gravity](Mut-Gravity) · [Mut-Dusk](Mut-Dusk) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# Orbs

> A trick that ascended bosses borrow: a heavy orb drifts toward your ship, and if you shoot it enough it flies back and wounds the boss.

| Item | Value |
|---|---|
| Key | `orbs` |
| Orb size | 54 px |
| Damage to the ship | 80 |
| Boss wound when the orb returns | 4% of max HP |
| Pause after the trick | 900 ms |
| Bosses that never borrow it | Rebound Titan, Void Emperor |

## How it works
- From a boss's second appearance (tier 2 and up) it borrows up to min(3, tier−1) tricks, and `orbs` is one of the ten possible tricks.
- The orb leaves the boss's mouth and sinks slowly toward your ship. It absorbs every shot that hits it.
- Each shot takes min(shot damage, 9) from the orb. When its life runs out it turns green, passes through your shots and flies to the boss's centre. On arrival the boss is wounded for 4% of max HP (no exposure, so no double damage).
- If the orb reaches the bottom of the arena (78 px above the bottom edge) it explodes, and if the ship is within 92 px horizontally of its centre it takes 80 damage.
- The first trick fires 6000 ms after the fight starts, then every (trick duration + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. Tricks rotate in order.

## Numbers
- Orb life: round(3 × ship power), at least 1. Ship power = max(1, bullet damage × fire rate).
- Descent speed: 1.7 px per step (60 steps per second); sideways drift toward the ship: 0.55 × 1.7 px per step.
- Return speed to the boss: 7 px per step.
- A phase change (66% and 33% HP) removes orbs that are still in the air.

## How to deal with it
- Shoot the orb before it reaches the bottom: once it turns green it wounds the boss for 4%.
- If you cannot destroy it in time, leave the 92 px horizontal range around its centre.
- Rebound Titan and Void Emperor never borrow this trick.

## Links
[Bosses](Bosses) · [Boss-Rebound](Boss-Rebound) · [Boss-Emperor](Boss-Emperor) · [Mut-Escort](Mut-Escort) · [Mut-Gravity](Mut-Gravity) · [Mut-Dusk](Mut-Dusk) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# الكرات

> حيلة يستعيرها الزعماء المترقّون: كرة ثقيلة تنجرف نحو سفينتك، وإن أطلقت عليها ما يكفي ترتدّ وتجرح الزعيم.

| البند | القيمة |
|---|---|
| المفتاح | `orbs` |
| حجم الكرة | 54 px |
| الضرر على السفينة | 80 |
| جرح الزعيم عند عودة الكرة | 4% من الصحة القصوى |
| الوقفة بعد الحيلة | 900 ms |
| زعماء لا يستعيرونها | عملاق الارتداد، إمبراطور الفراغ |

## كيف تعمل
- بدءًا من المواجهة الثانية مع الزعيم (tier 2 فما فوق) يستعير حتى min(3, tier−1) من الحيل، و`orbs` واحدة من الحيل العشر الممكنة.
- تخرج الكرة من فم الزعيم وتهبط ببطء نحو سفينتك. وهي تمتص كل طلقة تصيبها.
- كل طلقة تُنقص من الكرة min(ضرر الطلقة، 9). عندما تنفد صحتها تتحول إلى الأخضر، وتمرّ عبر طلقاتك وتطير إلى مركز الزعيم. عند وصولها يُجرح الزعيم بنسبة 4% من الصحة القصوى (بلا كشف، أي بلا ضرر مضاعف).
- إذا بلغت الكرة أسفل الساحة (78 px فوق الحافة السفلية) تنفجر، وإذا كانت السفينة على بعد أقل من 92 px أفقيًا من مركزها تتلقى 80 ضررًا.
- تُفعَّل الحيلة الأولى بعد 6000 ms من بدء القتال، ثم كل (مدة الحيلة + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. تتناوب الحيل بالترتيب.

## الأرقام
- صحة الكرة: round(3 × قوة السفينة)، وعلى الأقل 1. قوة السفينة = max(1, ضرر الطلقة × معدل الإطلاق).
- سرعة الهبوط: 1.7 px لكل خطوة (60 خطوة في الثانية)؛ الانجراف الجانبي نحو السفينة: 0.55 × 1.7 px لكل خطوة.
- سرعة العودة إلى الزعيم: 7 px لكل خطوة.
- تغيّر الطور (عند 66% و33% من الصحة) يزيل الكرات التي ما زالت في الجو.

## كيف تتعامل معها
- أطلق على الكرة قبل أن تبلغ الأسفل: عندما تصير خضراء تجرح الزعيم بنسبة 4%.
- إن لم تستطع تدميرها في الوقت المناسب فابتعد عن مدى 92 px الأفقي حول مركزها.
- عملاق الارتداد وإمبراطور الفراغ لا يستعيران هذه الحيلة أبدًا.

## روابط
[Bosses](Bosses) · [Boss-Rebound](Boss-Rebound) · [Boss-Emperor](Boss-Emperor) · [Mut-Escort](Mut-Escort) · [Mut-Gravity](Mut-Gravity) · [Mut-Dusk](Mut-Dusk) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# Сферы

> Приём, который заимствуют возвышенные боссы: тяжёлая сфера плывёт к кораблю, а если расстрелять её достаточно, она летит назад и ранит босса.

| Параметр | Значение |
|---|---|
| Ключ | `orbs` |
| Размер сферы | 54 px |
| Урон кораблю | 80 |
| Ранение босса при возвращении сферы | 4% от макс. HP |
| Пауза после приёма | 900 ms |
| Боссы, которые его не заимствуют | Титан Отскока, Император Пустоты |

## Как работает
- Со второй встречи с боссом (tier 2 и выше) он заимствует до min(3, tier−1) приёмов, и `orbs` — один из десяти возможных приёмов.
- Сфера выходит изо рта босса и медленно опускается к кораблю. Она поглощает каждый выстрел, который в неё попал.
- Каждый выстрел отнимает у сферы min(урон выстрела, 9). Когда её прочность кончается, она становится зелёной, проходит сквозь ваши выстрелы и летит к центру босса. По прибытии босс получает ранение в 4% от макс. HP (без раскрытия, то есть без двойного урона).
- Если сфера достигает низа арены (78 px над нижним краем), она взрывается, и если корабль по горизонтали ближе 92 px к её центру, он получает 80 урона.
- Первый приём срабатывает через 6000 ms после начала боя, затем каждые (длительность приёма + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. Приёмы идут по очереди.

## Числа
- Прочность сферы: round(3 × мощность корабля), не менее 1. Мощность корабля = max(1, урон выстрела × скорострельность).
- Скорость спуска: 1.7 px за шаг (60 шагов в секунду); боковой дрейф к кораблю: 0.55 × 1.7 px за шаг.
- Скорость возврата к боссу: 7 px за шаг.
- Смена фазы (66% и 33% HP) убирает сферы, ещё находящиеся в воздухе.

## Как с этим справиться
- Стреляйте по сфере, пока она не достигла низа: став зелёной, она ранит босса на 4%.
- Если не успеваете уничтожить её, отойдите за пределы 92 px по горизонтали от её центра.
- Титан Отскока и Император Пустоты никогда не заимствуют этот приём.

## Ссылки
[Bosses](Bosses) · [Boss-Rebound](Boss-Rebound) · [Boss-Emperor](Boss-Emperor) · [Mut-Escort](Mut-Escort) · [Mut-Gravity](Mut-Gravity) · [Mut-Dusk](Mut-Dusk) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# Sphères

> Une technique empruntée par les boss élevés : une lourde sphère dérive vers votre vaisseau, et si vous la criblez assez elle repart et blesse le boss.

| Élément | Valeur |
|---|---|
| Clé | `orbs` |
| Taille de la sphère | 54 px |
| Dégâts au vaisseau | 80 |
| Blessure du boss au retour de la sphère | 4 % des PV max |
| Pause après la technique | 900 ms |
| Boss qui ne l’empruntent jamais | Titan Rebond, Empereur du Vide |

## Fonctionnement
- À partir de la deuxième apparition d’un boss (tier 2 et plus), il emprunte jusqu’à min(3, tier−1) techniques, et `orbs` est l’une des dix techniques possibles.
- La sphère sort de la bouche du boss et descend lentement vers votre vaisseau. Elle absorbe chaque tir qui la touche.
- Chaque tir lui retire min(dégâts du tir, 9). Quand sa résistance est épuisée, elle devient verte, traverse vos tirs et file vers le centre du boss. À l’arrivée, le boss est blessé de 4 % des PV max (sans exposition, donc sans dégâts doublés).
- Si la sphère atteint le bas de l’arène (78 px au-dessus du bord inférieur), elle explose, et si le vaisseau est à moins de 92 px à l’horizontale de son centre, il subit 80 dégâts.
- La première technique se déclenche 6000 ms après le début du combat, puis toutes les (durée de la technique + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. Les techniques tournent dans l’ordre.

## Chiffres
- Résistance de la sphère : round(3 × puissance du vaisseau), au minimum 1. Puissance du vaisseau = max(1, dégâts du tir × cadence).
- Vitesse de descente : 1.7 px par pas (60 pas par seconde) ; dérive latérale vers le vaisseau : 0.55 × 1.7 px par pas.
- Vitesse de retour vers le boss : 7 px par pas.
- Un changement de phase (66 % et 33 % de PV) supprime les sphères encore en l’air.

## Comment s'en sortir
- Tirez sur la sphère avant qu’elle n’atteigne le bas : une fois verte, elle blesse le boss de 4 %.
- Si vous ne pouvez pas la détruire à temps, sortez de la zone horizontale de 92 px autour de son centre.
- Titan Rebond et Empereur du Vide n’empruntent jamais cette technique.

## Liens
[Bosses](Bosses) · [Boss-Rebound](Boss-Rebound) · [Boss-Emperor](Boss-Emperor) · [Mut-Escort](Mut-Escort) · [Mut-Gravity](Mut-Gravity) · [Mut-Dusk](Mut-Dusk) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# Orbes

> Un truco que toman prestado los jefes ascendidos: un orbe pesado se desplaza hacia tu nave y, si le disparas lo suficiente, regresa y hiere al jefe.

| Elemento | Valor |
|---|---|
| Clave | `orbs` |
| Tamaño del orbe | 54 px |
| Daño a la nave | 80 |
| Herida al jefe cuando el orbe regresa | 4 % del HP máximo |
| Pausa tras el truco | 900 ms |
| Jefes que nunca lo toman prestado | Titán Rebote, Emperador del Vacío |

## Cómo funciona
- Desde la segunda aparición de un jefe (tier 2 y superior) toma prestados hasta min(3, tier−1) trucos, y `orbs` es uno de los diez trucos posibles.
- El orbe sale de la boca del jefe y baja despacio hacia tu nave. Absorbe todos los disparos que lo alcanzan.
- Cada disparo le quita min(daño del disparo, 9). Cuando se le acaba la vida se vuelve verde, atraviesa tus disparos y vuela al centro del jefe. Al llegar, el jefe sufre una herida del 4 % del HP máximo (sin exposición, es decir, sin daño doble).
- Si el orbe llega al fondo de la arena (78 px sobre el borde inferior) explota, y si la nave está a menos de 92 px en horizontal de su centro recibe 80 de daño.
- El primer truco se activa 6000 ms después de empezar el combate, y luego cada (duración del truco + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. Los trucos rotan en orden.

## Números
- Vida del orbe: round(3 × potencia de la nave), como mínimo 1. Potencia de la nave = max(1, daño del disparo × cadencia).
- Velocidad de descenso: 1.7 px por paso (60 pasos por segundo); deriva lateral hacia la nave: 0.55 × 1.7 px por paso.
- Velocidad de regreso al jefe: 7 px por paso.
- Un cambio de fase (66 % y 33 % de HP) elimina los orbes que aún están en el aire.

## Cómo afrontarlo
- Dispara al orbe antes de que llegue al fondo: cuando se vuelve verde hiere al jefe un 4 %.
- Si no puedes destruirlo a tiempo, sal del rango horizontal de 92 px alrededor de su centro.
- Titán Rebote y Emperador del Vacío nunca toman prestado este truco.

## Enlaces
[Bosses](Bosses) · [Boss-Rebound](Boss-Rebound) · [Boss-Emperor](Boss-Emperor) · [Mut-Escort](Mut-Escort) · [Mut-Gravity](Mut-Gravity) · [Mut-Dusk](Mut-Dusk) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)
