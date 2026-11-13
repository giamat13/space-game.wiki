# תחמושת (Ammo)

כל ירי צורך תחמושת אחת. ב-0 תחמושת אין ירי, עד שהיא חוזרת.

## מלאי מרבי

`maxAmmo = round(10 × fireRate)` של הספינה:

| ספינה | fireRate | מלאי מרבי |
|---|---|---|
| Classic / Interceptor / Tanker | 1.0 | 10 |
| [Phoenix](Ship-Phoenix) | 1.3 | 13 |
| [Vortex](Ship-Vortex) | 1.6 | 16 |
| [Joker](Ship-Joker) | 2.0 | 20 |
| [Baby Dragon](Ship-Dragon) | 2.2 | 22 |

## קצב האש

- זמן בין שני ירי: `180 ms / fireRate` (Classic: 180 ms, Joker: 90 ms).
- ירי לא יוצא אם עוד לא עבר הזמן, או אם אין תחמושת.

## חידוש

- תחמושת אחת מתחדשת כל `400 / fireRate` מילישניות.
- **בבוס**: החידוש מהיר פי 2.
- יכולות של בוסים מסוימים מאטות את החידוש (למשל [Null](Boss-Null)).

## מקורות תחמושת נוספת

- **הריגת יריב**: מקבלים את הערך של הטבלה ב-[Scoring](Scoring), עד המלאי המרבי.
- **ברק (Lightning)**: מילוי מלא ([Mech-Lightning](Mech-Lightning)).

## תחמושת ככוח

- יריב מסוג [Leech](Enemy-Leech) שולח כדורים שמנקזים תחמושת במקום רק נזק.
- יריב [Orbiter](Enemy-Orbiter) ויריבים אחרים שולחים רצפי ירי גדולים: כדאי לנצל את מלאי החידוש.

## קישורים

[Controls](Controls) · [Pickups](Pickups) · [Gameplay-Basics](Gameplay-Basics)

---

# Ammo (Ammo)

Every shot uses one ammo. At 0 ammo there is no firing until it recharges.

## Maximum ammo

`maxAmmo = round(10 × fireRate)` of the ship:

| Ship | fireRate | Max ammo |
|---|---|---|
| Classic / Interceptor / Tanker | 1.0 | 10 |
| [Phoenix](Ship-Phoenix) | 1.3 | 13 |
| [Vortex](Ship-Vortex) | 1.6 | 16 |
| [Joker](Ship-Joker) | 2.0 | 20 |
| [Baby Dragon](Ship-Dragon) | 2.2 | 22 |

## Fire rate

- Time between two shots: `180 ms / fireRate` (Classic: 180 ms, Joker: 90 ms).
- No shot is fired if that time has not passed yet, or if there is no ammo.

## Recharge

- One ammo recharges every `400 / fireRate` milliseconds.
- **Against a boss**: recharge is 2× faster.
- Some boss abilities slow recharge (for example [Null](Boss-Null)).

## Other sources of ammo

- **Killing an enemy**: you get the value from the table in [Scoring](Scoring), up to the maximum.
- **Lightning**: full refill ([Mech-Lightning](Mech-Lightning)).

## Ammo as a weapon

- The [Leech](Enemy-Leech) enemy fires bullets that drain ammo instead of only dealing damage.
- The [Orbiter](Enemy-Orbiter) and other enemies fire large volleys: use your recharge wisely.

## Links

[Controls](Controls) · [Pickups](Pickups) · [Gameplay-Basics](Gameplay-Basics)

---

# الذخيرة (Ammo)

كل طلقة تستهلك ذخيرة واحدة. عند 0 ذخيرة لا يمكن الإطلاق حتى تتجدد.

## الحد الأقصى للمخزون

`maxAmmo = round(10 × fireRate)` للسفينة:

| السفينة | fireRate | الحد الأقصى |
|---|---|---|
| Classic / Interceptor / Tanker | 1.0 | 10 |
| [Phoenix](Ship-Phoenix) | 1.3 | 13 |
| [Vortex](Ship-Vortex) | 1.6 | 16 |
| [Joker](Ship-Joker) | 2.0 | 20 |
| [Baby Dragon](Ship-Dragon) | 2.2 | 22 |

## معدل الإطلاق

- الزمن بين طلقتين: `180 ms / fireRate` (Classic: 180 ms، Joker: 90 ms).
- لا تُطلق الطلقة إذا لم يمضِ هذا الوقت بعد، أو إذا لم تكن هناك ذخيرة.

## التجدد

- تتجدد ذخيرة واحدة كل `400 / fireRate` ميلي ثانية.
- **ضد الزعيم**: التجدد أسرع بمقدار الضعف.
- بعض قدرات الزعماء تبطئ التجدد (مثل [Null](Boss-Null)).

## مصادر ذخيرة إضافية

- **قتل عدو**: تحصل على القيمة من الجدول في [Scoring](Scoring)، حتى الحد الأقصى.
- **البرق (Lightning)**: تعبئة كاملة ([Mech-Lightning](Mech-Lightning)).

## الذخيرة كسلاح

- العدو [Leech](Enemy-Leech) يطلق رصاصات تستنزف الذخيرة بدل أن تسبب ضررًا فقط.
- العدو [Orbiter](Enemy-Orbiter) وأعداء آخرون يطلقون دفعات كبيرة: استثمر مخزون التجدد بحكمة.

## الروابط

