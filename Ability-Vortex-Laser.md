# לייזר המערבולת

> יכולת הספינה Vortex: קרן בצורת חרוט קדימה שמשמידה כל מה שבתוכה ופוגעת בבוס.

| פרט | ערך |
|---|---|
| מקש | `B` (ברירת מחדל `KeyB`, ניתן לשינוי בהגדרות) |
| זמן טעינה | 30000 ms |
| זמן טעינה עם שדרוג `vortex_cooldown_half` | 15000 ms |
| חצי רוחב החרוט ליד הספינה | 42 px |
| התרחבות החרוט | 0.22 px לכל px של גובה |
| נזק לבוס | 6% מה-HP המרבי |

## איך זה עובד
- לחיצה על `B` (או על כפתור היכולת על המסך) יורה חרוט ישר קדימה מהספינה. החרוט נראה על המסך 380 ms.
- כל אויב ואסטרואיד שמרכזו בתוך החרוט מושמד מיד. על אויבים מקבלים את הניקוד הרגיל שלהם.
- כדורי אויב בתוך החרוט נמחקים (כדורים שכבר הוחזרו ברקושט לא נמחקים).
- בבוס: אם החרוט נוגע בגוף הבוס, הוא מקבל 6% מה-HP המרבי שלו, אף פעם לא את כל הפס.
- היכולת זמינה שוב אחרי זמן הטעינה. הכפתור מראה את הטעינה.

## מספרים
- חצי רוחב בגובה הספינה: 42 px. בכל px של גובה מעל הספינה החרוט מתרחב ב-0.22 px לכל צד.
- שדרוג `vortex_cooldown_half` עולה 20000 מטבעות ומקצר את זמן הטעינה מ-30000 ms ל-15000 ms.
- שדרוגי הקירור הכלליים (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) חלים גם על היכולת הזו ומחלקים את הקירור ב-2, ב-3 או ב-4. ראו [חנות ושדרוגים](Shop-and-Upgrades).
- נזק לבוס: 0.06 מה-HP המרבי.

## טיפים
- החרוט הולך ישר למעלה, אז מקמו את הספינה מתחת לקבוצת האויבים לפני הלחיצה.
- היכולת מנקה גם כדורי אויב, ולכן היא מגינה עליכם כשהמסך מלא כדורים.
- מול בוס צריך שהחרוט יגע בגופו, אז יישרו את הספינה אליו.

## קישורים
[Bosses](Bosses) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Joker-Chaos](Ability-Joker-Chaos) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# Vortex Laser

> The Vortex ship's ability: a forward cone that destroys everything inside it and hits the boss.

| Item | Value |
|---|---|
| Key | `B` (default `KeyB`, can be rebound in settings) |
| Cooldown | 30000 ms |
| Cooldown with the `vortex_cooldown_half` upgrade | 15000 ms |
| Cone half-width at the ship | 42 px |
| Cone widening | 0.22 px per px of height |
| Damage to a boss | 6% of max HP |

## How it works
- Pressing `B` (or the on-screen ability button) fires a cone straight ahead from the ship. The cone stays visible for 380 ms.
- Every enemy and asteroid whose centre is inside the cone is destroyed at once. Enemies give their normal score.
- Enemy bullets inside the cone are deleted (bullets that were already ricocheted are not).
- Against a boss: if the cone touches the boss body, it loses 6% of its max HP, never the whole bar.
- The ability is ready again after the cooldown. The button shows the recharge.

## Numbers
- Half-width at the ship: 42 px. For every px of height above the ship the cone grows 0.22 px on each side.
- The `vortex_cooldown_half` upgrade costs 20000 coins and cuts the cooldown from 30000 ms to 15000 ms.
- The general cooldown upgrades (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) apply to this ability too and divide its cooldown by 2, 3 or 4. See [Shop and Upgrades](Shop-and-Upgrades).
- Boss damage: 0.06 of max HP.

## Tips
- The cone goes straight up, so place the ship under the group of enemies before pressing.
- It also clears enemy bullets, so it works as a defence when the screen is full of shots.
- Against a boss the cone has to touch its body, so line the ship up with it.

## Links
[Bosses](Bosses) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Joker-Chaos](Ability-Joker-Chaos) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# ليزر الدوامة

> قدرة سفينة Vortex: مخروط أمامي يدمّر كل ما بداخله ويصيب الزعيم.

