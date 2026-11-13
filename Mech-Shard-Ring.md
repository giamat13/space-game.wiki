# טבעת רסיסים

> טבעת רסיסים מסתובבת סביב הבוס וחוסמת את היריות שלך. הן עוברות רק דרך הרווחים, או שאפשר לשבור את הרסיסים.

| פרט | ערך |
|---|---|
| גודל רסיס | 34 × 34 px |
| חיי רסיס | 3 × כוח הספינה (לפחות 1) |
| רדיוס ברירת מחדל | רוחב הבוס × 0.72 |
| מהירות בסיס | 0.021 רדיאן בכל טיק |
| בוסים | שומר הרסיסים, קיסר הריק |
| טריק מושאל | `shards` |

## איך זה עובד
- הפונקציה יוצרת n רסיסים במרווחים שווים סביב מרכז הבוס. הם נעים על אליפסה: הגובה הוא 0.62 מהרדיוס.
- כל רסיס חוסם יריות של השחקן ומאבד חיים לפי הנזק של היריה (עד 9 לכל יריה). כשהחיים נגמרים הוא מתפוצץ. אין בקוד נזק מנגיעה ברסיס.
- המהירות עולה עם הפאזה: × (1 + 0.25 × (פאזה − 1)), כלומר 0.021 / 0.02625 / 0.0315 לטיק. `dir` שלילי הופך את כיוון הסיבוב.
- יצירת טבעת חדשה מסלקת את כל הרסיסים הקיימים. הרסיסים לא נמחקים במעבר פאזה מעצמם (הם לא מסומנים כסכנה).
- שומר הרסיסים: מתחיל עם 6 רסיסים. הכרטיס `regrow` יוצר טבעת של 5 + פאזה רסיסים אם נשארו פחות מ-4 + פאזה. הכרטיס `throw` זורק את 1 + פאזה הרסיסים הראשונים אל הספינה, ברווח של 260 ms ביניהם.
- קיסר הריק: טבעת של 5 רסיסים ברדיוס של רוחב הבוס × 0.62. בכל מעבר פאזה הרסיסים מוסרים, ובפאזה 3 אחרי 1600 ms נוצרת טבעת של 4 בכיוון ההפוך.
- הטריק `shards`: אם יש פחות מ-2 רסיסים, נוצרת טבעת של 4 והבוס ממתין 300 ms.

## מספרים
- חיי רסיס: round(3 × כוח הספינה), לפחות 1. כוח הספינה = max(1, נזק יריה × קצב ירי).
- נזק רסיס זרוק (`throw`): 55, מהירות 4.6, כרטיס נמשך 900 ms.
- `regrow`: נמשך 600 ms. שומר הרסיסים מייצר 6 / 7 / 8 רסיסים בפאזות 1 / 2 / 3 (כשהמספר נמוך מ-5 / 6 / 7).
- שומר הרסיסים והקיסר לא לוקחים את הטריק `shards` בעלייה.

## איך מתמודדים
- ירה דרך הרווחים בין הרסיסים, או שבור רסיסים כדי לפתוח נתיב.
- שים לב לכרטיס `throw`: רסיסים נזרקים אל הספינה בנזק 55.
- בכל פאזה הטבעת מסתובבת מהר יותר, אז תזמון הירי משתנה.

## קישורים
[Bosses](Bosses) · [Boss-Shardkeeper](Boss-Shardkeeper) · [Boss-Emperor](Boss-Emperor) · [Mut-Shards](Mut-Shards)

---

# Shard Ring

> A ring of shards circles the boss and blocks your shots. They only pass through the gaps, or you can break the shards.

| Item | Value |
|---|---|
| Shard size | 34 × 34 px |
| Shard HP | 3 × ship power (at least 1) |
| Default radius | boss width × 0.72 |
| Base speed | 0.021 rad per tick |
| Bosses | Shardkeeper, Void Emperor |
| Borrowed trick | `shards` |

## How it works
- The function creates n shards evenly spaced around the boss centre. They move on an ellipse: the height is 0.62 of the radius.
- Each shard blocks player shots and loses HP by the shot's damage (at most 9 per shot). At 0 HP it blows up. The code has no contact damage from touching a shard.
- Speed rises with the phase: × (1 + 0.25 × (phase − 1)), that is 0.021 / 0.02625 / 0.0315 per tick. A negative `dir` reverses the spin.
- Creating a new ring removes all existing shards. Shards are not cleared by a phase change on their own (they are not flagged as hazards).
- Shardkeeper: starts with 6 shards. The `regrow` card makes a ring of 5 + phase shards if fewer than 4 + phase remain. The `throw` card hurls the first 1 + phase shards at the ship, 260 ms apart.
- Void Emperor: a ring of 5 shards at radius boss width × 0.62. Every phase change removes the shards, and in phase 3 after 1600 ms a ring of 4 appears spinning the other way.
- The `shards` trick: if fewer than 2 shards exist, a ring of 4 is made and the boss waits 300 ms.

