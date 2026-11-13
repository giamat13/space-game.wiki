# חושך (Darkness)

> הזירה כולה כהה, חוץ מבריכת אור קטנה סביב הספינה.

| פרט | ערך |
|---|---|
| הוק | `darkness` (מוטציה: `dusk`) |
| רדיוס האור | 175 px |
| אטימות החושך בשוליים | 0.94 |
| אור עוקב אחרי | מיקום הספינה בכל צעד משחק |

## איך זה עובד
- מעטפת כהה מכסה את הזירה. סביב הספינה נשאר עיגול שקוף שנע איתה לאורך ציר X (מרכזו 55 px מעל תחתית הזירה).
- בזמן החושך הבוס משגר קליעים שקשה לראות מרחוק. כשהזמן נגמר המעטפת דוהה ב-0.6 שניות.
- בהתחלת קרב ובסיומו המעטפת מוסרת.

## מספרים
- Nightshade `dusk`: 5200 ms. קליעי מניפה (3, פיזור 40, מהירות 2.9) אחרי 1400 ms, טבעת של 8 קליעים (מהירות 2.8) אחרי 3000 ms, ובסיום הבוס נחשף ל-1600 ms.
- Eclipse `night`: 5000 ms. מניפה של 3 (פיזור 40, מהירות 2.9) אחרי 1400 ms וטבעת של 8 (מהירות 2.8) אחרי 3100 ms, שניהם מהירח.
- Emperor `dusk` (פאזה 3): 4200 ms, טבעת של 9 קליעים (מהירות 2.9) אחרי 1500 ms.
- המוטציה `dusk`: 4200 ms.

## איך מתמודדים
- הסתכלו על הקליעים שנכנסים לבריכת האור ושמרו על תנועה קבועה. אין צורך לנחש מיקום: הטבעת והמניפה מגיעות בזמנים קבועים (1400 ms ואחר כך 3000 ms ב-Nightshade).
- ב-Nightshade, אחרי שהחושך נגמר הבוס נחשף ל-1600 ms (נזק כפול).

## קישורים
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor)

---

# Darkness

> The whole arena goes dark except for a small pool of light around the ship.

| Item | Value |
|---|---|
| Hook | `darkness` (mutation: `dusk`) |
| Light radius | 175 px |
| Darkness opacity at the edges | 0.94 |
| Light follows | the ship's position on every game tick |

## How it works
- A dark overlay covers the arena. A transparent circle stays around the ship and moves with it along the X axis (its centre is 55 px above the bottom of the arena).
- While it is dark the boss fires shots that are hard to see from afar. When the time runs out the overlay fades over 0.6 seconds.
- The overlay is removed at the start and the end of a fight.

## Numbers
- Nightshade `dusk`: 5200 ms. A fan (3 shots, spread 40, speed 2.9) after 1400 ms, a ring of 8 shots (speed 2.8) after 3000 ms, and at the end the boss is exposed for 1600 ms.
- Eclipse `night`: 5000 ms. A fan of 3 (spread 40, speed 2.9) after 1400 ms and a ring of 8 (speed 2.8) after 3100 ms, both from the moon.
- Emperor `dusk` (phase 3): 4200 ms, a ring of 9 shots (speed 2.9) after 1500 ms.
- The `dusk` mutation: 4200 ms.

## How to deal with it
- Watch the shots entering the pool of light and keep moving. You do not need to guess: the ring and the fan arrive at fixed times (1400 ms and then 3000 ms for Nightshade).
- With Nightshade, once the darkness ends the boss is exposed for 1600 ms (double damage).

## Links
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor)

---

# الظلام (Darkness)

> تظلم الساحة كلها إلا بقعة ضوء صغيرة حول السفينة.

| البند | القيمة |
|---|---|
| الخطاف | `darkness` (الطفرة: `dusk`) |
| نصف قطر الضوء | 175 px |
| عتمة الظلام عند الأطراف | 0.94 |
| الضوء يتبع | موضع السفينة في كل خطوة لعب |

## كيف تعمل
- تغطي الساحة طبقة داكنة. تبقى دائرة شفافة حول السفينة تتحرك معها على المحور X (مركزها فوق أسفل الساحة بـ 55 px).
- أثناء الظلام يطلق الزعيم طلقات يصعب رؤيتها من بعيد. عند انتهاء الوقت تتلاشى الطبقة خلال 0.6 ثانية.
- تُزال الطبقة عند بداية المعركة ونهايتها.

## الأرقام
- `dusk` لدى Nightshade: 5200 ms. مروحة (3 طلقات، الانتشار 40، السرعة 2.9) بعد 1400 ms، وحلقة من 8 طلقات (السرعة 2.8) بعد 3000 ms، وفي النهاية ينكشف الزعيم لمدة 1600 ms.
- `night` لدى Eclipse: 5000 ms. مروحة من 3 (الانتشار 40، السرعة 2.9) بعد 1400 ms وحلقة من 8 (السرعة 2.8) بعد 3100 ms، كلتاهما من القمر.
- `dusk` لدى Emperor (الطور 3): 4200 ms، حلقة من 9 طلقات (السرعة 2.9) بعد 1500 ms.
- الطفرة `dusk`: 4200 ms.

## كيف تتعامل معها
- راقب الطلقات الداخلة إلى بقعة الضوء وواصل الحركة. لا حاجة للتخمين: الحلقة والمروحة تأتيان في أوقات ثابتة (1400 ms ثم 3000 ms لدى Nightshade).
- مع Nightshade، بعد انتهاء الظلام ينكشف الزعيم لمدة 1600 ms (ضرر مضاعف).

