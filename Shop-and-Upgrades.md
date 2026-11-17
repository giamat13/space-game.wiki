# חנות ושדרוגים (Shop and Upgrades)

המטבעות נוצרים במשחק ([Scoring](Scoring)) ונשמרים בענן. בחנות קונים שלושה סוגים: **HP לכל ספינה**, **שדרוגים חד-פעמיים** ו**מכפיל ניקוד** (ברמות). הלוגיקה ב-`js/data.js`.

## שדרוגי HP

- כל ספינה יכולה לקבל עד **10 רמות** של HP.
- כל רמה: **+50 HP** למקסימום.
- מחירים: 3,000 · 6,000 · 10,000 · 15,000 · 21,000 · 28,000 · 36,000 · 45,000 · 55,000 · 66,000 (מצטבר: 285,000).
- **מכירה**: מחזירים 75% מהמחיר של הרמה האחרונה.

## שדרוגים חד-פעמיים

| שדרוג | מחיר | דורש | מה הוא עושה |
|---|---|---|---|
| `phoenix_super_feathers` | 12,000 | — | [Phoenix](Ship-Phoenix): 5 נוצות במקום 3 |
| `phoenix_homing_feathers` | 20,000 | `phoenix_super_feathers` | נוצות ממוקדות (כחולות, רודפות) |
| `phoenix_power_feathers` | 25,000 | `phoenix_homing_feathers` | נזק נוצה 999 במקום 5 |
| `vortex_cooldown_half` | 20,000 | — | כל הספינות: קירור היכולת ÷2 (שלב 1 מתוך 3 בסולם ה-Cooldown) |
| `cooldown_x3` | 40,000 | `vortex_cooldown_half` | כל הספינות: קירור היכולת ÷3 |
| `cooldown_x4` | 70,000 | `cooldown_x3` | כל הספינות: קירור היכולת ÷4 |
| `joker_duration_1` | 15,000 | — | [Joker](Ship-Joker): כאוס 15 שניות במקום 10 |
| `joker_duration_2` | 30,000 | `joker_duration_1` | [Joker](Ship-Joker): כאוס 20 שניות |
| `joker_duration_3` | 50,000 | `joker_duration_2` | [Joker](Ship-Joker): כאוס 25 שניות |
| `dragon_duration_1` | 15,000 | — | [Baby Dragon](Ship-Dragon): חסינות 15 שניות במקום 10 |
| `dragon_duration_2` | 30,000 | `dragon_duration_1` | [Baby Dragon](Ship-Dragon): חסינות 20 שניות |
| `dragon_duration_3` | 50,000 | `dragon_duration_2` | [Baby Dragon](Ship-Dragon): חסינות 25 שניות |
| `dragon_homing_ricochet` | 25,000 | — | [Baby Dragon](Ship-Dragon): השפעה מתוארת בטקסט ב-`upgDragonHomingDesc` |
| `joker_kill_coins` | 50,000 | — | [Joker](Ship-Joker): 100 מטבעות כל 10 הריגות ([Mech-Joker-Kill-Coins](Mech-Joker-Kill-Coins)) |

### שדרוג ניקוד

שדרוג אחד עם 5 רמות: ×2, ×4, ×6, ×8 ו-×10. מחירים ופרטים: [Scoring](Scoring).

## השבתה והפעלה

- כל שדרוג שנקנה ניתן **להשבתה** בלי לאבד אותו. מושבת = לא פעיל במשחק.
- **הסרה** מחזירה 75% מהמחיר.

## קישורים

[Scoring](Scoring) · [Accounts-and-Leaderboards](Accounts-and-Leaderboards) · [Ship-Phoenix](Ship-Phoenix)

---

# Shop and Upgrades

Coins are earned in the game ([Scoring](Scoring)) and saved in the cloud. In the shop you buy three kinds of upgrades: **HP per ship**, **one-time upgrades** and the **score multiplier** (in levels). The logic is in `js/data.js`.

## HP upgrades

- Every ship can get up to **10 levels** of HP.
- Each level: **+50 max HP**.
- Prices: 3,000 · 6,000 · 10,000 · 15,000 · 21,000 · 28,000 · 36,000 · 45,000 · 55,000 · 66,000 (total: 285,000).
- **Selling**: you get back 75% of the price of the last level.