## Numbers
- Shard HP: round(3 × ship power), at least 1. Ship power = max(1, bullet damage × fire rate).
- Thrown shard (`throw`): damage 55, speed 4.6, the card lasts 900 ms.
- `regrow`: lasts 600 ms. Shardkeeper makes 6 / 7 / 8 shards in phases 1 / 2 / 3 (when the count is below 5 / 6 / 7).
- Shardkeeper and the Emperor never borrow the `shards` trick when ascended.

## How to deal with it
- Shoot through the gaps between the shards, or break shards to open a path.
- Watch for the `throw` card: shards are hurled at the ship for 55 damage.
- The ring spins faster in each phase, so your shot timing changes.

## Links
[Bosses](Bosses) · [Boss-Shardkeeper](Boss-Shardkeeper) · [Boss-Emperor](Boss-Emperor) · [Mut-Shards](Mut-Shards)

---

# حلقة الشظايا

> حلقة من الشظايا تدور حول الزعيم وتحجب طلقاتك. لا تمر الطلقات إلا من الفجوات، أو يمكنك تحطيم الشظايا.

| البند | القيمة |
|---|---|
| حجم الشظية | 34 × 34 px |
| صحة الشظية | 3 × قوة السفينة (1 على الأقل) |
| نصف القطر الافتراضي | عرض الزعيم × 0.72 |
| السرعة الأساسية | 0.021 راديان لكل تيك |
| الزعماء | Shardkeeper، Void Emperor |
| الحيلة المستعارة | `shards` |

## كيف تعمل
- تنشئ الدالة n شظية متباعدة بالتساوي حول مركز الزعيم. تتحرك على قطع ناقص: الارتفاع 0.62 من نصف القطر.
- كل شظية تحجب طلقات اللاعب وتفقد صحة بقدر ضرر الطلقة (حتى 9 للطلقة). عند نفاد الصحة تنفجر. لا يوجد في الشيفرة ضرر من لمس الشظية.
- ترتفع السرعة مع الطور: × (1 + 0.25 × (الطور − 1))، أي 0.021 / 0.02625 / 0.0315 لكل تيك. القيمة السالبة لـ `dir` تعكس اتجاه الدوران.
- إنشاء حلقة جديدة يزيل كل الشظايا الموجودة. تغيّر الطور لا يمسح الشظايا من تلقاء نفسه (فهي غير موسومة كخطر).
- Shardkeeper: يبدأ بـ 6 شظايا. تنشئ البطاقة `regrow` حلقة من 5 + الطور شظايا إذا بقي أقل من 4 + الطور. وترمي البطاقة `throw` أول 1 + الطور شظايا نحو السفينة بفارق 260 ms.
- Void Emperor: حلقة من 5 شظايا بنصف قطر عرض الزعيم × 0.62. كل تغيّر طور يزيل الشظايا، وفي الطور 3 بعد 1600 ms تظهر حلقة من 4 تدور في الاتجاه المعاكس.
- الحيلة `shards`: إذا وُجد أقل من شظيتين تُنشأ حلقة من 4 وينتظر الزعيم 300 ms.

## الأرقام
- صحة الشظية: round(3 × قوة السفينة)، 1 على الأقل. قوة السفينة = max(1, ضرر الطلقة × معدل الإطلاق).
- الشظية المرمية (`throw`): الضرر 55، السرعة 4.6، تستغرق البطاقة 900 ms.
- `regrow`: تستغرق 600 ms. ينتج Shardkeeper ‏6 / 7 / 8 شظايا في الأطوار 1 / 2 / 3 (عندما يكون العدد أقل من 5 / 6 / 7).
- لا يستعير Shardkeeper وEmperor الحيلة `shards` عند الصعود.

## كيف تتعامل معها
- أطلق عبر الفجوات بين الشظايا، أو حطّم شظايا لفتح ممر.
- انتبه لبطاقة `throw`: تُرمى الشظايا نحو السفينة بضرر 55.
- تدور الحلقة أسرع في كل طور، فيتغير توقيت إطلاقك.

