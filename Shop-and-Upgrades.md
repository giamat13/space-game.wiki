# חנות ושדרוגים (Shop and Upgrades)

המטבעות נוצרים במשחק ([Scoring](Scoring)) ונשמרים בענן. בחנות קונים שלושה סוגים: **HP לכל ספינה**, **שדרוגים חד-פעמיים** ו**שדרוגים בסולמות** (ניקוד, קירור, משך). הלוגיקה ב-`js/data.js`.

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
| `dragon_homing_ricochet` | 25,000 | — | [Baby Dragon](Ship-Dragon): השפעה מתוארת בטקסט ב-`upgDragonHomingDesc` |
| `joker_kill_coins` | 50,000 | — | [Joker](Ship-Joker): 100 מטבעות כל 10 הריגות ([Mech-Joker-Kill-Coins](Mech-Joker-Kill-Coins)) |

### שדרוגים בסולמות

- **ניקוד** (לשונית כללי): ×2, ×4, ×6, ×8, ×10. מחירים: 50,000 · 150,000 · 400,000 · 800,000 · 1,500,000. פרטים: [Scoring](Scoring).
- **קירור** (לשונית כללי, חל על כל הספינות): ÷2, ÷3, ÷4. מחירים: 150,000 · 400,000 · 900,000.
- **משך** (בלשונית של Joker ו-Baby Dragon): +5, +10, +15 שניות. מחירים: 15,000 · 30,000 · 50,000.
- **שן** (בלשונית של Ivory, 49 רמות): בלי תוספת זמן, כל רמה מוסיפה 2 פגיעות לשן המגן, עד 100 פגיעות. מחיר רמה: 5,000 × מספר הרמה.
- **מכירה**: מחזירים 75% מהמחיר של הרמה האחרונה.

## השבתה והפעלה

- כל שדרוג חד-פעמי שנקנה ניתן **להשבתה** בלי לאבד אותו. שדרוגים בסולמות אי אפשר להשבית, רק למכור. מושבת = לא פעיל במשחק.
- **הסרה** מחזירה 75% מהמחיר.

## קישורים

[Scoring](Scoring) · [Accounts-and-Leaderboards](Accounts-and-Leaderboards) · [Ship-Phoenix](Ship-Phoenix)

---

# Shop and Upgrades

Coins are earned in the game ([Scoring](Scoring)) and saved in the cloud. In the shop you buy three kinds of upgrades: **HP per ship**, **one-time upgrades** and the **leveled upgrades** (score, cooldown, duration). The logic is in `js/data.js`.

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
| `dragon_homing_ricochet` | 25,000 | — | [Baby Dragon](Ship-Dragon): effect described in the text of `upgDragonHomingDesc` |
| `joker_kill_coins` | 50,000 | — | [Joker](Ship-Joker): 100 coins every 10 kills ([Mech-Joker-Kill-Coins](Mech-Joker-Kill-Coins)) |

### Leveled upgrades

- **Score** (General tab): ×2, ×4, ×6, ×8, ×10. Prices: 50,000 · 150,000 · 400,000 · 800,000 · 1,500,000. Details: [Scoring](Scoring).
- **Cooldown** (General tab, applies to every ship): ÷2, ÷3, ÷4. Prices: 150,000 · 400,000 · 900,000.
- **Duration** (the tab of Joker and Baby Dragon): +5, +10, +15 s. Prices: 15,000 · 30,000 · 50,000.
- **Tooth** (the Ivory tab, 49 levels): no extra time, each level adds 2 hits to the tooth shield, up to 100 hits. A level costs 5,000 × its number.
- **Selling**: you get back 75% of the price of the top level.

## Disable and enable

- Every one-time upgrade you buy can be **disabled** without losing it. Leveled upgrades cannot be disabled, only sold. Disabled = not active in the game.
- **Removing** returns 75% of the price.

## Links

[Scoring](Scoring) · [Accounts-and-Leaderboards](Accounts-and-Leaderboards) · [Ship-Phoenix](Ship-Phoenix)

---

# المتجر والترقيات (Shop and Upgrades)

