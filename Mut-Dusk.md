# דמדומים

> טריק שמחזירים בוסים מדורגים: הזירה חשוכה ורק כתם אור קטן נשאר גלוי.

| פרט | ערך |
|---|---|
| מפתח | `dusk` |
| משך החושך | 4200 ms |
| רדיוס כתם האור | 175 px |
| הפסקה אחרי הטריק | 4200 ms |
| בוסים שלא לוקחים אותו | פרח הלילה, ליקוי, קיסר הריק |

## איך זה עובד
- מהמפגש השני עם בוס (tier 2 ומעלה) הוא לוקח עד min(3, tier−1) טריקים מושאלים, ו`dusk` הוא אחד מעשרת הטריקים האפשריים.
- הטריק מכסה את הזירה בשכבה כהה (אטימות 0.94 בקצה) עם כתם שקוף סביב מרכז-תחתית המסך. הוא לא פוגע בספינה ישירות.
- הטריק הראשון מופעל 6000 ms אחרי תחילת הקרב, ואחר כך כל (משך הטריק + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. הטריקים מתחלפים לפי הסדר.
- אצל בוס שלוקח את הטריק בהשאלה, כתם האור נשאר קבוע באמצע רוחב הזירה ולא עוקב אחרי הספינה. רק פרח הלילה, ליקוי וקיסר הריק מזיזים אותו עם הספינה.

## מספרים
- חושך: 4200 ms. הכתם שקוף עד כ-50% מהרדיוס (175 px) ומתכהה עד הקצה.
- מרכז הכתם: 55 px מעל תחתית הזירה.
- מעבר פאזה (66% ו-33% HP) מכבה את החושך מיד.

## איך מתמודדים
- החושך נמשך 4200 ms בלבד; הישארו בתוך כתם האור ואל תתרחקו לצדדים.
- מעבר פאזה מסיים אותו מוקדם.
- פרח הלילה, ליקוי וקיסר הריק לא לוקחים את הטריק הזה.

## קישורים
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor) · [Mut-Escort](Mut-Escort) · [Mut-Gravity](Mut-Gravity) · [Mut-Orbs](Mut-Orbs) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# Dusk

> A trick that ascended bosses borrow: the arena goes dark and only a small pool of light stays visible.

| Item | Value |
|---|---|
| Key | `dusk` |
| Darkness duration | 4200 ms |
| Light pool radius | 175 px |
| Pause after the trick | 4200 ms |
| Bosses that never borrow it | Nightshade, Eclipse, Void Emperor |

## How it works
- From a boss's second appearance (tier 2 and up) it borrows up to min(3, tier−1) tricks, and `dusk` is one of the ten possible tricks.
- The trick covers the arena with a dark layer (0.94 opacity at the edge) with a clear pool near the bottom centre of the screen. It does not damage the ship directly.
- The first trick fires 6000 ms after the fight starts, then every (trick duration + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. Tricks rotate in order.
- When a boss borrows this trick, the pool of light stays fixed at the horizontal middle of the arena and does not follow the ship. Only Nightshade, Eclipse and Void Emperor move it with the ship.

## Numbers
- Darkness: 4200 ms. The pool is clear up to about 50% of its radius (175 px) and darkens toward the edge.
- Pool centre: 55 px above the bottom of the arena.
- A phase change (66% and 33% HP) switches the darkness off at once.

## How to deal with it
- The darkness lasts only 4200 ms; stay inside the pool of light and avoid drifting to the sides.
- A phase change ends it early.
- Nightshade, Eclipse and Void Emperor never borrow this trick.

## Links
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor) · [Mut-Escort](Mut-Escort) · [Mut-Gravity](Mut-Gravity) · [Mut-Orbs](Mut-Orbs) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# الغسق

> حيلة يستعيرها الزعماء المترقّون: تُظلم الساحة ولا يبقى مرئيًا سوى بقعة ضوء صغيرة.

