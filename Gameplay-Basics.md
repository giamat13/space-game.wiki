# יסודות המשחק (Gameplay Basics)

המטרה: לשרוד כמה שיותר זמן, לצבור ניקוד, לעלות שלבים ולהביס בוסים. המשחק פועל בלולאה אחת (`update()` ב-`js/main.js`) בקצב **60 צעדי לוגיקה בשנייה**, לא תלוי בקצב הרענון של המסך.

## מה כל פריים עושה

1. עליית שלב, ספאון, טעינת תחמושת, קירור יכולות.
2. תזוזת הספינה ותזוזת כל הישויות.
3. בדיקות התנגשות: כדורים מול יריבים, אסטרואידים, בורגרים, ו-HP.

## חיים (HP)

- ערך התחלתי: **200** לכל ספינה, בתוספת בונוסים:
  - ספינה עם `maxHP` משלה (Vortex: 400, Joker: 600, Dragon: 800).
  - שדרוגי HP בחנות: +50 לכל רמה, עד 10 רמות ([Shop-and-Upgrades](Shop-and-Upgrades)).
  - "שריון" שנצבר מהבוסים: +25 לכל בוס רגיל, +60 לכל בוס מיילסטון, עד 1500 בסך הכול ([Mech-Boss-Plating](Mech-Boss-Plating)).
- במעבר שלב ה-HP מתמלא במלואו ([Level-Up](Level-Up)).
- ב-0 HP המשחק נגמר. ריצת דיבוג אינה נשמרת בלוחות התוצאות (ראו [Developer-Debug](Developer-Debug)).

## נזק

כל נזק מוכפל ב-`dangerForLevel(level)`, ולכן הנזק גדל בשלבים גבוהים ([Damage-and-Difficulty](Damage-and-Difficulty)).

מקורות נזק:
- כדור אויב: 9 לאויבים הקלאסיים עד שלב 20, ו-15 מהשלב ה-21 ואילך. לאויבים החדשים ברירת מחדל 18. Elite ×1.4, וכדורים מיוחדים: Sniper 34, Mine 42.
- התנגשות באויב: 18 בשלבים עד 20, ו-30 מעבר לכך (והאויב נעלם).
- התנגשות באסטרואיד: 40 (והאסטרואיד נעלם). ראו [Mech-Asteroids](Mech-Asteroids).
- מתקפות בוסים: הנזק תלוי בכל בוס ובכל התקפה (ראו [Bosses](Bosses)).

## ספינה

הספינה נבחרת לפני המשחק, ורוב הספינות נפתחות בהתקדמות ([Ship-Classic](Ship-Classic) עד [Baby Dragon](Ship-Dragon)). לכל ספינה: קצב אש, מהירות כדור, נזק כדור, HP ויכולת מיוחדת.

## ניקוד ומטבעות

ראו [Scoring](Scoring) ו-[Shop-and-Upgrades](Shop-and-Upgrades).

## קישורים

[Controls](Controls) · [Level-Up](Level-Up) · [Ammo](Ammo) · [Pickups](Pickups) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Gameplay Basics

The goal: survive as long as possible, collect points, level up and defeat bosses. The game runs in one loop (`update()` in `js/main.js`) at **60 logic steps per second**, independent of the screen refresh rate.

## What each frame does

1. Level-up, spawning, ammo recharge, ability cooldowns.
2. Movement of the ship and of all entities.
3. Collision checks: bullets against enemies, asteroids and burgers, and HP.

## Health (HP)

- Starting value: **200** for every ship, plus bonuses:
  - A ship with its own `maxHP` (Vortex: 400, Joker: 600, Dragon: 800).
  - HP upgrades in the shop: +50 per level, up to 10 levels ([Shop-and-Upgrades](Shop-and-Upgrades)).
  - "Armor" earned from bosses: +25 per regular boss, +60 per milestone boss, up to 1500 in total ([Mech-Boss-Plating](Mech-Boss-Plating)).
- On a level-up the HP is fully refilled ([Level-Up](Level-Up)).
- At 0 HP the game ends. A debug run is never saved to the leaderboards (see [Developer-Debug](Developer-Debug)).

## Damage