## One-time upgrades

| Upgrade | Price | Requires | What it does |
|---|---|---|---|
| `phoenix_super_feathers` | 12,000 | — | [Phoenix](Ship-Phoenix): 5 feathers instead of 3 |
| `phoenix_homing_feathers` | 20,000 | `phoenix_super_feathers` | Homing feathers (blue, they chase) |
| `phoenix_power_feathers` | 25,000 | `phoenix_homing_feathers` | Feather damage 999 instead of 5 |
| `vortex_cooldown_half` | 20,000 | — | Every ship: ability cooldown ÷2 (step 1 of 3 on the Cooldown ladder) |
| `cooldown_x3` | 40,000 | `vortex_cooldown_half` | Every ship: ability cooldown ÷3 |
| `cooldown_x4` | 70,000 | `cooldown_x3` | Every ship: ability cooldown ÷4 |
| `joker_duration_1` | 15,000 | — | [Joker](Ship-Joker): Chaos lasts 15 seconds instead of 10 |
| `joker_duration_2` | 30,000 | `joker_duration_1` | [Joker](Ship-Joker): Chaos lasts 20 seconds |
| `joker_duration_3` | 50,000 | `joker_duration_2` | [Joker](Ship-Joker): Chaos lasts 25 seconds |
| `dragon_duration_1` | 15,000 | — | [Baby Dragon](Ship-Dragon): invincibility lasts 15 seconds instead of 10 |
| `dragon_duration_2` | 30,000 | `dragon_duration_1` | [Baby Dragon](Ship-Dragon): invincibility lasts 20 seconds |
| `dragon_duration_3` | 50,000 | `dragon_duration_2` | [Baby Dragon](Ship-Dragon): invincibility lasts 25 seconds |
| `dragon_homing_ricochet` | 25,000 | — | [Baby Dragon](Ship-Dragon): effect described in the text of `upgDragonHomingDesc` |
| `joker_kill_coins` | 50,000 | — | [Joker](Ship-Joker): 100 coins every 10 kills ([Mech-Joker-Kill-Coins](Mech-Joker-Kill-Coins)) |

### Score upgrade

One upgrade with 5 levels: ×2, ×4, ×6, ×8 and ×10. Prices and details: [Scoring](Scoring).

## Disable and enable

- Every upgrade you buy can be **disabled** without losing it. Disabled = not active in the game.
- **Removing** returns 75% of the price.

## Links

[Scoring](Scoring) · [Accounts-and-Leaderboards](Accounts-and-Leaderboards) · [Ship-Phoenix](Ship-Phoenix)

---

# المتجر والترقيات (Shop and Upgrades)

تُجمع العملات في اللعبة ([Scoring](Scoring)) وتُحفظ في السحابة. في المتجر تشتري ثلاثة أنواع من الترقيات: **صحة لكل سفينة** و**ترقيات لمرة واحدة** و**مضاعف النقاط** (بمستويات). المنطق موجود في `js/data.js`.

## ترقيات الصحة

- يمكن لكل سفينة الحصول على حتى **10 مستويات** من الصحة.
- كل مستوى: **+50 صحة قصوى**.
- الأسعار: 3,000 · 6,000 · 10,000 · 15,000 · 21,000 · 28,000 · 36,000 · 45,000 · 55,000 · 66,000 (المجموع التراكمي: 285,000).
- **البيع**: تسترد 75% من سعر آخر مستوى.

## ترقيات لمرة واحدة