| البند | القيمة |
|---|---|
| المفتاح | `dusk` |
| مدة العتمة | 4200 ms |
| نصف قطر بقعة الضوء | 175 px |
| الوقفة بعد الحيلة | 4200 ms |
| زعماء لا يستعيرونها | زهرة الليل، الكسوف، إمبراطور الفراغ |

## كيف تعمل
- بدءًا من المواجهة الثانية مع الزعيم (tier 2 فما فوق) يستعير حتى min(3, tier−1) من الحيل، و`dusk` واحدة من الحيل العشر الممكنة.
- تغطي الحيلة الساحة بطبقة داكنة (عتمة 0.94 عند الحافة) مع بقعة شفافة قرب منتصف أسفل الشاشة. وهي لا تؤذي السفينة مباشرة.
- تُفعَّل الحيلة الأولى بعد 6000 ms من بدء القتال، ثم كل (مدة الحيلة + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. تتناوب الحيل بالترتيب.
- عندما يستعير الزعيم هذه الحيلة تبقى بقعة الضوء ثابتة في منتصف عرض الساحة ولا تتبع السفينة. فقط زهرة الليل والكسوف وإمبراطور الفراغ يحركونها مع السفينة.

## الأرقام
- العتمة: 4200 ms. البقعة شفافة حتى نحو 50% من نصف قطرها (175 px) ثم تعتم نحو الحافة.
- مركز البقعة: 55 px فوق أسفل الساحة.
- تغيّر الطور (عند 66% و33% من الصحة) يطفئ العتمة فورًا.

## كيف تتعامل معها
- العتمة تدوم 4200 ms فقط؛ ابقَ داخل بقعة الضوء وتجنب الانجراف إلى الجانبين.
- تغيّر الطور ينهيها مبكرًا.
- زهرة الليل والكسوف وإمبراطور الفراغ لا يستعيرون هذه الحيلة أبدًا.

## روابط
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor) · [Mut-Escort](Mut-Escort) · [Mut-Gravity](Mut-Gravity) · [Mut-Orbs](Mut-Orbs) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# Сумерки

> Приём, который заимствуют возвышенные боссы: арена темнеет, видимо лишь небольшое пятно света.

| Параметр | Значение |
|---|---|
| Ключ | `dusk` |
| Длительность тьмы | 4200 ms |
| Радиус пятна света | 175 px |
| Пауза после приёма | 4200 ms |
| Боссы, которые его не заимствуют | Ночная Тень, Затмение, Император Пустоты |

## Как работает
- Со второй встречи с боссом (tier 2 и выше) он заимствует до min(3, tier−1) приёмов, и `dusk` — один из десяти возможных приёмов.
- Приём накрывает арену тёмным слоем (непрозрачность 0.94 у края) с прозрачным пятном у нижнего центра экрана. Корабль он напрямую не ранит.
- Первый приём срабатывает через 6000 ms после начала боя, затем каждые (длительность приёма + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. Приёмы идут по очереди.
- Когда босс заимствует этот приём, пятно света остаётся неподвижным в середине ширины арены и не следует за кораблём. Только Ночная Тень, Затмение и Император Пустоты двигают его вместе с кораблём.

## Числа
- Тьма: 4200 ms. Пятно прозрачно примерно до 50% радиуса (175 px) и темнеет к краю.
- Центр пятна: 55 px выше низа арены.
- Смена фазы (66% и 33% HP) сразу выключает тьму.

## Как с этим справиться
- Тьма длится только 4200 ms; оставайтесь внутри пятна света и не дрейфуйте к краям.
- Смена фазы заканчивает её раньше.
- Ночная Тень, Затмение и Император Пустоты никогда не заимствуют этот приём.

## Ссылки
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor) · [Mut-Escort](Mut-Escort) · [Mut-Gravity](Mut-Gravity) · [Mut-Orbs](Mut-Orbs) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# Crépuscule

> Une technique empruntée par les boss élevés : l’arène s’assombrit et seule une petite tache de lumière reste visible.

