# כאוס הג'וקר

> יכולת הספינה Joker: מחוץ לבוס היא הופכת את האויבים לכאוטיים שיורים זה בזה, ובקרב בוס היא מזמנת ארבעה משרתים שיורים בבוס.

| פרט | ערך |
|---|---|
| מקש | `B` (ברירת מחדל `KeyB`, ניתן לשינוי בהגדרות) |
| זמן טעינה | 30000 ms |
| משך האפקט | 10000 ms |
| נזק לבוס בהפעלה | 4% מה-HP המרבי |
| משרתים בקרב בוס | 4, יורים כל 520 ms |
| ניקוד על המרת אויב | 75% |

## איך זה עובד
- בכל הפעלה הבוס (אם יש) מקבל מיד 4% מה-HP המרבי שלו.
- מחוץ לקרב בוס: במשך 10 שניות כל האויבים על המסך הופכים לכאוטיים (מסגרת תכלת). על כל אחד מקבלים מיד 75% מניקוד ההשמדה שלו. גם אויבים שמופיעים בזמן האפקט נולדים כאוטיים.
- אויבים כאוטיים יורים באויבים הרגילים, והכדורים שלהם ותגובת ההתנגשות שלהם לא פוגעים בספינה.
- בקרב בוס: מופיעים 4 משרתי ליצן ליד הספינה (בהיסט -80, -40, 40, 80). הם עוקבים אחריה ויורים בבוס במשך 10 שניות, כל אחד פעם ב-520 ms, בנזק של `bulletDamage * 0.7` לפחות 1.
- השדרוג `joker_kill_coins`: על כל 10 השמדות (בכל שיטה) מקבלים 100 מטבעות.

## מספרים
- זמן טעינה: 30000 ms.
- משך כאוס: 10 שניות בסיס. שדרוג **משך** (לשונית הג׳וקר, 3 רמות) מוסיף 5 שניות לכל רמה: 15, 20, 25 שניות. ראו [חנות ושדרוגים](Shop-and-Upgrades).
- שדרוג הקירור (לשונית **כללי**, ×2 / ×3 / ×4) חל גם על היכולת הזו ומחלק את הקירור ב-2, ב-3 או ב-4. ראו [חנות ושדרוגים](Shop-and-Upgrades).
- הקירור מתחיל רק כשהאפקט נגמר, לכן אי אפשר לשרשר אותו.
- משך אפקט וגם משך המשרתים: 10000 ms.
- נזק לבוס: 0.04 מה-HP המרבי, ובנוסף ירי המשרתים.
- `joker_kill_coins` עולה 50000 מטבעות.

## טיפים
- הפעילו את היכולת כשיש הרבה אויבים על המסך, כדי שההמרה תיתן הרבה נקודות.
- בקרב בוס הפעילו אותה מוקדם: המשרתים נעלמים אחרי 10 שניות, ואז צריך לחכות לטעינה.

## קישורים
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# Joker Chaos

> The Joker ship's ability: outside a boss it turns enemies chaotic so they shoot each other, and in a boss fight it summons four servants that shoot the boss.

| Item | Value |
|---|---|
| Key | `B` (default `KeyB`, can be rebound in settings) |
| Cooldown | 30000 ms |
| Effect duration | 10000 ms |
| Damage to a boss on use | 4% of max HP |
| Servants in a boss fight | 4, firing every 520 ms |
| Score for converting an enemy | 75% |

## How it works
- Every use immediately deals 4% of max HP to the boss (if there is one).
- Outside a boss fight: for 10 seconds every enemy on screen becomes chaotic (cyan border). For each one you instantly get 75% of its kill score. Enemies that appear during the effect are also born chaotic.
- Chaotic enemies shoot at the normal enemies, and their bullets and collisions do not hurt your ship.
- In a boss fight: 4 jester servants appear beside the ship (offsets -80, -40, 40, 80). They follow it and shoot the boss for 10 seconds, each once every 520 ms, with damage `bulletDamage * 0.7`, at least 1.
- The `joker_kill_coins` upgrade: every 10 kills (by any method) give 100 coins.

