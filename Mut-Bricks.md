# לבנים (bricks)

> טריק שבוסים בעלייה לוקחים: שורה של לבנים נופלת לעבר השחקן.

| פרט | ערך |
|---|---|
| מפתח | `bricks` |
| לבנים בשורה | מקסימום בין 6 ל-W/62 מעוגל (W = רוחב הזירה) |
| גובה לבנה | 26 px |
| מהירות נפילה | 0.95 px לפריים |
| נזק לשחקן | 55 |
| בוסים שלא לוקחים אותו | `rampart` |

## איך זה עובד
- השורה נבנית מתחת לבוס.
- הלבנים נופלות לאט ו**חוסמות את הירי שלכם**.
- לבנה שמגיעה לתחתית המסך נעלמת. אם השחקן נמצא מתחתיה, הוא מקבל 55 נזק. לבנה שלא הגיעה לתחתית לא פוגעת בכם.
- כל לבנה נשברת בפגיעה אחת בסיסית. מספר הפגיעות מותאם לעוצמת הספינה.
- הטריק נמשך 900 ms, ואז הבוס ממשיך בהתקפות הרגילות שלו.

## איך מתמודדים
- ירו לבלוקים שמעליכם כדי לפתוח דרך, כי הם חוסמים גם את הירי שלכם.
- עברו לעמודה פנויה לפני שהשורה מגיעה לתחתית.

## קישורים
[Bosses](Bosses) · [Boss-Rampart](Boss-Rampart) · [Mut-Shards](Mut-Shards) · [Mut-Storm](Mut-Storm) · [Mech-Shard-Ring](Mech-Shard-Ring)

---

# Bricks (bricks)

> A trick that ranked-up bosses borrow: a row of bricks falls toward the player.

| Item | Value |
|---|---|
| Key | `bricks` |
| Bricks per row | the larger of 6 and W/62, rounded (W = arena width) |
| Brick height | 26 px |
| Fall speed | 0.95 px per frame |
| Damage to the player | 55 |
| Bosses that never borrow it | `rampart` |

## How it works
- The row is built just below the boss.
- The bricks fall slowly and **block your shots**.
- A brick that reaches the bottom of the screen disappears. If the player is under it, the player takes 55 damage. A brick that never reaches the bottom does not hurt you.
- Each brick breaks after one basic hit. The hit count scales with your ship's power.
- The trick lasts 900 ms, then the boss goes back to its normal attacks.

## How to deal with it
- Shoot the bricks above you to open a path, because they also block your shots.
- Move to a clear column before the row reaches the bottom.

## Links
[Bosses](Bosses) · [Boss-Rampart](Boss-Rampart) · [Mut-Shards](Mut-Shards) · [Mut-Storm](Mut-Storm) · [Mech-Shard-Ring](Mech-Shard-Ring)

---

# الكتل (bricks)

> حيلة يستعيرها الزعماء المترقّون: صفّ من الكتل يسقط نحو اللاعب.

| البند | القيمة |
|---|---|
| المفتاح | `bricks` |
| الكتل في الصف | أكبر قيمة بين 6 و W/62 مقرّبًا (W = عرض الساحة) |
| ارتفاع الكتلة | 26 px |
| سرعة السقوط | 0.95 px لكل إطار |
| الضرر للاعب | 55 |
| زعماء لا يستعيرونها | `rampart` |

## كيف تعمل
- يُبنى الصف تحت الزعيم مباشرة.
- تسقط الكتل ببطء و**تحجب طلقاتك**.
- الكتلة التي تصل إلى أسفل الشاشة تختفي. إذا كان اللاعب تحتها يتلقى 55 ضررًا. الكتلة التي لا تصل إلى الأسفل لا تؤذيك.
- تنكسر كل كتلة بإصابة أساسية واحدة. عدد الإصابات يتناسب مع قوة سفينتك.
- تستمر الحيلة 900 ms، ثم يعود الزعيم إلى هجماته العادية.

## كيف تتعامل معها
- أطلق على الكتل فوقك لتفتح طريقًا، لأنها تحجب طلقاتك أيضًا.
- انتقل إلى عمود خالٍ قبل أن يصل الصف إلى الأسفل.

## روابط
[Bosses](Bosses) · [Boss-Rampart](Boss-Rampart) · [Mut-Shards](Mut-Shards) · [Mut-Storm](Mut-Storm) · [Mech-Shard-Ring](Mech-Shard-Ring)

