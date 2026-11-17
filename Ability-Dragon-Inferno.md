# תופת הדרקון

> יכולת הספינה Dragon: פיצוץ של 32 להבות לכל הכיוונים וחסינות מנזק במשך 10 שניות, כשכדורי אויב שפוגעים בספינה חוזרים אליהם.

| פרט | ערך |
|---|---|
| מקש | `B` (ברירת מחדל `KeyB`, ניתן לשינוי בהגדרות) |
| זמן טעינה | 25000 ms |
| חסינות | 10000 ms |
| להבות | 32 |
| מהירות להבה | 18 (±3) |
| נזק להבה | 15 |
| נזק לבוס בהפעלה | 5% מה-HP המרבי |

## איך זה עובד
- בהפעלה הספינה הופכת לחסינה ל-10 שניות: `damagePlayer` מתעלם מכל נזק בזמן הזה.
- 32 להבות נורות מהספינה במעגל שלם, במרווחי זווית שווים. לכל להבה מהירות אקראית סביב 18 (בין 15 ל-21) ונזק 15.
- אם הבוס קיים, הוא מקבל מיד 5% מה-HP המרבי שלו.
- בזמן החסינות, כדור אויב שפוגע בספינה לא פוגע בה אלא מוחזר למעלה (רקושט) עם נזק 40.
- עם `dragon_homing_ricochet` הכדורים המוחזרים מכוונים את עצמם אל האויב הקרוב ביותר (פנייה של עד 0.25 רדיאן לפריים).

## מספרים
- זמן טעינה: 25000 ms. חסינות: 10000 ms.
- משך החסינות: 10 שניות בסיס. שדרוגי `dragon_duration_1..3` (15,000 / 30,000 / 50,000 מטבעות) מוסיפים 5 שניות לכל רמה: 15, 20, 25 שניות.
- שדרוגי הקירור הכלליים (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) חלים גם על היכולת הזו ומחלקים את הקירור ב-2, ב-3 או ב-4. ראו [חנות ושדרוגים](Shop-and-Upgrades).
- 32 להבות, מהירות 18 ±3, נזק 15 לכל אחת.
- נזק לבוס בהפעלה: 0.05 מה-HP המרבי.
- נזק של כדור מוחזר: 40.
- `dragon_homing_ricochet` עולה 25000 מטבעות.

## טיפים
- בזמן החסינות אפשר להיכנס לתוך ירי אויבים בלי נזק, והכדורים שנפגעים בספינה חוזרים אליהם.
- שדרוג הכיוון האוטומטי מקל על פגיעה באויבים בכדורים המוחזרים.
- החסינות נגמרת אחרי 10 שניות, אבל זמן הטעינה הוא 25000 ms, אז תכננו מתי להפעיל.

## קישורים
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Joker-Chaos](Ability-Joker-Chaos)

---

# Dragon Inferno

> The Dragon ship's ability: a burst of 32 flames in every direction and 10 seconds of invincibility, while enemy bullets that hit the ship are sent back at them.

| Item | Value |
|---|---|
| Key | `B` (default `KeyB`, can be rebound in settings) |
| Cooldown | 25000 ms |
| Invincibility | 10000 ms |
| Flames | 32 |
| Flame speed | 18 (±3) |
| Damage per flame | 15 |
| Damage to a boss on use | 5% of max HP |

## How it works
- On use the ship becomes invincible for 10 seconds: `damagePlayer` ignores all damage during that time.
- 32 flames are fired from the ship in a full circle at equal angles. Each flame has a random speed around 18 (between 15 and 21) and deals 15 damage.
- If a boss exists, it immediately takes 5% of its max HP.
- While invincible, an enemy bullet that hits the ship does not hurt it but is sent back upward (ricochet) with 40 damage.
- With `dragon_homing_ricochet` the returned bullets steer themselves toward the nearest enemy (turning up to 0.25 radians per frame).

## Numbers
- Cooldown: 25000 ms. Invincibility: 10000 ms.
- Invincibility duration: 10 s base. Upgrades `dragon_duration_1..3` (15,000 / 30,000 / 50,000 coins) add 5 s per level: 15, 20, 25 s.
- The general cooldown upgrades (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) apply to this ability too and divide its cooldown by 2, 3 or 4. See [Shop and Upgrades](Shop-and-Upgrades).
- 32 flames, speed 18 ±3, 15 damage each.
- Boss damage on use: 0.05 of max HP.
- Damage of a returned bullet: 40.
- `dragon_homing_ricochet` costs 25000 coins.

## Tips
- While invincible you can move into enemy fire without damage, and the bullets that hit the ship fly back at them.
- The homing upgrade makes the returned bullets hit enemies more easily.
- The invincibility ends after 10 seconds but the cooldown is 25000 ms, so plan when to use it.

## Links
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Joker-Chaos](Ability-Joker-Chaos)

---

# جحيم التنين

> قدرة سفينة Dragon: انفجار من 32 لهباً في كل الاتجاهات وحصانة من الضرر لمدة 10 ثوانٍ، وتُرَدّ رصاصات الأعداء التي تصيب السفينة إليهم.