## Numbers
- Cooldown: 30000 ms.
- Chaos duration: 10 s base. The Duration upgrade (Joker tab, 3 levels) adds 5 s per level: 15, 20, 25 s. See [Shop and Upgrades](Shop-and-Upgrades).
- The Cooldown upgrade (General tab, ×2 / ×3 / ×4) applies to this ability too and divides its cooldown by 2, 3 or 4. See [Shop and Upgrades](Shop-and-Upgrades).
- The cooldown starts only when the effect ends, so it cannot be chained.
- Effect duration and servant duration: 10000 ms.
- Boss damage: 0.04 of max HP, plus the servants' shots.
- `joker_kill_coins` costs 50000 coins.

## Tips
- Use it when there are many enemies on screen, so the conversion gives a lot of points.
- In a boss fight use it early: the servants disappear after 10 seconds and then you wait for the cooldown.

## Links
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# فوضى الجوكر

> قدرة سفينة Joker: خارج معركة الزعيم تحوّل الأعداء إلى فوضويين يطلقون النار على بعضهم، وفي معركة الزعيم تستدعي أربعة خدم يطلقون النار على الزعيم.

| البند | القيمة |
|---|---|
| المفتاح | `B` (الافتراضي `KeyB`، يمكن تغييره من الإعدادات) |
| زمن الشحن | 30000 ms |
| مدة التأثير | 10000 ms |
| الضرر على الزعيم عند الاستخدام | 4% من الصحة القصوى |
| الخدم في معركة الزعيم | 4، يطلقون كل 520 ms |
| النقاط عند تحويل عدو | 75% |

## كيف تعمل
- كل استخدام يوقع فوراً 4% من الصحة القصوى على الزعيم (إن وُجد).
- خارج معركة الزعيم: لمدة 10 ثوانٍ يصبح كل عدو على الشاشة فوضوياً (إطار سماوي). عن كل واحد تحصل فوراً على 75% من نقاط تدميره. والأعداء الذين يظهرون أثناء التأثير يولدون فوضويين أيضاً.
- الأعداء الفوضويون يطلقون النار على الأعداء العاديين، ولا تؤذي رصاصاتهم ولا اصطداماتهم سفينتك.
- في معركة الزعيم: يظهر 4 خدم مهرجين بجانب السفينة (بإزاحات -80 و-40 و40 و80). يتبعونها ويطلقون النار على الزعيم 10 ثوانٍ، كلٌّ منهم مرة كل 520 ms، بضرر `bulletDamage * 0.7` وبحد أدنى 1.
- ترقية `joker_kill_coins`: كل 10 عمليات قتل (بأي وسيلة) تمنحك 100 عملة.

## الأرقام
- زمن الشحن: 30000 ms.
- مدة الفوضى: 10 ثوانٍ أساساً. ترقية المدة (تبويب Joker، 3 مستويات) تضيف 5 ثوانٍ لكل مستوى: 15 و20 و25 ثانية. انظر [المتجر والترقيات](Shop-and-Upgrades).
- ترقية التبريد (تبويب «عام»، ×2 / ×3 / ×4) تنطبق على هذه القدرة أيضاً وتقسم زمن التبريد على 2 أو 3 أو 4. انظر [المتجر والترقيات](Shop-and-Upgrades).
- يبدأ التبريد فقط بعد انتهاء التأثير، لذلك لا يمكن تسلسل القدرة.
- مدة التأثير ومدة الخدم: 10000 ms.
- الضرر على الزعيم: 0.04 من الصحة القصوى، إضافةً إلى طلقات الخدم.
- `joker_kill_coins` تكلّف 50000 عملة.

## نصائح
- استخدمها حين يكون على الشاشة أعداء كثيرون، فيمنحك التحويل نقاطاً كثيرة.
- في معركة الزعيم استخدمها مبكراً: يختفي الخدم بعد 10 ثوانٍ ثم عليك انتظار الشحن.

