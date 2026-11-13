# טילים (missiles)

> טריק שבוסים בעלייה לוקחים: שני טילים מתנקמים שרודפים אחרי הספינה ואפשר להפיל אותם בירי.

| פרט | ערך |
|---|---|
| מפתח | `missiles` |
| כמות | 2, אחד כל 420 ms |
| נזק | 45 |
| מהירות | 2.5 עד 4.4 |
| חיי טיל | 9000 ms |
| בוסים שלא לוקחים אותו | אין הגבלה |

## איך זה עובד
- בוס שעלה בדרגה (tier 2 ומעלה) לוקח עד 3 טריקים (`min(3, tier-1)`) ומפעיל אותם לסירוגין.
- שני הטילים יוצאים מהצד השמאלי (20% מרוחב הבוס) והימני (80%) של החלק התחתון שלו.
- הטיל מתחיל לרדת ומסתובב לעבר הספינה עד 1.7 מעלות לפעימה, ומאיץ ב-0.012 לפעימה עד 4.4.
- אם הוא מגיע למרחק פחות מ-30 px מהספינה הוא מתפוצץ ופוגע ב-45.
- ירי מפיל אותו (ומוסיף 40 נקודות). הוא נעלם גם אחרי 9000 ms או כשהוא יוצא מהמסך.

## מספרים
- 2 טילים, מרווח 420 ms, הטריק נמשך 840 ms; ההמתנה אחריו 6500 ms חלקי (1 + 0.15 × (tier − 2)).
- גודל 26 px; חיים `K.hp(b, 1)`, כלומר כעוצמת הספינה, מעוגל, לפחות 1.

## איך מתמודדים
- יורים בטיל לפני שהוא מגיע, הוא איטי בהתחלה (2.5).
- הוא פונה לאט (1.7 מעלות לפעימה), ולכן תנועה חדה הצידה מאבדת אותו לעיתים.

## קישורים
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Meteors](Mut-Meteors)

---

# Missiles (missiles)

> A trick that ranked-up bosses borrow: two homing missiles chase the ship and can be shot down.

| Item | Value |
|---|---|
| Key | `missiles` |
| Count | 2, one every 420 ms |
| Damage | 45 |
| Speed | 2.5 up to 4.4 |
| Missile lifetime | 9000 ms |
| Bosses that never borrow it | none |

## How it works
- A ranked-up boss (tier 2 or higher) borrows up to 3 tricks (`min(3, tier-1)`) and cycles through them.
- The two missiles leave from the lower left (20% of the boss width) and lower right (80%) of the boss.
- The missile starts heading down and turns toward the ship up to 1.7 degrees per tick, accelerating by 0.012 per tick up to 4.4.
- If it gets within 30 px of the ship it explodes and deals 45.
- Shooting it down destroys it (and adds 40 points). It also vanishes after 9000 ms or when it leaves the screen.

## Numbers
- 2 missiles, 420 ms apart, the trick lasts 840 ms; the wait after it is 6500 ms divided by (1 + 0.15 × (tier − 2)).
- Size 26 px; health `K.hp(b, 1)`, i.e. the ship's power, rounded, at least 1.

## How to deal with it
- Shoot the missile before it arrives; it starts slow (2.5).
- It turns slowly (1.7 degrees per tick), so a sharp sideways move can shake it off.

## Links
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Meteors](Mut-Meteors)

---

# الصواريخ (missiles)

> حيلة يستعيرها الزعماء المترقّون: صاروخان موجّهان يطاردان السفينة ويمكن إسقاطهما بإطلاق النار.

| البند | القيمة |
|---|---|
| المفتاح | `missiles` |
| العدد | 2، واحد كل 420 ms |
| الضرر | 45 |
| السرعة | من 2.5 إلى 4.4 |
| عمر الصاروخ | 9000 ms |
| زعماء لا يستعيرونها | بلا قيود |

## كيف تعمل
- الزعيم المترقّي (tier 2 فأكثر) يستعير حتى 3 حيل (`min(3, tier-1)`) ويشغّلها بالتناوب.
- يخرج الصاروخان من الجهة السفلية اليسرى (20% من عرض الزعيم) واليمنى (80%).
- يبدأ الصاروخ بالهبوط ثم يدور نحو السفينة بما يصل إلى 1.7 درجة في كل نبضة، ويتسارع 0.012 في كل نبضة حتى 4.4.
- إذا اقترب أقل من 30 px من السفينة ينفجر ويسبب 45.
- إطلاق النار يسقطه (ويضيف 40 نقطة). ويختفي أيضًا بعد 9000 ms أو عند خروجه من الشاشة.

## الأرقام
- صاروخان بفاصل 420 ms، وتستغرق الحيلة 840 ms؛ والانتظار بعدها 6500 ms مقسومًا على (1 + 0.15 × (tier − 2)).
- الحجم 26 px؛ الصحة `K.hp(b, 1)` أي قوة السفينة، مقرَّبة، 1 على الأقل.

## كيف تتعامل معها
- أطلق النار على الصاروخ قبل وصوله؛ يبدأ بطيئًا (2.5).
- يدور ببطء (1.7 درجة في النبضة)، فحركة جانبية حادة قد تُفقده الهدف.

