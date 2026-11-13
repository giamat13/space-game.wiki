# טיטאן הריבאונד

![טיטאן הריבאונד](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-rebound.png)

> מה שנורה חוזר

**רמז במשחק:** ירה בכדורים עד שיחזרו אליו

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 625 |
| צבע | `#ff8a5c` |
| גודל | 170 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1900 ms |
| טריקים שהוא לא לוקח בעלייה | `orbs` |

## פאזות
- פאזה 1 (מעל 66% HP): `orb`, `fan`, `orb`
- פאזה 2 (33%–66%): `orb`, `orb`, `fan`, `orb`
- פאזה 3 (מתחת ל-33%): `orb`, `bait`, `orb`, `fan`, `orb`

## מכניקה
- שריון הגוף: ירי ישיר בבוס גורם רק ל-20% מהנזק (×0.2).
- `orb`: כדור כבד (54 px) שנוסע אל השחקן במהירות 1.5 + 0.25 × מספר הפאזה (1.75 / 2.0 / 2.25). הוא סופג פגיעות בשווי 3 × עוצמת הספינה (כל ירייה נחשבת עד 9 לכל היותר). אחרי זה הוא מסתובב וטס אל הבוס במהירות 7: פצע של 8.5% מה-HP המרבי ו-900 ms של חשיפה (נזק כפול). כדור שמגיע לתחתית כשהשחקן במרחק של פחות מ-92 px ממנו גורם 80 נזק. בפאזה 2 ומעלה מגיע כדור שני אחרי 900 ms (מהירות 1.6, סטייה אקראית של עד ±60 px).
- `bait`: כדור נפיץ (מהירות 2). ירייה בו מפוצצת אותו לטבעת של 10 קליעים (מהירות 3.4) והוא לא חוזר אל הבוס.
- `fan`: מניפה של 5 קליעים (בפגישה הראשונה, ועוד 1 לכל דרגת עלייה), פיזור 50°, מהירות 3.5.

## איך מנצחים
- ירו בכדורים הרגילים עד שהם מסתובבים: זו הדרך העיקרית לפגוע בבוס.
- אל תבזבזו ירי על הבוס עצמו, הוא מקבל רק 20% מהנזק.
- כדור ה-`bait` לא ימצא את דרכו חזרה: ירי בו רק יוצר טבעת קליעים, לכן התרחקו ממנו.
- אחרי חזרת כדור יש 900 ms של נזק כפול, נצלו אותם.

## קישורים
[Bosses](Bosses)

---

# Rebound Titan

![Rebound Titan](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-rebound.png)

> What is fired comes back

**In-game hint:** Shoot the orbs until they fly back at it

| Item | Value |
|---|---|
| First appears at level | 625 |
| Colour | `#ff8a5c` |
| Size | 170 px |
| HP factor | ×1 |
| Base pause between attacks | 1900 ms |
| Tricks it never borrows (when ascended) | `orbs` |

## Phases
- Phase 1 (above 66% HP): `orb`, `fan`, `orb`
- Phase 2 (33%–66%): `orb`, `orb`, `fan`, `orb`
- Phase 3 (below 33%): `orb`, `bait`, `orb`, `fan`, `orb`

## Mechanic
- Body armour: shots that hit the boss directly deal only 20% damage (×0.2).
- `orb`: a heavy orb (54 px) that drifts toward the player at speed 1.5 + 0.25 × phase number (1.75 / 2.0 / 2.25). It absorbs hits worth 3 × ship power (each shot counts for at most 9). Then it turns and flies into the boss at speed 7: a wound of 8.5% of max HP and 900 ms of exposure (double damage). An orb that reaches the bottom while the player is within 92 px of it deals 80 damage. From phase 2 a second orb follows after 900 ms (speed 1.6, random sideways offset up to ±60 px).
- `bait`: a volatile orb (speed 2). Shooting it blows it into a ring of 10 shots (speed 3.4) and it never returns to the boss.
- `fan`: a spread of 5 shots (at first appearance, +1 per ascension tier), spread 50°, speed 3.5.

## How to beat it
- Shoot the normal orbs until they turn: this is the main way to hurt the boss.
- Do not waste fire on the boss body, it takes only 20% damage.
- The `bait` orb never comes back: shooting it only makes a ring of shots, so stay away from it.
- After an orb returns there are 900 ms of double damage, use them.

## Links
[Bosses](Bosses)

---

# عملاق الارتداد