---

# Кирпичи (bricks)

> Приём, который заимствуют возвышенные боссы: ряд кирпичей падает к игроку.

| Параметр | Значение |
|---|---|
| Ключ | `bricks` |
| Кирпичей в ряду | большее из 6 и W/62, округлённое (W = ширина арены) |
| Высота кирпича | 26 px |
| Скорость падения | 0.95 px за кадр |
| Урон игроку | 55 |
| Боссы, которые его не заимствуют | `rampart` |

## Как работает
- Ряд строится непосредственно под боссом.
- Кирпичи медленно падают и **блокируют ваши выстрелы**.
- Кирпич, который доходит до низа экрана, исчезает. Если игрок под ним, он получает 55 урона. Кирпич, не дошедший до низа, вас не задевает.
- Каждый кирпич разрушается от одного базового попадания. Число попаданий масштабируется по мощности вашего корабля.
- Приём длится 900 ms, затем босс возвращается к обычным атакам.

## Как с этим справиться
- Стреляйте по кирпичам над вами, чтобы открыть проход: они блокируют и ваши выстрелы.
- Перейдите в свободную колонну, пока ряд не дошёл до низа.

## Ссылки
[Bosses](Bosses) · [Boss-Rampart](Boss-Rampart) · [Mut-Shards](Mut-Shards) · [Mut-Storm](Mut-Storm) · [Mech-Shard-Ring](Mech-Shard-Ring)

---

# Briques (bricks)

> Une technique empruntée par les boss élevés : une rangée de briques tombe vers le joueur.

| Élément | Valeur |
|---|---|
| Clé | `bricks` |
| Briques par rangée | le plus grand de 6 et de W/62, arrondi (W = largeur de l’arène) |
| Hauteur d’une brique | 26 px |
| Vitesse de chute | 0.95 px par image |
| Dégâts au joueur | 55 |
| Boss qui ne l’empruntent jamais | `rampart` |

## Fonctionnement
- La rangée se construit juste sous le boss.
- Les briques tombent lentement et **bloquent tes tirs**.
- Une brique qui atteint le bas de l’écran disparaît. Si le joueur est dessous, il subit 55 dégâts. Une brique qui n’atteint pas le bas ne te blesse pas.
- Chaque brique se brise à un coup de base. Le nombre de coups dépend de la puissance de ton vaisseau.
- La technique dure 900 ms, puis le boss reprend ses attaques normales.

## Comment s’en sortir
- Tire sur les briques au-dessus de toi pour ouvrir un passage, car elles bloquent aussi tes tirs.
- Passe dans une colonne libre avant que la rangée n’atteigne le bas.

## Liens
[Bosses](Bosses) · [Boss-Rampart](Boss-Rampart) · [Mut-Shards](Mut-Shards) · [Mut-Storm](Mut-Storm) · [Mech-Shard-Ring](Mech-Shard-Ring)

---

# Ladrillos (bricks)

> Un truco que toman prestado los jefes ascendidos: una fila de ladrillos cae hacia el jugador.

| Elemento | Valor |
|---|---|
| Clave | `bricks` |
| Ladrillos por fila | el mayor entre 6 y W/62, redondeado (W = ancho de la arena) |
| Altura de ladrillo | 26 px |
| Velocidad de caída | 0.95 px por fotograma |
| Daño al jugador | 55 |
| Jefes que nunca lo toman prestado | `rampart` |

## Cómo funciona
- La fila se construye justo debajo del jefe.
- Los ladrillos caen despacio y **bloquean tus disparos**.
- Un ladrillo que llega al fondo de la pantalla desaparece. Si el jugador está debajo, recibe 55 de daño. Un ladrillo que no llega al fondo no te hace daño.
- Cada ladrillo se rompe con un impacto base. El número de impactos depende de la potencia de tu nave.
- El truco dura 900 ms y después el jefe vuelve a sus ataques normales.

## Cómo afrontarlo
- Dispara a los ladrillos sobre ti para abrir paso, porque también bloquean tus disparos.
- Muévete a una columna libre antes de que la fila llegue al fondo.

## Enlaces
[Bosses](Bosses) · [Boss-Rampart](Boss-Rampart) · [Mut-Shards](Mut-Shards) · [Mut-Storm](Mut-Storm) · [Mech-Shard-Ring](Mech-Shard-Ring)
