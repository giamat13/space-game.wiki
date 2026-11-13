# מכניקה: צלילה (Dive)

**מוגדר ב:** `js/boss-roster.js` (הטריק `slam`) ו-`js/enemy-types.js` (היריב Diver).

## צלילת בוס (Slam)
כמה בוסים צוללים ישירות אל העמודה שבה אתם עומדים:
1. **סימון:** הבוס עוצר, והרצפה מתחת לעמודה שלכם מסומנת באזהרה (כ-900 ms, ועוד 400 ms של סימון).
2. **צלילה:** הבוס יורד לרצפה. היעד נקבע לפי המיקום שלכם ברגע תחילת האזהרה, לכן צאו מהעמודה לפני שהוא יורד.
3. **פגיעה:** כ-430 ms אחרי תחילת הירידה מופיעה גלת הדף ורעידה. אם אתם מתחת לבוס (בטווח הרוחב שלו ועוד 6 px), אתם מקבלים 90 נזק.
4. **סיום:** הבוס חוזר לגובה המנוחה. ב-Cubeking וב-Crusher הוא נחשף 1000 ms בסיום הטריק.

בוסים עם הטריק הזה: [Boss-Cubeking](Boss-Cubeking), [Boss-Bastion](Boss-Bastion), [Boss-Crusher](Boss-Crusher).

## צלילת Diver (יריב)
Diver מופיע משלב 150 ולא יורה. הוא נועל על עמודת הספינה עם סימון `k-warn` למשך 50 פריימים, ואז צולל במהירות פי 7 ממהירותו. הפרטים ב-[Enemy-Diver](Enemy-Diver).

## איך מתמודדים
- **בוס:** בזמן הסימון זוזו הצידה. הצלילה פוגעת רק אם אתם נמצאים מתחת לרוחב הבוס.
- **Diver:** זוזו בזמן שהסימון מוצג. הכיוון נקבע בנעילה.

## קישורים
[Enemy-Diver](Enemy-Diver) · [Boss-Cubeking](Boss-Cubeking) · [Boss-Bastion](Boss-Bastion) · [Boss-Crusher](Boss-Crusher)

---

# Mechanic: Dive

**Defined in:** `js/boss-roster.js` (the `slam` trick) and `js/enemy-types.js` (the Diver enemy).

## Boss dive (slam)
Some bosses dive straight at the column where you stand:
1. **Mark:** the boss stops and the floor under your column is marked with a warning (about 900 ms, plus 400 ms of marker).
2. **Dive:** the boss drops to the floor. Its target is set from where you were when the warning started, so leave that column before it drops.
3. **Impact:** about 430 ms after the drop starts, a shockwave and a shake. If you are under the boss (within its width plus 6 px), you take 90 damage.
4. **End:** the boss climbs back to rest height. The Cubeking and the Crusher are exposed for 1000 ms when the trick ends.

Bosses with this trick: [Boss-Cubeking](Boss-Cubeking), [Boss-Bastion](Boss-Bastion), [Boss-Crusher](Boss-Crusher).

## Diver enemy
The Diver appears from level 150 and never fires. It locks onto your ship's column with a `k-warn` marker for 50 frames, then dives at 7 times its speed. Details: [Enemy-Diver](Enemy-Diver).

## How to deal with it
- **Boss:** during the mark, move sideways. The dive only hits if you are under the boss's width.
- **Diver:** move while the marker is showing. Its direction is fixed at the lock.

## Links
[Enemy-Diver](Enemy-Diver) · [Boss-Cubeking](Boss-Cubeking) · [Boss-Bastion](Boss-Bastion) · [Boss-Crusher](Boss-Crusher)

---

# الميكانيكا: الغطس (Dive)

**معرّف في:** `js/boss-roster.js` (الحيلة `slam`) و`js/enemy-types.js` (العدو Diver).

## غطسة الزعيم (Slam)
بعض الزعماء ينقضّون مباشرة على العمود الذي تقف فيه:
1. **التعليم:** يتوقف الزعيم، وتُعلَّم الأرضية تحت عمودك بتحذير (نحو 900 ms، ثم 400 ms من العلامة).
2. **الغطس:** ينزل الزعيم إلى الأرض. يُحدَّد هدفه من مكانك لحظة بدء التحذير، فاخرج من ذلك العمود قبل أن ينزل.
3. **الاصطدام:** بعد نحو 430 ms من بدء النزول تظهر موجة صدمة واهتزاز. إذا كنت تحت الزعيم (ضمن عرضه زائد 6 px)، تتلقى 90 ضررًا.
4. **النهاية:** يعود الزعيم إلى ارتفاع الراحة. عند Cubeking وCrusher يُكشف الزعيم 1000 ms عند انتهاء الحيلة.

الزعماء الذين يستخدمون هذه الحيلة: [Boss-Cubeking](Boss-Cubeking)، [Boss-Bastion](Boss-Bastion)، [Boss-Crusher](Boss-Crusher).

## عدو الغطس (Diver)
يظهر Diver من المرحلة 150 ولا يطلق النار أبدًا. يثبّت هدفه على عمود سفينتك مع علامة `k-warn` لمدة 50 إطارًا، ثم ينقضّ بسرعة تساوي 7 أضعاف سرعته. التفاصيل في [Enemy-Diver](Enemy-Diver).

## كيف تتعامل معه
- **الزعيم:** أثناء العلامة تحرّك جانبًا. الغطسة تصيبك فقط إذا كنت تحت عرض الزعيم.
- **Diver:** تحرّك أثناء ظهور العلامة. يُحدَّد اتجاهه عند التثبيت.

