# חשיפה

> אחרי התקפות מסוימות הבוס נחשף לזמן קצר, וכל ירייה שפוגעת בו גורמת פי 2 נזק.

| פרט | ערך |
|---|---|
| מכפיל נזק בזמן חשיפה | ×2 |
| תקרת נזק לירייה רגילה | 9 (לפני המכפיל) |
| תקרת נזק לירייה מוחזרת (ricochet) | 18 (לפני המכפיל) |
| חשיפה בכל מעבר פאזה | 1500 ms |
| חשיפה אחרי `shield` של `cubeking` | 1500 ms |
| חשיפה אחרי `beam` של `cubeking` | 1200 ms |

## איך זה עובד
הרבה בוסים מסיימים התקפה חזקה בחשיפה. בזמן החשיפה הבוס זוהר, פס החיים שלו משתנה, ונזק שהוא סופג מוכפל. חשיפה חדשה לא מצטברת עם הישנה: נשמר הזמן הארוך מביניהם. המכפיל חל על יריות ועל יכולות של הספינה, והוא מוכפל גם במכפיל האישי של הבוס אם יש לו כזה. הוא לא עוזר כשהבוס חסין או מוגן במגן: שם הנזק נשאר 0. תקרת הנזק של ירייה (9, או 18 ל-ricochet) נבדקת לפני הכפל, ולכן ירייה רגילה בחשיפה גורמת עד 18.
`cubeking` מציג זאת בצורה הברורה ביותר: אחרי `shield` הוא נחשף 1500 ms, אחרי `beam` 1200 ms, ואחרי `slam` 1000 ms ([Boss-Cubeking](Boss-Cubeking)).

## מספרים
- מכפיל: ×2.
- נזק מרבי לירייה רגילה: 9, ולכן עד 18 בחשיפה.
- נזק מרבי לירייה מוחזרת: 18, ולכן עד 36 בחשיפה.
- בכל מעבר פאזה הבוס נחשף 1500 ms (ובמקביל נחסמות ההתקפות שלו ל-1500 ms).
- התקפות שנגמרות בחשיפה משתמשות בזמנים שונים לכל בוס (למשל 1000 עד 3600 ms).

## איך מתמודדים
- חכה לסוף ההתקפה של הבוס (מגן, קרן, חבטה) והפעל אש מרוכזת בזמן החשיפה.
- אם יש לך יכולת מיוחדת, כדאי להפעיל אותה בזמן חשיפה, כי גם היא מוכפלת.
- בבוס שחסין (מגן או סיבה אחרת) המכפיל לא עוזר, ולכן אל תבזבז תחמושת.

## קישורים
[Bosses](Bosses) · [Boss-Cubeking](Boss-Cubeking) · [Boss-Bulwark](Boss-Bulwark) · [Mech-Boss-Plating](Mech-Boss-Plating)

---

# Exposed

> After certain attacks a boss is exposed for a short time, and every shot that hits it does double damage.

| Item | Value |
|---|---|
| Damage multiplier while exposed | ×2 |
| Damage cap per normal shot | 9 (before the multiplier) |
| Damage cap per ricochet shot | 18 (before the multiplier) |
| Exposure at every phase change | 1500 ms |
| Exposure after `cubeking`'s `shield` | 1500 ms |
| Exposure after `cubeking`'s `beam` | 1200 ms |

## How it works
Many bosses end a strong attack by becoming exposed. While exposed the boss glows, its health bar changes, and the damage it takes is doubled. A new exposure does not stack with the old one: the longer of the two is kept. The multiplier applies to shots and to ship abilities, and it is also multiplied by the boss's own hit modifier if it has one. It does not help while the boss is invulnerable or shielded: damage stays 0 there. The per-shot damage cap (9, or 18 for a ricochet) is applied before the doubling, so a normal shot does up to 18 while exposed.
`cubeking` shows this most clearly: after `shield` it is exposed for 1500 ms, after `beam` for 1200 ms, and after `slam` for 1000 ms ([Boss-Cubeking](Boss-Cubeking)).

## Numbers
- Multiplier: ×2.
- Maximum damage of a normal shot: 9, so up to 18 while exposed.
- Maximum damage of a ricochet shot: 18, so up to 36 while exposed.
- At every phase change the boss is exposed for 1500 ms (and its attacks are held for 1500 ms).
- Attacks that end in exposure use different times for each boss (for example 1000 to 3600 ms).

## How to deal with it
- Wait for the end of the boss's attack (shield, beam, slam) and put your fire on it during the exposure.
- If you have a special ability, use it during the exposure, because it is doubled too.
- Against an invulnerable boss (shield or another cause) the multiplier does not help, so do not waste ammo.

## Links
[Bosses](Bosses) · [Boss-Cubeking](Boss-Cubeking) · [Boss-Bulwark](Boss-Bulwark) · [Mech-Boss-Plating](Mech-Boss-Plating)

---

# الانكشاف

> بعد هجمات معينة ينكشف الزعيم لفترة قصيرة، وكل طلقة تصيبه تُحدث ضعف الضرر.