تُجمع العملات في اللعبة ([Scoring](Scoring)) وتُحفظ في السحابة. في المتجر تشتري ثلاثة أنواع من الترقيات: **صحة لكل سفينة** و**ترقيات لمرة واحدة** و**ترقيات بمستويات** (النقاط والتبريد والمدة). المنطق موجود في `js/data.js`.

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
| `dragon_homing_ricochet` | 25,000 | — | [Baby Dragon](Ship-Dragon): التأثير موصوف في نص `upgDragonHomingDesc` |
| `joker_kill_coins` | 50,000 | — | [Joker](Ship-Joker): 100 عملة كل 10 قتلات ([Mech-Joker-Kill-Coins](Mech-Joker-Kill-Coins)) |

### ترقيات بمستويات

- **النقاط** (تبويب عام): ×2 و×4 و×6 و×8 و×10. الأسعار: 50,000 · 150,000 · 400,000 · 800,000 · 1,500,000. التفاصيل: [Scoring](Scoring).
- **التبريد** (تبويب عام، ينطبق على كل السفن): ÷2 و÷3 و÷4. الأسعار: 150,000 · 400,000 · 900,000.
- **المدة** (تبويب Joker وBaby Dragon): +5 و+10 و+15 ثانية. الأسعار: 15,000 · 30,000 · 50,000.
- **السن** (تبويب Ivory، 49 مستوى): دون وقت إضافي، كل مستوى يضيف ضربتين لدرع السن، حتى 100 ضربة. سعر المستوى: 5,000 × رقمه.
- **البيع**: تسترد 75% من سعر المستوى الأعلى.

## التعطيل والتفعيل

- يمكن **تعطيل** أي ترقية لمرة واحدة اشتريتها دون أن تفقدها. الترقيات بمستويات لا تُعطَّل، بل تُباع فقط. المعطّلة = غير فعّالة في اللعبة.
- **الإزالة** تسترد 75% من السعر.

## الروابط

[Scoring](Scoring) · [الحساب والمتصدرون](Accounts-and-Leaderboards) · [Ship-Phoenix](Ship-Phoenix)

---

# Магазин и улучшения (Shop and Upgrades)

Монеты зарабатываются в игре ([Scoring](Scoring)) и сохраняются в облаке. В магазине покупаются три типа улучшений: **HP для каждого корабля**, **разовые улучшения** и **улучшения с уровнями** (очки, перезарядка, длительность). Логика находится в `js/data.js`.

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
| `dragon_homing_ricochet` | 25,000 | — | [Baby Dragon](Ship-Dragon): эффект описан в тексте `upgDragonHomingDesc` |
| `joker_kill_coins` | 50,000 | — | [Joker](Ship-Joker): 100 монет каждые 10 убийств ([Mech-Joker-Kill-Coins](Mech-Joker-Kill-Coins)) |

### Улучшения с уровнями

- **Очки** (вкладка «Общее»): ×2, ×4, ×6, ×8, ×10. Цены: 50 000 · 150 000 · 400 000 · 800 000 · 1 500 000. Подробности: [Scoring](Scoring).
- **Перезарядка** (вкладка «Общее», действует на все корабли): ÷2, ÷3, ÷4. Цены: 150 000 · 400 000 · 900 000.
- **Длительность** (вкладка Joker и Baby Dragon): +5, +10, +15 с. Цены: 15 000 · 30 000 · 50 000.
- **Зуб** (вкладка Ivory, 49 уровней): без добавочного времени, каждый уровень добавляет зубу-щиту 2 удара, максимум 100 ударов. Цена уровня: 5 000 × его номер.
- **Продажа**: возвращается 75% цены последнего уровня.

## Отключение и включение

- Любое купленное разовое улучшение можно **отключить**, не теряя его. Улучшения с уровнями нельзя отключить, только продать. Отключённое = не работает в игре.
- **Удаление** возвращает 75% цены.

## Ссылки

[Scoring](Scoring) · [Аккаунт и таблицы лидеров](Accounts-and-Leaderboards) · [Ship-Phoenix](Ship-Phoenix)

---

