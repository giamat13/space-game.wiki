# האדריכל

![האדריכל](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-architect.png)

> בונה את עצמו מחדש

**רמז במשחק:** הוא מחליף צורה — כל צורה נלחמת אחרת

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 500 |
| צבע | `#6ad7ff` |
| גודל | 230 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1400 ms |
| טריקים שהוא לא לוקח בעלייה | `escort`, `storm` |
| פרס | 15000 ניקוד, 30000 מטבעות (+7500 בהריגה ראשונה), +60 HP מקסימלי עד סוף הריצה |

## פאזות
- פאזה 1 (מעל 66% HP): `morph`, `act`, `act`, `act`
- פאזה 2 (33%–66%): `morph`, `act`, `act`, `act`
- פאזה 3 (מתחת ל-33%): `morph`, `act`, `act`

## מכניקה
- `morph`: מחליף צורה לפי הסדר מבצר, סערה, כוורת, ושוב מבצר. הצורה הקודמת (לוחית או רחפנים) נעלמת. הפסקה של 1100 ms. הצורה הראשונה בקרב היא מבצר.
- `act`: ההתקפה תלויה בצורה הנוכחית.
- מבצר: לוחית שאי אפשר להרוס חוסמת 56% מרוחב האדריכל ומחליפה צד בכל `act`. הוא יורה מהצד שהלוחית לא מכסה: 3 סלבות של 2 קליעים (12°, מהירות 3.9) כל 230 ms. נזק רגיל.
- סערה: 5 נתיבים, נתיב בטוח אחד. האזהרה נמשכת 1400 − 100×מספר הפאזה ms (1300 / 1200 / 1100). בזמן האזהרה (הטעינה) הוא מקבל נזק ×1.7, ומחוץ לה רק ×0.3.
- כוורת: מזמן רחפנים עד 2 + מספר הפאזה (HP של רחפן 2.2, כפול העוצמה של הספינה) וגשם של 9 קליעים כל 150 ms (מהירות 3.6). כל עוד נשארים 2 רחפנים או יותר הוא חסין.

## איך מנצחים
- במבצר, התעלמו מהלוחית ויריו בצד שהיא לא מכסה. היא חוסמת את הירי שלכם.
- בסערה, שמרו את הירי לזמן האזהרה: אז הנזק ×1.7. אחרי הפגיעה של הנתיבים הנזק יורד ל-×0.3.
- בכוורת הפילו קודם את הרחפנים, ורק אז יורים באדריכל (הוא חסין בזמן שיש 2 רחפנים).

## קישורים
[Bosses](Bosses) · [Mut-Escort](Mut-Escort)

---

# The Architect

![The Architect](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-architect.png)

> It rebuilds itself

**In-game hint:** It changes form — each form fights differently

| Item | Value |
|---|---|
| First appears at level | 500 |
| Colour | `#6ad7ff` |
| Size | 230 px |
| HP factor | ×1 |
| Base pause between attacks | 1400 ms |
| Tricks it never borrows (when ascended) | `escort`, `storm` |
| Reward | 15000 score, 30000 coins (+7500 on first kill), +60 max HP until the end of the run |

## Phases
- Phase 1 (above 66% HP): `morph`, `act`, `act`, `act`
- Phase 2 (33%–66%): `morph`, `act`, `act`, `act`
- Phase 3 (below 33%): `morph`, `act`, `act`

