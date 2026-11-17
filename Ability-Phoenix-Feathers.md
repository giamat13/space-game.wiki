# נוצות הפניקס

> יכולת הספינה Phoenix: נוצות בוערות שנורות לכיוון העכבר ומתפוצצות על האויב הראשון שהן פוגעות בו.

| פרט | ערך |
|---|---|
| מקש | `B` (ברירת מחדל `KeyB`, ניתן לשינוי בהגדרות) |
| זמן טעינה | 15000 ms |
| מספר נוצות | 3 (5 עם `phoenix_super_feathers`) |
| נזק לנוצה | 5.0 (999 עם `phoenix_power_feathers`) |
| מהירות | 8 |
| רדיוס פיצוץ | 150 px |

## איך זה עובד
- לחיצה על `B` (או על כפתור היכולת על המסך) משגרת נוצות לכיוון המיקום האחרון של העכבר. הנוצות יוצאות אחת אחרי השנייה, בהפרש של 100 ms.
- הזווית בין נוצות סמוכות היא 15 מעלות, והנוצות מתפזרות סביב כיוון הכוונה.
- כשנוצה פוגעת באויב היא מתפוצצת, ופוגעת בכל האויבים שמרכזם ברדיוס 150 px מהפגיעה.
- עם `phoenix_homing_feathers` הנוצות כחולות ומכוונות את עצמן אל האויב הקרוב ביותר (פנייה של עד 0.2 רדיאן לפריים).
- שלושת השדרוגים מסודרים בשרשרת: `phoenix_homing_feathers` דורש את `phoenix_super_feathers`, ו-`phoenix_power_feathers` דורש את `phoenix_homing_feathers`.

## מספרים
- זמן טעינה: 15000 ms.
- שדרוגי הקירור הכלליים (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) חלים גם על היכולת הזו ומחלקים את הקירור ב-2, ב-3 או ב-4. ראו [חנות ושדרוגים](Shop-and-Upgrades).
- `phoenix_super_feathers`: 5 נוצות במקום 3, עולה 12000 מטבעות.
- `phoenix_homing_feathers`: נוצות מכוונות, עולה 20000 מטבעות.
- `phoenix_power_feathers`: נזק 999 לנוצה במקום 5.0, עולה 25000 מטבעות.
- מול בוס, פגיעה רגילה מוגבלת ל-9 נזק לכל היותר, ולכן 999 לא מנצח בוס בפגיעה אחת.

## טיפים
- כוונו את העכבר למקום שבו האויבים מצטופפים: הפיצוץ פוגע בכולם ברדיוס 150 px.
- השדרוג המכוון מתאים כשהאויבים מפוזרים ולא מספיק לכוון ידנית.
- מול בוס הנזק לפגיעה מוגבל, אז היכולת שימושית בעיקר לניקוי אויבים.

## קישורים
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Joker-Chaos](Ability-Joker-Chaos) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# Phoenix Feathers

> The Phoenix ship's ability: burning feathers fired toward the mouse that explode on the first enemy they hit.

| Item | Value |
|---|---|
| Key | `B` (default `KeyB`, can be rebound in settings) |
| Cooldown | 15000 ms |
| Number of feathers | 3 (5 with `phoenix_super_feathers`) |
| Damage per feather | 5.0 (999 with `phoenix_power_feathers`) |
| Speed | 8 |
| Explosion radius | 150 px |

## How it works
- Pressing `B` (or the on-screen ability button) launches feathers toward the last mouse position. The feathers leave one after another, 100 ms apart.
- The angle between neighbouring feathers is 15 degrees, so they fan out around the aim direction.
- When a feather hits an enemy it explodes and damages every enemy whose centre is within 150 px of the hit.
- With `phoenix_homing_feathers` the feathers turn cyan and steer themselves toward the nearest enemy (turning up to 0.2 radians per frame).
- The three upgrades form a chain: `phoenix_homing_feathers` requires `phoenix_super_feathers`, and `phoenix_power_feathers` requires `phoenix_homing_feathers`.

## Numbers
- Cooldown: 15000 ms.
- The general cooldown upgrades (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) apply to this ability too and divide its cooldown by 2, 3 or 4. See [Shop and Upgrades](Shop-and-Upgrades).
- `phoenix_super_feathers`: 5 feathers instead of 3, costs 12000 coins.
- `phoenix_homing_feathers`: homing feathers, costs 20000 coins.
- `phoenix_power_feathers`: damage 999 per feather instead of 5.0, costs 25000 coins.
- Against a boss a normal hit is capped at 9 damage, so 999 does not kill a boss in one hit.

## Tips
- Aim the mouse where enemies are bunched up: the explosion hits all of them within 150 px.
- The homing upgrade helps when enemies are scattered and manual aim is not enough.
- Against a boss the damage per hit is capped, so the ability is mostly useful for clearing enemies.

## Links
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Joker-Chaos](Ability-Joker-Chaos) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# ريش العنقاء