![عملاق الارتداد](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-rebound.png)

> ما يُطلق يعود

**تلميح في اللعبة:** أطلق على الكرات حتى تعود إليه

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 625 |
| اللون | `#ff8a5c` |
| الحجم | 170 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1900 ms |
| حيل لا يستعيرها (عند الصعود) | `orbs` |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `orb`, `fan`, `orb`
- الطور 2 (33%–66%): `orb`, `orb`, `fan`, `orb`
- الطور 3 (تحت 33%): `orb`, `bait`, `orb`, `fan`, `orb`

## الآلية
- درع الجسم: الطلقات التي تصيب الزعيم مباشرة تسبب 20% فقط من الضرر (×0.2).
- `orb`: كرة ثقيلة (54 px) تتجه نحو اللاعب بسرعة 1.5 + 0.25 × رقم الطور (1.75 / 2.0 / 2.25). تتحمل إصابات تعادل 3 × قوة السفينة (كل طلقة تُحسب 9 كحد أقصى). بعد ذلك تنقلب وتطير نحو الزعيم بسرعة 7: جرح بنسبة 8.5% من أقصى صحة و900 ms من الكشف (ضرر مضاعف). الكرة التي تصل إلى الأسفل واللاعب على بُعد أقل من 92 px منها تسبب 80 ضررًا. من الطور 2 تأتي كرة ثانية بعد 900 ms (السرعة 1.6، انحراف جانبي عشوائي حتى ±60 px).
- `bait`: كرة متفجرة (السرعة 2). إطلاق النار عليها يفجّرها إلى حلقة من 10 طلقات (السرعة 3.4) ولا تعود إلى الزعيم.
- `fan`: مروحة من 5 طلقات (عند أول ظهور، و+1 لكل درجة صعود)، الانتشار 50°، السرعة 3.5.

## كيف تهزمه
- أطلق على الكرات العادية حتى تنقلب: هذه هي الطريقة الرئيسية لإيذاء الزعيم.
- لا تهدر النار على جسم الزعيم، فهو يتلقى 20% فقط من الضرر.
- كرة `bait` لا تعود أبدًا: إطلاق النار عليها ينتج حلقة طلقات فقط، فابتعد عنها.
- بعد عودة الكرة تتوفر 900 ms من الضرر المضاعف، فاستغلها.

## روابط
[Bosses](Bosses)

---

# Титан Отскока

![Титан Отскока](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-rebound.png)

> Что выпущено — вернётся

**Подсказка в игре:** Стреляй по сферам, пока не полетят обратно

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 625 |
| Цвет | `#ff8a5c` |
| Размер | 170 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1900 ms |
| Приёмы, которые он не заимствует (при возвышении) | `orbs` |

## Фазы
- Фаза 1 (выше 66% HP): `orb`, `fan`, `orb`
- Фаза 2 (33%–66%): `orb`, `orb`, `fan`, `orb`
- Фаза 3 (ниже 33%): `orb`, `bait`, `orb`, `fan`, `orb`

## Механика
- Броня корпуса: выстрелы, попавшие прямо в босса, наносят всего 20% урона (×0.2).
- `orb`: тяжёлая сфера (54 px) движется к игроку со скоростью 1.5 + 0.25 × номер фазы (1.75 / 2.0 / 2.25). Она выдерживает попадания на 3 × мощность корабля (каждый выстрел считается не более чем за 9). Затем она разворачивается и летит в босса со скоростью 7: рана в 8.5% от максимального HP и 900 ms уязвимости (двойной урон). Сфера, достигшая низа, когда игрок ближе 92 px к ней, наносит 80 урона. С фазы 2 через 900 ms появляется вторая сфера (скорость 1.6, случайный боковой сдвиг до ±60 px).
- `bait`: взрывоопасная сфера (скорость 2). Выстрел превращает её в кольцо из 10 снарядов (скорость 3.4), и к боссу она не возвращается.
- `fan`: веер из 5 снарядов (при первом появлении, +1 за каждую ступень возвышения), разброс 50°, скорость 3.5.

## Как победить
- Стреляйте по обычным сферам, пока они не развернутся: это главный способ ранить босса.
- Не тратьте огонь на корпус босса, он получает только 20% урона.
- Сфера `bait` никогда не вернётся: выстрел по ней лишь создаёт кольцо снарядов, держитесь от неё подальше.
- После возврата сферы действуют 900 ms двойного урона, используйте их.

