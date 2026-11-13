# שריון

> המילה "שריון" במשחק מתארת שני דברים: שריון קבוע שהשחקן מקבל אחרי בוס, ולוח שריון שחוסם יריות על גוף הבוס.

| פרט | ערך |
|---|---|
| שריון שחקן, בוס רגיל | +25 HP מרבי |
| שריון שחקן, בוס מיילסטון | +60 HP מרבי |
| תקרת מונה השריון | 1500 |
| HP מרבי בזמן קרב בוס | לפחות 600 |
| לוח שריון של בוס (`bulwark`) | 56% מרוחב הבוס, חוסם יריות |

## איך זה עובד
**שריון השחקן.** בתחילת קרב בוס אם ה-HP המרבי של השחקן נמוך מ-600, הוא עולה ל-600 וה-HP מתמלא. כשהבוס מת, ה-HP המרבי חוזר לערך שהיה לפני הקרב ועוד השריון החדש, וה-HP מתמלא. השריון נשאר עד סוף המשחק ונצבר מבוס לבוס. מונה השריון (`runHpBonus`) נעצר ב-1500, והוא מתאפס בתחילת משחק חדש.
**לוח שריון של בוס.** `bulwark` (ובצורת המבצר של `architect`) נושא לוח שמכסה 56% מרוחבו. לוח כזה חוסם כל ירייה שפוגעת בו, והירייה נעלמת בלי לגרום נזק. הלוח זז לצד השני בהחלקה, והצד שלא מכוסה פתוח לפגיעה ([Boss-Bulwark](Boss-Bulwark)).

## מספרים
- שריון שחקן: +25 לבוס רגיל, +60 לבוס מיילסטון.
- תקרת מונה השריון: 1500.
- HP מרבי בזמן קרב: לפחות 600 (`ARENA_HP`), ובסיומו חוזר לערך שלפני הקרב ועוד השריון.
- לוח הבוס: רוחב 0.56 מרוחב הבוס, וגובה 0.62 מגובהו ב-`bulwark`.
- קלף `shift` של `bulwark` אורך 700 ms.

## איך מתמודדים
- בקרב נגד לוח שריון, תעמוד מתחת לצד הפתוח ותירה משם.
- אל תירה דרך הלוח: היריות נעלמות בלי נזק.
- שריון השחקן נשמר, ולכן כל בוס שמנצחים מקל על הבאים.

## קישורים
[Bosses](Bosses) · [Boss-Bulwark](Boss-Bulwark) · [Mech-Boss-Rewards](Mech-Boss-Rewards) · [Mech-Kill-Heal](Mech-Kill-Heal) · [Gameplay-Basics](Gameplay-Basics)

---

# Plating

> In the game, "plating" means two things: the permanent armour the player gains after a boss, and an armour plate on a boss that blocks shots.

| Item | Value |
|---|---|
| Player plating, normal boss | +25 max HP |
| Player plating, milestone boss | +60 max HP |
| Plating counter cap | 1500 |
| Max HP during a boss fight | at least 600 |
| Boss armour plate (`bulwark`) | 56% of the boss width, blocks shots |

## How it works
**Player plating.** At the start of a boss fight if the player's max HP is below 600, it is raised to 600 and HP is filled. When the boss dies, max HP returns to the value it had before the fight plus the new plating, and HP is filled. The plating stays until the end of the game and stacks from boss to boss. The plating counter (`runHpBonus`) stops at 1500, and it resets when a new game starts.
**Boss armour plate.** `bulwark` (and the fortress form of `architect`) carries a plate that covers 56% of its width. Such a plate blocks every shot that hits it, and the shot disappears without doing damage. The plate slides to the other side, and the uncovered side is open to hits ([Boss-Bulwark](Boss-Bulwark)).

## Numbers
- Player plating: +25 for a normal boss, +60 for a milestone boss.
- Plating counter cap: 1500.
- Max HP during the fight: at least 600 (`ARENA_HP`); afterwards it returns to the pre-fight value plus the plating.
- Boss plate: width 0.56 of the boss width, and height 0.62 of its height on `bulwark`.
- The `shift` card of `bulwark` lasts 700 ms.

## How to deal with it
- Against a boss plate, stand under the open side and shoot from there.
- Do not shoot through the plate: the shots vanish without damage.
- Player plating is kept, so every boss you beat makes the next ones easier.

## Links
[Bosses](Bosses) · [Boss-Bulwark](Boss-Bulwark) · [Mech-Boss-Rewards](Mech-Boss-Rewards) · [Mech-Kill-Heal](Mech-Kill-Heal) · [Gameplay-Basics](Gameplay-Basics)

---

# الدرع

> كلمة "الدرع" في اللعبة تعني شيئين: درعاً دائماً يكسبه اللاعب بعد الزعيم، ولوح درع على الزعيم يحجب الطلقات.