> قدرة سفينة Phoenix: ريش مشتعل يُطلق نحو الفأرة وينفجر عند أول عدو يصيبه.

| البند | القيمة |
|---|---|
| المفتاح | `B` (الافتراضي `KeyB`، يمكن تغييره من الإعدادات) |
| زمن الشحن | 15000 ms |
| عدد الريشات | 3 (و5 مع `phoenix_super_feathers`) |
| الضرر لكل ريشة | 5.0 (و999 مع `phoenix_power_feathers`) |
| السرعة | 8 |
| نصف قطر الانفجار | 150 px |

## كيف تعمل
- الضغط على `B` (أو على زر القدرة على الشاشة) يطلق الريش نحو آخر موضع للفأرة. تنطلق الريشات واحدة بعد الأخرى بفارق 100 ms.
- الزاوية بين الريشات المتجاورة 15 درجة، فتنتشر حول اتجاه التصويب.
- عندما تصيب ريشة عدواً تنفجر وتضرر كل عدو يقع مركزه ضمن 150 px من نقطة الإصابة.
- مع `phoenix_homing_feathers` يصبح الريش سماوي اللون ويوجّه نفسه نحو أقرب عدو (انعطاف حتى 0.2 راديان في الإطار).
- الترقيات الثلاث متسلسلة: `phoenix_homing_feathers` تتطلب `phoenix_super_feathers`، و`phoenix_power_feathers` تتطلب `phoenix_homing_feathers`.

## الأرقام
- زمن الشحن: 15000 ms.
- ترقيات التبريد العامة (`vortex_cooldown_half` ×2، `cooldown_x3` ×3، `cooldown_x4` ×4) تنطبق على هذه القدرة أيضاً وتقسم زمن التبريد على 2 أو 3 أو 4. انظر [المتجر والترقيات](Shop-and-Upgrades).
- `phoenix_super_feathers`: 5 ريشات بدل 3، تكلّف 12000 عملة.
- `phoenix_homing_feathers`: ريش موجَّه، يكلّف 20000 عملة.
- `phoenix_power_feathers`: ضرر 999 لكل ريشة بدل 5.0، يكلّف 25000 عملة.
- ضد الزعيم تُحدَّد الإصابة العادية بـ 9 ضرر كحد أقصى، لذا لا يقتل 999 الزعيم بإصابة واحدة.

## نصائح
- صوّب الفأرة حيث يتجمع الأعداء: الانفجار يصيبهم جميعاً ضمن 150 px.
- الترقية الموجّهة مفيدة حين يكون الأعداء متفرقين ولا يكفي التصويب اليدوي.
- ضد الزعيم الضرر لكل إصابة محدود، فالقدرة مفيدة أساساً لتنظيف الأعداء.

## روابط
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Joker-Chaos](Ability-Joker-Chaos) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# Перья феникса

> Способность корабля Phoenix: горящие перья летят в сторону мыши и взрываются на первом враге.

| Параметр | Значение |
|---|---|
| Клавиша | `B` (по умолчанию `KeyB`, можно изменить в настройках) |
| Перезарядка | 15000 ms |
| Число перьев | 3 (5 с `phoenix_super_feathers`) |
| Урон пера | 5.0 (999 с `phoenix_power_feathers`) |
| Скорость | 8 |
| Радиус взрыва | 150 px |

## Как работает
- Нажатие `B` (или кнопки способности на экране) запускает перья в сторону последней позиции мыши. Перья вылетают одно за другим с интервалом 100 ms.
- Угол между соседними перьями 15 градусов, поэтому они веером расходятся вокруг направления прицела.
- Когда перо попадает во врага, оно взрывается и наносит урон каждому врагу, центр которого в пределах 150 px от места попадания.
- С `phoenix_homing_feathers` перья становятся бирюзовыми и сами наводятся на ближайшего врага (поворот до 0.2 радиана за кадр).
- Три улучшения образуют цепочку: `phoenix_homing_feathers` требует `phoenix_super_feathers`, а `phoenix_power_feathers` требует `phoenix_homing_feathers`.

## Числа
- Перезарядка: 15000 ms.
- Общие улучшения перезарядки (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) действуют и на эту способность и делят перезарядку на 2, 3 или 4. См. [Магазин и улучшения](Shop-and-Upgrades).
- `phoenix_super_feathers`: 5 перьев вместо 3, стоит 12000 монет.
- `phoenix_homing_feathers`: самонаводящиеся перья, стоит 20000 монет.
- `phoenix_power_feathers`: урон 999 на перо вместо 5.0, стоит 25000 монет.
- Против босса обычное попадание ограничено 9 единицами урона, поэтому 999 не убивает босса одним попаданием.

## Советы
- Цельтесь мышью туда, где враги сбились в кучу: взрыв задевает всех в радиусе 150 px.
- Самонаведение полезно, когда враги разбросаны и ручного прицела не хватает.
- Против босса урон за попадание ограничен, поэтому способность полезна в основном для зачистки врагов.

## Ссылки
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Joker-Chaos](Ability-Joker-Chaos) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# Plumes du Phénix

