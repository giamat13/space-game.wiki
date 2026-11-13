# מטאורים (meteors)

> טריק שבוסים בעלייה לוקחים: ארבעה מטאורים נופלים בעמודות שמסומנות מראש ליד הספינה.

| פרט | ערך |
|---|---|
| מפתח | `meteors` |
| כמות | 4, אחד כל 330 ms |
| אזהרה | 850 ms |
| נזק | 60 |
| מהירות נפילה | 9 px לפעימה |
| בוסים שלא לוקחים אותו | אין הגבלה |

## איך זה עובד
- בוס שעלה בדרגה (tier 2 ומעלה) לוקח עד 3 טריקים (`min(3, tier-1)`) ומפעיל אותם לסירוגין.
- כל מטאור מסומן בתחתית הזירה (פס של 60 px) לפי מיקום הספינה ברגע ההגרלה, בסטייה אקראית של עד 150 px לכל כיוון, בתוך 30 px מהקצוות.
- אחרי 850 ms המטאור יורד מלמעלה במהירות 9 px לפעימה.
- אם הוא פוגע בספינה (בטווח אופקי קטן, בתחתית) הוא גורם 60 נזק ומתפוצץ.
- אפשר להפיל אותו בירי לפני שהוא מגיע.

## מספרים
- 4 מטאורים, מרווח 330 ms, הטריק נמשך 1320 ms; ההמתנה אחריו 6500 ms חלקי (1 + 0.15 × (tier − 2)).
- גודל מטאור 44 px; חיים `K.hp(b, 2)`, כלומר פי 2 מעוצמת הספינה, מעוגל, לפחות 1.

## איך מתמודדים
- הסימון נקבע לפי מקום הספינה כשהוא נוצר, אז זזים מהעמודה המסומנת בתוך 850 ms.
- יורים במטאור שנופל על העמודה שלכם, אם יש לכם זמן.

## קישורים
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles)

---

# Meteors (meteors)

> A trick that ranked-up bosses borrow: four meteors fall down columns that are marked in advance near the ship.

| Item | Value |
|---|---|
| Key | `meteors` |
| Count | 4, one every 330 ms |
| Warning | 850 ms |
| Damage | 60 |
| Fall speed | 9 px per tick |
| Bosses that never borrow it | none |

## How it works
- A ranked-up boss (tier 2 or higher) borrows up to 3 tricks (`min(3, tier-1)`) and cycles through them.
- Each meteor is marked at the bottom of the arena (a 60 px strip) at the ship's position at the moment it is drawn, shifted randomly by up to 150 px either way, kept within 30 px of the edges.
- After 850 ms the meteor falls from the top at 9 px per tick.
- If it hits the ship (small horizontal range, at the bottom) it deals 60 damage and explodes.
- You can shoot it down before it arrives.

## Numbers
- 4 meteors, 330 ms apart, the trick lasts 1320 ms; the wait after it is 6500 ms divided by (1 + 0.15 × (tier − 2)).
- Meteor size 44 px; health `K.hp(b, 2)`, i.e. 2 times the ship's power, rounded, at least 1.

## How to deal with it
- The mark is set from the ship's position when the meteor is created, so leave the marked column within 850 ms.
- Shoot a meteor falling down your column if you have time.

## Links
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles)

---

# النيازك (meteors)

> حيلة يستعيرها الزعماء المترقّون: أربعة نيازك تسقط في أعمدة تُعلَّم مسبقًا قرب السفينة.

| البند | القيمة |
|---|---|
| المفتاح | `meteors` |
| العدد | 4، واحد كل 330 ms |
| التحذير | 850 ms |
| الضرر | 60 |
| سرعة السقوط | 9 px في النبضة |
| زعماء لا يستعيرونها | بلا قيود |

## كيف تعمل
- الزعيم المترقّي (tier 2 فأكثر) يستعير حتى 3 حيل (`min(3, tier-1)`) ويشغّلها بالتناوب.
- يُعلَّم كل نيزك في أسفل الساحة (شريط 60 px) عند موضع السفينة لحظة السحب، مع انحراف عشوائي حتى 150 px في أي اتجاه، وضمن 30 px من الحواف.
- بعد 850 ms يسقط النيزك من الأعلى بسرعة 9 px في النبضة.
- إذا أصاب السفينة (نطاق أفقي ضيق، في الأسفل) يسبب ضرر 60 وينفجر.
- يمكن إسقاطه بإطلاق النار قبل وصوله.

## الأرقام
- 4 نيازك، بفاصل 330 ms، وتستغرق الحيلة 1320 ms؛ والانتظار بعدها 6500 ms مقسومًا على (1 + 0.15 × (tier − 2)).
- حجم النيزك 44 px؛ صحته `K.hp(b, 2)` أي ضعف قوة السفينة، مقرَّبة، 1 على الأقل.