## روابط
[Bosses](Bosses) · [Boss-Shardkeeper](Boss-Shardkeeper) · [Boss-Emperor](Boss-Emperor) · [Mut-Shards](Mut-Shards)

---

# Кольцо осколков

> Кольцо осколков кружит вокруг босса и блокирует твои выстрелы. Они проходят только через промежутки, либо осколки можно разбить.

| Параметр | Значение |
|---|---|
| Размер осколка | 34 × 34 px |
| HP осколка | 3 × мощность корабля (минимум 1) |
| Радиус по умолчанию | ширина босса × 0.72 |
| Базовая скорость | 0.021 рад за тик |
| Боссы | Shardkeeper, Void Emperor |
| Заимствуемый приём | `shards` |

## Как работает
- Функция создаёт n осколков с равными промежутками вокруг центра босса. Они движутся по эллипсу: высота равна 0.62 радиуса.
- Каждый осколок блокирует выстрелы игрока и теряет HP на величину урона выстрела (не более 9 за выстрел). При нуле HP он взрывается. В коде нет урона от касания осколка.
- Скорость растёт с фазой: × (1 + 0.25 × (фаза − 1)), то есть 0.021 / 0.02625 / 0.0315 за тик. Отрицательный `dir` меняет направление вращения.
- Создание новой кольца убирает все существующие осколки. Смена фазы сама осколки не удаляет (они не помечены как опасность).
- Shardkeeper: начинает с 6 осколков. Карта `regrow` создаёт кольцо из 5 + фаза осколков, если осталось меньше 4 + фаза. Карта `throw` бросает первые 1 + фаза осколков в корабль с интервалом 260 ms.
- Void Emperor: кольцо из 5 осколков с радиусом ширина босса × 0.62. Каждая смена фазы убирает осколки, а в фазе 3 через 1600 ms появляется кольцо из 4, вращающееся в обратную сторону.
- Приём `shards`: если осколков меньше 2, создаётся кольцо из 4, и босс ждёт 300 ms.

## Числа
- HP осколка: round(3 × мощность корабля), минимум 1. Мощность корабля = max(1, урон выстрела × скорострельность).
- Брошенный осколок (`throw`): урон 55, скорость 4.6, карта длится 900 ms.
- `regrow`: длится 600 ms. Shardkeeper создаёт 6 / 7 / 8 осколков в фазах 1 / 2 / 3 (когда их меньше 5 / 6 / 7).
- Shardkeeper и Emperor не заимствуют приём `shards` при возвышении.

## Как с этим справиться
- Стреляй через промежутки между осколками либо разбивай осколки, чтобы открыть путь.
- Следи за картой `throw`: осколки летят в корабль с уроном 55.
- В каждой фазе кольцо вращается быстрее, поэтому время выстрелов меняется.

## Ссылки
[Bosses](Bosses) · [Boss-Shardkeeper](Boss-Shardkeeper) · [Boss-Emperor](Boss-Emperor) · [Mut-Shards](Mut-Shards)

---

# Anneau d'éclats

> Un anneau d'éclats tourne autour du boss et bloque tes tirs. Ils ne passent que par les trous, ou tu peux briser les éclats.

| Élément | Valeur |
|---|---|
| Taille d'un éclat | 34 × 34 px |
| PV d'un éclat | 3 × puissance du vaisseau (au moins 1) |
| Rayon par défaut | largeur du boss × 0.72 |
| Vitesse de base | 0.021 rad par tick |
| Boss | Shardkeeper, Void Emperor |
| Technique empruntée | `shards` |

## Fonctionnement
- La fonction crée n éclats régulièrement espacés autour du centre du boss. Ils suivent une ellipse : la hauteur vaut 0.62 du rayon.
- Chaque éclat bloque les tirs du joueur et perd des PV selon les dégâts du tir (9 au maximum par tir). À 0 PV il explose. Le code ne prévoit aucun dégât au contact d'un éclat.
- La vitesse augmente avec la phase : × (1 + 0.25 × (phase − 1)), soit 0.021 / 0.02625 / 0.0315 par tick. Un `dir` négatif inverse le sens de rotation.
- Créer un nouvel anneau supprime tous les éclats existants. Un changement de phase ne les efface pas de lui-même (ils ne sont pas marqués comme danger).
- Shardkeeper : commence avec 6 éclats. La carte `regrow` crée un anneau de 5 + phase éclats s'il en reste moins de 4 + phase. La carte `throw` lance les 1 + phase premiers éclats sur le vaisseau, à 260 ms d'intervalle.
- Void Emperor : un anneau de 5 éclats au rayon largeur du boss × 0.62. Chaque changement de phase retire les éclats, et en phase 3, 1600 ms plus tard, un anneau de 4 apparaît, tournant dans l'autre sens.
- La technique `shards` : s'il y a moins de 2 éclats, un anneau de 4 est créé et le boss attend 300 ms.