| Élément | Valeur |
|---|---|
| Clé | `dusk` |
| Durée de l’obscurité | 4200 ms |
| Rayon de la tache de lumière | 175 px |
| Pause après la technique | 4200 ms |
| Boss qui ne l’empruntent jamais | Belladone, Éclipse, Empereur du Vide |

## Fonctionnement
- À partir de la deuxième apparition d’un boss (tier 2 et plus), il emprunte jusqu’à min(3, tier−1) techniques, et `dusk` est l’une des dix techniques possibles.
- La technique couvre l’arène d’un voile sombre (opacité 0.94 au bord) avec une zone claire près du bas au centre de l’écran. Elle ne blesse pas directement le vaisseau.
- La première technique se déclenche 6000 ms après le début du combat, puis toutes les (durée de la technique + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. Les techniques tournent dans l’ordre.
- Quand un boss emprunte cette technique, la tache de lumière reste fixe au milieu de la largeur de l’arène et ne suit pas le vaisseau. Seuls Belladone, Éclipse et Empereur du Vide la déplacent avec le vaisseau.

## Chiffres
- Obscurité : 4200 ms. La tache est claire jusqu’à environ 50 % de son rayon (175 px) puis s’assombrit vers le bord.
- Centre de la tache : 55 px au-dessus du bas de l’arène.
- Un changement de phase (66 % et 33 % de PV) coupe l’obscurité aussitôt.

## Comment s'en sortir
- L’obscurité ne dure que 4200 ms ; restez dans la tache de lumière et évitez de dériver sur les côtés.
- Un changement de phase l’interrompt plus tôt.
- Belladone, Éclipse et Empereur du Vide n’empruntent jamais cette technique.

## Liens
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor) · [Mut-Escort](Mut-Escort) · [Mut-Gravity](Mut-Gravity) · [Mut-Orbs](Mut-Orbs) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)

---

# Crepúsculo

> Un truco que toman prestado los jefes ascendidos: la arena se oscurece y solo queda visible una pequeña zona de luz.

| Elemento | Valor |
|---|---|
| Clave | `dusk` |
| Duración de la oscuridad | 4200 ms |
| Radio de la zona de luz | 175 px |
| Pausa tras el truco | 4200 ms |
| Jefes que nunca lo toman prestado | Belladona, Eclipse, Emperador del Vacío |

## Cómo funciona
- Desde la segunda aparición de un jefe (tier 2 y superior) toma prestados hasta min(3, tier−1) trucos, y `dusk` es uno de los diez trucos posibles.
- El truco cubre la arena con una capa oscura (opacidad 0.94 en el borde) con una zona clara cerca del centro inferior de la pantalla. No daña la nave directamente.
- El primer truco se activa 6000 ms después de empezar el combate, y luego cada (duración del truco + 6500 ÷ (1 + 0.15 × (tier − 2))) ms. Los trucos rotan en orden.
- Cuando un jefe toma prestado este truco, la zona de luz queda fija en la mitad del ancho de la arena y no sigue a la nave. Solo Belladona, Eclipse y Emperador del Vacío la mueven con la nave.

## Números
- Oscuridad: 4200 ms. La zona es clara hasta cerca del 50 % de su radio (175 px) y se oscurece hacia el borde.
- Centro de la zona: 55 px sobre el fondo de la arena.
- Un cambio de fase (66 % y 33 % de HP) apaga la oscuridad al instante.

## Cómo afrontarlo
- La oscuridad dura solo 4200 ms; quédate dentro de la zona de luz y evita desplazarte a los lados.
- Un cambio de fase la termina antes.
- Belladona, Eclipse y Emperador del Vacío nunca toman prestado este truco.

## Enlaces
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor) · [Mut-Escort](Mut-Escort) · [Mut-Gravity](Mut-Gravity) · [Mut-Orbs](Mut-Orbs) · [Mut-Bricks](Mut-Bricks) · [Mut-Shards](Mut-Shards)
