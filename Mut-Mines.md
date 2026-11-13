# מוקשים (mines)

> טריק שבוסים בעלייה לוקחים: שלושה מוקשים נופלים ונעצרים באמצע הזירה, ומתפוצצים כשמתקרבים אליהם או יורים בהם.

| פרט | ערך |
|---|---|
| מפתח | `mines` |
| כמות | 3, אחד כל 260 ms |
| רדיוס פיצוץ | 95 px |
| נזק | 45 |
| פתיל | 650 ms |
| בוסים שלא לוקחים אותו | `bombardier` |

## איך זה עובד
- בוס שעלה בדרגה (tier 2 ומעלה) לוקח עד 3 טריקים (`min(3, tier-1)`) ומפעיל אותם לסירוגין.
- כל מוקש נוצר באקראי לרוחב הזירה (40 עד רוחב הזירה פחות 40), בגובה חלק תחתון של הבוס, ויורד ב-2.2 px לפעימה עד גובה עצירה אקראי (45% מגובה הזירה עד 150 px מהתחתית).
- כשהספינה קרובה למוקש (פחות מ-76 px) נדלק פתיל של 650 ms ואז הוא מתפוצץ.
- ירי במוקש מפוצץ אותו מיד. אם הספינה ברדיוס 95 px מהפיצוץ היא מקבלת 45 נזק.
- מוקש שלא התפוצץ נעלם אחרי 11000 ms.

## מספרים
- 3 מוקשים, מרווח 260 ms, הטריק נמשך 780 ms; ההמתנה אחריו 6500 ms חלקי (1 + 0.15 × (tier − 2)).
- גודל מוקש 34 px; חיים לפי `K.hp(b, 1.2)`, כלומר 1.2 כפול עוצמת הספינה, מעוגל, לפחות 1.

## איך מתמודדים
- מתרחקים ממוקש לפני שהספינה נכנסת ל-76 px, או יורים בו כשהוא רחוק מהספינה (הפיצוץ פוגע רק ברדיוס 95 px).
- לא עוצרים ליד מוקש שכבר נעצר באמצע הזירה.

## קישורים
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# Mines (mines)

> A trick that ranked-up bosses borrow: three mines drop and stop mid-arena, and explode when you get close or shoot them.

| Item | Value |
|---|---|
| Key | `mines` |
| Count | 3, one every 260 ms |
| Blast radius | 95 px |
| Damage | 45 |
| Fuse | 650 ms |
| Bosses that never borrow it | `bombardier` |

## How it works
- A ranked-up boss (tier 2 or higher) borrows up to 3 tricks (`min(3, tier-1)`) and cycles through them.
- Each mine appears at a random x across the arena (40 to arena width minus 40), at the lower part of the boss, and sinks 2.2 px per tick to a random stopping height (from 45% of the arena height down to 150 px above the bottom).
- When the ship is near a mine (under 76 px) a 650 ms fuse starts, then it explodes.
- Shooting a mine detonates it at once. If the ship is within 95 px of the blast it takes 45 damage.
- A mine that has not exploded disappears after 11000 ms.

## Numbers
- 3 mines, 260 ms apart, the trick lasts 780 ms; the wait after it is 6500 ms divided by (1 + 0.15 × (tier − 2)).
- Mine size 34 px; health `K.hp(b, 1.2)`, i.e. 1.2 times the ship's power, rounded, at least 1.

## How to deal with it
- Stay away from a mine before the ship gets within 76 px, or shoot it while it is far from the ship (the blast only reaches 95 px).
- Do not park next to a mine that has already stopped mid-arena.

## Links
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# الألغام (mines)

> حيلة يستعيرها الزعماء المترقّون: ثلاثة ألغام تسقط وتتوقف في منتصف الساحة، وتنفجر عند الاقتراب منها أو إطلاق النار عليها.

| البند | القيمة |
|---|---|
| المفتاح | `mines` |
| العدد | 3، واحد كل 260 ms |
| نصف قطر الانفجار | 95 px |
| الضرر | 45 |
| الفتيل | 650 ms |
| زعماء لا يستعيرونها | `bombardier` |

## كيف تعمل
- الزعيم المترقّي (tier 2 فأكثر) يستعير حتى 3 حيل (`min(3, tier-1)`) ويشغّلها بالتناوب.
- يظهر كل لغم عند موضع أفقي عشوائي (من 40 إلى عرض الساحة ناقص 40) عند الجزء السفلي من الزعيم، ويهبط 2.2 px في كل نبضة حتى ارتفاع توقف عشوائي (من 45% من ارتفاع الساحة إلى 150 px فوق القاع).
- عندما تقترب السفينة من لغم (أقل من 76 px) يبدأ فتيل 650 ms ثم ينفجر.
- إطلاق النار على اللغم يفجّره فورًا. إذا كانت السفينة ضمن 95 px من الانفجار تتلقى ضرر 45.
- اللغم الذي لم ينفجر يختفي بعد 11000 ms.

## الأرقام
- 3 ألغام، بفاصل 260 ms، وتستغرق الحيلة 780 ms؛ والانتظار بعدها 6500 ms مقسومًا على (1 + 0.15 × (tier − 2)).
- حجم اللغم 34 px؛ صحته `K.hp(b, 1.2)` أي 1.2 ضعف قوة السفينة، مقرَّبة، 1 على الأقل.

