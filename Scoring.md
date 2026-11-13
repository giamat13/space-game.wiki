# ניקוד ומטבעות (Scoring and Coins)

## ניקוד על יריבים

| יריב | נקודות | תחמושת שמתקבלת בהריגה |
|---|---|---|
| [Red](Enemy-Red) | 50 | 1 |
| [Orange](Enemy-Orange) | 150 | 2 |
| [Green](Enemy-Green) | 100 | 2 |
| [Blue](Enemy-Blue) | 250 | 3 |
| [Wasp](Enemy-Wasp) | 180 | 2 |
| [Splitter](Enemy-Splitter) | 220 | 2 |
| [Shard](Enemy-Shard) | 60 | 1 |
| [Warden](Enemy-Warden) | 260 | 3 |
| [Sniper](Enemy-Sniper) | 300 | 3 |
| [Diver](Enemy-Diver) | 240 | 2 |
| [Medic](Enemy-Medic) | 320 | 2 |
| [Layer](Enemy-Layer) | 300 | 3 |
| [Phase](Enemy-Phase) | 320 | 3 |
| [Carrier](Enemy-Carrier) | 600 | 5 |
| [Fighter](Enemy-Fighter) | 50 | 1 |
| [Orbiter](Enemy-Orbiter) | 380 | 3 |
| [Leech](Enemy-Leech) | 360 | 4 |
| [Juggernaut](Enemy-Juggernaut) | 800 | 6 |
| [Swarm](Enemy-Swarm) | 70 | 1 |
| [Wraith](Enemy-Wraith) | 600 | 4 |

ניקוד יריב מוכפל ב**מכפיל הניקוד הפעיל** (ראו למטה).

## ניקוד אחר

- **בורגר שנהרג בירי**: 75 נקודות ([Mech-Burgers-and-Fat](Mech-Burgers-and-Fat)).
- **בוס שנהרג**: 5000 נקודות (×3 לבוס מיילסטון). מופיע בנפרד ממונה העליית שלב ([Mech-Boss-Rewards](Mech-Boss-Rewards)).
- **Joker Chaos**: מי שהופך לכאוטי מקבל 75% מהנקודות מיד ([Ability-Joker-Chaos](Ability-Joker-Chaos)).

## מכפיל ניקוד (שדרוגים בחנות)

נלקח המכפיל **הגבוה ביותר** מבין השדרוגים הפעילים, לא סכום:

| שדרוג | מכפיל | מחיר (מטבעות) | דורש |
|---|---|---|---|
| `double_score` | ×2 | 300,000 | — |
| `score_x4` | ×4 | 2,000,000 | `double_score` |
| `score_x6` | ×6 | 6,000,000 | `score_x4` |
| `score_x8` | ×8 | 8,000,000 | `score_x6` |
| `score_x10` | ×10 | 10,000,000 | `score_x8` |

## מטבעות

- נצברים מבוסים (`2000 + 400 × min(n, 60)` ×3 למיילסטון), מעליות שלב, מ-`joker_kill_coins`, ומבונוס "הפעם הראשונה שמביסים בוס" (+2500 ×3 למיילסטון).
- נשמרים מקומית וגם בענן ([Accounts-and-Leaderboards](Accounts-and-Leaderboards)).
- מניתנים לשינוי בחנות ([Shop-and-Upgrades](Shop-and-Upgrades)).

## קישורים

[Level-Up](Level-Up) · [Shop-and-Upgrades](Shop-and-Upgrades) · [Speedrun](Speedrun)

---

# Scoring and Coins

## Points for enemies