[عناصر التحكم](Controls) · [التقاطات](Pickups) · [أساسيات اللعب](Gameplay-Basics)

---

# Патроны (Ammo)

Каждый выстрел тратит один патрон. При 0 патронов стрельба невозможна, пока они не восстановятся.

## Максимальный запас

`maxAmmo = round(10 × fireRate)` корабля:

| Корабль | fireRate | Макс. запас |
|---|---|---|
| Classic / Interceptor / Tanker | 1.0 | 10 |
| [Phoenix](Ship-Phoenix) | 1.3 | 13 |
| [Vortex](Ship-Vortex) | 1.6 | 16 |
| [Joker](Ship-Joker) | 2.0 | 20 |
| [Baby Dragon](Ship-Dragon) | 2.2 | 22 |

## Скорострельность

- Время между двумя выстрелами: `180 ms / fireRate` (Classic: 180 ms, Joker: 90 ms).
- Выстрел не происходит, если это время ещё не прошло, или если патронов нет.

## Восстановление

- Один патрон восстанавливается каждые `400 / fireRate` миллисекунд.
- **Против босса**: восстановление в 2 раза быстрее.
- Некоторые способности боссов замедляют восстановление (например, [Null](Boss-Null)).

## Другие источники патронов

- **Убийство врага**: получаете значение из таблицы в [Scoring](Scoring), до максимума.
- **Молния (Lightning)**: полное пополнение ([Mech-Lightning](Mech-Lightning)).

## Патроны как оружие

- Враг [Leech](Enemy-Leech) стреляет пулями, которые выкачивают патроны, а не только наносят урон.
- [Orbiter](Enemy-Orbiter) и другие враги выпускают большие залпы: используйте восстановление с умом.

## Ссылки

[Управление](Controls) · [Подбираемые предметы](Pickups) · [Основы игры](Gameplay-Basics)

---

# Munitions (Ammo)

Chaque tir consomme une munition. À 0 munition, on ne tire plus tant qu'elle n'est pas rechargée.

## Stock maximal

`maxAmmo = round(10 × fireRate)` du vaisseau :

| Vaisseau | fireRate | Munitions max |
|---|---|---|
| Classic / Interceptor / Tanker | 1.0 | 10 |
| [Phoenix](Ship-Phoenix) | 1.3 | 13 |
| [Vortex](Ship-Vortex) | 1.6 | 16 |
| [Joker](Ship-Joker) | 2.0 | 20 |
| [Baby Dragon](Ship-Dragon) | 2.2 | 22 |

## Cadence de tir

- Temps entre deux tirs : `180 ms / fireRate` (Classic : 180 ms, Joker : 90 ms).
- Aucun tir n'est effectué tant que ce délai n'est pas écoulé, ni s'il n'y a plus de munitions.

## Recharge

- Une munition se recharge toutes les `400 / fireRate` millisecondes.
- **Contre un boss** : la recharge est deux fois plus rapide.
- Certaines capacités de boss ralentissent la recharge (par exemple [Null](Boss-Null)).

## Autres sources de munitions

- **Destruction d'un ennemi** : vous obtenez la valeur du tableau de [Scoring](Scoring), jusqu'au maximum.
- **Éclair (Lightning)** : remplissage complet ([Mech-Lightning](Mech-Lightning)).

## Les munitions comme arme

- L'ennemi [Leech](Enemy-Leech) tire des balles qui drainent les munitions au lieu de seulement infliger des dégâts.
- L'[Orbiter](Enemy-Orbiter) et d'autres ennemis tirent de grandes salves : utilisez bien votre recharge.

## Liens

[Commandes](Controls) · [Bonus](Pickups) · [Bases du jeu](Gameplay-Basics)

---

# Munición (Ammo)

Cada disparo gasta una munición. Con 0 de munición no se puede disparar hasta que se recargue.

## Munición máxima

`maxAmmo = round(10 × fireRate)` de la nave:

| Nave | fireRate | Munición máx. |
|---|---|---|
| Classic / Interceptor / Tanker | 1.0 | 10 |
| [Phoenix](Ship-Phoenix) | 1.3 | 13 |
| [Vortex](Ship-Vortex) | 1.6 | 16 |
| [Joker](Ship-Joker) | 2.0 | 20 |
| [Baby Dragon](Ship-Dragon) | 2.2 | 22 |

## Cadencia de disparo

- Tiempo entre dos disparos: `180 ms / fireRate` (Classic: 180 ms, Joker: 90 ms).
- No se dispara si aún no ha pasado ese tiempo, ni si no hay munición.

## Recarga

- Una munición se recarga cada `400 / fireRate` milisegundos.
- **Contra un jefe**: la recarga es 2 veces más rápida.
- Algunas habilidades de jefes ralentizan la recarga (por ejemplo, [Null](Boss-Null)).

## Otras fuentes de munición

- **Destruir un enemigo**: obtienes el valor de la tabla de [Scoring](Scoring), hasta el máximo.
- **Rayo (Lightning)**: recarga completa ([Mech-Lightning](Mech-Lightning)).

## La munición como arma

- El enemigo [Leech](Enemy-Leech) dispara balas que drenan munición en lugar de solo hacer daño.
- El [Orbiter](Enemy-Orbiter) y otros enemigos disparan grandes ráfagas: aprovecha bien tu recarga.

## Enlaces

[Controles](Controls) · [Objetos](Pickups) · [Fundamentos](Gameplay-Basics)