# Boutique et améliorations (Shop and Upgrades)

Les pièces s'obtiennent dans le jeu ([Scoring](Scoring)) et sont sauvegardées dans le cloud. Dans la boutique, on achète trois types d'améliorations : **PV par vaisseau**, **améliorations uniques** et **améliorations par niveaux** (score, recharge, durée). La logique se trouve dans `js/data.js`.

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
| `dragon_homing_ricochet` | 25 000 | — | [Baby Dragon](Ship-Dragon) : effet décrit dans le texte de `upgDragonHomingDesc` |
| `joker_kill_coins` | 50 000 | — | [Joker](Ship-Joker) : 100 pièces toutes les 10 destructions ([Mech-Joker-Kill-Coins](Mech-Joker-Kill-Coins)) |

### Améliorations par niveaux

- **Score** (onglet Général) : ×2, ×4, ×6, ×8, ×10. Prix : 50 000 · 150 000 · 400 000 · 800 000 · 1 500 000. Détails : [Scoring](Scoring).
- **Recharge** (onglet Général, s’applique à tous les vaisseaux) : ÷2, ÷3, ÷4. Prix : 150 000 · 400 000 · 900 000.
- **Durée** (onglet de Joker et Baby Dragon) : +5, +10, +15 s. Prix : 15 000 · 30 000 · 50 000.
- **Dent** (onglet d’Ivory, 49 niveaux) : pas de temps en plus, chaque niveau ajoute 2 coups au bouclier-dent, jusqu’à 100 coups. Un niveau coûte 5 000 × son numéro.
- **Revente** : vous récupérez 75 % du prix du dernier niveau.

## Désactiver et activer

- Chaque amélioration unique achetée peut être **désactivée** sans être perdue. Les améliorations par niveaux ne peuvent pas être désactivées, seulement revendues. Désactivée = inactive dans le jeu.
- **Retirer** une amélioration rapporte 75 % du prix.

## Liens

[Scoring](Scoring) · [Compte et classements](Accounts-and-Leaderboards) · [Ship-Phoenix](Ship-Phoenix)

---

# Tienda y mejoras (Shop and Upgrades)

Las monedas se obtienen en el juego ([Scoring](Scoring)) y se guardan en la nube. En la tienda se compran tres tipos de mejoras: **HP por nave**, **mejoras de un solo uso** y **mejoras por niveles** (puntuación, enfriamiento, duración). La lógica está en `js/data.js`.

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
| `dragon_homing_ricochet` | 25,000 | — | [Baby Dragon](Ship-Dragon): efecto descrito en el texto de `upgDragonHomingDesc` |
| `joker_kill_coins` | 50,000 | — | [Joker](Ship-Joker): 100 monedas cada 10 destrucciones ([Mech-Joker-Kill-Coins](Mech-Joker-Kill-Coins)) |

### Mejoras por niveles

- **Puntuación** (pestaña General): ×2, ×4, ×6, ×8, ×10. Precios: 50,000 · 150,000 · 400,000 · 800,000 · 1,500,000. Detalles: [Scoring](Scoring).
- **Enfriamiento** (pestaña General, afecta a todas las naves): ÷2, ÷3, ÷4. Precios: 150,000 · 400,000 · 900,000.
- **Duración** (pestaña de Joker y Baby Dragon): +5, +10, +15 s. Precios: 15,000 · 30,000 · 50,000.
- **Diente** (pestaña de Ivory, 49 niveles): sin tiempo extra, cada nivel añade 2 golpes al escudo-diente, hasta 100 golpes. Un nivel cuesta 5,000 × su número.
- **Venta**: recuperas el 75 % del precio del último nivel.

## Desactivar y activar

- Cada mejora de un solo uso comprada se puede **desactivar** sin perderla. Las mejoras por niveles no se desactivan, solo se venden. Desactivada = no activa en el juego.
- **Quitar** una mejora devuelve el 75 % del precio.

## Enlaces

[Scoring](Scoring) · [Cuenta y clasificaciones](Accounts-and-Leaderboards) · [Ship-Phoenix](Ship-Phoenix)
