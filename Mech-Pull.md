# משיכה (Pull)

> במשך כמה שניות הספינה נדחפת הצידה בכל פריים לעבר מרכז הבוס (או הרחק ממנו).

| פרט | ערך |
|---|---|
| הוק | `pull` (מוטציה: `gravity`) |
| כיוון | אל מרכז הבוס; ב-`repel` הרחק ממנו |
| גבול הזזה | 170 |
| אפקט חזותי | הילה תכלת בשולי הזירה |

## איך זה עובד
- ההתקפה קובעת זמן ועוצמה. בכל צעד משחק (tick) הספינה נדחפת בעוצמה הזו לכיוון עמודת המרכז של הבוס (`pushPlayer`, גבול 170).
- ב-`repel` של Magnetar הכיוון הפוך והספינה נדחפת הרחק מהבוס.
- בזמן המשיכה הזירה זוהרת בתכלת. הזוהר נעלם בסיומה.

## מספרים
- Magnetar `pull`: 2600 ms, עוצמה 2.1 + 0.3 × מספר הפאזה (2.4 / 2.7 / 3.0). במקביל קרן בעמודת המרכז של הבוס: התראה 1700 ms, פגיעה 900 ms, רוחב 96. אחרי 2600 ms הבוס נחשף ל-1300 ms.
- Magnetar `repel`: 2200 ms, עוצמה 2.4 הרחק מהבוס, יחד עם 5 נתיבים (שלושה בטוחים) והתראה של 1500 ms.
- Emperor `pull`: 2600 ms, עוצמה 2.6, קרן ברוחב 110 (התראה 1700 ms, פגיעה 900 ms).
- המוטציה `gravity`: 2600 ms, עוצמה 2.0.

## איך מתמודדים
- הקרן של `pull` נופלת על אותה עמודה שאליה אתם נמשכים: התנגדו למשיכה בתנועה הפוכה והתרחקו מעמודת המרכז לפני תום ההתראה.
- אחרי `pull` של Magnetar יש 1300 ms שבהם הבוס נחשף (נזק כפול). נצלו אותם.

## קישורים
[Bosses](Bosses) · [Boss-Magnetar](Boss-Magnetar) · [Boss-Emperor](Boss-Emperor)

---

# Pull

> For a few seconds the ship is shoved sideways every tick toward the boss's centre (or away from it).

| Item | Value |
|---|---|
| Hook | `pull` (mutation: `gravity`) |
| Direction | toward the boss's centre; with `repel` away from it |
| Push limit | 170 |
| Visual effect | cyan glow around the arena edges |

## How it works
- The attack sets a duration and a strength. On every game tick the ship is pushed by that strength toward the boss's centre column (`pushPlayer`, limit 170).
- Magnetar's `repel` reverses it: the ship is pushed away from the boss.
- While the pull lasts the arena glows cyan. The glow disappears when it ends.

## Numbers
- Magnetar `pull`: 2600 ms, strength 2.1 + 0.3 × phase number (2.4 / 2.7 / 3.0). At the same time a beam on the boss's centre column: warning 1700 ms, active 900 ms, width 96. After 2600 ms the boss is exposed for 1300 ms.
- Magnetar `repel`: 2200 ms, strength 2.4 away from the boss, together with 5 lanes (three safe) and a 1500 ms warning.
- Emperor `pull`: 2600 ms, strength 2.6, beam width 110 (warning 1700 ms, active 900 ms).
- The `gravity` mutation: 2600 ms, strength 2.0.

## How to deal with it
- The `pull` beam lands on the same column you are dragged toward: resist by moving the other way and leave the centre column before the warning ends.
- After Magnetar's `pull` there are 1300 ms in which the boss is exposed (double damage). Use them.

## Links
[Bosses](Bosses) · [Boss-Magnetar](Boss-Magnetar) · [Boss-Emperor](Boss-Emperor)

---

# الجذب (Pull)

> لعدة ثوانٍ تُدفع السفينة جانبيًا في كل خطوة نحو مركز الزعيم (أو بعيدًا عنه).