| البند | القيمة |
|---|---|
| مضاعف الضرر أثناء الانكشاف | ×2 |
| سقف ضرر الطلقة العادية | 9 (قبل المضاعف) |
| سقف ضرر الطلقة المرتدة (ricochet) | 18 (قبل المضاعف) |
| الانكشاف عند كل تغيير طور | 1500 ms |
| الانكشاف بعد `shield` عند `cubeking` | 1500 ms |
| الانكشاف بعد `beam` عند `cubeking` | 1200 ms |

## كيف يعمل
كثير من الزعماء ينهون هجوماً قوياً بالانكشاف. أثناء الانكشاف يتوهج الزعيم ويتغير شريط صحته ويتضاعف الضرر الذي يتلقاه. الانكشاف الجديد لا يُجمع مع القديم: يبقى الأطول من الاثنين. يسري المضاعف على الطلقات وعلى قدرات السفينة، ويُضرب أيضاً في معامل الإصابة الخاص بالزعيم إن كان له واحد. لا يفيد حين يكون الزعيم منيعاً أو محمياً بدرع: يبقى الضرر 0. سقف ضرر الطلقة (9، أو 18 للطلقة المرتدة) يُطبَّق قبل المضاعفة، لذلك تُحدث الطلقة العادية حتى 18 أثناء الانكشاف.
يعرض `cubeking` ذلك بأوضح صورة: بعد `shield` ينكشف 1500 ms، وبعد `beam` 1200 ms، وبعد `slam` 1000 ms ([Boss-Cubeking](Boss-Cubeking)).

## الأرقام
- المضاعف: ×2.
- أقصى ضرر للطلقة العادية: 9، أي حتى 18 أثناء الانكشاف.
- أقصى ضرر للطلقة المرتدة: 18، أي حتى 36 أثناء الانكشاف.
- عند كل تغيير طور ينكشف الزعيم 1500 ms (وتُوقَف هجماته 1500 ms).
- الهجمات التي تنتهي بالانكشاف تستخدم أزمنة مختلفة لكل زعيم (مثلاً من 1000 إلى 3600 ms).

## كيف تتعامل معه
- انتظر نهاية هجوم الزعيم (درع، شعاع، ضربة) ووجّه نيرانك عليه أثناء الانكشاف.
- إن كانت لديك قدرة خاصة فاستخدمها أثناء الانكشاف لأنها تتضاعف أيضاً.
- مع زعيم منيع (بدرع أو لسبب آخر) لا يفيد المضاعف، فلا تهدر الذخيرة.

## روابط
[الزعماء](Bosses) · [Boss-Cubeking](Boss-Cubeking) · [Boss-Bulwark](Boss-Bulwark) · [Mech-Boss-Plating](Mech-Boss-Plating)

---

# Уязвимость

> После некоторых атак босс на короткое время становится уязвимым, и каждый попавший в него выстрел наносит двойной урон.

| Параметр | Значение |
|---|---|
| Множитель урона при уязвимости | ×2 |
| Предел урона обычного выстрела | 9 (до множителя) |
| Предел урона рикошета (ricochet) | 18 (до множителя) |
| Уязвимость при каждой смене фазы | 1500 мс |
| Уязвимость после `shield` у `cubeking` | 1500 мс |
| Уязвимость после `beam` у `cubeking` | 1200 мс |

## Как работает
Многие боссы заканчивают сильную атаку уязвимостью. Пока босс уязвим, он светится, его полоса здоровья меняется, а получаемый урон удваивается. Новая уязвимость не суммируется со старой: остаётся более длинная. Множитель действует на выстрелы и на способности корабля, а также умножается на личный модификатор попаданий босса, если он есть. Он не помогает, пока босс неуязвим или защищён щитом: там урон остаётся 0. Предел урона выстрела (9, а для рикошета 18) применяется до удвоения, поэтому обычный выстрел при уязвимости наносит до 18.
Лучше всего это видно на `cubeking`: после `shield` он уязвим 1500 мс, после `beam` 1200 мс, после `slam` 1000 мс ([Boss-Cubeking](Boss-Cubeking)).

## Числа
- Множитель: ×2.
- Максимальный урон обычного выстрела: 9, то есть до 18 при уязвимости.
- Максимальный урон рикошета: 18, то есть до 36 при уязвимости.
- При каждой смене фазы босс уязвим 1500 мс (и его атаки приостановлены на 1500 мс).
- Атаки, заканчивающиеся уязвимостью, используют разное время у каждого босса (например, от 1000 до 3600 мс).

## Как с этим справиться
- Дождись конца атаки босса (щит, луч, удар) и сосредоточь огонь во время уязвимости.
- Если есть особая способность, применяй её во время уязвимости: она тоже удваивается.
- Против неуязвимого босса (щит или иная причина) множитель не помогает, так что не трать боезапас.

## Ссылки
[Боссы](Bosses) · [Boss-Cubeking](Boss-Cubeking) · [Boss-Bulwark](Boss-Bulwark) · [Mech-Boss-Plating](Mech-Boss-Plating)

---

# Exposition