Every damage amount is multiplied by `dangerForLevel(level)`, so damage grows at higher levels ([Damage-and-Difficulty](Damage-and-Difficulty)).

Sources of damage:
- Enemy bullet: 9 for the classic enemies up to level 20, and 15 from level 21 on. Newer enemies default to 18. Elite ×1.4, and special bullets: Sniper 34, Mine 42.
- Collision with an enemy: 18 up to level 20, and 30 beyond that (the enemy disappears).
- Collision with an asteroid: 40 (the asteroid disappears). See [Mech-Asteroids](Mech-Asteroids).
- Boss attacks: the damage depends on each boss and attack (see [Bosses](Bosses)).

## Ship

The ship is chosen before the game, and most ships unlock as you progress ([Ship-Classic](Ship-Classic) to [Baby Dragon](Ship-Dragon)). Each ship has a fire rate, bullet speed, bullet damage, HP and a special ability.

## Score and coins

See [Scoring](Scoring) and [Shop-and-Upgrades](Shop-and-Upgrades).

## Links

[Controls](Controls) · [Level-Up](Level-Up) · [Ammo](Ammo) · [Pickups](Pickups) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# أساسيات اللعب (Gameplay Basics)

الهدف: البقاء أطول مدة ممكنة، وجمع النقاط، ورفع المستوى، وهزيمة الزعماء. تعمل اللعبة في حلقة واحدة (`update()` في `js/main.js`) بمعدل **60 خطوة منطقية في الثانية**، بغض النظر عن معدل تحديث الشاشة.

## ما تفعله كل إطار

1. رفع المستوى، والظهور، وتجدد الذخيرة، وتبريد القدرات.
2. حركة السفينة وحركة كل الكيانات.
3. فحوص التصادم: الرصاصات ضد الأعداء والكويكبات والبرغر، وفحص الصحة (HP).

## الصحة (HP)

- القيمة الابتدائية: **200** لكل سفينة، مع إضافة المكافآت:
  - سفينة لها `maxHP` خاص بها (Vortex: 400، Joker: 600، Dragon: 800).
  - ترقيات الصحة في المتجر: +50 لكل مستوى، حتى 10 مستويات ([Shop-and-Upgrades](Shop-and-Upgrades)).
  - "الدرع" المكتسب من الزعماء: +25 لكل زعيم عادي، و+60 لكل زعيم مرحلي، حتى 1500 في المجموع ([Mech-Boss-Plating](Mech-Boss-Plating)).
- عند رفع المستوى تُملأ الصحة بالكامل ([Level-Up](Level-Up)).
- عند 0 صحة تنتهي اللعبة. جولة التصحيح لا تُحفظ في لوحات المتصدرين (انظر [Developer-Debug](Developer-Debug)).

## الضرر

كل قيمة ضرر تُضرب في `dangerForLevel(level)`، لذلك يزداد الضرر في المراحل العالية ([Damage-and-Difficulty](Damage-and-Difficulty)).

مصادر الضرر:
- رصاصة عدو: 9 للأعداء الكلاسيكيين حتى المرحلة 20، و15 من المرحلة 21 فصاعدًا. الأعداء الأحدث الافتراضي 18. Elite ×1.4، ورصاصات خاصة: Sniper 34، Mine 42.
- الاصطدام بعدو: 18 حتى المرحلة 20، و30 بعد ذلك (ويختفي العدو).
- الاصطدام بكويكب: 40 (ويختفي الكويكب). انظر [Mech-Asteroids](Mech-Asteroids).
- هجمات الزعماء: يعتمد الضرر على كل زعيم وكل هجوم (انظر [Bosses](Bosses)).

## السفينة

تُختار السفينة قبل اللعب، وتُفتح معظم السفن مع التقدم ([Ship-Classic](Ship-Classic) حتى [Baby Dragon](Ship-Dragon)). لكل سفينة: معدل إطلاق، وسرعة رصاصة، وضرر رصاصة، وصحة، وقدرة خاصة.

## النقاط والعملات

انظر [Scoring](Scoring) و[Shop-and-Upgrades](Shop-and-Upgrades).

## الروابط