## روابط
[Enemy-Diver](Enemy-Diver) · [Boss-Cubeking](Boss-Cubeking) · [Boss-Bastion](Boss-Bastion) · [Boss-Crusher](Boss-Crusher)

---

# Механика: пикирование (Dive)

**Определено в:** `js/boss-roster.js` (приём `slam`) и `js/enemy-types.js` (враг Diver).

## Пикирование босса (Slam)
Некоторые боссы пикируют прямо на колонну, где вы стоите:
1. **Метка:** босс останавливается, пол под вашей колонной помечается предупреждением (около 900 ms, плюс 400 ms метки).
2. **Пике:** босс падает к полу. Цель фиксируется по вашему положению в момент предупреждения, поэтому уйдите из колонны до падения.
3. **Удар:** примерно через 430 ms после начала падения — ударная волна и тряска. Если вы под боссом (в пределах его ширины плюс 6 px), вы получаете 90 урона.
4. **Завершение:** босс возвращается на высоту покоя. У Cubeking и Crusher он открыт на 1000 ms при завершении приёма.

Боссы с этим приёмом: [Boss-Cubeking](Boss-Cubeking), [Boss-Bastion](Boss-Bastion), [Boss-Crusher](Boss-Crusher).

## Враг Diver
Diver появляется с уровня 150 и никогда не стреляет. Он захватывает колонну вашего корабля с маркером `k-warn` на 50 кадров, затем пикирует со скоростью, в 7 раз большей его собственной. Подробнее: [Enemy-Diver](Enemy-Diver).

## Как с этим справиться
- **Босс:** во время метки уходите в сторону. Пике попадает, только если вы под шириной босса.
- **Diver:** двигайтесь, пока виден маркер. Направление фиксируется при захвате.

## Ссылки
[Enemy-Diver](Enemy-Diver) · [Boss-Cubeking](Boss-Cubeking) · [Boss-Bastion](Boss-Bastion) · [Boss-Crusher](Boss-Crusher)

---

# Mécanique : plongeon (Dive)

**Défini dans :** `js/boss-roster.js` (la technique `slam`) et `js/enemy-types.js` (l’ennemi Diver).

## Plongeon du boss (Slam)
Certains boss plongent droit sur la colonne où tu te trouves :
1. **Marquage :** le boss s’arrête et le sol sous ta colonne est marqué d’un avertissement (environ 900 ms, plus 400 ms de marqueur).
2. **Plongeon :** le boss descend vers le sol. Sa cible est fixée selon ta position au début de l’avertissement : quitte la colonne avant qu’il ne tombe.
3. **Impact :** environ 430 ms après le début de la chute, onde de choc et secousse. Si tu es sous le boss (dans sa largeur plus 6 px), tu subis 90 dégâts.
4. **Fin :** le boss remonte à sa hauteur de repos. Chez Cubeking et Crusher, il est exposé 1000 ms à la fin de la technique.

Boss qui utilisent cette technique : [Boss-Cubeking](Boss-Cubeking), [Boss-Bastion](Boss-Bastion), [Boss-Crusher](Boss-Crusher).

## Ennemi Diver
Le Diver apparaît à partir du niveau 150 et ne tire jamais. Il se verrouille sur la colonne de ton vaisseau avec un marqueur `k-warn` pendant 50 images, puis plonge à 7 fois sa vitesse. Détails : [Enemy-Diver](Enemy-Diver).

## Comment s’en sortir
- **Boss :** pendant le marqueur, bouge sur le côté. Le plongeon ne touche que si tu es sous la largeur du boss.
- **Diver :** bouge pendant que le marqueur est affiché. Sa direction est fixée au verrouillage.

## Liens
[Enemy-Diver](Enemy-Diver) · [Boss-Cubeking](Boss-Cubeking) · [Boss-Bastion](Boss-Bastion) · [Boss-Crusher](Boss-Crusher)

---

# Mecánica: picado (Dive)

**Definido en:** `js/boss-roster.js` (el truco `slam`) y `js/enemy-types.js` (el enemigo Diver).

## Picado del jefe (Slam)
Algunos jefes se lanzan en picado sobre la columna donde estás:
1. **Marca:** el jefe se detiene y el suelo bajo tu columna se marca con un aviso (unos 900 ms, más 400 ms de marca).
2. **Picado:** el jefe cae al suelo. Su objetivo se fija según tu posición al empezar el aviso, así que sal de esa columna antes de que caiga.
3. **Impacto:** unos 430 ms después de empezar la caída, onda de choque y sacudida. Si estás bajo el jefe (dentro de su ancho más 6 px), recibes 90 de daño.
4. **Final:** el jefe vuelve a su altura de reposo. En Cubeking y Crusher queda expuesto 1000 ms al terminar el truco.

Jefes con este truco: [Boss-Cubeking](Boss-Cubeking), [Boss-Bastion](Boss-Bastion), [Boss-Crusher](Boss-Crusher).

## Enemigo Diver
El Diver aparece desde el nivel 150 y nunca dispara. Se fija en la columna de tu nave con una marca `k-warn` durante 50 fotogramas y luego se lanza en picado a 7 veces su velocidad. Detalles: [Enemy-Diver](Enemy-Diver).

## Cómo afrontarlo
- **Jefe:** durante la marca, muévete a un lado. El picado solo te alcanza si estás bajo el ancho del jefe.
- **Diver:** muévete mientras se ve la marca. Su dirección se fija al bloquearse.

## Enlaces
[Enemy-Diver](Enemy-Diver) · [Boss-Cubeking](Boss-Cubeking) · [Boss-Bastion](Boss-Bastion) · [Boss-Crusher](Boss-Crusher)