| البند | القيمة |
|---|---|
| الخطاف | `pull` (الطفرة: `gravity`) |
| الاتجاه | نحو مركز الزعيم؛ في `repel` بعيدًا عنه |
| حد الدفع | 170 |
| المؤثر البصري | توهج سماوي على حواف الساحة |

## كيف تعمل
- يحدد الهجوم المدة والقوة. في كل خطوة لعب (tick) تُدفع السفينة بهذه القوة نحو عمود مركز الزعيم (`pushPlayer`، الحد 170).
- في `repel` لدى Magnetar ينعكس الاتجاه وتُدفع السفينة بعيدًا عن الزعيم.
- أثناء الجذب تتوهج الساحة بالسماوي، ويختفي التوهج عند انتهائه.

## الأرقام
- `pull` لدى Magnetar: 2600 ms، القوة 2.1 + 0.3 × رقم الطور (2.4 / 2.7 / 3.0). في الوقت نفسه شعاع على عمود مركز الزعيم: تحذير 1700 ms، فعال 900 ms، العرض 96. بعد 2600 ms ينكشف الزعيم لمدة 1300 ms.
- `repel` لدى Magnetar: 2200 ms، القوة 2.4 بعيدًا عن الزعيم، مع 5 ممرات (ثلاثة آمنة) وتحذير 1500 ms.
- `pull` لدى Emperor: 2600 ms، القوة 2.6، عرض الشعاع 110 (تحذير 1700 ms، فعال 900 ms).
- الطفرة `gravity`: 2600 ms، القوة 2.0.

## كيف تتعامل معها
- يسقط شعاع `pull` على العمود نفسه الذي تُسحب نحوه: قاوم بالتحرك في الاتجاه المعاكس وابتعد عن عمود المركز قبل انتهاء التحذير.
- بعد `pull` لدى Magnetar تتوفر 1300 ms يكون فيها الزعيم مكشوفًا (ضرر مضاعف). استغلها.

## روابط
[Bosses](Bosses) · [Boss-Magnetar](Boss-Magnetar) · [Boss-Emperor](Boss-Emperor)

---

# Притяжение (Pull)

> На несколько секунд корабль на каждом тике сдвигается вбок к центру босса (или от него).

| Параметр | Значение |
|---|---|
| Хук | `pull` (мутация: `gravity`) |
| Направление | к центру босса; при `repel` от него |
| Предел сдвига | 170 |
| Визуальный эффект | голубое свечение по краям арены |

## Как работает
- Атака задаёт длительность и силу. На каждом игровом тике корабль сдвигается с этой силой к центральной колонке босса (`pushPlayer`, предел 170).
- `repel` у Magnetar меняет направление: корабль отталкивается от босса.
- Пока действует притяжение, арена светится голубым. Свечение гаснет в конце.

## Числа
- `pull` у Magnetar: 2600 ms, сила 2.1 + 0.3 × номер фазы (2.4 / 2.7 / 3.0). Одновременно луч по центральной колонке босса: предупреждение 1700 ms, действие 900 ms, ширина 96. Через 2600 ms босс уязвим 1300 ms.
- `repel` у Magnetar: 2200 ms, сила 2.4 от босса, вместе с 5 полосами (три безопасные) и предупреждением 1500 ms.
- `pull` у Emperor: 2600 ms, сила 2.6, ширина луча 110 (предупреждение 1700 ms, действие 900 ms).
- Мутация `gravity`: 2600 ms, сила 2.0.

## Как с этим справиться
- Луч `pull` бьёт по той же колонке, к которой вас тянет: сопротивляйтесь движением в обратную сторону и уйдите из центральной колонки до конца предупреждения.
- После `pull` у Magnetar есть 1300 ms, когда босс уязвим (двойной урон). Используйте их.

## Ссылки
[Bosses](Bosses) · [Boss-Magnetar](Boss-Magnetar) · [Boss-Emperor](Boss-Emperor)