## روابط
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# Хаос Джокера

> Способность корабля Joker: вне боя с боссом делает врагов хаотичными, и они стреляют друг в друга, а в бою с боссом призывает четырёх слуг, которые стреляют в босса.

| Параметр | Значение |
|---|---|
| Клавиша | `B` (по умолчанию `KeyB`, можно изменить в настройках) |
| Перезарядка | 30000 ms |
| Длительность эффекта | 10000 ms |
| Урон боссу при использовании | 4% от максимального HP |
| Слуги в бою с боссом | 4, стреляют каждые 520 ms |
| Очки за превращение врага | 75% |

## Как работает
- Каждое использование сразу наносит боссу (если он есть) 4% максимального HP.
- Вне боя с боссом: 10 секунд все враги на экране становятся хаотичными (бирюзовая рамка). За каждого сразу начисляется 75% очков за его уничтожение. Враги, появившиеся во время эффекта, тоже рождаются хаотичными.
- Хаотичные враги стреляют в обычных врагов, а их пули и столкновения не вредят вашему кораблю.
- В бою с боссом: рядом с кораблём появляются 4 слуги-шута (смещения -80, -40, 40, 80). Они следуют за кораблём и 10 секунд стреляют в босса, каждый раз в 520 ms, с уроном `bulletDamage * 0.7`, не менее 1.
- Улучшение `joker_kill_coins`: за каждые 10 убийств (любым способом) начисляется 100 монет.

## Числа
- Перезарядка: 30000 ms.
- Длительность хаоса: базово 10 с. Улучшение длительности (вкладка Joker, 3 уровня) добавляет 5 с за уровень: 15, 20, 25 с. См. [Магазин и улучшения](Shop-and-Upgrades).
- Улучшение перезарядки (вкладка «Общее», ×2 / ×3 / ×4) действует и на эту способность и делит перезарядку на 2, 3 или 4. См. [Магазин и улучшения](Shop-and-Upgrades).
- Перезарядка начинается только после окончания эффекта, поэтому способность нельзя применять подряд.
- Длительность эффекта и слуг: 10000 ms.
- Урон боссу: 0.04 от максимального HP плюс выстрелы слуг.
- `joker_kill_coins` стоит 50000 монет.

## Советы
- Используйте способность, когда на экране много врагов: превращение даст много очков.
- В бою с боссом применяйте её раньше: слуги исчезают через 10 секунд, и приходится ждать перезарядку.

## Ссылки
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# Chaos du Joker

> Capacité du vaisseau Joker : hors combat de boss, elle rend les ennemis chaotiques et ils se tirent dessus ; en combat de boss, elle invoque quatre serviteurs qui tirent sur le boss.

| Élément | Valeur |
|---|---|
| Touche | `B` (par défaut `KeyB`, modifiable dans les réglages) |
| Temps de recharge | 30000 ms |
| Durée de l’effet | 10000 ms |
| Dégâts au boss à l’activation | 4 % des PV max |
| Serviteurs en combat de boss | 4, tirent toutes les 520 ms |
| Score pour la conversion d’un ennemi | 75 % |

## Fonctionnement
- Chaque utilisation inflige aussitôt 4 % des PV max au boss (s’il y en a un).
- Hors combat de boss : pendant 10 secondes, tous les ennemis à l’écran deviennent chaotiques (bordure cyan). Pour chacun, vous gagnez aussitôt 75 % de son score de destruction. Les ennemis qui apparaissent pendant l’effet naissent aussi chaotiques.
- Les ennemis chaotiques tirent sur les ennemis normaux, et leurs tirs et leurs collisions ne blessent pas votre vaisseau.
- En combat de boss : 4 serviteurs bouffons apparaissent à côté du vaisseau (décalages -80, -40, 40, 80). Ils le suivent et tirent sur le boss pendant 10 secondes, chacun toutes les 520 ms, avec des dégâts de `bulletDamage * 0.7`, au minimum 1.
- L’amélioration `joker_kill_coins` : toutes les 10 victimes (par n’importe quel moyen) rapportent 100 pièces.