## كيف تتعامل معها
- يُحدَّد العلامة بحسب موضع السفينة عند إنشاء النيزك، فاترك العمود المعلَّم خلال 850 ms.
- أطلق النار على نيزك يسقط في عمودك إن توفر الوقت.

## روابط
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles)

---

# Метеоры (meteors)

> Приём, который заимствуют возвышенные боссы: четыре метеора падают по заранее отмеченным колоннам возле корабля.

| Параметр | Значение |
|---|---|
| Ключ | `meteors` |
| Количество | 4, по одному каждые 330 ms |
| Предупреждение | 850 ms |
| Урон | 60 |
| Скорость падения | 9 px за такт |
| Боссы, которые его не заимствуют | без ограничений |

## Как работает
- Возвышенный босс (tier 2 и выше) заимствует до 3 приёмов (`min(3, tier-1)`) и чередует их.
- Каждый метеор отмечается внизу арены (полоса 60 px) в позиции корабля в момент розыгрыша, со случайным сдвигом до 150 px в любую сторону, не ближе 30 px к краям.
- Через 850 ms метеор падает сверху со скоростью 9 px за такт.
- Если он попадает в корабль (узкий диапазон по горизонтали, внизу), он наносит 60 урона и взрывается.
- Его можно сбить выстрелом до подлёта.

## Числа
- 4 метеора с интервалом 330 ms, приём длится 1320 ms; пауза после него 6500 ms, делённая на (1 + 0.15 × (tier − 2)).
- Размер метеора 44 px; здоровье `K.hp(b, 2)`, то есть удвоенная мощность корабля, округлённо, не меньше 1.

## Как с этим справиться
- Метка ставится по положению корабля в момент создания, поэтому покиньте отмеченную колонну за 850 ms.
- Если успеваете, сбейте метеор, падающий на вашу колонну.

## Ссылки
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles)

---

# Météores (meteors)

> Une technique empruntée par les boss élevés : quatre météores tombent dans des colonnes marquées à l'avance près du vaisseau.

| Élément | Valeur |
|---|---|
| Clé | `meteors` |
| Nombre | 4, un toutes les 330 ms |
| Avertissement | 850 ms |
| Dégâts | 60 |
| Vitesse de chute | 9 px par tick |
| Boss qui ne l'empruntent jamais | aucune restriction |

## Fonctionnement
- Un boss élevé (tier 2 ou plus) emprunte jusqu'à 3 techniques (`min(3, tier-1)`) et les alterne.
- Chaque météore est marqué en bas de l'arène (bande de 60 px) à la position du vaisseau au moment du tirage, décalée au hasard de 150 px maximum de chaque côté, à au moins 30 px des bords.
- Après 850 ms, le météore tombe du haut à 9 px par tick.
- S'il touche le vaisseau (faible plage horizontale, en bas), il inflige 60 dégâts et explose.
- On peut l'abattre avant son arrivée.

## Chiffres
- 4 météores espacés de 330 ms, la technique dure 1320 ms ; l'attente suivante est 6500 ms divisé par (1 + 0.15 × (tier − 2)).
- Taille d'un météore 44 px ; vie `K.hp(b, 2)`, soit 2 fois la puissance du vaisseau, arrondi, au moins 1.

## Comment s'en sortir
- Le marquage suit la position du vaisseau à la création : quittez la colonne marquée en 850 ms.
- Abattez le météore qui tombe dans votre colonne si vous avez le temps.

## Liens
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles)

---

# Meteoritos (meteors)

> Un truco que toman prestado los jefes ascendidos: cuatro meteoritos caen por columnas marcadas de antemano cerca de la nave.

| Elemento | Valor |
|---|---|
| Clave | `meteors` |
| Cantidad | 4, uno cada 330 ms |
| Aviso | 850 ms |
| Daño | 60 |
| Velocidad de caída | 9 px por tick |
| Jefes que nunca lo toman prestado | sin restricción |

## Cómo funciona
- Un jefe ascendido (tier 2 o más) toma prestados hasta 3 trucos (`min(3, tier-1)`) y los alterna.
- Cada meteorito se marca en la parte baja de la arena (franja de 60 px) en la posición de la nave en el momento del sorteo, desplazada al azar hasta 150 px a cada lado, a 30 px o más de los bordes.
- Tras 850 ms el meteorito cae desde arriba a 9 px por tick.
- Si golpea la nave (rango horizontal pequeño, abajo) causa 60 de daño y explota.
- Se puede derribar a tiros antes de que llegue.

## Números
- 4 meteoritos separados 330 ms, el truco dura 1320 ms; la espera posterior es 6500 ms dividido entre (1 + 0.15 × (tier − 2)).
- Tamaño del meteorito 44 px; vida `K.hp(b, 2)`, es decir 2 veces la potencia de la nave, redondeado, mínimo 1.

## Cómo afrontarlo
- La marca se fija con la posición de la nave al crearse, así que sal de la columna marcada en 850 ms.
- Si te da tiempo, derriba el meteorito que cae por tu columna.

## Enlaces
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles)