| البند | القيمة |
|---|---|
| درع اللاعب، زعيم عادي | +25 صحة قصوى |
| درع اللاعب، زعيم المعلم | +60 صحة قصوى |
| سقف عدّاد الدرع | 1500 |
| الصحة القصوى أثناء معركة الزعيم | 600 على الأقل |
| لوح درع الزعيم (`bulwark`) | 56% من عرض الزعيم، يحجب الطلقات |

## كيف تعمل
**درع اللاعب.** عند بدء معركة الزعيم إذا كانت صحة اللاعب القصوى أقل من 600 فإنها ترتفع إلى 600 وتمتلئ الصحة. عند موت الزعيم تعود الصحة القصوى إلى قيمتها قبل المعركة مضافاً إليها الدرع الجديد، وتمتلئ الصحة. يبقى الدرع حتى نهاية اللعبة ويتراكم من زعيم إلى آخر. عدّاد الدرع (`runHpBonus`) يتوقف عند 1500، ويُعاد ضبطه عند بدء لعبة جديدة.
**لوح درع الزعيم.** يحمل `bulwark` (وشكل الحصن لدى `architect`) لوحاً يغطي 56% من عرضه. هذا اللوح يحجب كل طلقة تصيبه، وتختفي الطلقة دون ضرر. ينزلق اللوح إلى الجانب الآخر، والجانب غير المغطى مفتوح للإصابة ([Boss-Bulwark](Boss-Bulwark)).

## الأرقام
- درع اللاعب: +25 للزعيم العادي، +60 لزعيم المعلم.
- سقف عدّاد الدرع: 1500.
- الصحة القصوى أثناء المعركة: 600 على الأقل (`ARENA_HP`)، وبعدها تعود إلى قيمتها قبل المعركة مضافاً إليها الدرع.
- لوح الزعيم: عرضه 0.56 من عرض الزعيم، وارتفاعه 0.62 من ارتفاعه في `bulwark`.
- بطاقة `shift` عند `bulwark` تستغرق 700 ms.

## كيف تتعامل معه
- أمام لوح درع الزعيم، قف تحت الجانب المفتوح وأطلق النار من هناك.
- لا تطلق النار عبر اللوح: الطلقات تختفي دون ضرر.
- درع اللاعب يبقى، فكل زعيم تهزمه يسهّل ما بعده.

## روابط
[الزعماء](Bosses) · [Boss-Bulwark](Boss-Bulwark) · [Mech-Boss-Rewards](Mech-Boss-Rewards) · [Mech-Kill-Heal](Mech-Kill-Heal) · [Gameplay-Basics](Gameplay-Basics)

---

# Обшивка

> В игре «обшивка» — это две вещи: постоянная броня, которую игрок получает после босса, и броневая пластина на боссе, блокирующая выстрелы.

| Параметр | Значение |
|---|---|
| Обшивка игрока, обычный босс | +25 к макс. HP |
| Обшивка игрока, босс-рубеж | +60 к макс. HP |
| Предел счётчика обшивки | 1500 |
| Макс. HP во время боя с боссом | не менее 600 |
| Пластина босса (`bulwark`) | 56% ширины босса, блокирует выстрелы |

## Как работает
**Обшивка игрока.** В начале боя с боссом если максимальный HP игрока ниже 600, он поднимается до 600, и HP заполняется. Когда босс погибает, максимальный HP возвращается к значению до боя плюс новая обшивка, и HP заполняется. Обшивка остаётся до конца игры и накапливается от босса к боссу. Счётчик обшивки (`runHpBonus`) останавливается на 1500 и обнуляется при начале новой игры.
**Пластина босса.** `bulwark` (и форма-крепость у `architect`) несёт пластину, закрывающую 56% его ширины. Такая пластина блокирует каждый выстрел, который в неё попал, и выстрел исчезает без урона. Пластина скользит на другую сторону, а незакрытая сторона открыта для попаданий ([Boss-Bulwark](Boss-Bulwark)).

## Числа
- Обшивка игрока: +25 за обычного босса, +60 за босса-рубежа.
- Предел счётчика обшивки: 1500.
- Макс. HP во время боя: не менее 600 (`ARENA_HP`); после боя он возвращается к значению до боя плюс обшивка.
- Пластина босса: ширина 0.56 ширины босса, высота 0.62 его высоты у `bulwark`.
- Карта `shift` у `bulwark` длится 700 мс.

## Как с этим справиться
- Против пластины босса встань под открытой стороной и стреляй оттуда.
- Не стреляй сквозь пластину: выстрелы исчезают без урона.
- Обшивка игрока сохраняется, поэтому каждый побеждённый босс облегчает следующих.

## Ссылки
[Боссы](Bosses) · [Boss-Bulwark](Boss-Bulwark) · [Mech-Boss-Rewards](Mech-Boss-Rewards) · [Mech-Kill-Heal](Mech-Kill-Heal) · [Gameplay-Basics](Gameplay-Basics)

---

# Blindage