| الترقية | السعر | تتطلب | ماذا تفعل |
|---|---|---|---|
| `phoenix_super_feathers` | 12,000 | — | [Phoenix](Ship-Phoenix): 5 ريشات بدل 3 |
| `phoenix_homing_feathers` | 20,000 | `phoenix_super_feathers` | ريشات موجهة (زرقاء، تطارد الهدف) |
| `phoenix_power_feathers` | 25,000 | `phoenix_homing_feathers` | ضرر الريشة 999 بدل 5 |
| `vortex_cooldown_half` | 20,000 | — | كل السفن: تبريد القدرة ÷2 (المرحلة 1 من 3 في سلّم التبريد) |
| `cooldown_x3` | 40,000 | `vortex_cooldown_half` | كل السفن: تبريد القدرة ÷3 |
| `cooldown_x4` | 70,000 | `cooldown_x3` | كل السفن: تبريد القدرة ÷4 |
| `joker_duration_1` | 15,000 | — | [Joker](Ship-Joker): الفوضى 15 ثانية بدل 10 |
| `joker_duration_2` | 30,000 | `joker_duration_1` | [Joker](Ship-Joker): الفوضى 20 ثانية |
| `joker_duration_3` | 50,000 | `joker_duration_2` | [Joker](Ship-Joker): الفوضى 25 ثانية |
| `dragon_duration_1` | 15,000 | — | [Baby Dragon](Ship-Dragon): الحصانة 15 ثانية بدل 10 |
| `dragon_duration_2` | 30,000 | `dragon_duration_1` | [Baby Dragon](Ship-Dragon): الحصانة 20 ثانية |
| `dragon_duration_3` | 50,000 | `dragon_duration_2` | [Baby Dragon](Ship-Dragon): الحصانة 25 ثانية |
| `dragon_homing_ricochet` | 25,000 | — | [Baby Dragon](Ship-Dragon): التأثير موصوف في نص `upgDragonHomingDesc` |
| `joker_kill_coins` | 50,000 | — | [Joker](Ship-Joker): 100 عملة كل 10 قتلات ([Mech-Joker-Kill-Coins](Mech-Joker-Kill-Coins)) |

### ترقية النقاط

ترقية واحدة بخمسة مستويات: ×2 و×4 و×6 و×8 و×10. الأسعار والتفاصيل: [Scoring](Scoring).

## التعطيل والتفعيل

- يمكن **تعطيل** أي ترقية اشتريتها دون أن تفقدها. المعطّلة = غير فعّالة في اللعبة.
- **الإزالة** تسترد 75% من السعر.

## الروابط

[Scoring](Scoring) · [الحساب والمتصدرون](Accounts-and-Leaderboards) · [Ship-Phoenix](Ship-Phoenix)

---

# Магазин и улучшения (Shop and Upgrades)

Монеты зарабатываются в игре ([Scoring](Scoring)) и сохраняются в облаке. В магазине покупаются три типа улучшений: **HP для каждого корабля**, **разовые улучшения** и **множитель очков** (с уровнями). Логика находится в `js/data.js`.

## Улучшения HP

- Каждый корабль может получить до **10 уровней** HP.
- Каждый уровень: **+50 макс. HP**.
- Цены: 3,000 · 6,000 · 10,000 · 15,000 · 21,000 · 28,000 · 36,000 · 45,000 · 55,000 · 66,000 (всего: 285,000).
- **Продажа**: возвращается 75% цены последнего уровня.

## Разовые улучшения

| Улучшение | Цена | Требует | Что делает |
|---|---|---|---|
| `phoenix_super_feathers` | 12,000 | — | [Phoenix](Ship-Phoenix): 5 перьев вместо 3 |
| `phoenix_homing_feathers` | 20,000 | `phoenix_super_feathers` | Самонаводящиеся перья (синие, преследуют цель) |
| `phoenix_power_feathers` | 25,000 | `phoenix_homing_feathers` | Урон пера 999 вместо 5 |
| `vortex_cooldown_half` | 20,000 | — | Все корабли: перезарядка способности ÷2 (этап 1 из 3 лестницы перезарядки) |
| `cooldown_x3` | 40,000 | `vortex_cooldown_half` | Все корабли: перезарядка ÷3 |
| `cooldown_x4` | 70,000 | `cooldown_x3` | Все корабли: перезарядка ÷4 |
| `joker_duration_1` | 15,000 | — | [Joker](Ship-Joker): хаос 15 секунд вместо 10 |
| `joker_duration_2` | 30,000 | `joker_duration_1` | [Joker](Ship-Joker): хаос 20 секунд |
| `joker_duration_3` | 50,000 | `joker_duration_2` | [Joker](Ship-Joker): хаос 25 секунд |
| `dragon_duration_1` | 15,000 | — | [Baby Dragon](Ship-Dragon): неуязвимость 15 секунд вместо 10 |
| `dragon_duration_2` | 30,000 | `dragon_duration_1` | [Baby Dragon](Ship-Dragon): неуязвимость 20 секунд |
| `dragon_duration_3` | 50,000 | `dragon_duration_2` | [Baby Dragon](Ship-Dragon): неуязвимость 25 секунд |
| `dragon_homing_ricochet` | 25,000 | — | [Baby Dragon](Ship-Dragon): эффект описан в тексте `upgDragonHomingDesc` |
| `joker_kill_coins` | 50,000 | — | [Joker](Ship-Joker): 100 монет каждые 10 убийств ([Mech-Joker-Kill-Coins](Mech-Joker-Kill-Coins)) |

