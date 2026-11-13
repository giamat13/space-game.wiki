# Warden (סוהר)

![Warden (סוהר)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-warden.png)

מופיע משלב 90. יש לו מגן שצריך לשבור לפני שפוגעים בגוף.

| נתון | ערך |
|---|---|
| HP בסיס | 6 |
| מגן | `ceil(5 × hpMult)` פגיעות |
| מהירות | 0.75 |
| קצב ירי | כל 1800 מילישניות |
| נקודות | 260 |
| תחמושת בהריגה | 3 |
| ריפוי בהריגה | 40 |
| גודל | 58 פיקסלים |

## מנגנון המגן

- כל פגיעה בזמן שיש מגן מורידה אותו ב-1, **ללא נזק לגוף**.
- כשהמגן נשבר מופיעה ההודעה "kShieldDown", ורק אז הפגיעות הופכות לנזק רגיל.
- ב-Elite המגן גדל גם הוא (`hpMult` כולל את ×2.5).

## יריה

שלושה כדורים מכוונים בהפרש של 14 פיקסלים זה מזה, מהירות 4.6, נזק 14.

## קישורים

[Enemies](Enemies) · [Enemy-Sniper](Enemy-Sniper) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Warden

![Warden](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-warden.png)

Appears from level 90. It has a shield that must be broken before you can hit the body.

| Stat | Value |
|---|---|
| Base HP | 6 |
| Shield | `ceil(5 × hpMult)` hits |
| Speed | 0.75 |
| Fire interval | every 1800 ms |
| Points | 260 |
| Ammo on kill | 3 |
| Heal on kill | 40 |
| Size | 58 px |

## Shield mechanic

- Every hit while the shield is up removes 1 from it, **with no damage to the body**.
- When the shield breaks, the message `kShieldDown` appears, and only then do hits become normal damage.
- In Elite the shield also grows (`hpMult` includes ×2.5).

## Firing

Three aimed bullets 14 px apart, speed 4.6, damage 14.

## Links

[Enemies](Enemies) · [Enemy-Sniper](Enemy-Sniper) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# الحارس (Warden)

![الحارس (Warden)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-warden.png)

يظهر من المرحلة 90. لديه درع يجب كسره قبل أن تصيب جسده.

| الخاصية | القيمة |
|---|---|
| نقاط الصحة الأساسية | 6 |
| الدرع | `ceil(5 × hpMult)` إصابة |
| السرعة | 0.75 |
| فاصل الإطلاق | كل 1800 ms |
| النقاط | 260 |
| الذخيرة عند القتل | 3 |
| الشفاء عند القتل | 40 |
| الحجم | 58 px |

## آلية الدرع

- كل إصابة أثناء وجود الدرع تُنقص منه 1، **دون أي ضرر للجسم**.
- عند انكسار الدرع تظهر الرسالة `kShieldDown`، وعندها فقط تصبح الإصابات ضررًا عاديًا.
- في النخبة (Elite) يكبر الدرع أيضًا (`hpMult` يشمل ×2.5).

## إطلاق النار

ثلاث رصاصات موجّهة تفصل بينها 14 بكسل، سرعة 4.6، ضرر 14.

## الروابط

[الأعداء](Enemies) · [Enemy-Sniper](Enemy-Sniper) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Страж (Warden)

![Страж (Warden)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-warden.png)

Появляется с уровня 90. У него есть щит, который нужно сломать, прежде чем попадать по корпусу.

| Параметр | Значение |
|---|---|
| Базовое HP | 6 |
| Щит | `ceil(5 × hpMult)` попаданий |
| Скорость | 0.75 |
| Интервал стрельбы | каждые 1800 ms |
| Очки | 260 |
| Патроны за убийство | 3 |
| Лечение за убийство | 40 |
| Размер | 58 px |

## Механика щита

- Каждое попадание, пока есть щит, снимает с него 1, **без урона корпусу**.
- Когда щит ломается, появляется сообщение `kShieldDown`, и только после этого попадания наносят обычный урон.
- В Elite щит тоже растёт (`hpMult` включает ×2.5).

## Стрельба

Три прицельных пули с интервалом 14 px, скорость 4.6, урон 14.

## Ссылки

[Враги](Enemies) · [Enemy-Sniper](Enemy-Sniper) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Gardien (Warden)

![Gardien (Warden)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-warden.png)

Apparaît au niveau 90. Il possède un bouclier qu'il faut briser avant de toucher le corps.

| Donnée | Valeur |
|---|---|
| PV de base | 6 |
| Bouclier | `ceil(5 × hpMult)` impacts |
| Vitesse | 0.75 |
| Intervalle de tir | toutes les 1800 ms |
| Points | 260 |
| Munitions à la destruction | 3 |
| Soin à la destruction | 40 |
| Taille | 58 px |

## Mécanique du bouclier

- Chaque impact pendant que le bouclier est actif lui retire 1, **sans aucun dégât au corps**.
- Quand le bouclier se brise, le message `kShieldDown` apparaît, et seulement alors les impacts deviennent des dégâts normaux.
- En Elite, le bouclier grandit aussi (`hpMult` inclut ×2.5).

## Tir

Trois balles visées espacées de 14 px, vitesse 4.6, dégâts 14.

## Liens

[Ennemis](Enemies) · [Enemy-Sniper](Enemy-Sniper) · [Damage-and-Difficulty](Damage-and-Difficulty)

---

# Guardián (Warden)

![Guardián (Warden)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-warden.png)

Aparece desde el nivel 90. Tiene un escudo que hay que romper antes de poder golpear el cuerpo.

| Dato | Valor |
|---|---|
| HP base | 6 |
| Escudo | `ceil(5 × hpMult)` impactos |
| Velocidad | 0.75 |
| Intervalo de disparo | cada 1800 ms |
| Puntos | 260 |
| Munición al destruir | 3 |
| Curación al destruir | 40 |
| Tamaño | 58 px |

## Mecánica del escudo

- Cada impacto mientras hay escudo le quita 1, **sin daño al cuerpo**.
- Cuando el escudo se rompe aparece el mensaje `kShieldDown`, y solo entonces los impactos pasan a ser daño normal.
- En Elite el escudo también crece (`hpMult` incluye ×2.5).

## Disparo

Tres balas dirigidas separadas 14 px, velocidad 4.6, daño 14.

## Enlaces

[Enemigos](Enemies) · [Enemy-Sniper](Enemy-Sniper) · [Damage-and-Difficulty](Damage-and-Difficulty)
