# פרסי בוס

> הריגת בוס נותנת ניקוד, מטבעות, בונוס על הניצחון הראשון, שריון קבוע לריצה, ולפעמים חללית.

| פרט | ערך |
|---|---|
| ניקוד בונוס | `(500 + 100 × שלב) × דרגה` (×3 לבוס מיילסטון) |
| מטבעות | `(2000 + 400 × min(n, 60)) × מכפיל × מקדם HP` |
| מקדם HP | לכל בוס לפי מקדם ה-HP שלו (`joker` 0.5, `phoenix` 0.85, `vortex` 0.65, `baby_dragon` 1.6, `twins` 1). מוכפל בכל סכום המטבעות, כולל בונוס הניצחון הראשון |
| בונוס ניצחון ראשון | `2500 × מכפיל` מטבעות |
| מכפיל | 1 לבוס רגיל, 3 לבוס מיילסטון |
| שריון | +25 HP מרבי (+60 למיילסטון) |

## איך זה עובד
כשהבוס מת, השחקן מקבל ניקוד בונוס ומטבעות. `n` הוא מספר המפגש עם בוס, שמתחיל מ-0 (שלושת בוסי הספינות בשלבים 3, 5 ו-10 הם 0, ניבי התאומים הוא 1), ובחישוב המטבעות הוא נעצר ב-60. הניצחון הראשון על כל בוס מוסיף בונוס מטבעות. הרשימה של בוסים שכבר נוצחו נשמרת בדפדפן. אחרי הקרב ה-HP מתמלא במלואו, התחמושת מתמלאת, וה-HP המרבי עולה בשריון ([Mech-Boss-Plating](Mech-Boss-Plating)).
הניקוד מהבוס לא נחשב לעליית שלב ([Level-Up](Level-Up)). במשחק דיבאג (`startLvl`) לא מקבלים מטבעות, לא נרשם ניצחון ראשון ולא נפתחות חלליות.
ניצחון ראשון על `phoenix` פותח את החללית Phoenix, וניצחון ראשון על `vortex` פותח את Vortex, וניצחון ראשון על `joker` פותח את Joker, וניצחון ראשון על `baby_dragon` פותח את Dragon.

## מספרים
- ניקוד: `(500 + 100 × שלב) × דרגה` לבוס רגיל, פי 3 לבוס מיילסטון. לדוגמה: עוף החול (שלב 3) 800, מערבולת הזעם (שלב 5) 1000, הליצן (שלב 10) 1500, ניבי התאומים (שלב 15) 2000.
- מטבעות לבוס רגיל (מקדם HP 1): מ-2000 (n = 0) עד 26000 (n ≥ 60), ובמיילסטון פי 3 מזה.
- בונוס ניצחון ראשון: 2500 מטבעות לבוס רגיל, 7500 לבוס מיילסטון.
- שריון: +25 לבוס רגיל, +60 לבוס מיילסטון.

## איך מתמודדים
- הפרסים ניתנים רק בהריגה, ולכן כדאי לסיים את הקרב ולא רק לשרוד אותו.
- הניצחון הראשון הוא הכי משתלם בכל בוס, וגם הוא היחיד שפותח את Phoenix / Vortex / Joker / Dragon (דרך `phoenix` / `vortex` / `joker` / `baby_dragon`).

## קישורים
[Bosses](Bosses) · [Mech-Boss-Plating](Mech-Boss-Plating) · [Scoring](Scoring) · [Level-Up](Level-Up) · [Boss-Twins](Boss-Twins)

---

# Boss rewards

> Killing a boss gives score, coins, a first-kill bonus, permanent armour for the run, and sometimes a ship.

| Item | Value |
|---|---|
| Bonus score | `(500 + 100 × level) × tier` (×3 for a milestone boss) |
| Coins | `(2000 + 400 × min(n, 60)) × multiplier × HP factor` |
| HP factor | Per boss, from its own HP factor (`joker` 0.5, `phoenix` 0.85, `vortex` 0.65, `baby_dragon` 1.6, `twins` 1). It multiplies the whole coin total, first-kill bonus included |
| First-kill bonus | `2500 × multiplier` coins |
| Multiplier | 1 for a normal boss, 3 for a milestone boss |
| Plating | +25 max HP (+60 for a milestone) |

## How it works
When the boss dies, the player gets bonus score and coins. `n` is the boss encounter number, starting at 0 (the three ship bosses at levels 3, 5 and 10 are 0, Twin Fangs is 1), and it stops counting at 60 in the coin formula. The first kill of each boss adds a coin bonus. The list of bosses already beaten is stored in the browser. After the fight HP is refilled completely, ammo is refilled, and max HP goes up by the plating ([Mech-Boss-Plating](Mech-Boss-Plating)).
The boss score does not count toward the next level-up ([Level-Up](Level-Up)). In a debug game (`startLvl`) no coins are given, no first kill is recorded and no ships are unlocked.
The first kill of `phoenix` unlocks the Phoenix ship, the first kill of `vortex` unlocks the Vortex ship, the first kill of `joker` unlocks the Joker ship, and the first kill of `baby_dragon` unlocks the Dragon ship.