> Dans le jeu, le « blindage » désigne deux choses : l’armure permanente que le joueur gagne après un boss, et une plaque blindée sur un boss qui bloque les tirs.

| Élément | Valeur |
|---|---|
| Blindage du joueur, boss normal | +25 PV max |
| Blindage du joueur, boss de jalon | +60 PV max |
| Plafond du compteur de blindage | 1500 |
| PV max pendant un combat de boss | au moins 600 |
| Plaque blindée du boss (`bulwark`) | 56 % de la largeur du boss, bloque les tirs |

## Fonctionnement
**Blindage du joueur.** Au début d’un combat de boss, si les PV max du joueur sont inférieurs à 600, ils montent à 600 et les PV sont remplis. À la mort du boss, les PV max reviennent à leur valeur d’avant le combat plus le nouveau blindage, et les PV sont remplis. Le blindage reste jusqu’à la fin de la partie et s’accumule de boss en boss. Le compteur de blindage (`runHpBonus`) s’arrête à 1500 et se remet à zéro au début d’une nouvelle partie.
**Plaque blindée du boss.** `bulwark` (et la forme forteresse de `architect`) porte une plaque qui couvre 56 % de sa largeur. Cette plaque bloque tout tir qui la touche, et le tir disparaît sans dégâts. La plaque glisse de l’autre côté, et le côté non couvert est exposé aux coups ([Boss-Bulwark](Boss-Bulwark)).

## Chiffres
- Blindage du joueur : +25 pour un boss normal, +60 pour un boss de jalon.
- Plafond du compteur de blindage : 1500.
- PV max pendant le combat : au moins 600 (`ARENA_HP`) ; ensuite ils reviennent à la valeur d’avant le combat plus le blindage.
- Plaque du boss : largeur 0.56 de celle du boss, et hauteur 0.62 de la sienne pour `bulwark`.
- La carte `shift` de `bulwark` dure 700 ms.

## Comment s'en sortir
- Face à la plaque d’un boss, place-toi sous le côté ouvert et tire de là.
- Ne tire pas à travers la plaque : les tirs disparaissent sans dégâts.
- Le blindage du joueur est conservé : chaque boss vaincu facilite les suivants.

## Liens
[Boss](Bosses) · [Boss-Bulwark](Boss-Bulwark) · [Mech-Boss-Rewards](Mech-Boss-Rewards) · [Mech-Kill-Heal](Mech-Kill-Heal) · [Gameplay-Basics](Gameplay-Basics)

---

# Blindaje

> En el juego, el «blindaje» designa dos cosas: la armadura permanente que gana el jugador tras un jefe, y una placa blindada del jefe que bloquea los disparos.

| Elemento | Valor |
|---|---|
| Blindaje del jugador, jefe normal | +25 de HP máx. |
| Blindaje del jugador, jefe de hito | +60 de HP máx. |
| Tope del contador de blindaje | 1500 |
| HP máx. durante un combate de jefe | al menos 600 |
| Placa blindada del jefe (`bulwark`) | 56 % del ancho del jefe, bloquea disparos |

## Cómo funciona
**Blindaje del jugador.** Al empezar un combate de jefe, si el HP máximo del jugador es inferior a 600, sube a 600 y el HP se rellena. Cuando el jefe muere, el HP máximo vuelve al valor previo al combate más el nuevo blindaje, y el HP se rellena. El blindaje permanece hasta el final de la partida y se acumula de jefe en jefe. El contador de blindaje (`runHpBonus`) se detiene en 1500 y se reinicia al empezar una partida nueva.
**Placa blindada del jefe.** `bulwark` (y la forma fortaleza de `architect`) lleva una placa que cubre el 56 % de su anchura. Esa placa bloquea todo disparo que la golpea, y el disparo desaparece sin causar daño. La placa se desliza al otro lado, y el lado sin cubrir queda abierto a los impactos ([Boss-Bulwark](Boss-Bulwark)).

## Números
- Blindaje del jugador: +25 por un jefe normal, +60 por un jefe de hito.
- Tope del contador de blindaje: 1500.
- HP máx. durante el combate: al menos 600 (`ARENA_HP`); después vuelve al valor previo más el blindaje.
- Placa del jefe: anchura 0.56 de la del jefe, y altura 0.62 de la suya en `bulwark`.
- La carta `shift` de `bulwark` dura 700 ms.

## Cómo afrontarlo
- Ante la placa de un jefe, colócate bajo el lado abierto y dispara desde ahí.
- No dispares a través de la placa: los disparos desaparecen sin daño.
- El blindaje del jugador se conserva: cada jefe derrotado facilita los siguientes.

## Enlaces
[Jefes](Bosses) · [Boss-Bulwark](Boss-Bulwark) · [Mech-Boss-Rewards](Mech-Boss-Rewards) · [Mech-Kill-Heal](Mech-Kill-Heal) · [Gameplay-Basics](Gameplay-Basics)