## Chiffres
- PV d'un éclat : round(3 × puissance du vaisseau), au moins 1. Puissance du vaisseau = max(1, dégâts du tir × cadence).
- Éclat lancé (`throw`) : dégâts 55, vitesse 4.6, la carte dure 900 ms.
- `regrow` : dure 600 ms. Shardkeeper crée 6 / 7 / 8 éclats en phases 1 / 2 / 3 (quand le nombre est inférieur à 5 / 6 / 7).
- Shardkeeper et l'Emperor n'empruntent jamais la technique `shards` s'ils sont élevés.

## Comment s'en sortir
- Tire à travers les trous entre les éclats, ou brise des éclats pour ouvrir un passage.
- Méfie-toi de la carte `throw` : des éclats sont lancés sur le vaisseau pour 55 de dégâts.
- L'anneau tourne plus vite à chaque phase, donc le rythme de tes tirs change.

## Liens
[Bosses](Bosses) · [Boss-Shardkeeper](Boss-Shardkeeper) · [Boss-Emperor](Boss-Emperor) · [Mut-Shards](Mut-Shards)

---

# Anillo de fragmentos

> Un anillo de fragmentos gira alrededor del jefe y bloquea tus disparos. Solo pasan por los huecos, o puedes romper los fragmentos.

| Elemento | Valor |
|---|---|
| Tamaño del fragmento | 34 × 34 px |
| HP del fragmento | 3 × potencia de la nave (mínimo 1) |
| Radio por defecto | ancho del jefe × 0.72 |
| Velocidad base | 0.021 rad por tick |
| Jefes | Shardkeeper, Void Emperor |
| Truco prestado | `shards` |

## Cómo funciona
- La función crea n fragmentos espaciados por igual alrededor del centro del jefe. Se mueven en una elipse: la altura es 0.62 del radio.
- Cada fragmento bloquea los disparos del jugador y pierde HP según el daño del disparo (máximo 9 por disparo). Con 0 HP explota. El código no tiene daño por tocar un fragmento.
- La velocidad sube con la fase: × (1 + 0.25 × (fase − 1)), es decir 0.021 / 0.02625 / 0.0315 por tick. Un `dir` negativo invierte el giro.
- Crear un anillo nuevo elimina todos los fragmentos existentes. Un cambio de fase no los borra por sí solo (no están marcados como peligro).
- Shardkeeper: empieza con 6 fragmentos. La carta `regrow` crea un anillo de 5 + fase fragmentos si quedan menos de 4 + fase. La carta `throw` lanza los primeros 1 + fase fragmentos contra la nave, con 260 ms entre cada uno.
- Void Emperor: un anillo de 5 fragmentos con radio ancho del jefe × 0.62. Cada cambio de fase quita los fragmentos, y en la fase 3, tras 1600 ms, aparece un anillo de 4 que gira en sentido contrario.
- El truco `shards`: si hay menos de 2 fragmentos, se crea un anillo de 4 y el jefe espera 300 ms.

## Números
- HP del fragmento: round(3 × potencia de la nave), mínimo 1. Potencia de la nave = max(1, daño del disparo × cadencia).
- Fragmento lanzado (`throw`): daño 55, velocidad 4.6, la carta dura 900 ms.
- `regrow`: dura 600 ms. Shardkeeper crea 6 / 7 / 8 fragmentos en las fases 1 / 2 / 3 (cuando el número es menor que 5 / 6 / 7).
- Shardkeeper y el Emperor nunca toman prestado el truco `shards` al ascender.

## Cómo afrontarlo
- Dispara por los huecos entre los fragmentos, o rompe fragmentos para abrir paso.
- Atento a la carta `throw`: los fragmentos se lanzan contra la nave con 55 de daño.
- El anillo gira más rápido en cada fase, así que cambia el momento de tus disparos.

## Enlaces
[Bosses](Bosses) · [Boss-Shardkeeper](Boss-Shardkeeper) · [Boss-Emperor](Boss-Emperor) · [Mut-Shards](Mut-Shards)