## Numbers
- Score: `(500 + 100 × level) × tier` for a normal boss, three times that for a milestone boss. Examples: Ashen Phoenix (level 3) 800, Maelstrom (level 5) 1000, The Jester (level 10) 1500, Twin Fangs (level 15) 2000.
- Coins for a normal boss (HP factor 1): from 2000 (n = 0) up to 26000 (n ≥ 60); a milestone gives three times that.
- First-kill bonus: 2500 coins for a normal boss, 7500 for a milestone boss.
- Plating: +25 for a normal boss, +60 for a milestone boss.

## How to deal with it
- Rewards are paid only on the kill, so finish the fight instead of just surviving it.
- The first kill of each boss pays the most, and it is the only one that unlocks Phoenix / Vortex / Joker / Dragon (through `phoenix` / `vortex` / `joker` / `baby_dragon`).

## Links
[Bosses](Bosses) · [Mech-Boss-Plating](Mech-Boss-Plating) · [Scoring](Scoring) · [Level-Up](Level-Up) · [Boss-Twins](Boss-Twins)

---

# جوائز الزعيم

> قتل الزعيم يمنح نقاطاً وعملات ومكافأة أول قتل ودرعاً دائماً للجولة، وأحياناً سفينة.

| البند | القيمة |
|---|---|
| نقاط المكافأة | `(500 + 100 × المرحلة) × المستوى` (×3 لزعيم المعلم) |
| العملات | `(2000 + 400 × min(n, 60)) × المعامل × معامل الصحة` |
| معامل الصحة | لكل زعيم حسب معامل صحته (`joker` 0.5، `phoenix` 0.85، `vortex` 0.65، `baby_dragon` 1.6، `twins` 1). يُضرب في إجمالي العملات كله، بما فيه مكافأة أول قتل |
| مكافأة أول قتل | `2500 × المعامل` عملة |
| المعامل | 1 للزعيم العادي، 3 لزعيم المعلم |
| الدرع | +25 صحة قصوى (+60 للمعلم) |

## كيف تعمل
عند موت الزعيم يحصل اللاعب على نقاط مكافأة وعملات. `n` هو رقم مواجهة الزعيم ويبدأ من 0 (زعماء السفن الثلاثة عند المراحل 3 و5 و10 هم 0، والنابان التوأمان 1)، ويتوقف عند 60 في معادلة العملات. أول قتل لكل زعيم يضيف مكافأة عملات. قائمة الزعماء الذين هُزموا تُحفظ في المتصفح. بعد المعركة تمتلئ الصحة بالكامل وتمتلئ الذخيرة، وترتفع الصحة القصوى بمقدار الدرع ([Mech-Boss-Plating](Mech-Boss-Plating)).
نقاط الزعيم لا تُحتسب للانتقال إلى المرحلة التالية ([Level-Up](Level-Up)). في لعبة التصحيح (`startLvl`) لا تُمنح عملات ولا يُسجَّل أول قتل ولا تُفتح سفن.
أول قتل لـ`phoenix` يفتح سفينة Phoenix، وأول قتل لـ`vortex` يفتح سفينة Vortex، وأول قتل لـ`joker` يفتح سفينة Joker، وأول قتل لـ`baby_dragon` يفتح سفينة Dragon.

## الأرقام
- النقاط: `(500 + 100 × المرحلة) × المستوى` للزعيم العادي، وثلاثة أضعاف ذلك لزعيم المعلم. أمثلة: العنقاء الرمادية (المرحلة 3) 800، الدوامة الهائجة (المرحلة 5) 1000، المهرج (المرحلة 10) 1500، النابان التوأمان (المرحلة 15) 2000.
- عملات الزعيم العادي (معامل الصحة 1): من 2000 (n = 0) إلى 26000 (n ≥ 60)، ولزعيم المعلم ثلاثة أضعاف ذلك.
- مكافأة أول قتل: 2500 عملة للزعيم العادي، 7500 لزعيم المعلم.
- الدرع: +25 للزعيم العادي، +60 لزعيم المعلم.

## كيف تتعامل معها
- الجوائز تُمنح عند القتل فقط، لذا أنهِ المعركة ولا تكتفِ بالنجاة.
- أول قتل لكل زعيم هو الأكثر ربحاً، وهو الوحيد الذي يفتح Phoenix / Vortex / Joker / Dragon (عبر `phoenix` / `vortex` / `joker` / `baby_dragon`).