> Capacité du vaisseau Phoenix : des plumes enflammées tirées vers la souris, qui explosent sur le premier ennemi touché.

| Élément | Valeur |
|---|---|
| Touche | `B` (par défaut `KeyB`, modifiable dans les réglages) |
| Temps de recharge | 15000 ms |
| Nombre de plumes | 3 (5 avec `phoenix_super_feathers`) |
| Dégâts par plume | 5.0 (999 avec `phoenix_power_feathers`) |
| Vitesse | 8 |
| Rayon d’explosion | 150 px |

## Fonctionnement
- Appuyer sur `B` (ou sur le bouton de capacité à l’écran) lance des plumes vers la dernière position de la souris. Les plumes partent l’une après l’autre, à 100 ms d’intervalle.
- L’angle entre deux plumes voisines est de 15 degrés : elles s’ouvrent en éventail autour de la direction visée.
- Quand une plume touche un ennemi, elle explose et blesse tous les ennemis dont le centre est à moins de 150 px du point d’impact.
- Avec `phoenix_homing_feathers`, les plumes deviennent cyan et se dirigent seules vers l’ennemi le plus proche (virage jusqu’à 0.2 radian par image).
- Les trois améliorations forment une chaîne : `phoenix_homing_feathers` exige `phoenix_super_feathers`, et `phoenix_power_feathers` exige `phoenix_homing_feathers`.

## Chiffres
- Temps de recharge : 15000 ms.
- Les améliorations de recharge générales (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) s’appliquent aussi à cette capacité et divisent sa recharge par 2, 3 ou 4. Voir [Boutique et améliorations](Shop-and-Upgrades).
- `phoenix_super_feathers` : 5 plumes au lieu de 3, coûte 12000 pièces.
- `phoenix_homing_feathers` : plumes à tête chercheuse, coûte 20000 pièces.
- `phoenix_power_feathers` : 999 de dégâts par plume au lieu de 5.0, coûte 25000 pièces.
- Contre un boss, un tir normal est plafonné à 9 de dégâts : 999 ne tue donc pas un boss en un coup.

## Conseils
- Visez avec la souris là où les ennemis sont regroupés : l’explosion les touche tous dans un rayon de 150 px.
- L’amélioration à tête chercheuse aide quand les ennemis sont dispersés et que la visée manuelle ne suffit pas.
- Contre un boss, les dégâts par tir sont plafonnés : la capacité sert surtout à nettoyer les ennemis.

## Liens
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Joker-Chaos](Ability-Joker-Chaos) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# Plumas del Fénix

> Habilidad de la nave Phoenix: plumas ardientes que se lanzan hacia el ratón y explotan en el primer enemigo que golpean.

| Elemento | Valor |
|---|---|
| Tecla | `B` (por defecto `KeyB`, se puede cambiar en ajustes) |
| Enfriamiento | 15000 ms |
| Número de plumas | 3 (5 con `phoenix_super_feathers`) |
| Daño por pluma | 5.0 (999 con `phoenix_power_feathers`) |
| Velocidad | 8 |
| Radio de explosión | 150 px |

## Cómo funciona
- Pulsar `B` (o el botón de habilidad en pantalla) lanza plumas hacia la última posición del ratón. Las plumas salen una tras otra, con 100 ms de diferencia.
- El ángulo entre plumas vecinas es de 15 grados, así que se abren en abanico alrededor de la dirección de puntería.
- Cuando una pluma golpea a un enemigo, explota y daña a todos los enemigos cuyo centro esté a menos de 150 px del impacto.
- Con `phoenix_homing_feathers` las plumas se vuelven cian y se dirigen solas hacia el enemigo más cercano (giran hasta 0.2 radianes por fotograma).
- Las tres mejoras forman una cadena: `phoenix_homing_feathers` requiere `phoenix_super_feathers`, y `phoenix_power_feathers` requiere `phoenix_homing_feathers`.

## Números
- Enfriamiento: 15000 ms.
- Las mejoras de enfriamiento generales (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) también se aplican a esta habilidad y dividen su enfriamiento entre 2, 3 o 4. Ver [Tienda y mejoras](Shop-and-Upgrades).
- `phoenix_super_feathers`: 5 plumas en vez de 3, cuesta 12000 monedas.
- `phoenix_homing_feathers`: plumas teledirigidas, cuesta 20000 monedas.
- `phoenix_power_feathers`: daño 999 por pluma en vez de 5.0, cuesta 25000 monedas.
- Contra un jefe un golpe normal está limitado a 9 de daño, así que 999 no mata a un jefe de un solo golpe.

## Consejos
- Apunta el ratón donde los enemigos están agrupados: la explosión los alcanza a todos en 150 px.
- La mejora teledirigida ayuda cuando los enemigos están dispersos y la puntería manual no basta.
- Contra un jefe el daño por golpe está limitado, así que la habilidad sirve sobre todo para limpiar enemigos.

## Enlaces
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Joker-Chaos](Ability-Joker-Chaos) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)