| البند | القيمة |
|---|---|
| المفتاح | `B` (الافتراضي `KeyB`، يمكن تغييره من الإعدادات) |
| زمن الشحن | 25000 ms |
| الحصانة | 10000 ms |
| اللهب | 32 |
| سرعة اللهب | 18 (±3) |
| ضرر كل لهب | 15 |
| الضرر على الزعيم عند الاستخدام | 5% من الصحة القصوى |

## كيف تعمل
- عند الاستخدام تصبح السفينة محصّنة 10 ثوانٍ: `damagePlayer` يتجاهل كل ضرر خلال هذه المدة.
- تُطلق 32 لهباً من السفينة في دائرة كاملة بزوايا متساوية. لكل لهب سرعة عشوائية حول 18 (بين 15 و21) وضرره 15.
- إن وُجد زعيم فإنه يخسر فوراً 5% من صحته القصوى.
- أثناء الحصانة، رصاصة عدو تصيب السفينة لا تؤذيها بل تُرَدّ إلى الأعلى (ارتداد) بضرر 40.
- مع `dragon_homing_ricochet` توجّه الرصاصات المرتدة نفسها نحو أقرب عدو (انعطاف حتى 0.25 راديان في الإطار).

## الأرقام
- زمن الشحن: 25000 ms. الحصانة: 10000 ms.
- مدة الحصانة: 10 ثوانٍ أساساً. ترقيات `dragon_duration_1..3` (15,000 / 30,000 / 50,000 عملة) تضيف 5 ثوانٍ لكل مستوى: 15 و20 و25 ثانية.
- ترقيات التبريد العامة (`vortex_cooldown_half` ×2، `cooldown_x3` ×3، `cooldown_x4` ×4) تنطبق على هذه القدرة أيضاً وتقسم زمن التبريد على 2 أو 3 أو 4. انظر [المتجر والترقيات](Shop-and-Upgrades).
- 32 لهباً، السرعة 18 ±3، ضرر 15 لكل لهب.
- الضرر على الزعيم عند الاستخدام: 0.05 من الصحة القصوى.
- ضرر الرصاصة المرتدة: 40.
- `dragon_homing_ricochet` تكلّف 25000 عملة.

## نصائح
- أثناء الحصانة يمكنك دخول نيران الأعداء دون ضرر، وترتد الرصاصات التي تصيب السفينة نحوهم.
- ترقية التوجيه تسهّل إصابة الأعداء بالرصاصات المرتدة.
- تنتهي الحصانة بعد 10 ثوانٍ لكن زمن الشحن 25000 ms، فخطّط لوقت الاستخدام.

## روابط
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Joker-Chaos](Ability-Joker-Chaos)

---

# Адское пламя дракона

> Способность корабля Dragon: взрыв из 32 огней во все стороны и 10 секунд неуязвимости, при этом пули врагов, попавшие в корабль, возвращаются к ним.

| Параметр | Значение |
|---|---|
| Клавиша | `B` (по умолчанию `KeyB`, можно изменить в настройках) |
| Перезарядка | 25000 ms |
| Неуязвимость | 10000 ms |
| Огней | 32 |
| Скорость огня | 18 (±3) |
| Урон огня | 15 |
| Урон боссу при использовании | 5% от максимального HP |

## Как работает
- При использовании корабль становится неуязвимым на 10 секунд: `damagePlayer` игнорирует любой урон в это время.
- 32 огня вылетают из корабля полным кругом с равными углами. У каждого случайная скорость около 18 (от 15 до 21) и урон 15.
- Если есть босс, он сразу теряет 5% максимального HP.
- Во время неуязвимости вражеская пуля, попавшая в корабль, не наносит вреда, а отражается вверх (рикошет) с уроном 40.
- С `dragon_homing_ricochet` отражённые пули сами наводятся на ближайшего врага (поворот до 0.25 радиана за кадр).

## Числа
- Перезарядка: 25000 ms. Неуязвимость: 10000 ms.
- Длительность неуязвимости: базово 10 с. Улучшения `dragon_duration_1..3` (15 000 / 30 000 / 50 000 монет) добавляют 5 с за уровень: 15, 20, 25 с.
- Общие улучшения перезарядки (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) действуют и на эту способность и делят перезарядку на 2, 3 или 4. См. [Магазин и улучшения](Shop-and-Upgrades).
- 32 огня, скорость 18 ±3, урон 15 у каждого.
- Урон боссу при использовании: 0.05 от максимального HP.
- Урон отражённой пули: 40.
- `dragon_homing_ricochet` стоит 25000 монет.

## Советы
- Пока вы неуязвимы, можно входить под вражеский огонь без урона, а пули, попавшие в корабль, летят обратно во врагов.
- Улучшение с наведением помогает отражённым пулям попадать во врагов.
- Неуязвимость кончается через 10 секунд, а перезарядка длится 25000 ms, поэтому планируйте момент использования.

## Ссылки
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Joker-Chaos](Ability-Joker-Chaos)

---

# Inferno du Dragon