## روابط
[الزعماء](Bosses) · [Mech-Boss-Plating](Mech-Boss-Plating) · [Scoring](Scoring) · [Level-Up](Level-Up) · [Boss-Twins](Boss-Twins)

---

# Награды за босса

> Убийство босса даёт очки, монеты, бонус за первую победу, постоянную броню на забег, а иногда и корабль.

| Параметр | Значение |
|---|---|
| Бонусные очки | `(500 + 100 × уровень) × ранг` (×3 за босса-рубежа) |
| Монеты | `(2000 + 400 × min(n, 60)) × множитель × множитель HP` |
| Множитель HP | Для каждого босса — его множитель HP (`joker` 0.5, `phoenix` 0.85, `vortex` 0.65, `baby_dragon` 1.6, `twins` 1). Умножает весь итог монет, включая бонус за первую победу |
| Бонус за первую победу | `2500 × множитель` монет |
| Множитель | 1 для обычного босса, 3 для босса-рубежа |
| Обшивка | +25 к макс. HP (+60 за рубеж) |

## Как работает
Когда босс погибает, игрок получает бонусные очки и монеты. `n` — номер встречи с боссом, начиная с 0 (три босса-корабля на уровнях 3, 5 и 10 — это 0, Клыки-Близнецы — 1); в формуле монет он ограничен значением 60. Первая победа над каждым боссом добавляет бонус монет. Список побеждённых боссов хранится в браузере. После боя HP полностью восстанавливается, боезапас пополняется, а максимальный HP растёт на величину обшивки ([Mech-Boss-Plating](Mech-Boss-Plating)).
Очки за босса не идут в счёт повышения уровня ([Level-Up](Level-Up)). В отладочной игре (`startLvl`) монеты не выдаются, первая победа не записывается и корабли не открываются.
Первая победа над `phoenix` открывает корабль Phoenix, над `vortex` — корабль Vortex, а над `joker` — корабль Joker, над `baby_dragon` — корабль Dragon.

## Числа
- Очки: `(500 + 100 × уровень) × ранг` за обычного босса, втрое больше за босса-рубежа. Примеры: Пепельный Феникс (уровень 3) 800, Мальстрём (уровень 5) 1000, Шут (уровень 10) 1500, Клыки-Близнецы (уровень 15) 2000.
- Монеты за обычного босса (множитель HP 1): от 2000 (n = 0) до 26000 (n ≥ 60); за босса-рубежа втрое больше.
- Бонус за первую победу: 2500 монет за обычного босса, 7500 за босса-рубежа.
- Обшивка: +25 за обычного босса, +60 за босса-рубежа.

## Как с этим справиться
- Награды выдаются только за убийство, поэтому нужно добить босса, а не просто выжить.
- Первая победа над каждым боссом самая выгодная, и только она открывает Phoenix / Vortex / Joker / Dragon (через `phoenix` / `vortex` / `joker` / `baby_dragon`).

## Ссылки
[Боссы](Bosses) · [Mech-Boss-Plating](Mech-Boss-Plating) · [Scoring](Scoring) · [Level-Up](Level-Up) · [Boss-Twins](Boss-Twins)

---

# Récompenses de boss

> Tuer un boss donne du score, des pièces, un bonus de première victoire, un blindage permanent pour la partie, et parfois un vaisseau.

| Élément | Valeur |
|---|---|
| Score bonus | `(500 + 100 × niveau) × rang` (×3 pour un boss de jalon) |
| Pièces | `(2000 + 400 × min(n, 60)) × multiplicateur × facteur PV` |
| Facteur PV | Pour chaque boss, selon son facteur de PV (`joker` 0.5, `phoenix` 0.85, `vortex` 0.65, `baby_dragon` 1.6, `twins` 1). Il multiplie tout le total de pièces, bonus de première victoire compris |
| Bonus de première victoire | `2500 × multiplicateur` pièces |
| Multiplicateur | 1 pour un boss normal, 3 pour un boss de jalon |
| Blindage | +25 PV max (+60 pour un jalon) |

## Fonctionnement
À la mort du boss, le joueur reçoit un score bonus et des pièces. `n` est le numéro de la rencontre avec un boss, à partir de 0 (les trois boss de vaisseau aux niveaux 3, 5 et 10 valent 0, les Crocs Jumeaux 1), et il est plafonné à 60 dans la formule des pièces. La première victoire sur chaque boss ajoute un bonus de pièces. La liste des boss déjà vaincus est conservée dans le navigateur. Après le combat, les PV sont entièrement restaurés, les munitions sont rechargées, et les PV max augmentent du blindage ([Mech-Boss-Plating](Mech-Boss-Plating)).
Le score du boss ne compte pas pour le passage au niveau suivant ([Level-Up](Level-Up)). Dans une partie de débogage (`startLvl`), aucune pièce n’est donnée, aucune première victoire n’est enregistrée et aucun vaisseau n’est débloqué.
La première victoire sur `phoenix` débloque le vaisseau Phoenix, sur `vortex` le vaisseau Vortex, sur `joker` le vaisseau Joker, et sur `baby_dragon` le vaisseau Dragon.