## روابط
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor)

---

# Тьма (Darkness)

> Вся арена темнеет, кроме небольшого пятна света вокруг корабля.

| Параметр | Значение |
|---|---|
| Хук | `darkness` (мутация: `dusk`) |
| Радиус света | 175 px |
| Непрозрачность тьмы по краям | 0.94 |
| Свет следует за | положением корабля на каждом игровом тике |

## Как работает
- Тёмная пелена закрывает арену. Вокруг корабля остаётся прозрачный круг, который двигается вместе с ним по оси X (его центр на 55 px выше низа арены).
- Пока темно, босс выпускает снаряды, которые плохо видны издали. Когда время выходит, пелена гаснет за 0.6 секунды.
- В начале и в конце боя пелена убирается.

## Числа
- `dusk` у Nightshade: 5200 ms. Веер (3 снаряда, разброс 40, скорость 2.9) через 1400 ms, кольцо из 8 снарядов (скорость 2.8) через 3000 ms, в конце босс уязвим 1600 ms.
- `night` у Eclipse: 5000 ms. Веер из 3 (разброс 40, скорость 2.9) через 1400 ms и кольцо из 8 (скорость 2.8) через 3100 ms, оба от Луны.
- `dusk` у Emperor (фаза 3): 4200 ms, кольцо из 9 снарядов (скорость 2.9) через 1500 ms.
- Мутация `dusk`: 4200 ms.

## Как с этим справиться
- Следите за снарядами, входящими в пятно света, и не стойте на месте. Гадать не нужно: кольцо и веер приходят в фиксированное время (у Nightshade 1400 ms, затем 3000 ms).
- У Nightshade после конца тьмы босс уязвим 1600 ms (двойной урон).

## Ссылки
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor)

---

# Ténèbres (Darkness)

> Toute l’arène s’assombrit, sauf une petite poche de lumière autour du vaisseau.

| Élément | Valeur |
|---|---|
| Hook | `darkness` (mutation : `dusk`) |
| Rayon de lumière | 175 px |
| Opacité des ténèbres sur les bords | 0.94 |
| La lumière suit | la position du vaisseau à chaque tick de jeu |

## Fonctionnement
- Un voile sombre recouvre l’arène. Un cercle transparent reste autour du vaisseau et se déplace avec lui sur l’axe X (son centre est à 55 px au-dessus du bas de l’arène).
- Dans le noir, le boss tire des projectiles difficiles à voir de loin. Quand le temps est écoulé, le voile s’estompe en 0.6 seconde.
- Le voile est retiré au début et à la fin d’un combat.

## Chiffres
- `dusk` de Nightshade : 5200 ms. Un éventail (3 tirs, ouverture 40, vitesse 2.9) après 1400 ms, un anneau de 8 tirs (vitesse 2.8) après 3000 ms, et à la fin le boss est exposé 1600 ms.
- `night` d’Eclipse : 5000 ms. Un éventail de 3 (ouverture 40, vitesse 2.9) après 1400 ms et un anneau de 8 (vitesse 2.8) après 3100 ms, tous deux depuis la lune.
- `dusk` d’Emperor (phase 3) : 4200 ms, un anneau de 9 tirs (vitesse 2.9) après 1500 ms.
- La mutation `dusk` : 4200 ms.

## Comment s'en sortir
- Surveille les tirs qui entrent dans la poche de lumière et reste en mouvement. Inutile de deviner : l’anneau et l’éventail arrivent à des moments fixes (1400 ms puis 3000 ms pour Nightshade).
- Avec Nightshade, à la fin des ténèbres le boss est exposé 1600 ms (dégâts doublés).

## Liens
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor)

---

# Oscuridad (Darkness)

> Toda la arena se oscurece salvo un pequeño charco de luz alrededor de la nave.

| Elemento | Valor |
|---|---|
| Hook | `darkness` (mutación: `dusk`) |
| Radio de luz | 175 px |
| Opacidad de la oscuridad en los bordes | 0.94 |
| La luz sigue | la posición de la nave en cada tick de juego |

## Cómo funciona
- Una capa oscura cubre la arena. Alrededor de la nave queda un círculo transparente que se mueve con ella en el eje X (su centro está 55 px por encima del fondo de la arena).
- Mientras está oscuro, el jefe dispara proyectiles difíciles de ver de lejos. Cuando acaba el tiempo, la capa se desvanece en 0.6 segundos.
- La capa se retira al empezar y al terminar un combate.

## Números
- `dusk` de Nightshade: 5200 ms. Un abanico (3 disparos, apertura 40, velocidad 2.9) tras 1400 ms, un anillo de 8 disparos (velocidad 2.8) tras 3000 ms, y al final el jefe queda expuesto 1600 ms.
- `night` de Eclipse: 5000 ms. Un abanico de 3 (apertura 40, velocidad 2.9) tras 1400 ms y un anillo de 8 (velocidad 2.8) tras 3100 ms, ambos desde la luna.
- `dusk` de Emperor (fase 3): 4200 ms, un anillo de 9 disparos (velocidad 2.9) tras 1500 ms.
- La mutación `dusk`: 4200 ms.

## Cómo afrontarlo
- Vigila los disparos que entran en el charco de luz y no te quedes quieto. No hace falta adivinar: el anillo y el abanico llegan en momentos fijos (1400 ms y luego 3000 ms en Nightshade).
- Con Nightshade, al acabar la oscuridad el jefe queda expuesto 1600 ms (daño doble).

## Enlaces
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor)