| البند | القيمة |
|---|---|
| المفتاح | `B` (الافتراضي `KeyB`، يمكن تغييره من الإعدادات) |
| زمن الشحن | 30000 ms |
| زمن الشحن مع ترقية `vortex_cooldown_half` | 15000 ms |
| نصف عرض المخروط عند السفينة | 42 px |
| اتساع المخروط | 0.22 px لكل px من الارتفاع |
| الضرر على الزعيم | 6% من الصحة القصوى |

## كيف تعمل
- الضغط على `B` (أو على زر القدرة على الشاشة) يطلق مخروطاً مباشرة أمام السفينة. يبقى المخروط ظاهراً 380 ms.
- كل عدو وكويكب يقع مركزه داخل المخروط يُدمَّر فوراً. الأعداء يمنحون نقاطهم المعتادة.
- رصاصات الأعداء داخل المخروط تُحذف (الرصاصات التي ارتدّت سابقاً لا تُحذف).
- ضد الزعيم: إذا لمس المخروط جسمه يخسر 6% من صحته القصوى، ولا يخسر الشريط كله أبداً.
- تعود القدرة بعد زمن الشحن. الزر يعرض مستوى الشحن.

## الأرقام
- نصف العرض عند السفينة: 42 px. مع كل px ارتفاع فوق السفينة يتسع المخروط 0.22 px من كل جانب.
- ترقية `vortex_cooldown_half` تكلّف 20000 عملة وتقلّل زمن الشحن من 30000 ms إلى 15000 ms.
- ترقيات التبريد العامة (`vortex_cooldown_half` ×2، `cooldown_x3` ×3، `cooldown_x4` ×4) تنطبق على هذه القدرة أيضاً وتقسم زمن التبريد على 2 أو 3 أو 4. انظر [المتجر والترقيات](Shop-and-Upgrades).
- الضرر على الزعيم: 0.06 من الصحة القصوى.

## نصائح
- المخروط يتجه إلى الأعلى مباشرة، فضع السفينة تحت مجموعة الأعداء قبل الضغط.
- تزيل القدرة أيضاً رصاصات الأعداء، فهي دفاع جيد حين تمتلئ الشاشة بالطلقات.
- ضد الزعيم يجب أن يلمس المخروط جسمه، فحاذِ السفينة معه.

## روابط
[Bosses](Bosses) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Joker-Chaos](Ability-Joker-Chaos) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# Лазер-вихрь

> Способность корабля Vortex: конус вперёд, который уничтожает всё внутри и бьёт по боссу.

| Параметр | Значение |
|---|---|
| Клавиша | `B` (по умолчанию `KeyB`, можно изменить в настройках) |
| Перезарядка | 30000 ms |
| Перезарядка с улучшением `vortex_cooldown_half` | 15000 ms |
| Полуширина конуса у корабля | 42 px |
| Расширение конуса | 0.22 px на каждый px высоты |
| Урон боссу | 6% от максимального HP |

## Как работает
- Нажатие `B` (или кнопки способности на экране) запускает конус прямо перед кораблём. Конус виден 380 ms.
- Каждый враг и астероид, центр которого внутри конуса, мгновенно уничтожается. За врагов начисляются обычные очки.
- Пули врагов внутри конуса удаляются (уже отражённые пули не удаляются).
- Против босса: если конус касается тела босса, тот теряет 6% максимального HP, но никогда не всю шкалу.
- После перезарядки способность снова готова. Кнопка показывает прогресс.

## Числа
- Полуширина у корабля: 42 px. На каждый px высоты над кораблём конус расширяется на 0.22 px с каждой стороны.
- Улучшение `vortex_cooldown_half` стоит 20000 монет и сокращает перезарядку с 30000 ms до 15000 ms.
- Общие улучшения перезарядки (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) действуют и на эту способность и делят перезарядку на 2, 3 или 4. См. [Магазин и улучшения](Shop-and-Upgrades).
- Урон боссу: 0.06 от максимального HP.

## Советы
- Конус идёт строго вверх, поэтому встаньте под группу врагов перед нажатием.
- Он также очищает пули врагов, так что помогает, когда экран полон выстрелов.
- Против босса конус должен коснуться его тела, поэтому выровняйтесь по нему.

## Ссылки
[Bosses](Bosses) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Joker-Chaos](Ability-Joker-Chaos) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# Laser Vortex