## Chiffres
- Temps de recharge : 30000 ms.
- Durée du chaos : 10 s de base. L'amélioration de durée (onglet Joker, 3 niveaux) ajoute 5 s par niveau : 15, 20, 25 s. Voir [Boutique et améliorations](Shop-and-Upgrades).
- L'amélioration de recharge (onglet « Général », ×2 / ×3 / ×4) s'applique aussi à cette capacité et divise sa recharge par 2, 3 ou 4. Voir [Boutique et améliorations](Shop-and-Upgrades).
- La recharge ne commence qu'à la fin de l'effet, donc on ne peut pas l'enchaîner.
- Durée de l’effet et des serviteurs : 10000 ms.
- Dégâts au boss : 0.04 des PV max, plus les tirs des serviteurs.
- `joker_kill_coins` coûte 50000 pièces.

## Conseils
- Utilisez-la quand il y a beaucoup d’ennemis à l’écran : la conversion rapporte alors beaucoup de points.
- En combat de boss, utilisez-la tôt : les serviteurs disparaissent après 10 secondes, puis il faut attendre la recharge.

## Liens
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)

---

# Caos del Joker

> Habilidad de la nave Joker: fuera de un jefe vuelve caóticos a los enemigos para que se disparen entre sí, y en un combate de jefe invoca cuatro sirvientes que disparan al jefe.

| Elemento | Valor |
|---|---|
| Tecla | `B` (por defecto `KeyB`, se puede cambiar en ajustes) |
| Enfriamiento | 30000 ms |
| Duración del efecto | 10000 ms |
| Daño al jefe al usarla | 4 % del HP máximo |
| Sirvientes en combate de jefe | 4, disparan cada 520 ms |
| Puntos por convertir a un enemigo | 75 % |

## Cómo funciona
- Cada uso inflige al instante 4 % del HP máximo al jefe (si hay uno).
- Fuera de un combate de jefe: durante 10 segundos todos los enemigos en pantalla se vuelven caóticos (borde cian). Por cada uno recibes al instante el 75 % de su puntuación de destrucción. Los enemigos que aparecen durante el efecto también nacen caóticos.
- Los enemigos caóticos disparan a los enemigos normales, y sus balas y colisiones no dañan tu nave.
- En un combate de jefe: aparecen 4 sirvientes bufones junto a la nave (desplazamientos -80, -40, 40, 80). La siguen y disparan al jefe durante 10 segundos, cada uno una vez cada 520 ms, con daño `bulletDamage * 0.7`, mínimo 1.
- La mejora `joker_kill_coins`: cada 10 bajas (por cualquier método) dan 100 monedas.

## Números
- Enfriamiento: 30000 ms.
- Duración del caos: 10 s base. La mejora de duración (pestaña Joker, 3 niveles) añade 5 s por nivel: 15, 20 y 25 s. Ver [Tienda y mejoras](Shop-and-Upgrades).
- La mejora de enfriamiento (pestaña «General», ×2 / ×3 / ×4) también se aplica a esta habilidad y divide su enfriamiento entre 2, 3 o 4. Ver [Tienda y mejoras](Shop-and-Upgrades).
- El enfriamiento empieza solo cuando termina el efecto, así que no se puede encadenar.
- Duración del efecto y de los sirvientes: 10000 ms.
- Daño al jefe: 0.04 del HP máximo, más los disparos de los sirvientes.
- `joker_kill_coins` cuesta 50000 monedas.

## Consejos
- Úsala cuando haya muchos enemigos en pantalla: la conversión da muchos puntos.
- En un combate de jefe úsala pronto: los sirvientes desaparecen tras 10 segundos y luego hay que esperar el enfriamiento.

## Enlaces
[Bosses](Bosses) · [Ability-Vortex-Laser](Ability-Vortex-Laser) · [Ability-Phoenix-Feathers](Ability-Phoenix-Feathers) · [Ability-Dragon-Inferno](Ability-Dragon-Inferno)