| Enemy | Points | Ammo on kill |
|---|---|---|
| [Red](Enemy-Red) | 50 | 1 |
| [Orange](Enemy-Orange) | 150 | 2 |
| [Green](Enemy-Green) | 100 | 2 |
| [Blue](Enemy-Blue) | 250 | 3 |
| [Wasp](Enemy-Wasp) | 180 | 2 |
| [Splitter](Enemy-Splitter) | 220 | 2 |
| [Shard](Enemy-Shard) | 60 | 1 |
| [Warden](Enemy-Warden) | 260 | 3 |
| [Sniper](Enemy-Sniper) | 300 | 3 |
| [Diver](Enemy-Diver) | 240 | 2 |
| [Medic](Enemy-Medic) | 320 | 2 |
| [Layer](Enemy-Layer) | 300 | 3 |
| [Phase](Enemy-Phase) | 320 | 3 |
| [Carrier](Enemy-Carrier) | 600 | 5 |
| [Fighter](Enemy-Fighter) | 50 | 1 |
| [Orbiter](Enemy-Orbiter) | 380 | 3 |
| [Leech](Enemy-Leech) | 360 | 4 |
| [Juggernaut](Enemy-Juggernaut) | 800 | 6 |
| [Swarm](Enemy-Swarm) | 70 | 1 |
| [Wraith](Enemy-Wraith) | 600 | 4 |

An enemy's points are multiplied by the **active score multiplier** (see below).

## Other points

- **Burger shot down**: 75 points ([Mech-Burgers-and-Fat](Mech-Burgers-and-Fat)).
- **Boss defeated**: 5000 points (×3 for a milestone boss). Counted separately from the level-up ([Mech-Boss-Rewards](Mech-Boss-Rewards)).
- **Joker Chaos**: whoever becomes chaotic gets 75% of the points at once ([Ability-Joker-Chaos](Ability-Joker-Chaos)).

## Score multiplier (shop upgrades)

The **highest** multiplier among the active upgrades is used, not a sum:

| Upgrade | Multiplier | Price (coins) | Requires |
|---|---|---|---|
| `double_score` | ×2 | 300,000 | — |
| `score_x4` | ×4 | 2,000,000 | `double_score` |
| `score_x6` | ×6 | 6,000,000 | `score_x4` |
| `score_x8` | ×8 | 8,000,000 | `score_x6` |
| `score_x10` | ×10 | 10,000,000 | `score_x8` |

## Coins

- Earned from bosses (`2000 + 400 × min(n, 60)`, ×3 for a milestone), from level-ups, from `joker_kill_coins`, and from the "first time a boss is defeated" bonus (+2500, ×3 for a milestone).
- Saved locally and in the cloud ([Accounts-and-Leaderboards](Accounts-and-Leaderboards)).
- Spent in the shop ([Shop-and-Upgrades](Shop-and-Upgrades)).

## Links

[Level-Up](Level-Up) · [Shop-and-Upgrades](Shop-and-Upgrades) · [Speedrun](Speedrun)

---

# النقاط والعملات (Scoring and Coins)

## النقاط على الأعداء

| العدو | النقاط | الذخيرة عند القتل |
|---|---|---|
| [Red](Enemy-Red) | 50 | 1 |
| [Orange](Enemy-Orange) | 150 | 2 |
| [Green](Enemy-Green) | 100 | 2 |
| [Blue](Enemy-Blue) | 250 | 3 |
| [Wasp](Enemy-Wasp) | 180 | 2 |
| [Splitter](Enemy-Splitter) | 220 | 2 |
| [Shard](Enemy-Shard) | 60 | 1 |
| [Warden](Enemy-Warden) | 260 | 3 |
| [Sniper](Enemy-Sniper) | 300 | 3 |
| [Diver](Enemy-Diver) | 240 | 2 |
| [Medic](Enemy-Medic) | 320 | 2 |
| [Layer](Enemy-Layer) | 300 | 3 |
| [Phase](Enemy-Phase) | 320 | 3 |
| [Carrier](Enemy-Carrier) | 600 | 5 |
| [Fighter](Enemy-Fighter) | 50 | 1 |
| [Orbiter](Enemy-Orbiter) | 380 | 3 |
| [Leech](Enemy-Leech) | 360 | 4 |
| [Juggernaut](Enemy-Juggernaut) | 800 | 6 |
| [Swarm](Enemy-Swarm) | 70 | 1 |
| [Wraith](Enemy-Wraith) | 600 | 4 |

