# מכניקה: אסטרואידים (Asteroids)

![מכניקה: אסטרואידים (Asteroids)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/art-asteroid.png)

**מוגדר ב:** `js/systems.js` (`handleSpawning`), `js/updates.js` (`updateAsteroids`).

## מה זה

- **הופעה**: 40% מהספאונים, הכי הרבה מכל סוג אחרי היריבים.
- **מהירות**: אקראית בין `1.2` ל-`3.2`, כפול מכפיל השלב.
- **סיבוב**: מסתובבים לאורך הנפילה.

## התנגשות עם הספינה

- נזק **40** (מוכפל ב-[dangerForLevel](Damage-and-Difficulty)).
- האסטרואיד נעלם בהתנגשות.

## כדורים

כללי המשחק (`js/data.js`, `gameRules`) קובעים מה עוצר מה:

| כלל | ברירת מחדל | משמעות |
|---|---|---|
| `enemiesShootThroughAsteroids` | `true` | כדורי יריבים **עוברים** דרך אסטרואידים |
| `playerShootThroughAsteroids` | `false` | כדורי השחקן **נעצרים** באסטרואידים |

שני הכללים ניתנים לשינוי בהגדרות ([Settings](Settings)) והם מסונכרנים לענן.

## טיפים

- כל עוד השחקן לא יכול לירות דרך אסטרואידים, אסטרואיד באמצע המסך חוסם את הירי הישיר. כדאי להזיז את הספינה לנתיב פנוי.
- אסטרואידים הם המכשול היחיד שלא מתנהג לפי ה-AI של יריב, ולכן הם הסיכון הבסיסי במשחק.

## קישורים

[Pickups](Pickups) · [Settings](Settings) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Mechanic: Asteroids

![Mechanic: Asteroids](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/art-asteroid.png)

**Defined in:** `js/systems.js` (`handleSpawning`), `js/updates.js` (`updateAsteroids`).

## What it is

- **Spawn**: 40% of spawns, the most of any type after enemies.
- **Speed**: random between `1.2` and `3.2`, times the level multiplier.
- **Rotation**: they rotate as they fall.

## Collision with the ship

- Damage **40** (multiplied by [dangerForLevel](Damage-and-Difficulty)).
- The asteroid disappears on collision.

## Bullets

The game rules (`js/data.js`, `gameRules`) decide what stops what:

| Rule | Default | Meaning |
|---|---|---|
| `enemiesShootThroughAsteroids` | `true` | Enemy bullets **pass through** asteroids |
| `playerShootThroughAsteroids` | `false` | Player bullets are **stopped** by asteroids |

Both rules can be changed in settings ([Settings](Settings)) and are synced to the cloud.

## Tips

- As long as the player cannot shoot through asteroids, an asteroid in the middle of the screen blocks direct fire. Move the ship to a clear lane.
- Asteroids are the only obstacle that does not follow enemy AI, so they are the basic risk of the game.

## Links

[Pickups](Pickups) · [Settings](Settings) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# الميكانيكا: الكويكبات (Asteroids)

![الميكانيكا: الكويكبات (Asteroids)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/art-asteroid.png)

**معرّف في:** `js/systems.js` (`handleSpawning`)، `js/updates.js` (`updateAsteroids`).

## ما هو

- **الظهور**: 40% من الظهورات، وهو الأكثر بين كل الأنواع بعد الأعداء.
- **السرعة**: عشوائية بين `1.2` و`3.2`، مضروبة في مضاعف المرحلة.
- **الدوران**: تدور أثناء السقوط.

## الاصطدام بالسفينة

- ضرر **40** (مضروب في [dangerForLevel](Damage-and-Difficulty)).
- يختفي الكويكب عند الاصطدام.

## الرصاصات

قواعد اللعبة (`js/data.js`، `gameRules`) تحدد ما يوقف ماذا:

| القاعدة | الافتراضي | المعنى |
|---|---|---|
| `enemiesShootThroughAsteroids` | `true` | رصاصات الأعداء **تعبر** الكويكبات |
| `playerShootThroughAsteroids` | `false` | رصاصات اللاعب **تتوقف** عند الكويكبات |

يمكن تغيير القاعدتين في الإعدادات ([Settings](Settings))، وتتزامنان مع السحابة.

## نصائح

- ما دام اللاعب لا يستطيع الإطلاق عبر الكويكبات، فإن كويكبًا في منتصف الشاشة يحجب الإطلاق المباشر. حرّك السفينة إلى ممر خالٍ.
- الكويكبات هي العائق الوحيد الذي لا يتصرف بذكاء العدو، لذا فهي الخطر الأساسي في اللعبة.