[عناصر التحكم](Controls) · [Level-Up](Level-Up) · [الذخيرة](Ammo) · [التقاطات](Pickups) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Основы игры (Gameplay Basics)

Цель: продержаться как можно дольше, набрать очки, повышать уровень и побеждать боссов. Игра работает в одном цикле (`update()` в `js/main.js`) с частотой **60 логических шагов в секунду**, независимо от частоты обновления экрана.

## Что делает каждый кадр

1. Повышение уровня, появление врагов, восстановление патронов, перезарядка способностей.
2. Движение корабля и всех объектов.
3. Проверка столкновений: пули против врагов, астероидов и бургеров, а также HP.

## Здоровье (HP)

- Стартовое значение: **200** для каждого корабля, плюс бонусы:
  - Корабль со своим `maxHP` (Vortex: 400, Joker: 600, Dragon: 800).
  - Улучшения HP в магазине: +50 за уровень, до 10 уровней ([Shop-and-Upgrades](Shop-and-Upgrades)).
  - «Броня», полученная от боссов: +25 за обычного босса, +60 за босса-веху, до 1500 всего ([Mech-Boss-Plating](Mech-Boss-Plating)).
- При повышении уровня HP полностью восстанавливается ([Level-Up](Level-Up)).
- При 0 HP игра заканчивается. Отладочный запуск не сохраняется в таблицах лидеров (см. [Developer-Debug](Developer-Debug)).

## Урон

Каждое значение урона умножается на `dangerForLevel(level)`, поэтому урон растёт на высоких уровнях ([Damage-and-Difficulty](Damage-and-Difficulty)).

Источники урона:
- Пуля врага: 9 у классических врагов до уровня 20, 15 с уровня 21. У новых врагов по умолчанию 18. Elite ×1.4, особые пули: Sniper 34, Mine 42.
- Столкновение с врагом: 18 до уровня 20, и 30 дальше (враг исчезает).
- Столкновение с астероидом: 40 (астероид исчезает). См. [Mech-Asteroids](Mech-Asteroids).
- Атаки боссов: урон зависит от каждого босса и каждой атаки (см. [Bosses](Bosses)).

## Корабль

Корабль выбирается перед игрой, большинство кораблей открываются по мере прогресса ([Ship-Classic](Ship-Classic) — [Baby Dragon](Ship-Dragon)). У каждого корабля есть скорострельность, скорость пули, урон пули, HP и особая способность.

## Очки и монеты

См. [Scoring](Scoring) и [Shop-and-Upgrades](Shop-and-Upgrades).

## Ссылки

[Управление](Controls) · [Level-Up](Level-Up) · [Патроны](Ammo) · [Подбираемые предметы](Pickups) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Bases du jeu (Gameplay Basics)

Objectif : survivre le plus longtemps possible, accumuler des points, passer des niveaux et vaincre les boss. Le jeu fonctionne sur une seule boucle (`update()` dans `js/main.js`) à **60 étapes logiques par seconde**, indépendamment de la fréquence de rafraîchissement de l'écran.

## Ce que fait chaque image

1. Passage de niveau, apparitions, recharge des munitions, temps de recharge des capacités.
2. Déplacement du vaisseau et de toutes les entités.
3. Tests de collision : balles contre ennemis, astéroïdes et burgers, et PV.

## Points de vie (HP)

- Valeur de départ : **200** pour chaque vaisseau, plus des bonus :
  - Un vaisseau avec son propre `maxHP` (Vortex : 400, Joker : 600, Dragon : 800).
  - Améliorations de PV dans la boutique : +50 par niveau, jusqu'à 10 niveaux ([Shop-and-Upgrades](Shop-and-Upgrades)).
  - « Blindage » gagné sur les boss : +25 par boss normal, +60 par boss-jalon, jusqu'à 1500 au total ([Mech-Boss-Plating](Mech-Boss-Plating)).
- Au passage de niveau, les PV sont entièrement restaurés ([Level-Up](Level-Up)).
- À 0 PV, la partie se termine. Une partie de débogage n'est jamais enregistrée dans les classements (voir [Developer-Debug](Developer-Debug)).

## Dégâts