## Chiffres
- Score : `(500 + 100 × niveau) × rang` pour un boss normal, trois fois plus pour un boss de jalon. Exemples : Phénix de Cendre (niveau 3) 800, Maelström (niveau 5) 1000, Le Bouffon (niveau 10) 1500, Crocs Jumeaux (niveau 15) 2000.
- Pièces pour un boss normal (facteur PV 1) : de 2000 (n = 0) à 26000 (n ≥ 60) ; un jalon donne le triple.
- Bonus de première victoire : 2500 pièces pour un boss normal, 7500 pour un jalon.
- Blindage : +25 pour un boss normal, +60 pour un jalon.

## Comment s'en sortir
- Les récompenses ne sont versées qu’à la mort du boss : il faut finir le combat, pas seulement survivre.
- La première victoire sur chaque boss rapporte le plus, et c’est la seule qui débloque Phoenix / Vortex / Joker / Dragon (via `phoenix` / `vortex` / `joker` / `baby_dragon`).

## Liens
[Boss](Bosses) · [Mech-Boss-Plating](Mech-Boss-Plating) · [Scoring](Scoring) · [Level-Up](Level-Up) · [Boss-Twins](Boss-Twins)

---

# Recompensas de jefe

> Matar a un jefe da puntos, monedas, un bonus de primera victoria, blindaje permanente para la partida y, a veces, una nave.

| Elemento | Valor |
|---|---|
| Puntos extra | `(500 + 100 × nivel) × rango` (×3 para un jefe de hito) |
| Monedas | `(2000 + 400 × min(n, 60)) × multiplicador × factor de HP` |
| Factor de HP | Por cada jefe, según su factor de HP (`joker` 0.5, `phoenix` 0.85, `vortex` 0.65, `baby_dragon` 1.6, `twins` 1). Multiplica todo el total de monedas, incluido el bonus de primera victoria |
| Bonus de primera victoria | `2500 × multiplicador` monedas |
| Multiplicador | 1 para un jefe normal, 3 para un jefe de hito |
| Blindaje | +25 de HP máx. (+60 para un hito) |

## Cómo funciona
Cuando el jefe muere, el jugador recibe puntos extra y monedas. `n` es el número de encuentro con un jefe, empezando en 0 (los tres jefes de nave en los niveles 3, 5 y 10 valen 0, los Colmillos Gemelos 1), y en la fórmula de monedas se detiene en 60. La primera victoria sobre cada jefe añade un bonus de monedas. La lista de jefes ya derrotados se guarda en el navegador. Tras el combate el HP se rellena por completo, la munición se rellena y el HP máximo sube con el blindaje ([Mech-Boss-Plating](Mech-Boss-Plating)).
Los puntos del jefe no cuentan para subir de nivel ([Level-Up](Level-Up)). En una partida de depuración (`startLvl`) no se dan monedas, no se registra la primera victoria y no se desbloquean naves.
La primera victoria sobre `phoenix` desbloquea la nave Phoenix, sobre `vortex` la nave Vortex, sobre `joker` la nave Joker, y sobre `baby_dragon` la nave Dragon.

## Números
- Puntos: `(500 + 100 × nivel) × rango` por un jefe normal, el triple por un jefe de hito. Ejemplos: Fénix de Ceniza (nivel 3) 800, Maelstrom (nivel 5) 1000, El Bufón (nivel 10) 1500, Colmillos Gemelos (nivel 15) 2000.
- Monedas de un jefe normal (factor de HP 1): de 2000 (n = 0) a 26000 (n ≥ 60); un hito da el triple.
- Bonus de primera victoria: 2500 monedas por un jefe normal, 7500 por un hito.
- Blindaje: +25 por un jefe normal, +60 por un hito.

## Cómo afrontarlo
- Las recompensas solo se pagan al matar al jefe, así que hay que terminar el combate y no solo sobrevivir.
- La primera victoria sobre cada jefe es la que más da, y es la única que desbloquea Phoenix / Vortex / Joker / Dragon (con `phoenix` / `vortex` / `joker` / `baby_dragon`).

## Enlaces
[Jefes](Bosses) · [Mech-Boss-Plating](Mech-Boss-Plating) · [Scoring](Scoring) · [Level-Up](Level-Up) · [Boss-Twins](Boss-Twins)