### Улучшение очков

Одно улучшение с 5 уровнями: ×2, ×4, ×6, ×8 и ×10. Цены и подробности: [Scoring](Scoring).

## Отключение и включение

- Любое купленное улучшение можно **отключить**, не теряя его. Отключённое = не работает в игре.
- **Удаление** возвращает 75% цены.

## Ссылки

[Scoring](Scoring) · [Аккаунт и таблицы лидеров](Accounts-and-Leaderboards) · [Ship-Phoenix](Ship-Phoenix)

---

# Boutique et améliorations (Shop and Upgrades)

Les pièces s'obtiennent dans le jeu ([Scoring](Scoring)) et sont sauvegardées dans le cloud. Dans la boutique, on achète trois types d'améliorations : **PV par vaisseau**, **améliorations uniques** et **multiplicateur de score** (par niveaux). La logique se trouve dans `js/data.js`.

## Améliorations de PV

- Chaque vaisseau peut recevoir jusqu'à **10 niveaux** de PV.
- Chaque niveau : **+50 PV max**.
- Prix : 3 000 · 6 000 · 10 000 · 15 000 · 21 000 · 28 000 · 36 000 · 45 000 · 55 000 · 66 000 (total : 285 000).
- **Revente** : vous récupérez 75 % du prix du dernier niveau.

## Améliorations uniques

| Amélioration | Prix | Nécessite | Effet |
|---|---|---|---|
| `phoenix_super_feathers` | 12 000 | — | [Phoenix](Ship-Phoenix) : 5 plumes au lieu de 3 |
| `phoenix_homing_feathers` | 20 000 | `phoenix_super_feathers` | Plumes à tête chercheuse (bleues, elles poursuivent la cible) |
| `phoenix_power_feathers` | 25 000 | `phoenix_homing_feathers` | Dégâts de plume 999 au lieu de 5 |
| `vortex_cooldown_half` | 20 000 | — | Tous les vaisseaux : recharge de capacité ÷2 (étape 1 sur 3 de l’échelle de recharge) |
| `cooldown_x3` | 40 000 | `vortex_cooldown_half` | Tous les vaisseaux : recharge ÷3 |
| `cooldown_x4` | 70 000 | `cooldown_x3` | Tous les vaisseaux : recharge ÷4 |
| `joker_duration_1` | 15 000 | — | [Joker](Ship-Joker) : chaos de 15 secondes au lieu de 10 |
| `joker_duration_2` | 30 000 | `joker_duration_1` | [Joker](Ship-Joker) : chaos de 20 secondes |
| `joker_duration_3` | 50 000 | `joker_duration_2` | [Joker](Ship-Joker) : chaos de 25 secondes |
| `dragon_duration_1` | 15 000 | — | [Baby Dragon](Ship-Dragon) : invincibilité de 15 secondes au lieu de 10 |
| `dragon_duration_2` | 30 000 | `dragon_duration_1` | [Baby Dragon](Ship-Dragon) : invincibilité de 20 secondes |
| `dragon_duration_3` | 50 000 | `dragon_duration_2` | [Baby Dragon](Ship-Dragon) : invincibilité de 25 secondes |
| `dragon_homing_ricochet` | 25 000 | — | [Baby Dragon](Ship-Dragon) : effet décrit dans le texte de `upgDragonHomingDesc` |
| `joker_kill_coins` | 50 000 | — | [Joker](Ship-Joker) : 100 pièces toutes les 10 destructions ([Mech-Joker-Kill-Coins](Mech-Joker-Kill-Coins)) |