## الروابط

[التقاطات](Pickups) · [Settings](Settings) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Механика: астероиды (Asteroids)

![Механика: астероиды (Asteroids)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/art-asteroid.png)

**Определено в:** `js/systems.js` (`handleSpawning`), `js/updates.js` (`updateAsteroids`).

## Что это

- **Появление**: 40% появлений — больше всего после врагов.
- **Скорость**: случайная от `1.2` до `3.2`, умножается на множитель уровня.
- **Вращение**: вращаются при падении.

## Столкновение с кораблём

- Урон **40** (умножается на [dangerForLevel](Damage-and-Difficulty)).
- Астероид исчезает при столкновении.

## Пули

Правила игры (`js/data.js`, `gameRules`) определяют, что что останавливает:

| Правило | По умолчанию | Значение |
|---|---|---|
| `enemiesShootThroughAsteroids` | `true` | Пули врагов **пролетают** сквозь астероиды |
| `playerShootThroughAsteroids` | `false` | Пули игрока **останавливаются** об астероиды |

Оба правила можно изменить в настройках ([Settings](Settings)); они синхронизируются с облаком.

## Советы

- Пока игрок не может стрелять сквозь астероиды, астероид посреди экрана блокирует прямой огонь. Переместите корабль на свободную полосу.
- Астероиды — единственное препятствие, которое не работает по ИИ врагов, поэтому это базовый риск игры.

## Ссылки

[Бонусы и опасности](Pickups) · [Settings](Settings) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Mécanique : astéroïdes (Asteroids)

![Mécanique : astéroïdes (Asteroids)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/art-asteroid.png)

**Défini dans :** `js/systems.js` (`handleSpawning`), `js/updates.js` (`updateAsteroids`).

## Ce que c'est

- **Apparition** : 40 % des apparitions, le plus fréquent après les ennemis.
- **Vitesse** : aléatoire entre `1.2` et `3.2`, multipliée par le multiplicateur de niveau.
- **Rotation** : ils tournent pendant leur chute.

## Collision avec le vaisseau

- Dégâts **40** (multipliés par [dangerForLevel](Damage-and-Difficulty)).
- L'astéroïde disparaît à la collision.

## Balles

Les règles du jeu (`js/data.js`, `gameRules`) décident de ce qui arrête quoi :

| Règle | Par défaut | Signification |
|---|---|---|
| `enemiesShootThroughAsteroids` | `true` | Les balles ennemies **traversent** les astéroïdes |
| `playerShootThroughAsteroids` | `false` | Les balles du joueur sont **arrêtées** par les astéroïdes |

Les deux règles peuvent être modifiées dans les paramètres ([Settings](Settings)) et sont synchronisées avec le cloud.

## Conseils

- Tant que le joueur ne peut pas tirer à travers les astéroïdes, un astéroïde au milieu de l'écran bloque le tir direct. Déplacez le vaisseau vers une voie libre.
- Les astéroïdes sont le seul obstacle qui ne suit pas l'IA des ennemis : c'est le risque de base du jeu.

## Liens

[Bonus](Pickups) · [Settings](Settings) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Mecánica: asteroides (Asteroids)

![Mecánica: asteroides (Asteroids)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/art-asteroid.png)

**Definido en:** `js/systems.js` (`handleSpawning`), `js/updates.js` (`updateAsteroids`).

## Qué es

- **Aparición**: 40 % de las apariciones, el más frecuente después de los enemigos.
- **Velocidad**: aleatoria entre `1.2` y `3.2`, por el multiplicador del nivel.
- **Rotación**: giran mientras caen.

## Colisión con la nave

- Daño **40** (multiplicado por [dangerForLevel](Damage-and-Difficulty)).
- El asteroide desaparece al colisionar.

## Balas

Las reglas del juego (`js/data.js`, `gameRules`) deciden qué detiene a qué:

| Regla | Predeterminado | Significado |
|---|---|---|
| `enemiesShootThroughAsteroids` | `true` | Las balas enemigas **atraviesan** los asteroides |
| `playerShootThroughAsteroids` | `false` | Las balas del jugador **son detenidas** por los asteroides |

Ambas reglas se pueden cambiar en la configuración ([Settings](Settings)) y se sincronizan con la nube.

## Consejos

- Mientras el jugador no pueda disparar a través de asteroides, un asteroide en medio de la pantalla bloquea el disparo directo. Mueve la nave a un carril libre.
- Los asteroides son el único obstáculo que no sigue la IA de los enemigos, así que son el riesgo básico del juego.

## Enlaces

[Objetos](Pickups) · [Settings](Settings) · [Damage-and-Difficulty](Damage-and-Difficulty)