## Mechanic
- `morph`: changes form in the order fortress, storm, hive, then fortress again. The previous form's plate or drones disappear. Pause of 1100 ms. The first form in a fight is the fortress.
- `act`: the attack depends on the current form.
- Fortress: an indestructible plate blocks 56% of the Architect's width and swaps sides on every `act`. It fires from the side the plate does not cover: 3 volleys of 2 shots (12°, speed 3.9) every 230 ms. Normal damage.
- Storm: 5 lanes, 1 safe lane. The warning lasts 1400 − 100×phase number ms (1300 / 1200 / 1100). During the warning (the charge) it takes ×1.7 damage, and only ×0.3 outside it.
- Hive: summons drones up to 2 + phase number (drone HP 2.2, multiplied by your ship's power) and a rain of 9 shots every 150 ms (speed 3.6). While 2 or more drones are alive it is invulnerable.

## How to beat it
- In the fortress form, ignore the plate and shoot the side it does not cover. The plate blocks your shots.
- In the storm form, save your fire for the warning: damage is ×1.7 then. After the lanes strike, damage drops to ×0.3.
- In the hive form, shoot the drones down first, and only then the Architect (it is invulnerable while 2 drones are alive).

## Links
[Bosses](Bosses) · [Mut-Escort](Mut-Escort)

---

# المعماري

![المعماري](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-architect.png)

> يعيد بناء نفسه

**تلميح في اللعبة:** يغيّر شكله — كل شكل يقاتل بطريقة مختلفة

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 500 |
| اللون | `#6ad7ff` |
| الحجم | 230 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1400 ms |
| حيل لا يستعيرها (عند الصعود) | `escort`، `storm` |
| المكافأة | 15000 نقطة، 30000 عملة (+7500 عند القتل الأول)، +60 صحة قصوى حتى نهاية الجولة |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `morph`، `act`، `act`، `act`
- الطور 2 (33%–66%): `morph`، `act`، `act`، `act`
- الطور 3 (تحت 33%): `morph`، `act`، `act`

## الآلية
- `morph`: يغيّر شكله بالترتيب: حصن، عاصفة، خلية، ثم حصن من جديد. تختفي لوحة الشكل السابق أو طائراته. وقفة 1100 ms. أول شكل في المعركة هو الحصن.
- `act`: يعتمد الهجوم على الشكل الحالي.
- الحصن: لوحة لا تُدمَّر تحجب 56% من عرض المعماري وتبدّل جانبها في كل `act`. يطلق النار من الجانب الذي لا تغطيه اللوحة: 3 رشقات من طلقتين (12°، سرعة 3.9) كل 230 ms. ضرر عادي.
- العاصفة: 5 مسارات ومسار آمن واحد. يستمر التحذير 1400 − 100×رقم الطور ms (1300 / 1200 / 1100). أثناء التحذير (الشحن) يتلقى ضررًا ×1.7، وخارجه ×0.3 فقط.
- الخلية: يستدعي طائرات حتى 2 + رقم الطور (صحة الطائرة 2.2 مضروبة في قوة سفينتك) ومطرًا من 9 طلقات كل 150 ms (سرعة 3.6). ما دامت طائرتان أو أكثر حيّتين فهو منيع.

## كيف تهزمه
- في شكل الحصن تجاهل اللوحة وأطلق النار على الجانب الذي لا تغطيه. اللوحة تحجب طلقاتك.
- في شكل العاصفة احتفظ بنيرانك لوقت التحذير: يكون الضرر حينها ×1.7. بعد ضربة المسارات ينخفض الضرر إلى ×0.3.
- في شكل الخلية أسقط الطائرات أولًا ثم أطلق على المعماري (فهو منيع ما دامت طائرتان حيّتين).

## روابط
[Bosses](Bosses) · [Mut-Escort](Mut-Escort)

---

# Архитектор

![Архитектор](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-architect.png)

> Перестраивает себя

**Подсказка в игре:** Он меняет форму — каждая сражается иначе

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 500 |
| Цвет | `#6ad7ff` |
| Размер | 230 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1400 ms |
| Приёмы, которые он не заимствует (при возвышении) | `escort`, `storm` |
| Награда | 15000 очков, 30000 монет (+7500 за первое убийство), +60 макс. HP до конца забега |

## Фазы
- Фаза 1 (выше 66% HP): `morph`, `act`, `act`, `act`
- Фаза 2 (33%–66%): `morph`, `act`, `act`, `act`
- Фаза 3 (ниже 33%): `morph`, `act`, `act`

## Механика
- `morph`: меняет форму по порядку: крепость, буря, улей, затем снова крепость. Пластина или дроны прошлой формы исчезают. Пауза 1100 ms. Первая форма в бою — крепость.
- `act`: атака зависит от текущей формы.
- Крепость: неразрушимая пластина закрывает 56% ширины Архитектора и меняет сторону при каждом `act`. Он стреляет с той стороны, которую пластина не закрывает: 3 залпа по 2 снаряда (12°, скорость 3.9) каждые 230 ms. Обычный урон.
- Буря: 5 полос, 1 безопасная. Предупреждение длится 1400 − 100×номер фазы ms (1300 / 1200 / 1100). Во время предупреждения (зарядки) он получает урон ×1.7, вне его только ×0.3.
- Улей: призывает дронов до 2 + номер фазы (HP дрона 2.2, умноженное на мощность вашего корабля) и дождь из 9 снарядов каждые 150 ms (скорость 3.6). Пока живы 2 дрона или больше, он неуязвим.

## Как победить
- В форме крепости игнорируйте пластину и стреляйте по стороне, которую она не закрывает. Пластина блокирует ваши выстрелы.
- В форме бури берегите огонь для предупреждения: тогда урон ×1.7. После удара полос урон падает до ×0.3.
- В форме улья сначала сбейте дронов, а потом стреляйте по Архитектору (он неуязвим, пока живы 2 дрона).

## Ссылки
[Bosses](Bosses) · [Mut-Escort](Mut-Escort)

---

# L’Architecte

![L’Architecte](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-architect.png)

> Il se reconstruit

**Indice en jeu :** Il change de forme — chacune se bat autrement

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 500 |
| Couleur | `#6ad7ff` |
| Taille | 230 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1400 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | `escort`, `storm` |
| Récompense | 15000 points, 30000 pièces (+7500 au premier kill), +60 PV max jusqu’à la fin de la partie |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `morph`, `act`, `act`, `act`
- Phase 2 (33 %–66 %) : `morph`, `act`, `act`, `act`
- Phase 3 (en dessous de 33 %) : `morph`, `act`, `act`

## Mécanique
- `morph` : change de forme dans l’ordre forteresse, tempête, ruche, puis de nouveau forteresse. La plaque ou les drones de la forme précédente disparaissent. Pause de 1100 ms. La première forme d’un combat est la forteresse.
- `act` : l’attaque dépend de la forme actuelle.
- Forteresse : une plaque indestructible couvre 56 % de la largeur de l’Architecte et change de côté à chaque `act`. Il tire du côté que la plaque ne couvre pas : 3 salves de 2 tirs (12°, vitesse 3.9) toutes les 230 ms. Dégâts normaux.
- Tempête : 5 voies, 1 voie sûre. L’avertissement dure 1400 − 100×numéro de phase ms (1300 / 1200 / 1100). Pendant l’avertissement (la charge) il subit ×1.7 de dégâts, et seulement ×0.3 en dehors.
- Ruche : invoque des drones jusqu’à 2 + numéro de phase (PV d’un drone 2.2, multipliés par la puissance de ton vaisseau) et une pluie de 9 tirs toutes les 150 ms (vitesse 3.6). Tant que 2 drones ou plus sont en vie, il est invulnérable.

## Comment le vaincre
- En forteresse, ignore la plaque et tire du côté qu’elle ne couvre pas. La plaque bloque tes tirs.
- En tempête, garde ton feu pour l’avertissement : les dégâts sont alors ×1.7. Après la frappe des voies, ils tombent à ×0.3.
- En ruche, abats d’abord les drones, puis tire sur l’Architecte (il est invulnérable tant que 2 drones sont en vie).

## Liens
[Bosses](Bosses) · [Mut-Escort](Mut-Escort)

---

# El Arquitecto

![El Arquitecto](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-architect.png)

> Se reconstruye a sí mismo

**Pista en el juego:** Cambia de forma: cada una pelea distinto

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 500 |
| Color | `#6ad7ff` |
| Tamaño | 230 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1400 ms |
| Trucos que nunca toma prestados (si asciende) | `escort`, `storm` |
| Recompensa | 15000 puntos, 30000 monedas (+7500 en la primera victoria), +60 HP máx. hasta el final de la partida |

## Fases
- Fase 1 (por encima del 66 % de HP): `morph`, `act`, `act`, `act`
- Fase 2 (33 %–66 %): `morph`, `act`, `act`, `act`
- Fase 3 (por debajo del 33 %): `morph`, `act`, `act`

## Mecánica
- `morph`: cambia de forma en este orden: fortaleza, tormenta, colmena y de nuevo fortaleza. La placa o los drones de la forma anterior desaparecen. Pausa de 1100 ms. La primera forma de un combate es la fortaleza.
- `act`: el ataque depende de la forma actual.
- Fortaleza: una placa indestructible cubre el 56 % del ancho del Arquitecto y cambia de lado en cada `act`. Dispara desde el lado que la placa no cubre: 3 ráfagas de 2 disparos (12°, velocidad 3.9) cada 230 ms. Daño normal.
- Tormenta: 5 carriles, 1 carril seguro. El aviso dura 1400 − 100×número de fase ms (1300 / 1200 / 1100). Durante el aviso (la carga) recibe daño ×1.7, y fuera de él solo ×0.3.
- Colmena: invoca drones hasta 2 + número de fase (HP de un dron 2.2, multiplicado por la potencia de tu nave) y una lluvia de 9 disparos cada 150 ms (velocidad 3.6). Mientras haya 2 drones o más con vida, es invulnerable.

## Cómo vencerlo
- En la fortaleza, ignora la placa y dispara al lado que no cubre. La placa bloquea tus disparos.
- En la tormenta, guarda tu fuego para el aviso: entonces el daño es ×1.7. Después del golpe de los carriles baja a ×0.3.
- En la colmena derriba primero los drones y solo después dispara al Arquitecto (es invulnerable mientras haya 2 drones vivos).

## Enlaces
[Bosses](Bosses) · [Mut-Escort](Mut-Escort)