> Capacité du vaisseau Vortex : un cône vers l’avant qui détruit tout ce qu’il contient et touche le boss.

| Élément | Valeur |
|---|---|
| Touche | `B` (par défaut `KeyB`, modifiable dans les réglages) |
| Temps de recharge | 30000 ms |
| Recharge avec l’amélioration `vortex_cooldown_half` | 15000 ms |
| Demi-largeur du cône au niveau du vaisseau | 42 px |
| Élargissement du cône | 0.22 px par px de hauteur |
| Dégâts au boss | 6 % des PV max |

## Fonctionnement
- Appuyer sur `B` (ou sur le bouton de capacité à l’écran) lance un cône droit devant le vaisseau. Le cône reste visible 380 ms.
- Chaque ennemi et astéroïde dont le centre est dans le cône est détruit aussitôt. Les ennemis rapportent leur score normal.
- Les tirs ennemis dans le cône sont supprimés (les tirs déjà renvoyés par ricochet ne le sont pas).
- Contre un boss : si le cône touche son corps, il perd 6 % de ses PV max, jamais toute la barre.
- La capacité est de nouveau prête après la recharge. Le bouton affiche la progression.

## Chiffres
- Demi-largeur au niveau du vaisseau : 42 px. Pour chaque px de hauteur au-dessus du vaisseau, le cône s’élargit de 0.22 px de chaque côté.
- L’amélioration `vortex_cooldown_half` coûte 20000 pièces et réduit la recharge de 30000 ms à 15000 ms.
- Les améliorations de recharge générales (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) s’appliquent aussi à cette capacité et divisent sa recharge par 2, 3 ou 4. Voir [Boutique et améliorations](Shop-and-Upgrades).
- Dégâts au boss : 0.06 des PV max.

## Conseils
- Le cône part droit vers le haut : placez le vaisseau sous le groupe d’ennemis avant d’appuyer.
- Il efface aussi les tirs ennemis, ce qui sert de défense quand l’écran est plein de projectiles.
- Contre un boss, le cône doit toucher son corps : alignez-vous avec lui.

## Liens
[Bosses](Bosses) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Joker-Chaos](Ability-Joker-Chaos) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# Láser Vórtice

> Habilidad de la nave Vortex: un cono hacia delante que destruye todo lo que hay dentro y golpea al jefe.

| Elemento | Valor |
|---|---|
| Tecla | `B` (por defecto `KeyB`, se puede cambiar en ajustes) |
| Enfriamiento | 30000 ms |
| Enfriamiento con la mejora `vortex_cooldown_half` | 15000 ms |
| Semianchura del cono en la nave | 42 px |
| Ensanchamiento del cono | 0.22 px por px de altura |
| Daño al jefe | 6 % del HP máximo |

## Cómo funciona
- Pulsar `B` (o el botón de habilidad en pantalla) lanza un cono recto delante de la nave. El cono se ve 380 ms.
- Cada enemigo y asteroide cuyo centro esté dentro del cono se destruye al instante. Los enemigos dan su puntuación normal.
- Las balas enemigas dentro del cono se eliminan (las que ya rebotaron no).
- Contra un jefe: si el cono toca su cuerpo, pierde el 6 % de su HP máximo, nunca toda la barra.
- La habilidad vuelve a estar lista tras el enfriamiento. El botón muestra la recarga.

## Números
- Semianchura en la nave: 42 px. Por cada px de altura sobre la nave el cono se ensancha 0.22 px a cada lado.
- La mejora `vortex_cooldown_half` cuesta 20000 monedas y reduce el enfriamiento de 30000 ms a 15000 ms.
- Las mejoras de enfriamiento generales (`vortex_cooldown_half` ×2, `cooldown_x3` ×3, `cooldown_x4` ×4) también se aplican a esta habilidad y dividen su enfriamiento entre 2, 3 o 4. Ver [Tienda y mejoras](Shop-and-Upgrades).
- Daño al jefe: 0.06 del HP máximo.

## Consejos
- El cono va recto hacia arriba, así que sitúa la nave bajo el grupo de enemigos antes de pulsar.
- También limpia las balas enemigas, por lo que sirve de defensa cuando la pantalla está llena de disparos.
- Contra un jefe el cono debe tocar su cuerpo, así que alinéate con él.

## Enlaces
[Bosses](Bosses) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Joker-Chaos](Ability-Joker-Chaos) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)