> Capacité du vaisseau Dragon : une explosion de 32 flammes dans toutes les directions et 10 secondes d’invincibilité, pendant lesquelles les tirs ennemis qui touchent le vaisseau leur sont renvoyés.

| Élément | Valeur |
|---|---|
| Touche | `B` (par défaut `KeyB`, modifiable dans les réglages) |
| Temps de recharge | 25000 ms |
| Invincibilité | 10000 ms |
| Flammes | 32 |
| Vitesse des flammes | 18 (±3) |
| Dégâts par flamme | 15 |
| Dégâts au boss à l’activation | 5 % des PV max |

## Fonctionnement
- À l’activation, le vaisseau devient invincible pendant 10 secondes : `damagePlayer` ignore tous les dégâts pendant ce temps.
- 32 flammes partent du vaisseau en cercle complet, à angles égaux. Chaque flamme a une vitesse aléatoire autour de 18 (entre 15 et 21) et inflige 15 de dégâts.
- S’il y a un boss, il perd aussitôt 5 % de ses PV max.
- Pendant l’invincibilité, un tir ennemi qui touche le vaisseau ne le blesse pas : il est renvoyé vers le haut (ricochet) avec 40 de dégâts.
- Avec `dragon_homing_ricochet`, les tirs renvoyés se dirigent seuls vers l’ennemi le plus proche (virage jusqu’à 0.25 radian par image).

## Chiffres
- Temps de recharge : 25000 ms. Invincibilité : 10000 ms.
- Durée de l’invincibilité : 10 s de base. Les améliorations `dragon_duration_1..3` (15 000 / 30 000 / 50 000 pièces) ajoutent 5 s par niveau : 15, 20, 25 s.
- Les améliorations de recharge générales (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) s’appliquent aussi à cette capacité et divisent sa recharge par 2, 3 ou 4. Voir [Boutique et améliorations](Shop-and-Upgrades).
- 32 flammes, vitesse 18 ±3, 15 de dégâts chacune.
- Dégâts au boss à l’activation : 0.05 des PV max.
- Dégâts d’un tir renvoyé : 40.
- `dragon_homing_ricochet` coûte 25000 pièces.

## Conseils
- Invincible, vous pouvez entrer dans le feu ennemi sans dégâts, et les tirs qui touchent le vaisseau repartent vers eux.
- L’amélioration à tête chercheuse aide les tirs renvoyés à atteindre les ennemis.
- L’invincibilité s’arrête après 10 secondes mais la recharge dure 25000 ms : planifiez le moment de l’utiliser.

## Liens
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Joker-Chaos](Ability-Joker-Chaos)

---

# Infierno del Dragón

> Habilidad de la nave Dragon: una explosión de 32 llamas en todas direcciones y 10 segundos de invencibilidad, mientras las balas enemigas que golpean la nave se les devuelven.

| Elemento | Valor |
|---|---|
| Tecla | `B` (por defecto `KeyB`, se puede cambiar en ajustes) |
| Enfriamiento | 25000 ms |
| Invencibilidad | 10000 ms |
| Llamas | 32 |
| Velocidad de las llamas | 18 (±3) |
| Daño por llama | 15 |
| Daño al jefe al usarla | 5 % del HP máximo |

## Cómo funciona
- Al usarla la nave se vuelve invencible 10 segundos: `damagePlayer` ignora todo el daño durante ese tiempo.
- 32 llamas salen de la nave en círculo completo, a ángulos iguales. Cada llama tiene una velocidad aleatoria cercana a 18 (entre 15 y 21) e inflige 15 de daño.
- Si hay un jefe, pierde al instante el 5 % de su HP máximo.
- Durante la invencibilidad, una bala enemiga que golpea la nave no la daña: se devuelve hacia arriba (rebote) con 40 de daño.
- Con `dragon_homing_ricochet` las balas devueltas se dirigen solas al enemigo más cercano (giran hasta 0.25 radianes por fotograma).

## Números
- Enfriamiento: 25000 ms. Invencibilidad: 10000 ms.
- Duración de la invencibilidad: 10 s base. Las mejoras `dragon_duration_1..3` (15,000 / 30,000 / 50,000 monedas) añaden 5 s por nivel: 15, 20 y 25 s.
- Las mejoras de enfriamiento generales (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) también se aplican a esta habilidad y dividen su enfriamiento entre 2, 3 o 4. Ver [Tienda y mejoras](Shop-and-Upgrades).
- 32 llamas, velocidad 18 ±3, 15 de daño cada una.
- Daño al jefe al usarla: 0.05 del HP máximo.
- Daño de una bala devuelta: 40.
- `dragon_homing_ricochet` cuesta 25000 monedas.

## Consejos
- Con la invencibilidad puedes entrar en el fuego enemigo sin daño, y las balas que golpean la nave vuelven hacia ellos.
- La mejora teledirigida ayuda a que las balas devueltas alcancen a los enemigos.
- La invencibilidad acaba tras 10 segundos pero el enfriamiento es de 25000 ms, así que planifica cuándo usarla.

## Enlaces
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Joker-Chaos](Ability-Joker-Chaos)