تُضرب نقاط العدو في **مضاعف النقاط النشط** (انظر أدناه).

## نقاط أخرى

- **برغر أُسقط بالرصاص**: 75 نقطة ([Mech-Burgers-and-Fat](Mech-Burgers-and-Fat)).
- **زعيم مهزوم**: 5000 نقطة (×3 للزعيم المرحلي). تُحتسب منفصلة عن رفع المستوى ([Mech-Boss-Rewards](Mech-Boss-Rewards)).
- **Joker Chaos**: من يصبح فوضويًا يحصل فورًا على 75% من النقاط ([Ability-Joker-Chaos](Ability-Joker-Chaos)).

## مضاعف النقاط (ترقيات المتجر)

يُستخدم **أعلى** مضاعف من بين الترقيات النشطة، لا مجموعها:

| الترقية | المضاعف | السعر (عملات) | تتطلب |
|---|---|---|---|
| `double_score` | ×2 | 300,000 | — |
| `score_x4` | ×4 | 2,000,000 | `double_score` |
| `score_x6` | ×6 | 6,000,000 | `score_x4` |
| `score_x8` | ×8 | 8,000,000 | `score_x6` |
| `score_x10` | ×10 | 10,000,000 | `score_x8` |

## العملات

- تُجمع من الزعماء (`2000 + 400 × min(n, 60)`، ×3 للمرحلي)، ومن رفع المستوى، ومن `joker_kill_coins`، ومن مكافأة "أول مرة يُهزم فيها زعيم" (+2500، ×3 للمرحلي).
- تُحفظ محليًا وفي السحابة ([الحساب والمتصدرون](Accounts-and-Leaderboards)).
- تُنفق في المتجر ([Shop-and-Upgrades](Shop-and-Upgrades)).

## الروابط

[رفع المستوى](Level-Up) · [المتجر والترقيات](Shop-and-Upgrades) · [السباق بالزمن](Speedrun)

---

# Очки и монеты (Scoring and Coins)

## Очки за врагов

| Враг | Очки | Патроны за убийство |
|---|---|---|
| [Red](Enemy-Red) | 50 | 1 |
| [Orange](Enemy-Orange) | 150 | 2 |
| [Green](Enemy-Green) | 100 | 2 |
| [Blue](Enemy-Blue) | 250 | 3 |
| [Wasp](Enemy-Wasp) | 180 | 2 |
| [Splitter](Enemy-Splitter) | 220 | 2 |
| [Shard](Enemy-Shard) | 60 | 1 |
| [Warden](Enemy-Warden) | 260 | 3 |
| [Sniper](Enemy-Sniper) | 300 | 3 |
| [Diver](Enemy-Diver) | 240 | 2 |
| [Medic](Enemy-Medic) | 320 | 2 |
| [Layer](Enemy-Layer) | 300 | 3 |
| [Phase](Enemy-Phase) | 320 | 3 |
| [Carrier](Enemy-Carrier) | 600 | 5 |
| [Fighter](Enemy-Fighter) | 50 | 1 |
| [Orbiter](Enemy-Orbiter) | 380 | 3 |
| [Leech](Enemy-Leech) | 360 | 4 |
| [Juggernaut](Enemy-Juggernaut) | 800 | 6 |
| [Swarm](Enemy-Swarm) | 70 | 1 |
| [Wraith](Enemy-Wraith) | 600 | 4 |

Очки врага умножаются на **активный множитель очков** (см. ниже).

## Другие очки

- **Бургер, сбитый выстрелом**: 75 очков ([Mech-Burgers-and-Fat](Mech-Burgers-and-Fat)).
- **Побеждённый босс**: 5000 очков (×3 за босса-вехи). Считается отдельно от повышения уровня ([Mech-Boss-Rewards](Mech-Boss-Rewards)).
- **Joker Chaos**: кто становится хаотичным, сразу получает 75% очков ([Ability-Joker-Chaos](Ability-Joker-Chaos)).