## Ссылки
[Bosses](Bosses)

---

# Titan Rebond

![Titan Rebond](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-rebound.png)

> Ce qui est tiré revient

**Indice en jeu :** Tire sur les orbes jusqu’à les renvoyer

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 625 |
| Couleur | `#ff8a5c` |
| Taille | 170 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1900 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | `orbs` |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `orb`, `fan`, `orb`
- Phase 2 (33 %–66 %) : `orb`, `orb`, `fan`, `orb`
- Phase 3 (en dessous de 33 %) : `orb`, `bait`, `orb`, `fan`, `orb`

## Mécanique
- Blindage du corps : les tirs qui touchent directement le boss ne font que 20 % de dégâts (×0.2).
- `orb` : un orbe lourd (54 px) qui avance vers le joueur à la vitesse 1.5 + 0.25 × numéro de phase (1.75 / 2.0 / 2.25). Il absorbe des coups valant 3 × puissance du vaisseau (chaque tir compte pour 9 au maximum). Ensuite il fait demi-tour et fonce sur le boss à la vitesse 7 : blessure de 8.5 % des PV max et 900 ms d’exposition (dégâts doublés). Un orbe qui atteint le bas alors que le joueur est à moins de 92 px inflige 80 de dégâts. À partir de la phase 2, un second orbe suit après 900 ms (vitesse 1.6, décalage latéral aléatoire jusqu’à ±60 px).
- `bait` : un orbe instable (vitesse 2). Le toucher le fait éclater en un anneau de 10 tirs (vitesse 3.4) et il ne revient jamais vers le boss.
- `fan` : un éventail de 5 tirs (au premier combat, +1 par palier d’élévation), ouverture 50°, vitesse 3.5.

## Comment le vaincre
- Tire sur les orbes normaux jusqu’à ce qu’ils fassent demi-tour : c’est le moyen principal de blesser le boss.
- Ne gaspille pas ton feu sur le corps du boss, il ne subit que 20 % des dégâts.
- L’orbe `bait` ne revient jamais : le toucher crée seulement un anneau de tirs, reste donc loin de lui.
- Après le retour d’un orbe, 900 ms de dégâts doublés s’ouvrent, profites-en.

## Liens
[Bosses](Bosses)

---

# Titán Rebote

![Titán Rebote](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-rebound.png)

> Lo que se dispara vuelve

**Pista en el juego:** Dispara a los orbes hasta devolvérselos

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 625 |
| Color | `#ff8a5c` |
| Tamaño | 170 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1900 ms |
| Trucos que nunca toma prestados (si asciende) | `orbs` |

## Fases
- Fase 1 (por encima del 66 % de HP): `orb`, `fan`, `orb`
- Fase 2 (33 %–66 %): `orb`, `orb`, `fan`, `orb`
- Fase 3 (por debajo del 33 %): `orb`, `bait`, `orb`, `fan`, `orb`

## Mecánica
- Blindaje del cuerpo: los disparos que dan directamente al jefe hacen solo el 20 % del daño (×0.2).
- `orb`: un orbe pesado (54 px) que avanza hacia el jugador a velocidad 1.5 + 0.25 × número de fase (1.75 / 2.0 / 2.25). Aguanta golpes por valor de 3 × potencia de la nave (cada disparo cuenta como máximo 9). Después da la vuelta y vuela hacia el jefe a velocidad 7: herida del 8.5 % del HP máximo y 900 ms de exposición (daño doble). Un orbe que llega abajo cuando el jugador está a menos de 92 px causa 80 de daño. Desde la fase 2 llega un segundo orbe tras 900 ms (velocidad 1.6, desvío lateral aleatorio de hasta ±60 px).
- `bait`: un orbe volátil (velocidad 2). Dispararle lo hace estallar en un anillo de 10 disparos (velocidad 3.4) y nunca vuelve hacia el jefe.
- `fan`: un abanico de 5 disparos (en el primer combate, +1 por cada nivel de ascenso), apertura 50°, velocidad 3.5.

## Cómo vencerlo
- Dispara a los orbes normales hasta que den la vuelta: es la forma principal de herir al jefe.
- No malgastes fuego en el cuerpo del jefe, solo recibe el 20 % del daño.
- El orbe `bait` nunca regresa: dispararle solo crea un anillo de disparos, así que aléjate de él.
- Tras el regreso de un orbe hay 900 ms de daño doble, aprovéchalos.

## Enlaces
[Bosses](Bosses)
