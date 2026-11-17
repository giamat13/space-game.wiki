# ג'וקר

![ג'וקר](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/ship-joker.png)

> חללית אש עם פי 3 נזק, 600 חיים ויכולת כאוס שהופכת את האויבים.

| פרט | ערך |
|---|---|
| קצב ירי | ×2.0 |
| מהירות כדור | ×1.6 |
| נזק כדור | ×3.0 |
| HP מקסימלי | 600 |
| צבע | `#ff4500` |
| פתיחה | ניצחון על הליצן בשלב 10 |

## איך פותחים
- מביסים בפעם הראשונה את [הליצן](Boss-Joker), שמופיע בשלב 10. הספינה ניתנת כפרס (`unlockBoss: joker`).

## יכולת
- כאוס ג'וקר: מחוץ לבוס, מצב כאוס של 10 שניות שבו כל האויבים הופכים לכאוטיים (75% נקודות בהמרה).
- בבוס: 4% מה-HP המקסימלי, ואז 4 משרתי ליצן ל-10 שניות. כל ירייה שלהם גורמת max(1, נזק כדור × 0.7) כל 520 ms.
- קירור: 30000 ms. השדרוג `joker_kill_coins` עולה 50000 מטבעות.
- משך כאוס: 10 שניות בסיס. שדרוג **משך** (לשונית הג׳וקר, 3 רמות) מוסיף 5 שניות לכל רמה: 15, 20, 25 שניות. ראו [חנות ושדרוגים](Shop-and-Upgrades).
- שדרוג הקירור (לשונית **כללי**, ×2 / ×3 / ×4) חל גם על היכולת הזו ומחלק את הקירור ב-2, ב-3 או ב-4. ראו [חנות ושדרוגים](Shop-and-Upgrades).
- הקירור מתחיל רק כשהאפקט נגמר, לכן אי אפשר לשרשר אותו.

## כדור
- כדור בצורת קלף משחק שמסתובב, בצבעי זהב וורוד.

## הערות
- מול בוס, ה-HP שלו גדל לפי עוצמת החללית (נזק × קצב ירי): לג'וקר 6.
- פירוט מלא: [כאוס ג'וקר](Ability-Joker-Chaos)

## קישורים
[כאוס ג'וקר](Ability-Joker-Chaos) · [חנות ושדרוגים](Shop-and-Upgrades)

---

# Joker

![Joker](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/ship-joker.png)

> A fire ship with triple damage, 600 HP and a chaos ability that turns the enemies.

| Item | Value |
|---|---|
| Fire rate | ×2.0 |
| Bullet speed | ×1.6 |
| Bullet damage | ×3.0 |
| Max HP | 600 |
| Colour | `#ff4500` |
| Unlock | defeat the Jester at level 10 |

## How to unlock
- Defeat the [Jester](Boss-Joker) boss, who appears at level 10, for the first time. The ship is given as a reward (`unlockBoss: joker`).

## Ability
- Joker Chaos: outside a boss, a 10-second chaos mode where every enemy turns chaotic (75% points on conversion).
- On a boss: 4% of max HP, then 4 jester servants for 10 seconds. Each of their shots deals max(1, bullet damage × 0.7) every 520 ms.
- Cooldown: 30000 ms. The upgrade `joker_kill_coins` costs 50000 coins.
- Chaos duration: 10 s base. The Duration upgrade (Joker tab, 3 levels) adds 5 s per level: 15, 20, 25 s. See [Shop and Upgrades](Shop-and-Upgrades).
- The Cooldown upgrade (General tab, ×2 / ×3 / ×4) applies to this ability too and divides its cooldown by 2, 3 or 4. See [Shop and Upgrades](Shop-and-Upgrades).
- The cooldown starts only when the effect ends, so it cannot be chained.

## Shot
- A spinning playing-card shot in gold and magenta.

## Notes
- Against a boss, its HP scales with the ship's power (damage × fire rate): 6 for Joker.
- Full details: [Joker Chaos](Ability-Joker-Chaos)

## Links
[Joker Chaos](Ability-Joker-Chaos) · [Shop and Upgrades](Shop-and-Upgrades)

---

# الجوكر (Joker)

![الجوكر (Joker)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/ship-joker.png)

> سفينة نارية بضرر ثلاثي و600 صحة وقدرة فوضى تحوّل الأعداء.

| البند | القيمة |
|---|---|
| معدل الإطلاق | ×2.0 |
| سرعة الرصاصة | ×1.6 |
| ضرر الرصاصة | ×3.0 |
| أقصى صحة | 600 |
| اللون | `#ff4500` |
| الفتح | هزيمة المهرج في المرحلة 10 |

## كيف تفتحها
- هزيمة زعيم [المهرج](Boss-Joker) الذي يظهر عند المرحلة 10 لأول مرة. تُمنح السفينة كجائزة (`unlockBoss: joker`).

## القدرة
- فوضى الجوكر: خارج الزعيم، وضع فوضى لمدة 10 ثوانٍ يصبح فيه كل الأعداء فوضويين (75% من النقاط عند التحويل).
- على الزعيم: 4% من أقصى صحته، ثم 4 خدم مهرجين لمدة 10 ثوانٍ. كل طلقة منهم تسبب max(1، ضرر الرصاصة × 0.7) كل 520 ms.
- التبريد: 30000 ms. ترقية `joker_kill_coins` تكلف 50000 عملة.
- مدة الفوضى: 10 ثوانٍ أساساً. ترقية المدة (تبويب Joker، 3 مستويات) تضيف 5 ثوانٍ لكل مستوى: 15 و20 و25 ثانية. انظر [المتجر والترقيات](Shop-and-Upgrades).
- ترقية التبريد (تبويب «عام»، ×2 / ×3 / ×4) تنطبق على هذه القدرة أيضاً وتقسم زمن التبريد على 2 أو 3 أو 4. انظر [المتجر والترقيات](Shop-and-Upgrades).
- يبدأ التبريد فقط بعد انتهاء التأثير، لذلك لا يمكن تسلسل القدرة.

## الرصاصة
- رصاصة على شكل ورقة لعب تدور، بألوان ذهبية ووردية.

## ملاحظات
- أمام الزعيم، تزداد صحته بحسب قوة السفينة (الضرر × معدل الإطلاق): 6 للجوكر.
- التفاصيل الكاملة: [فوضى الجوكر](Ability-Joker-Chaos)

## روابط
[فوضى الجوكر](Ability-Joker-Chaos) · [المتجر والترقيات](Shop-and-Upgrades)

---

# Джокер

![Джокер](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/ship-joker.png)

> Огненный корабль с тройным уроном, 600 HP и способностью хаоса, обращающей врагов.

| Параметр | Значение |
|---|---|
| Скорострельность | ×2.0 |
| Скорость пули | ×1.6 |
| Урон пули | ×3.0 |
| Макс. HP | 600 |
| Цвет | `#ff4500` |
| Открытие | победа над Шутом на уровне 10 |

## Как открыть
- Впервые победить босса [Шут](Boss-Joker), который появляется на уровне 10. Корабль выдаётся наградой (`unlockBoss: joker`).

## Способность
- Хаос Джокера: вне босса, 10 секунд режима хаоса, когда все враги становятся хаотичными (75% очков при превращении).
- По боссу: 4% от макс. HP, затем 4 слуги-шута на 10 секунд. Каждый их выстрел наносит max(1, урон пули × 0.7) раз в 520 ms.
- Перезарядка: 30000 ms. Улучшение `joker_kill_coins` стоит 50000 монет.
- Длительность хаоса: базово 10 с. Улучшение длительности (вкладка Joker, 3 уровня) добавляет 5 с за уровень: 15, 20, 25 с. См. [Магазин и улучшения](Shop-and-Upgrades).
- Улучшение перезарядки (вкладка «Общее», ×2 / ×3 / ×4) действует и на эту способность и делит перезарядку на 2, 3 или 4. См. [Магазин и улучшения](Shop-and-Upgrades).
- Перезарядка начинается только после окончания эффекта, поэтому способность нельзя применять подряд.

## Выстрел
- Пуля в виде вращающейся игральной карты, золотой и пурпурной.

## Заметки
- Против босса его HP растёт с мощью корабля (урон × скорострельность): у Джокера 6.
- Подробности: [Хаос Джокера](Ability-Joker-Chaos)

## Ссылки
[Хаос Джокера](Ability-Joker-Chaos) · [Магазин и улучшения](Shop-and-Upgrades)

---

# Joker

![Joker](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/ship-joker.png)

> Un vaisseau de feu à dégâts triples, 600 PV et une capacité de chaos qui retourne les ennemis.

| Élément | Valeur |
|---|---|
| Cadence de tir | ×2.0 |
| Vitesse du projectile | ×1.6 |
| Dégâts du projectile | ×3.0 |
| PV max | 600 |
| Couleur | `#ff4500` |
| Déblocage | vaincre le Bouffon au niveau 10 |

## Comment le débloquer
- Vaincre pour la première fois le boss [Le Bouffon](Boss-Joker), qui apparaît au niveau 10. Le vaisseau est donné en récompense (`unlockBoss: joker`).

## Capacité
- Chaos du Joker : hors boss, un mode chaos de 10 secondes où tous les ennemis deviennent chaotiques (75 % des points à la conversion).
- Sur un boss : 4 % de ses PV max, puis 4 serviteurs bouffons pendant 10 secondes. Chacun de leurs tirs inflige max(1, dégâts du projectile × 0.7) toutes les 520 ms.
- Recharge : 30000 ms. L'amélioration `joker_kill_coins` coûte 50000 pièces.
- Durée du chaos : 10 s de base. L'amélioration de durée (onglet Joker, 3 niveaux) ajoute 5 s par niveau : 15, 20, 25 s. Voir [Boutique et améliorations](Shop-and-Upgrades).
- L'amélioration de recharge (onglet « Général », ×2 / ×3 / ×4) s'applique aussi à cette capacité et divise sa recharge par 2, 3 ou 4. Voir [Boutique et améliorations](Shop-and-Upgrades).
- La recharge ne commence qu'à la fin de l'effet, donc on ne peut pas l'enchaîner.

## Tir
- Projectile en forme de carte à jouer qui tourne, or et magenta.

## Remarques
- Face à un boss, ses PV augmentent avec la puissance du vaisseau (dégâts × cadence) : 6 pour le Joker.
- Détails complets : [Chaos du Joker](Ability-Joker-Chaos)

## Liens
[Chaos du Joker](Ability-Joker-Chaos) · [Boutique et améliorations](Shop-and-Upgrades)

---

# Comodín (Joker)

![Comodín (Joker)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/ship-joker.png)

> Una nave de fuego con daño triple, 600 de vida y una habilidad de caos que vuelve a los enemigos.

| Elemento | Valor |
|---|---|
| Cadencia de disparo | ×2.0 |
| Velocidad de la bala | ×1.6 |
| Daño de la bala | ×3.0 |
| Vida máx. | 600 |
| Color | `#ff4500` |
| Desbloqueo | vencer al Bufón en el nivel 10 |

## Cómo desbloquearla
- Derrotar por primera vez al jefe [El Bufón](Boss-Joker), que aparece en el nivel 10. La nave se entrega como recompensa (`unlockBoss: joker`).

## Habilidad
- Caos del Comodín: fuera de un jefe, un modo caos de 10 segundos en el que todos los enemigos se vuelven caóticos (75 % de los puntos al convertirse).
- En un jefe: 4 % de su vida máx., luego 4 sirvientes bufones durante 10 segundos. Cada disparo suyo causa max(1, daño de la bala × 0.7) cada 520 ms.
- Enfriamiento: 30000 ms. La mejora `joker_kill_coins` cuesta 50000 monedas.
- Duración del caos: 10 s base. La mejora de duración (pestaña Joker, 3 niveles) añade 5 s por nivel: 15, 20 y 25 s. Ver [Tienda y mejoras](Shop-and-Upgrades).
- La mejora de enfriamiento (pestaña «General», ×2 / ×3 / ×4) también se aplica a esta habilidad y divide su enfriamiento entre 2, 3 o 4. Ver [Tienda y mejoras](Shop-and-Upgrades).
- El enfriamiento empieza solo cuando termina el efecto, así que no se puede encadenar.

## Disparo
- Bala en forma de carta de juego que gira, en dorado y magenta.

## Notas
- Contra un jefe, su vida escala con el poder de la nave (daño × cadencia): 6 para el Comodín.
- Detalles completos: [Caos del Comodín](Ability-Joker-Chaos)

## Enlaces
[Caos del Comodín](Ability-Joker-Chaos) · [Tienda y mejoras](Shop-and-Upgrades)