## Множитель очков (улучшения магазина)

Берётся **самый высокий** множитель из активных улучшений, а не сумма:

| Улучшение | Множитель | Цена (монеты) | Требует |
|---|---|---|---|
| `double_score` | ×2 | 300,000 | — |
| `score_x4` | ×4 | 2,000,000 | `double_score` |
| `score_x6` | ×6 | 6,000,000 | `score_x4` |
| `score_x8` | ×8 | 8,000,000 | `score_x6` |
| `score_x10` | ×10 | 10,000,000 | `score_x8` |

## Монеты

- Собираются с боссов (`2000 + 400 × min(n, 60)`, ×3 для вехи), за повышения уровня, из `joker_kill_coins` и за бонус «первая победа над боссом» (+2500, ×3 для вехи).
- Сохраняются локально и в облаке ([Accounts-and-Leaderboards](Accounts-and-Leaderboards)).
- Тратятся в магазине ([Shop-and-Upgrades](Shop-and-Upgrades)).

## Ссылки

[Повышение уровня](Level-Up) · [Магазин и улучшения](Shop-and-Upgrades) · [Спидран](Speedrun)

---

# Points et pièces (Scoring and Coins)

## Points pour les ennemis

| Ennemi | Points | Munitions à la destruction |
|---|---|---|
| [Red](Enemy-Red) | 50 | 1 |
| [Orange](Enemy-Orange) | 150 | 2 |
| [Green](Enemy-Green) | 100 | 2 |
| [Blue](Enemy-Blue) | 250 | 3 |
| [Wasp](Enemy-Wasp) | 180 | 2 |
| [Splitter](Enemy-Splitter) | 220 | 2 |
| [Shard](Enemy-Shard) | 60 | 1 |
| [Warden](Enemy-Warden) | 260 | 3 |
| [Sniper](Enemy-Sniper) | 300 | 3 |
| [Diver](Enemy-Diver) | 240 | 2 |
| [Medic](Enemy-Medic) | 320 | 2 |
| [Layer](Enemy-Layer) | 300 | 3 |
| [Phase](Enemy-Phase) | 320 | 3 |
| [Carrier](Enemy-Carrier) | 600 | 5 |
| [Fighter](Enemy-Fighter) | 50 | 1 |
| [Orbiter](Enemy-Orbiter) | 380 | 3 |
| [Leech](Enemy-Leech) | 360 | 4 |
| [Juggernaut](Enemy-Juggernaut) | 800 | 6 |
| [Swarm](Enemy-Swarm) | 70 | 1 |
| [Wraith](Enemy-Wraith) | 600 | 4 |

Les points d'un ennemi sont multipliés par le **multiplicateur de score actif** (voir ci-dessous).

## Autres points

- **Burger abattu** : 75 points ([Mech-Burgers-and-Fat](Mech-Burgers-and-Fat)).
- **Boss vaincu** : 5000 points (×3 pour un boss-jalon). Compté à part du passage de niveau ([Mech-Boss-Rewards](Mech-Boss-Rewards)).
- **Joker Chaos** : celui qui devient chaotique reçoit immédiatement 75 % des points ([Ability-Joker-Chaos](Ability-Joker-Chaos)).

## Multiplicateur de score (améliorations de la boutique)

On utilise le multiplicateur **le plus élevé** parmi les améliorations actives, et non la somme :

| Amélioration | Multiplicateur | Prix (pièces) | Nécessite |
|---|---|---|---|
| `double_score` | ×2 | 300 000 | — |
| `score_x4` | ×4 | 2 000 000 | `double_score` |
| `score_x6` | ×6 | 6 000 000 | `score_x4` |
| `score_x8` | ×8 | 8 000 000 | `score_x6` |
| `score_x10` | ×10 | 10 000 000 | `score_x8` |

