# כדור כבד (Orb)

> כדור כבד שנוסע אל השחקן. אם יורים בו מספיק הוא מסתובב וטס אל הבוס ופוצע אותו.

| פרט | ערך |
|---|---|
| הוק | `orb` (מוטציה: `orbs`) |
| גודל | 54 px |
| חוסן | 3 × עוצמת הספינה (כל ירייה נחשבת עד 9) |
| מהירות חזרה אל הבוס | 7 |
| נזק בנחיתה | 80 (אם הספינה במרחק פחות מ-92 px) |
| פצע ברירת מחדל | 8.5% מה-HP המרבי + חשיפה 900 ms |

## איך זה עובד
- הכדור נוצר בפה של הבוס ויורד אל השחקן: בכל צעד הוא יורד במהירות שלו ונסחף לעבר הספינה ב-0.55 מהמהירות.
- ירי עליו מוריד חוסן. כשהחוסן נגמר הוא הופך לירוק ובטוח (ירי עובר דרכו), ופונה אל הבוס.
- בהגיעו לבוס הוא פוצע אותו ב-8.5% מה-HP המרבי ואחר כך חושף אותו ל-900 ms (נזק כפול).
- כדור שלא הופך מגיע לתחתית, מתפוצץ, ופוגע ב-80 אם הספינה במרחק פחות מ-92 px.
- כדור נפיץ (`volatile`, אדום): ירי עליו מפוצץ אותו מיד לטבעת של 10 קליעים (מהירות 3.4) ואינו חוזר אל הבוס.

## מספרים
- Rebound `orb`: מהירות 1.5 + 0.25 × מספר הפאזה (1.75 / 2.0 / 2.25). מפאזה 2 מגיע כדור שני אחרי 900 ms (מהירות 1.6, סטייה אקראית עד ±60 px). הפסקה 1500 ms.
- Rebound `bait`: כדור נפיץ במהירות 2.
- Emperor `orb` (פאזה 2): מהירות 1.9, כדור שני אחרי 800 ms (מהירות 1.7, סטייה עד ±70 px), פצע 7% מה-HP המרבי.
- המוטציה `orbs`: פצע 4%, בלי חשיפה, הפסקה 900 ms.

## איך מתמודדים
- ירו בכדור הרגיל עד שהוא הופך לירוק: הוא הדרך לפצוע את הבוס. חוסנו גדל עם עוצמת הספינה שלכם.
- אל תירו בכדור הנפיץ (`bait`) מקרוב: הוא רק יוצר טבעת קליעים.
- אם לא מצליחים להפוך כדור, התרחקו ממנו לפני שהוא מגיע לתחתית.

## קישורים
[Bosses](Bosses) · [Boss-Rebound](Boss-Rebound) · [Boss-Emperor](Boss-Emperor)

---

# Orb

> A heavy orb that drifts at the player. Shoot it enough and it turns and flies into the boss, wounding it.

| Item | Value |
|---|---|
| Hook | `orb` (mutation: `orbs`) |
| Size | 54 px |
| Toughness | 3 × ship power (each shot counts for at most 9) |
| Speed back to the boss | 7 |
| Damage on landing | 80 (if the ship is within 92 px) |
| Default wound | 8.5% of max HP + 900 ms exposure |

## How it works
- The orb spawns at the boss's mouth and descends toward the player: each tick it falls at its speed and drifts toward the ship at 0.55 of that speed.
- Shooting it reduces its toughness. When the toughness runs out it turns green and safe (shots pass through it) and heads for the boss.
- When it reaches the boss it wounds it for 8.5% of max HP and then exposes it for 900 ms (double damage).
- An orb that is not turned reaches the bottom, explodes, and deals 80 if the ship is within 92 px.
- A volatile orb (`volatile`, red): shooting it blows it up at once into a ring of 10 shots (speed 3.4) and it does not return to the boss.

## Numbers
- Rebound `orb`: speed 1.5 + 0.25 × phase number (1.75 / 2.0 / 2.25). From phase 2 a second orb comes after 900 ms (speed 1.6, random offset up to ±60 px). Pause 1500 ms.
- Rebound `bait`: a volatile orb at speed 2.
- Emperor `orb` (phase 2): speed 1.9, a second orb after 800 ms (speed 1.7, offset up to ±70 px), wound 7% of max HP.
- The `orbs` mutation: wound 4%, no exposure, pause 900 ms.

## How to deal with it
- Shoot the normal orb until it turns green: it is the way to wound the boss. Its toughness grows with your ship's power.
- Do not shoot the volatile orb (`bait`) from close range: it only creates a ring of shots.
- If you cannot turn an orb, move away from it before it reaches the bottom.

## Links
[Bosses](Bosses) · [Boss-Rebound](Boss-Rebound) · [Boss-Emperor](Boss-Emperor)

---

# الكرة الثقيلة (Orb)

> كرة ثقيلة تتجه نحو اللاعب. إذا أُطلق عليها ما يكفي تنقلب وتطير نحو الزعيم وتجرحه.