## روابط
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Meteors](Mut-Meteors)

---

# Ракеты (missiles)

> Приём, который заимствуют возвышенные боссы: две самонаводящиеся ракеты преследуют корабль, их можно сбить выстрелом.

| Параметр | Значение |
|---|---|
| Ключ | `missiles` |
| Количество | 2, по одной каждые 420 ms |
| Урон | 45 |
| Скорость | от 2.5 до 4.4 |
| Время жизни ракеты | 9000 ms |
| Боссы, которые его не заимствуют | без ограничений |

## Как работает
- Возвышенный босс (tier 2 и выше) заимствует до 3 приёмов (`min(3, tier-1)`) и чередует их.
- Две ракеты вылетают из нижней левой (20% ширины босса) и нижней правой (80%) частей босса.
- Ракета сначала летит вниз, затем поворачивает к кораблю до 1.7 градуса за такт и разгоняется на 0.012 за такт до 4.4.
- Если она ближе 30 px к кораблю, она взрывается и наносит 45.
- Выстрел сбивает её (и даёт 40 очков). Она также исчезает через 9000 ms или за пределами экрана.

## Числа
- 2 ракеты с интервалом 420 ms, приём длится 840 ms; пауза после него 6500 ms, делённая на (1 + 0.15 × (tier − 2)).
- Размер 26 px; здоровье `K.hp(b, 1)`, то есть мощность корабля, округлённо, не меньше 1.

## Как с этим справиться
- Сбивайте ракету до подлёта: вначале она медленная (2.5).
- Поворачивает она медленно (1.7 градуса за такт), поэтому резкий рывок в сторону может сбить её с курса.

## Ссылки
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Meteors](Mut-Meteors)

---

# Missiles (missiles)

> Une technique empruntée par les boss élevés : deux missiles à tête chercheuse poursuivent le vaisseau et peuvent être abattus.

| Élément | Valeur |
|---|---|
| Clé | `missiles` |
| Nombre | 2, un toutes les 420 ms |
| Dégâts | 45 |
| Vitesse | de 2.5 à 4.4 |
| Durée de vie du missile | 9000 ms |
| Boss qui ne l'empruntent jamais | aucune restriction |

## Fonctionnement
- Un boss élevé (tier 2 ou plus) emprunte jusqu'à 3 techniques (`min(3, tier-1)`) et les alterne.
- Les deux missiles partent du bas à gauche (20 % de la largeur du boss) et du bas à droite (80 %).
- Le missile part vers le bas puis tourne vers le vaisseau jusqu'à 1.7 degré par tick, en accélérant de 0.012 par tick jusqu'à 4.4.
- À moins de 30 px du vaisseau, il explose et inflige 45.
- Le tirer le détruit (et rapporte 40 points). Il disparaît aussi après 9000 ms ou en sortant de l'écran.

## Chiffres
- 2 missiles espacés de 420 ms, la technique dure 840 ms ; l'attente suivante est 6500 ms divisé par (1 + 0.15 × (tier − 2)).
- Taille 26 px ; vie `K.hp(b, 1)`, soit la puissance du vaisseau, arrondi, au moins 1.

## Comment s'en sortir
- Abattez le missile avant son arrivée ; il est lent au début (2.5).
- Il tourne lentement (1.7 degré par tick) : un écart latéral brusque peut le semer.

## Liens
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Meteors](Mut-Meteors)

---

# Misiles (missiles)

> Un truco que toman prestado los jefes ascendidos: dos misiles teledirigidos persiguen la nave y se pueden derribar a tiros.

| Elemento | Valor |
|---|---|
| Clave | `missiles` |
| Cantidad | 2, uno cada 420 ms |
| Daño | 45 |
| Velocidad | de 2.5 a 4.4 |
| Vida del misil | 9000 ms |
| Jefes que nunca lo toman prestado | sin restricción |

## Cómo funciona
- Un jefe ascendido (tier 2 o más) toma prestados hasta 3 trucos (`min(3, tier-1)`) y los alterna.
- Los dos misiles salen de la parte baja izquierda (20 % del ancho del jefe) y derecha (80 %).
- El misil empieza yendo hacia abajo y gira hacia la nave hasta 1.7 grados por tick, acelerando 0.012 por tick hasta 4.4.
- Si llega a menos de 30 px de la nave, explota y causa 45.
- Dispararle lo destruye (y suma 40 puntos). También desaparece tras 9000 ms o al salir de la pantalla.

## Números
- 2 misiles separados 420 ms, el truco dura 840 ms; la espera posterior es 6500 ms dividido entre (1 + 0.15 × (tier − 2)).
- Tamaño 26 px; vida `K.hp(b, 1)`, es decir la potencia de la nave, redondeado, mínimo 1.

## Cómo afrontarlo
- Derriba el misil antes de que llegue; al principio es lento (2.5).
- Gira despacio (1.7 grados por tick), así que un movimiento lateral brusco puede despistarlo.

## Enlaces
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Meteors](Mut-Meteors)