> Après certaines attaques, un boss est exposé pendant un court moment, et chaque tir qui le touche inflige le double de dégâts.

| Élément | Valeur |
|---|---|
| Multiplicateur de dégâts pendant l’exposition | ×2 |
| Plafond de dégâts d’un tir normal | 9 (avant le multiplicateur) |
| Plafond de dégâts d’un tir ricochet | 18 (avant le multiplicateur) |
| Exposition à chaque changement de phase | 1500 ms |
| Exposition après le `shield` de `cubeking` | 1500 ms |
| Exposition après le `beam` de `cubeking` | 1200 ms |

## Fonctionnement
Beaucoup de boss terminent une attaque puissante en étant exposés. Pendant l’exposition, le boss brille, sa barre de vie change et les dégâts qu’il subit sont doublés. Une nouvelle exposition ne s’ajoute pas à l’ancienne : on garde la plus longue des deux. Le multiplicateur s’applique aux tirs et aux capacités du vaisseau, et se combine aussi avec le modificateur de touche propre au boss, s’il en a un. Il ne sert à rien quand le boss est invulnérable ou protégé par un bouclier : les dégâts restent à 0. Le plafond de dégâts par tir (9, ou 18 pour un ricochet) est appliqué avant le doublement, donc un tir normal inflige jusqu’à 18 pendant l’exposition.
`cubeking` l’illustre le mieux : après `shield` il est exposé 1500 ms, après `beam` 1200 ms, et après `slam` 1000 ms ([Boss-Cubeking](Boss-Cubeking)).

## Chiffres
- Multiplicateur : ×2.
- Dégâts maximaux d’un tir normal : 9, soit jusqu’à 18 pendant l’exposition.
- Dégâts maximaux d’un tir ricochet : 18, soit jusqu’à 36 pendant l’exposition.
- À chaque changement de phase, le boss est exposé 1500 ms (et ses attaques sont suspendues 1500 ms).
- Les attaques qui se terminent par une exposition utilisent des durées différentes selon le boss (par exemple de 1000 à 3600 ms).

## Comment s'en sortir
- Attends la fin de l’attaque du boss (bouclier, rayon, coup) et concentre ton tir pendant l’exposition.
- Si tu as une capacité spéciale, utilise-la pendant l’exposition : elle est doublée aussi.
- Contre un boss invulnérable (bouclier ou autre cause), le multiplicateur ne sert à rien : ne gaspille pas de munitions.

## Liens
[Boss](Bosses) · [Boss-Cubeking](Boss-Cubeking) · [Boss-Bulwark](Boss-Bulwark) · [Mech-Boss-Plating](Mech-Boss-Plating)

---

# Exposición

> Tras ciertos ataques, un jefe queda expuesto un breve tiempo, y cada disparo que lo alcanza hace el doble de daño.

| Elemento | Valor |
|---|---|
| Multiplicador de daño mientras está expuesto | ×2 |
| Tope de daño de un disparo normal | 9 (antes del multiplicador) |
| Tope de daño de un disparo rebotado (ricochet) | 18 (antes del multiplicador) |
| Exposición en cada cambio de fase | 1500 ms |
| Exposición tras el `shield` de `cubeking` | 1500 ms |
| Exposición tras el `beam` de `cubeking` | 1200 ms |

## Cómo funciona
Muchos jefes terminan un ataque fuerte quedando expuestos. Mientras está expuesto, el jefe brilla, su barra de vida cambia y el daño que recibe se duplica. Una nueva exposición no se suma a la anterior: se conserva la más larga. El multiplicador se aplica a los disparos y a las habilidades de la nave, y también se multiplica por el modificador de impacto propio del jefe, si lo tiene. No sirve cuando el jefe es invulnerable o está protegido por un escudo: el daño sigue siendo 0. El tope de daño por disparo (9, o 18 para un ricochet) se aplica antes de duplicar, así que un disparo normal hace hasta 18 durante la exposición.
`cubeking` lo muestra con más claridad: tras `shield` queda expuesto 1500 ms, tras `beam` 1200 ms y tras `slam` 1000 ms ([Boss-Cubeking](Boss-Cubeking)).

## Números
- Multiplicador: ×2.
- Daño máximo de un disparo normal: 9, es decir, hasta 18 durante la exposición.
- Daño máximo de un disparo rebotado: 18, es decir, hasta 36 durante la exposición.
- En cada cambio de fase el jefe queda expuesto 1500 ms (y sus ataques se detienen 1500 ms).
- Los ataques que terminan en exposición usan tiempos distintos según el jefe (por ejemplo de 1000 a 3600 ms).

## Cómo afrontarlo
- Espera al final del ataque del jefe (escudo, rayo, golpe) y concentra tu fuego durante la exposición.
- Si tienes una habilidad especial, úsala durante la exposición, porque también se duplica.
- Contra un jefe invulnerable (escudo u otra causa) el multiplicador no sirve, así que no gastes munición.

## Enlaces
[Jefes](Bosses) · [Boss-Cubeking](Boss-Cubeking) · [Boss-Bulwark](Boss-Bulwark) · [Mech-Boss-Plating](Mech-Boss-Plating)