| البند | القيمة |
|---|---|
| الخطاف | `orb` (الطفرة: `orbs`) |
| الحجم | 54 px |
| المتانة | 3 × قوة السفينة (كل طلقة تُحسب 9 كحد أقصى) |
| السرعة عائدةً إلى الزعيم | 7 |
| الضرر عند الهبوط | 80 (إذا كانت السفينة على بُعد أقل من 92 px) |
| الجرح الافتراضي | 8.5% من أقصى صحة + كشف 900 ms |

## كيف تعمل
- تنشأ الكرة عند فم الزعيم وتهبط نحو اللاعب: في كل خطوة تنزل بسرعتها وتنجرف نحو السفينة بـ 0.55 من هذه السرعة.
- الإطلاق عليها يُنقص متانتها. عند نفادها تصبح خضراء وآمنة (تمر الطلقات عبرها) وتتجه نحو الزعيم.
- عند وصولها إلى الزعيم تجرحه بنسبة 8.5% من أقصى صحة ثم تكشفه لمدة 900 ms (ضرر مضاعف).
- الكرة التي لا تنقلب تصل إلى الأسفل وتنفجر وتسبب 80 ضررًا إذا كانت السفينة على بُعد أقل من 92 px.
- الكرة المتفجرة (`volatile`، حمراء): الإطلاق عليها يفجّرها فورًا إلى حلقة من 10 طلقات (السرعة 3.4) ولا تعود إلى الزعيم.

## الأرقام
- `orb` لدى Rebound: السرعة 1.5 + 0.25 × رقم الطور (1.75 / 2.0 / 2.25). من الطور 2 تأتي كرة ثانية بعد 900 ms (السرعة 1.6، انحراف عشوائي حتى ±60 px). الوقفة 1500 ms.
- `bait` لدى Rebound: كرة متفجرة بسرعة 2.
- `orb` لدى Emperor (الطور 2): السرعة 1.9، كرة ثانية بعد 800 ms (السرعة 1.7، انحراف حتى ±70 px)، جرح 7% من أقصى صحة.
- الطفرة `orbs`: جرح 4%، بلا كشف، وقفة 900 ms.

## كيف تتعامل معها
- أطلق على الكرة العادية حتى تصبح خضراء: هي الطريقة لجرح الزعيم. تزداد متانتها مع قوة سفينتك.
- لا تطلق على الكرة المتفجرة (`bait`) من مسافة قريبة: فهي تنتج حلقة طلقات فقط.
- إن لم تستطع قلب كرة، ابتعد عنها قبل أن تصل إلى الأسفل.

## روابط
[Bosses](Bosses) · [Boss-Rebound](Boss-Rebound) · [Boss-Emperor](Boss-Emperor)

---

# Сфера (Orb)

> Тяжёлая сфера, плывущая к игроку. Если достаточно по ней стрелять, она разворачивается, летит в босса и ранит его.

| Параметр | Значение |
|---|---|
| Хук | `orb` (мутация: `orbs`) |
| Размер | 54 px |
| Прочность | 3 × мощность корабля (каждый выстрел считается не более чем за 9) |
| Скорость возврата к боссу | 7 |
| Урон при падении | 80 (если корабль ближе 92 px) |
| Рана по умолчанию | 8.5% от максимального HP + уязвимость 900 ms |

## Как работает
- Сфера появляется у пасти босса и опускается к игроку: на каждом тике она падает со своей скоростью и сносится к кораблю со скоростью 0.55 от неё.
- Выстрелы снижают прочность. Когда она кончается, сфера становится зелёной и безопасной (выстрелы проходят сквозь неё) и летит к боссу.
- Достигнув босса, она ранит его на 8.5% от максимального HP, затем делает его уязвимым на 900 ms (двойной урон).
- Не развёрнутая сфера достигает низа, взрывается и наносит 80 урона, если корабль ближе 92 px.
- Взрывоопасная сфера (`volatile`, красная): выстрел сразу превращает её в кольцо из 10 снарядов (скорость 3.4), и к боссу она не возвращается.

## Числа
- `orb` у Rebound: скорость 1.5 + 0.25 × номер фазы (1.75 / 2.0 / 2.25). С фазы 2 через 900 ms появляется вторая сфера (скорость 1.6, случайный сдвиг до ±60 px). Пауза 1500 ms.
- `bait` у Rebound: взрывоопасная сфера со скоростью 2.
- `orb` у Emperor (фаза 2): скорость 1.9, вторая сфера через 800 ms (скорость 1.7, сдвиг до ±70 px), рана 7% от максимального HP.
- Мутация `orbs`: рана 4%, без уязвимости, пауза 900 ms.

## Как с этим справиться
- Стреляйте по обычной сфере, пока она не станет зелёной: это способ ранить босса. Её прочность растёт вместе с мощностью вашего корабля.
- Не стреляйте по взрывоопасной сфере (`bait`) вблизи: это лишь создаёт кольцо снарядов.
- Если не удаётся развернуть сферу, отойдите от неё до того, как она достигнет низа.

## Ссылки
[Bosses](Bosses) · [Boss-Rebound](Boss-Rebound) · [Boss-Emperor](Boss-Emperor)

