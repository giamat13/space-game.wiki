# תוספת: ליווי (escort)

> טריק שעליית דרגה של בוסים שחוזרים מלמדת אותם: רחפני ליווי שחוסמים ירי ויורים בחזרה.

| פרט | ערך |
|---|---|
| מפתח | `escort` |
| מספר רחפנים מרבי | 2 (3 מדרגה 3 ומעלה) |
| פגיעה של ירי רחפן | 30 |
| בוסים שלא לוקחים אותו | מלכת הכוורת, הדרדנוט, האדריכל |

## איך זה עובד
- הבוס משלים את מספר הרחפנים שלידו עד המקסימום. רחפנים שכבר חיים נספרים, כך שלא נוספים מעבר למקסימום.
- הרחפנים חגים סביב הבוס, חוסמים את הכדורים שלך (`block`) ויורים אליך.
- הטריק נבחר רק לבוסים בדרגה 2 ומעלה. בדרגה n יש עד min(3, n−1) טריקים שונים, והם רצים לסירוגין לצד ההתקפות הרגילות.

## מספרים
- משך: 600 ms.
- חיי רחפן: 2.2 × כוח הספינה שלך (מעוגל, לפחות 1).
- ירי של רחפן: כל 1900 ms, מהירות 4.0, פגיעה 30.
- הפסקה עד הטריק הבא: משך הטריק + 6500 / (1 + 0.15 × (דרגה − 2)) ms.

## איך מתמודדים
- הורגים את הרחפנים קודם: הם חוסמים את הכדורים שלך.
- רחפן שמת נותן 100 נקודות, והבוס מחליף אותו בפעם הבאה שהטריק רץ.

## קישורים
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# Mutation: Escort (`escort`)

> A trick that ranked-up, returning bosses borrow: escort drones that block shots and fire back.

| Item | Value |
|---|---|
| Key | `escort` |
| Max drones | 2 (3 from tier 3 up) |
| Drone shot damage | 30 |
| Bosses that never borrow it | Hive Queen, Dreadnought, The Architect |

## How it works
- The boss tops up the drones beside it to the maximum. Drones that are already alive count, so it never goes above the maximum.
- Drones orbit the boss, block your bullets (`block`) and shoot at you.
- The trick is only given to bosses of tier 2 and up. At tier n a boss has up to min(3, n−1) different tricks, used in turn alongside its normal attacks.

## Numbers
- Duration: 600 ms.
- Drone HP: 2.2 × your ship's power (rounded, at least 1).
- Drone fire: every 1900 ms, speed 4.0, damage 30.
- Pause before the next trick: trick duration + 6500 / (1 + 0.15 × (tier − 2)) ms.

## How to deal with it
- Kill the drones first: they absorb your bullets.
- A dead drone gives 100 points, and the boss replaces it the next time the trick runs.

## Links
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# طفرة: المرافقة (`escort`)

> حيلة يستعيرها الزعماء العائدون من رتبة أعلى: طائرات مرافقة تحجب الطلقات وترد بإطلاق النار.

| البند | القيمة |
|---|---|
| المفتاح | `escort` |
| أقصى عدد للمرافقات | 2 (3 من الرتبة 3 فأكثر) |
| ضرر طلقة المرافقة | 30 |
| زعماء لا يستعيرونها | ملكة الخلية، المدرّعة، المعماري |

## كيف تعمل
- يكمل الزعيم عدد المرافقات بجانبه حتى الحد الأقصى. المرافقات الحيّة تُحسب، فلا يتجاوز العدد الحد الأقصى.
- تدور المرافقات حول الزعيم، وتحجب طلقاتك (`block`) وتطلق النار عليك.
- تُمنح الحيلة فقط للزعماء من الرتبة 2 فأكثر. في الرتبة n يملك الزعيم حتى min(3, n−1) حيل مختلفة تُستخدم بالتناوب مع هجماته العادية.

## الأرقام
- المدة: 600 ms.
- صحة المرافقة: 2.2 × قوة سفينتك (مقرّبة، 1 على الأقل).
- إطلاق المرافقة: كل 1900 ms، السرعة 4.0، الضرر 30.
- الوقفة قبل الحيلة التالية: مدة الحيلة + 6500 / (1 + 0.15 × (الرتبة − 2)) ms.

## كيف تتعامل معها
- اقضِ على المرافقات أولًا: فهي تمتص طلقاتك.
- المرافقة التي تموت تمنح 100 نقطة، ويعوّضها الزعيم في المرة القادمة التي تعمل فيها الحيلة.