## كيف تتعامل معها
- ابتعد عن اللغم قبل أن تصبح السفينة ضمن 76 px، أو أطلق عليه وهو بعيد عن السفينة (الانفجار يصل إلى 95 px فقط).
- لا تقف بجانب لغم توقف في منتصف الساحة.

## روابط
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# Мины (mines)

> Приём, который заимствуют возвышенные боссы: три мины падают и замирают посреди арены, взрываясь при приближении или выстреле.

| Параметр | Значение |
|---|---|
| Ключ | `mines` |
| Количество | 3, по одной каждые 260 ms |
| Радиус взрыва | 95 px |
| Урон | 45 |
| Запал | 650 ms |
| Боссы, которые его не заимствуют | `bombardier` |

## Как работает
- Возвышенный босс (tier 2 и выше) заимствует до 3 приёмов (`min(3, tier-1)`) и чередует их.
- Каждая мина появляется в случайной точке по горизонтали (от 40 до ширины арены минус 40) у нижней части босса и опускается на 2.2 px за такт до случайной высоты остановки (от 45% высоты арены до 150 px над низом).
- Когда корабль рядом с миной (ближе 76 px), запускается запал 650 ms, затем взрыв.
- Выстрел по мине взрывает её сразу. Если корабль в пределах 95 px от взрыва, он получает 45 урона.
- Не взорвавшаяся мина исчезает через 11000 ms.

## Числа
- 3 мины с интервалом 260 ms, приём длится 780 ms; пауза после него 6500 ms, делённая на (1 + 0.15 × (tier − 2)).
- Размер мины 34 px; здоровье `K.hp(b, 1.2)`, то есть 1.2 от мощности корабля, округлённо, не меньше 1.

## Как с этим справиться
- Держитесь дальше, чем 76 px, или стреляйте по мине, пока она далеко от корабля (взрыв достаёт лишь на 95 px).
- Не стойте рядом с миной, уже замершей посреди арены.

## Ссылки
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# Mines (mines)

> Une technique empruntée par les boss élevés : trois mines tombent et s'arrêtent au milieu de l'arène, puis explosent au contact ou sous vos tirs.

| Élément | Valeur |
|---|---|
| Clé | `mines` |
| Nombre | 3, une toutes les 260 ms |
| Rayon d'explosion | 95 px |
| Dégâts | 45 |
| Mèche | 650 ms |
| Boss qui ne l'empruntent jamais | `bombardier` |

## Fonctionnement
- Un boss élevé (tier 2 ou plus) emprunte jusqu'à 3 techniques (`min(3, tier-1)`) et les alterne.
- Chaque mine apparaît à un x aléatoire (de 40 à la largeur de l'arène moins 40), en bas du boss, et descend de 2.2 px par tick jusqu'à une hauteur d'arrêt aléatoire (de 45 % de la hauteur de l'arène à 150 px au-dessus du bas).
- Quand le vaisseau est près d'une mine (moins de 76 px), une mèche de 650 ms démarre, puis elle explose.
- Tirer sur une mine la fait exploser aussitôt. Si le vaisseau est à moins de 95 px, il subit 45 dégâts.
- Une mine non explosée disparaît après 11000 ms.

## Chiffres
- 3 mines espacées de 260 ms, la technique dure 780 ms ; l'attente suivante est 6500 ms divisé par (1 + 0.15 × (tier − 2)).
- Taille d'une mine 34 px ; vie `K.hp(b, 1.2)`, soit 1.2 fois la puissance du vaisseau, arrondi, au moins 1.

## Comment s'en sortir
- Restez à plus de 76 px, ou tirez sur la mine quand elle est loin du vaisseau (l'explosion ne porte qu'à 95 px).
- Ne vous arrêtez pas près d'une mine déjà immobile au milieu de l'arène.

## Liens
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# Minas (mines)

> Un truco que toman prestado los jefes ascendidos: tres minas caen y se detienen a mitad de la arena, y explotan si te acercas o les disparas.

| Elemento | Valor |
|---|---|
| Clave | `mines` |
| Cantidad | 3, una cada 260 ms |
| Radio de explosión | 95 px |
| Daño | 45 |
| Mecha | 650 ms |
| Jefes que nunca lo toman prestado | `bombardier` |

## Cómo funciona
- Un jefe ascendido (tier 2 o más) toma prestados hasta 3 trucos (`min(3, tier-1)`) y los alterna.
- Cada mina aparece en una x aleatoria (de 40 al ancho de la arena menos 40), en la parte baja del jefe, y baja 2.2 px por tick hasta una altura de parada aleatoria (del 45 % de la altura de la arena a 150 px sobre el fondo).
- Cuando la nave está cerca de una mina (menos de 76 px) empieza una mecha de 650 ms y luego explota.
- Dispararle a una mina la detona al instante. Si la nave está a menos de 95 px, recibe 45 de daño.
- Una mina sin explotar desaparece tras 11000 ms.

## Números
- 3 minas separadas 260 ms, el truco dura 780 ms; la espera posterior es 6500 ms dividido entre (1 + 0.15 × (tier − 2)).
- Tamaño de la mina 34 px; vida `K.hp(b, 1.2)`, es decir 1.2 veces la potencia de la nave, redondeado, mínimo 1.

## Cómo afrontarlo
- Mantente a más de 76 px, o dispárale mientras esté lejos de la nave (la explosión solo llega a 95 px).
- No te quedes junto a una mina ya detenida a mitad de la arena.

## Enlaces
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)