---

# Orbe (Orb)

> Un orbe lourd qui dérive vers le joueur. Tire assez dessus et il fait demi-tour, fonce sur le boss et le blesse.

| Élément | Valeur |
|---|---|
| Hook | `orb` (mutation : `orbs`) |
| Taille | 54 px |
| Résistance | 3 × puissance du vaisseau (chaque tir compte pour 9 au maximum) |
| Vitesse de retour vers le boss | 7 |
| Dégâts à l’arrivée au sol | 80 (si le vaisseau est à moins de 92 px) |
| Blessure par défaut | 8.5 % des PV max + exposition 900 ms |

## Fonctionnement
- L’orbe naît à la bouche du boss et descend vers le joueur : à chaque tick il tombe à sa vitesse et dérive vers le vaisseau à 0.55 de cette vitesse.
- Lui tirer dessus réduit sa résistance. Quand elle est épuisée, il devient vert et inoffensif (les tirs le traversent) et file vers le boss.
- En atteignant le boss, il le blesse de 8.5 % des PV max puis l’expose 900 ms (dégâts doublés).
- Un orbe non retourné atteint le bas, explose et inflige 80 si le vaisseau est à moins de 92 px.
- Orbe instable (`volatile`, rouge) : lui tirer dessus le fait éclater aussitôt en un anneau de 10 tirs (vitesse 3.4) et il ne revient pas vers le boss.

## Chiffres
- `orb` de Rebound : vitesse 1.5 + 0.25 × numéro de phase (1.75 / 2.0 / 2.25). À partir de la phase 2, un second orbe suit après 900 ms (vitesse 1.6, décalage aléatoire jusqu’à ±60 px). Pause 1500 ms.
- `bait` de Rebound : un orbe instable à la vitesse 2.
- `orb` d’Emperor (phase 2) : vitesse 1.9, un second orbe après 800 ms (vitesse 1.7, décalage jusqu’à ±70 px), blessure de 7 % des PV max.
- La mutation `orbs` : blessure de 4 %, sans exposition, pause 900 ms.

## Comment s'en sortir
- Tire sur l’orbe normal jusqu’à ce qu’il devienne vert : c’est le moyen de blesser le boss. Sa résistance augmente avec la puissance de ton vaisseau.
- Ne tire pas de près sur l’orbe instable (`bait`) : cela crée seulement un anneau de tirs.
- Si tu ne parviens pas à retourner un orbe, éloigne-toi avant qu’il atteigne le bas.

## Liens
[Bosses](Bosses) · [Boss-Rebound](Boss-Rebound) · [Boss-Emperor](Boss-Emperor)

---

# Orbe (Orb)

> Un orbe pesado que se desliza hacia el jugador. Dispárale lo suficiente y da la vuelta, vuela hacia el jefe y lo hiere.

| Elemento | Valor |
|---|---|
| Hook | `orb` (mutación: `orbs`) |
| Tamaño | 54 px |
| Resistencia | 3 × potencia de la nave (cada disparo cuenta como máximo 9) |
| Velocidad de vuelta al jefe | 7 |
| Daño al llegar abajo | 80 (si la nave está a menos de 92 px) |
| Herida por defecto | 8.5 % del HP máximo + exposición 900 ms |

## Cómo funciona
- El orbe nace en la boca del jefe y desciende hacia el jugador: en cada tick cae a su velocidad y se desvía hacia la nave a 0.55 de esa velocidad.
- Dispararle reduce su resistencia. Al agotarse se vuelve verde e inofensivo (los disparos lo atraviesan) y se dirige al jefe.
- Al llegar al jefe lo hiere con el 8.5 % del HP máximo y luego lo expone 900 ms (daño doble).
- Un orbe que no se ha girado llega abajo, explota y causa 80 si la nave está a menos de 92 px.
- Orbe volátil (`volatile`, rojo): dispararle lo hace estallar al instante en un anillo de 10 disparos (velocidad 3.4) y no vuelve hacia el jefe.

## Números
- `orb` de Rebound: velocidad 1.5 + 0.25 × número de fase (1.75 / 2.0 / 2.25). Desde la fase 2 llega un segundo orbe tras 900 ms (velocidad 1.6, desvío aleatorio de hasta ±60 px). Pausa 1500 ms.
- `bait` de Rebound: un orbe volátil a velocidad 2.
- `orb` de Emperor (fase 2): velocidad 1.9, un segundo orbe tras 800 ms (velocidad 1.7, desvío de hasta ±70 px), herida del 7 % del HP máximo.
- La mutación `orbs`: herida del 4 %, sin exposición, pausa 900 ms.

## Cómo afrontarlo
- Dispara al orbe normal hasta que se ponga verde: es la forma de herir al jefe. Su resistencia crece con la potencia de tu nave.
- No dispares de cerca al orbe volátil (`bait`): solo crea un anillo de disparos.
- Si no logras girar un orbe, aléjate de él antes de que llegue abajo.

## Enlaces
[Bosses](Bosses) · [Boss-Rebound](Boss-Rebound) · [Boss-Emperor](Boss-Emperor)