### Amélioration de score

Une amélioration à 5 niveaux : ×2, ×4, ×6, ×8 et ×10. Prix et détails : [Scoring](Scoring).

## Désactiver et activer

- Chaque amélioration achetée peut être **désactivée** sans être perdue. Désactivée = inactive dans le jeu.
- **Retirer** une amélioration rapporte 75 % du prix.

## Liens

[Scoring](Scoring) · [Compte et classements](Accounts-and-Leaderboards) · [Ship-Phoenix](Ship-Phoenix)

---

# Tienda y mejoras (Shop and Upgrades)

Las monedas se obtienen en el juego ([Scoring](Scoring)) y se guardan en la nube. En la tienda se compran tres tipos de mejoras: **HP por nave**, **mejoras de un solo uso** y **multiplicador de puntuación** (por niveles). La lógica está en `js/data.js`.

## Mejoras de HP

- Cada nave puede tener hasta **10 niveles** de HP.
- Cada nivel: **+50 HP máximo**.
- Precios: 3,000 · 6,000 · 10,000 · 15,000 · 21,000 · 28,000 · 36,000 · 45,000 · 55,000 · 66,000 (total: 285,000).
- **Venta**: recuperas el 75 % del precio del último nivel.

## Mejoras de un solo uso

| Mejora | Precio | Requiere | Qué hace |
|---|---|---|---|
| `phoenix_super_feathers` | 12,000 | — | [Phoenix](Ship-Phoenix): 5 plumas en lugar de 3 |
| `phoenix_homing_feathers` | 20,000 | `phoenix_super_feathers` | Plumas teledirigidas (azules, persiguen objetivos) |
| `phoenix_power_feathers` | 25,000 | `phoenix_homing_feathers` | Daño de pluma 999 en lugar de 5 |
| `vortex_cooldown_half` | 20,000 | — | Todas las naves: enfriamiento de habilidad ÷2 (paso 1 de 3 de la escalera de enfriamiento) |
| `cooldown_x3` | 40,000 | `vortex_cooldown_half` | Todas las naves: enfriamiento ÷3 |
| `cooldown_x4` | 70,000 | `cooldown_x3` | Todas las naves: enfriamiento ÷4 |
| `joker_duration_1` | 15,000 | — | [Joker](Ship-Joker): caos de 15 segundos en vez de 10 |
| `joker_duration_2` | 30,000 | `joker_duration_1` | [Joker](Ship-Joker): caos de 20 segundos |
| `joker_duration_3` | 50,000 | `joker_duration_2` | [Joker](Ship-Joker): caos de 25 segundos |
| `dragon_duration_1` | 15,000 | — | [Baby Dragon](Ship-Dragon): invencibilidad de 15 segundos en vez de 10 |
| `dragon_duration_2` | 30,000 | `dragon_duration_1` | [Baby Dragon](Ship-Dragon): invencibilidad de 20 segundos |
| `dragon_duration_3` | 50,000 | `dragon_duration_2` | [Baby Dragon](Ship-Dragon): invencibilidad de 25 segundos |
| `dragon_homing_ricochet` | 25,000 | — | [Baby Dragon](Ship-Dragon): efecto descrito en el texto de `upgDragonHomingDesc` |
| `joker_kill_coins` | 50,000 | — | [Joker](Ship-Joker): 100 monedas cada 10 destrucciones ([Mech-Joker-Kill-Coins](Mech-Joker-Kill-Coins)) |

### Mejora de puntuación

Una mejora con 5 niveles: ×2, ×4, ×6, ×8 y ×10. Precios y detalles: [Scoring](Scoring).

## Desactivar y activar

- Cada mejora comprada se puede **desactivar** sin perderla. Desactivada = no activa en el juego.
- **Quitar** una mejora devuelve el 75 % del precio.

## Enlaces

[Scoring](Scoring) · [Cuenta y clasificaciones](Accounts-and-Leaderboards) · [Ship-Phoenix](Ship-Phoenix)