---

# Attraction (Pull)

> Pendant quelques secondes, le vaisseau est poussé de côté à chaque tick vers le centre du boss (ou à l’opposé).

| Élément | Valeur |
|---|---|
| Hook | `pull` (mutation : `gravity`) |
| Direction | vers le centre du boss ; avec `repel` à l’opposé |
| Limite de poussée | 170 |
| Effet visuel | lueur cyan sur les bords de l’arène |

## Fonctionnement
- L’attaque fixe une durée et une force. À chaque tick de jeu, le vaisseau est poussé avec cette force vers la colonne centrale du boss (`pushPlayer`, limite 170).
- Le `repel` de Magnetar inverse le sens : le vaisseau est repoussé loin du boss.
- Pendant l’attraction, l’arène luit en cyan. La lueur disparaît à la fin.

## Chiffres
- `pull` de Magnetar : 2600 ms, force 2.1 + 0.3 × numéro de phase (2.4 / 2.7 / 3.0). En même temps, un rayon sur la colonne centrale du boss : alerte 1700 ms, actif 900 ms, largeur 96. Après 2600 ms, le boss est exposé 1300 ms.
- `repel` de Magnetar : 2200 ms, force 2.4 en s’éloignant du boss, avec 5 couloirs (trois sûrs) et une alerte de 1500 ms.
- `pull` d’Emperor : 2600 ms, force 2.6, rayon de largeur 110 (alerte 1700 ms, actif 900 ms).
- La mutation `gravity` : 2600 ms, force 2.0.

## Comment s'en sortir
- Le rayon de `pull` tombe sur la colonne vers laquelle on vous attire : résistez en allant dans le sens opposé et quittez la colonne centrale avant la fin de l’alerte.
- Après le `pull` de Magnetar, le boss est exposé 1300 ms (dégâts doublés). Profitez-en.

## Liens
[Bosses](Bosses) · [Boss-Magnetar](Boss-Magnetar) · [Boss-Emperor](Boss-Emperor)

---

# Atracción (Pull)

> Durante unos segundos la nave es empujada de lado en cada tick hacia el centro del jefe (o lejos de él).

| Elemento | Valor |
|---|---|
| Hook | `pull` (mutación: `gravity`) |
| Dirección | hacia el centro del jefe; con `repel` lejos de él |
| Límite de empuje | 170 |
| Efecto visual | resplandor cian en los bordes de la arena |

## Cómo funciona
- El ataque fija una duración y una fuerza. En cada tick de juego la nave es empujada con esa fuerza hacia la columna central del jefe (`pushPlayer`, límite 170).
- El `repel` de Magnetar invierte el sentido: la nave es empujada lejos del jefe.
- Mientras dura la atracción la arena brilla en cian. El brillo desaparece al terminar.

## Números
- `pull` de Magnetar: 2600 ms, fuerza 2.1 + 0.3 × número de fase (2.4 / 2.7 / 3.0). A la vez, un rayo sobre la columna central del jefe: aviso 1700 ms, activo 900 ms, ancho 96. Tras 2600 ms el jefe queda expuesto 1300 ms.
- `repel` de Magnetar: 2200 ms, fuerza 2.4 alejándose del jefe, junto con 5 carriles (tres seguros) y un aviso de 1500 ms.
- `pull` de Emperor: 2600 ms, fuerza 2.6, rayo de ancho 110 (aviso 1700 ms, activo 900 ms).
- La mutación `gravity`: 2600 ms, fuerza 2.0.

## Cómo afrontarlo
- El rayo de `pull` cae en la misma columna hacia la que te arrastran: resiste moviéndote en sentido contrario y sal de la columna central antes de que acabe el aviso.
- Tras el `pull` de Magnetar hay 1300 ms en los que el jefe está expuesto (daño doble). Aprovéchalos.

## Enlaces
[Bosses](Bosses) · [Boss-Magnetar](Boss-Magnetar) · [Boss-Emperor](Boss-Emperor)