## Pièces

- Gagnées sur les boss (`2000 + 400 × min(n, 60)`, ×3 pour un jalon), aux passages de niveau, grâce à `joker_kill_coins`, et avec le bonus « première fois qu'un boss est vaincu » (+2500, ×3 pour un jalon).
- Sauvegardées localement et dans le cloud ([Accounts-and-Leaderboards](Accounts-and-Leaderboards)).
- Dépensées dans la boutique ([Shop-and-Upgrades](Shop-and-Upgrades)).

## Liens

[Passage de niveau](Level-Up) · [Boutique et améliorations](Shop-and-Upgrades) · [Speedrun](Speedrun)

---

# Puntuación y monedas (Scoring and Coins)

## Puntos por enemigo

| Enemigo | Puntos | Munición al destruir |
|---|---|---|
| [Red](Enemy-Red) | 50 | 1 |
| [Orange](Enemy-Orange) | 150 | 2 |
| [Green](Enemy-Green) | 100 | 2 |
| [Blue](Enemy-Blue) | 250 | 3 |
| [Wasp](Enemy-Wasp) | 180 | 2 |
| [Splitter](Enemy-Splitter) | 220 | 2 |
| [Shard](Enemy-Shard) | 60 | 1 |
| [Warden](Enemy-Warden) | 260 | 3 |
| [Sniper](Enemy-Sniper) | 300 | 3 |
| [Diver](Enemy-Diver) | 240 | 2 |
| [Medic](Enemy-Medic) | 320 | 2 |
| [Layer](Enemy-Layer) | 300 | 3 |
| [Phase](Enemy-Phase) | 320 | 3 |
| [Carrier](Enemy-Carrier) | 600 | 5 |
| [Fighter](Enemy-Fighter) | 50 | 1 |
| [Orbiter](Enemy-Orbiter) | 380 | 3 |
| [Leech](Enemy-Leech) | 360 | 4 |
| [Juggernaut](Enemy-Juggernaut) | 800 | 6 |
| [Swarm](Enemy-Swarm) | 70 | 1 |
| [Wraith](Enemy-Wraith) | 600 | 4 |

Los puntos de un enemigo se multiplican por el **multiplicador de puntuación activo** (ver abajo).

## Otros puntos

- **Hamburguesa derribada**: 75 puntos ([Mech-Burgers-and-Fat](Mech-Burgers-and-Fat)).
- **Jefe derrotado**: 5000 puntos (×3 para un jefe hito). Se cuenta aparte de la subida de nivel ([Mech-Boss-Rewards](Mech-Boss-Rewards)).
- **Joker Chaos**: quien se vuelve caótico recibe el 75 % de los puntos al instante ([Ability-Joker-Chaos](Ability-Joker-Chaos)).

## Multiplicador de puntuación (mejoras de la tienda)

Se usa el multiplicador **más alto** de las mejoras activas, no la suma:

| Mejora | Multiplicador | Precio (monedas) | Requiere |
|---|---|---|---|
| `double_score` | ×2 | 300,000 | — |
| `score_x4` | ×4 | 2,000,000 | `double_score` |
| `score_x6` | ×6 | 6,000,000 | `score_x4` |
| `score_x8` | ×8 | 8,000,000 | `score_x6` |
| `score_x10` | ×10 | 10,000,000 | `score_x8` |

## Monedas

- Se obtienen de los jefes (`2000 + 400 × min(n, 60)`, ×3 para un hito), de las subidas de nivel, de `joker_kill_coins`, y del bono "primera vez que se derrota a un jefe" (+2500, ×3 para un hito).
- Se guardan localmente y en la nube ([Accounts-and-Leaderboards](Accounts-and-Leaderboards)).
- Se gastan en la tienda ([Shop-and-Upgrades](Shop-and-Upgrades)).

## Enlaces

[Subida de nivel](Level-Up) · [Tienda y mejoras](Shop-and-Upgrades) · [Speedrun](Speedrun)