## روابط
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# Мутация: Эскорт (`escort`)

> Приём, который заимствуют вернувшиеся возвышенные боссы: дроны-эскорт, которые блокируют выстрелы и стреляют в ответ.

| Параметр | Значение |
|---|---|
| Ключ | `escort` |
| Макс. число дронов | 2 (3 с ранга 3 и выше) |
| Урон выстрела дрона | 30 |
| Боссы, которые его не берут | Королева Улья, Дредноут, Архитектор |

## Как работает
- Босс пополняет число дронов рядом с собой до максимума. Уже живые дроны учитываются, поэтому сверх максимума их не бывает.
- Дроны кружат вокруг босса, блокируют ваши пули (`block`) и стреляют по вам.
- Приём получают только боссы ранга 2 и выше. На ранге n у босса до min(3, n−1) разных приёмов, которые чередуются с обычными атаками.

## Числа
- Длительность: 600 ms.
- HP дрона: 2.2 × мощность вашего корабля (округляется, минимум 1).
- Огонь дрона: каждые 1900 ms, скорость 4.0, урон 30.
- Пауза до следующего приёма: длительность приёма + 6500 / (1 + 0.15 × (ранг − 2)) ms.

## Как с этим справиться
- Сначала уничтожайте дронов: они поглощают ваши пули.
- Погибший дрон даёт 100 очков, а босс заменяет его при следующем запуске приёма.

## Ссылки
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# Mutation : Escorte (`escort`)

> Une technique qu’empruntent les boss revenus et élevés de rang : des drones d’escorte qui bloquent les tirs et ripostent.

| Élément | Valeur |
|---|---|
| Clé | `escort` |
| Drones max | 2 (3 à partir du rang 3) |
| Dégâts d’un tir de drone | 30 |
| Boss qui ne l’empruntent jamais | Reine de la Ruche, Cuirassé, L’Architecte |

## Fonctionnement
- Le boss complète le nombre de drones à ses côtés jusqu’au maximum. Les drones déjà en vie comptent, donc le maximum n’est jamais dépassé.
- Les drones tournent autour du boss, bloquent vos balles (`block`) et vous tirent dessus.
- Seuls les boss de rang 2 et plus reçoivent cette technique. Au rang n, un boss a jusqu’à min(3, n−1) techniques différentes, utilisées à tour de rôle avec ses attaques normales.

## Chiffres
- Durée : 600 ms.
- PV d’un drone : 2.2 × la puissance de votre vaisseau (arrondi, au moins 1).
- Tir d’un drone : toutes les 1900 ms, vitesse 4.0, dégâts 30.
- Pause avant la technique suivante : durée de la technique + 6500 / (1 + 0.15 × (rang − 2)) ms.

## Comment s’en sortir
- Détruisez d’abord les drones : ils absorbent vos balles.
- Un drone détruit rapporte 100 points, et le boss le remplace à la prochaine exécution de la technique.

## Liens
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# Mutación: Escolta (`escort`)

> Un truco que toman prestado los jefes que regresan con rango superior: drones de escolta que bloquean los disparos y responden al fuego.

| Elemento | Valor |
|---|---|
| Clave | `escort` |
| Máx. de drones | 2 (3 desde el rango 3) |
| Daño del disparo del dron | 30 |
| Jefes que nunca lo toman | Reina de la Colmena, Acorazado, El Arquitecto |

## Cómo funciona
- El jefe completa los drones a su lado hasta el máximo. Los drones que siguen vivos cuentan, así que nunca supera el máximo.
- Los drones orbitan al jefe, bloquean tus balas (`block`) y te disparan.
- Solo los jefes de rango 2 o más reciben este truco. En el rango n un jefe tiene hasta min(3, n−1) trucos distintos, usados por turnos junto a sus ataques normales.

## Números
- Duración: 600 ms.
- HP del dron: 2.2 × el poder de tu nave (redondeado, mínimo 1).
- Disparo del dron: cada 1900 ms, velocidad 4.0, daño 30.
- Pausa hasta el siguiente truco: duración del truco + 6500 / (1 + 0.15 × (rango − 2)) ms.

## Cómo afrontarlo
- Elimina primero los drones: absorben tus balas.
- Un dron destruido da 100 puntos, y el jefe lo repone la próxima vez que se ejecuta el truco.

## Enlaces
[Bosses](Bosses) · [Mut-Storm](Mut-Storm) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)