Chaque montant de dégâts est multiplié par `dangerForLevel(level)`, donc les dégâts augmentent aux niveaux élevés ([Damage-and-Difficulty](Damage-and-Difficulty)).

Sources de dégâts :
- Balle ennemie : 9 pour les ennemis classiques jusqu'au niveau 20, 15 à partir du niveau 21. Les nouveaux ennemis : 18 par défaut. Elite ×1.4, balles spéciales : Sniper 34, Mine 42.
- Collision avec un ennemi : 18 jusqu'au niveau 20, puis 30 (l'ennemi disparaît).
- Collision avec un astéroïde : 40 (l'astéroïde disparaît). Voir [Mech-Asteroids](Mech-Asteroids).
- Attaques de boss : les dégâts dépendent de chaque boss et de chaque attaque (voir [Bosses](Bosses)).

## Vaisseau

Le vaisseau est choisi avant la partie, et la plupart des vaisseaux se débloquent avec la progression ([Ship-Classic](Ship-Classic) à [Baby Dragon](Ship-Dragon)). Chaque vaisseau a une cadence de tir, une vitesse de balle, des dégâts de balle, des PV et une capacité spéciale.

## Score et pièces

Voir [Scoring](Scoring) et [Shop-and-Upgrades](Shop-and-Upgrades).

## Liens

[Commandes](Controls) · [Level-Up](Level-Up) · [Munitions](Ammo) · [Bonus](Pickups) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Fundamentos del juego (Gameplay Basics)

El objetivo: sobrevivir todo el tiempo posible, acumular puntos, subir de nivel y derrotar a los jefes. El juego funciona en un solo bucle (`update()` en `js/main.js`) a **60 pasos lógicos por segundo**, independientemente de la frecuencia de refresco de la pantalla.

## Qué hace cada fotograma

1. Subida de nivel, apariciones, recarga de munición, enfriamiento de habilidades.
2. Movimiento de la nave y de todas las entidades.
3. Comprobaciones de colisión: balas contra enemigos, asteroides y hamburguesas, y HP.

## Vida (HP)

- Valor inicial: **200** para cada nave, más bonificaciones:
  - Una nave con su propio `maxHP` (Vortex: 400, Joker: 600, Dragon: 800).
  - Mejoras de HP en la tienda: +50 por nivel, hasta 10 niveles ([Shop-and-Upgrades](Shop-and-Upgrades)).
  - "Blindaje" obtenido de los jefes: +25 por jefe normal, +60 por jefe hito, hasta 1500 en total ([Mech-Boss-Plating](Mech-Boss-Plating)).
- Al subir de nivel el HP se rellena por completo ([Level-Up](Level-Up)).
- Con 0 HP la partida termina. Una partida de depuración nunca se guarda en las clasificaciones (ver [Developer-Debug](Developer-Debug)).

## Daño

Cada cantidad de daño se multiplica por `dangerForLevel(level)`, así que el daño crece en niveles altos ([Damage-and-Difficulty](Damage-and-Difficulty)).

Fuentes de daño:
- Bala enemiga: 9 para los enemigos clásicos hasta el nivel 20, 15 desde el nivel 21. Los enemigos nuevos: 18 por defecto. Elite ×1.4, balas especiales: Sniper 34, Mine 42.
- Colisión con un enemigo: 18 hasta el nivel 20, y 30 a partir de ahí (el enemigo desaparece).
- Colisión con un asteroide: 40 (el asteroide desaparece). Ver [Mech-Asteroids](Mech-Asteroids).
- Ataques de jefes: el daño depende de cada jefe y de cada ataque (ver [Bosses](Bosses)).

## Nave

La nave se elige antes de jugar, y la mayoría se desbloquean al avanzar ([Ship-Classic](Ship-Classic) a [Baby Dragon](Ship-Dragon)). Cada nave tiene cadencia de disparo, velocidad de bala, daño de bala, HP y una habilidad especial.

## Puntuación y monedas

Ver [Scoring](Scoring) y [Shop-and-Upgrades](Shop-and-Upgrades).

## Enlaces

[Controles](Controls) · [Subida de nivel](Level-Up) · [Munición](Ammo) · [Objetos](Pickups) · [Damage-and-Difficulty](Damage-and-Difficulty)
