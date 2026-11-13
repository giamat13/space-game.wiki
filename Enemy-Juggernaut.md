# ג'אגרנאוט (Juggernaut)

![ג'אגרנאוט (Juggernaut)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-juggernaut.png)

מופיע משלב 600. שריון כבד שמונע נזק גדול בפגיעה בודדת.

| נתון | ערך |
|---|---|
| HP בסיס | 26 |
| מהירות | 0.32 |
| קצב ירי | 1900 ms |
| נקודות | 800 |
| תחמושת בהריגה | 6 |
| ריפוי בהריגה | 120 |
| גודל | 78 px |

## מנגנון השריון

- **כל פגיעה מוגבלת ל-1.6 נזק.** מכפיל הנזק הוא `min(1, 1.6 / bulletDamage)`, כך שהנזק בפועל הוא `min(damage, 1.6)`.
- כדור בנזק 1 פוגע במלואו. כדור בנזק 5 פוגע בדיוק כמו כדור בנזק 1.6.
- המשמעות: כדור כבד לא עושה יותר מ-1.6. כדורים קטנים ורצופים מכניסים את מלוא הנזק שלהם בכל פגיעה.

## יריה

חמישה כדורים בזוויות של -30, -15, 0, 15 ו-30 מעלות. נזק 16, מהירות 3.8.

## טיפים

- אל תסתמכו על כדור גדול אחד. הוא לא יעשה יותר מ-1.6 נזק.
- הוא איטי מאוד, ולכן אפשר להתמקם מתחתיו ולירות בקצב קבוע.

## קישורים

[אויבים](Enemies) · [עלוקה](Enemy-Leech) · [יכולת: אש הדרקון](Ability-Dragon-Inferno)

---

# Juggernaut

![Juggernaut](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-juggernaut.png)

Appears from level 600. Heavy armour that stops big damage from a single hit.

| Stat | Value |
|---|---|
| Base HP | 26 |
| Speed | 0.32 |
| Fire interval | 1900 ms |
| Points | 800 |
| Ammo on kill | 6 |
| Heal on kill | 120 |
| Size | 78 px |

## Armour mechanic

- **Each hit is capped at 1.6 damage.** The damage multiplier is `min(1, 1.6 / bulletDamage)`, so the actual damage is `min(damage, 1.6)`.
- A bullet of damage 1 hits at full strength. A bullet of damage 5 hits exactly like a bullet of damage 1.6.
- Meaning: a heavy bullet does no more than 1.6. Small, rapid bullets deliver their full damage on each hit.

## Shot

Five bullets at -30, -15, 0, 15 and 30 degrees. Damage 16, speed 3.8.

## Tips

- Do not rely on one big bullet. It will not do more than 1.6 damage.
- It is very slow, so you can position yourself below it and fire at a steady rate.

## Links

[Enemies](Enemies) · [Leech](Enemy-Leech) · [Ability: Dragon Inferno](Ability-Dragon-Inferno)

---

# الجبار (Juggernaut)

![الجبار (Juggernaut)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-juggernaut.png)

يظهر من المرحلة 600. درع ثقيل يمنع الضرر الكبير من إصابة واحدة.

| الخاصية | القيمة |
|---|---|
| نقاط الصحة الأساسية | 26 |
| السرعة | 0.32 |
| فاصل الإطلاق | 1900 ms |
| النقاط | 800 |
| الذخيرة عند القتل | 6 |
| الشفاء عند القتل | 120 |
| الحجم | 78 px |

## آلية الدرع

- **كل إصابة محدودة بـ 1.6 ضرر.** مضاعف الضرر هو `min(1, 1.6 / bulletDamage)`، لذا الضرر الفعلي هو `min(damage, 1.6)`.
- طلقة بضرر 1 تصيب بقوتها الكاملة. طلقة بضرر 5 تصيب تمامًا مثل طلقة بضرر 1.6.
- المعنى: الطلقة الثقيلة لا تسبب أكثر من 1.6. الطلقات الصغيرة والمتتالية تسلّم ضررها الكامل في كل إصابة.

## الإطلاق

خمس طلقات بزوايا -30 و-15 و0 و15 و30 درجة. ضرر 16، سرعة 3.8.

## نصائح

- لا تعتمد على طلقة كبيرة واحدة. لن تسبب أكثر من 1.6 ضرر.
- إنه بطيء جدًا، لذا يمكنك التموضع تحته وإطلاق النار بوتيرة ثابتة.

## روابط

[الأعداء](Enemies) · [العلقة](Enemy-Leech) · [التنين: الجحيم](Ability-Dragon-Inferno)

---

# Джаггернаут (Juggernaut)

![Джаггернаут (Juggernaut)](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-juggernaut.png)

Появляется с уровня 600. Тяжёлая броня не даёт нанести большой урон одним попаданием.

| Параметр | Значение |
|---|---|
| Базовое HP | 26 |
| Скорость | 0.32 |
| Интервал стрельбы | 1900 ms |
| Очки | 800 |
| Патроны за убийство | 6 |
| Лечение за убийство | 120 |
| Размер | 78 px |

## Механика брони

- **Каждое попадание ограничено 1.6 урона.** Множитель урона: `min(1, 1.6 / bulletDamage)`, поэтому фактический урон: `min(damage, 1.6)`.
- Пуля с уроном 1 попадает в полную силу. Пуля с уроном 5 попадает так же, как пуля с уроном 1.6.
- Итог: тяжёлая пуля не наносит больше 1.6. Частые слабые пули наносят полный урон при каждом попадании.

## Выстрел

Пять пуль под углами -30, -15, 0, 15 и 30 градусов. Урон 16, скорость 3.8.

## Советы

- Не полагайтесь на одну большую пулю. Она не нанесёт больше 1.6 урона.
- Он очень медленный, поэтому можно встать под ним и стрелять ровным темпом.

## Ссылки

[Враги](Enemies) · [Пиявка](Enemy-Leech) · [Способность: Драконье пламя](Ability-Dragon-Inferno)

---

# Juggernaut

![Juggernaut](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-juggernaut.png)

Apparaît au niveau 600. Blindage lourd qui empêche les gros dégâts en un seul impact.

| Donnée | Valeur |
|---|---|
| PV de base | 26 |
| Vitesse | 0.32 |
| Intervalle de tir | 1900 ms |
| Points | 800 |
| Munitions à la destruction | 6 |
| Soin à la destruction | 120 |
| Taille | 78 px |

## Mécanique du blindage

- **Chaque impact est limité à 1,6 dégât.** Le multiplicateur est `min(1, 1.6 / bulletDamage)`, donc les dégâts réels sont `min(damage, 1.6)`.
- Un projectile de 1 dégât touche à pleine puissance. Un projectile de 5 dégâts touche exactement comme un projectile de 1,6.
- En clair : un projectile lourd ne fait pas plus de 1,6. Les petits projectiles rapides infligent leurs dégâts complets à chaque impact.

## Tir

Cinq projectiles à -30, -15, 0, 15 et 30 degrés. Dégâts 16, vitesse 3.8.

## Conseils

- Ne comptez pas sur un seul gros projectile : il ne fera pas plus de 1,6 dégât.
- Il est très lent : placez-vous sous lui et tirez à cadence régulière.

## Liens

[Ennemis](Enemies) · [Sangsue](Enemy-Leech) · [Capacité : Feu du dragon](Ability-Dragon-Inferno)

---

# Juggernaut

![Juggernaut](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/enemy-juggernaut.png)

Aparece desde el nivel 600. Blindaje pesado que impide que un solo impacto haga mucho daño.

| Dato | Valor |
|---|---|
| HP base | 26 |
| Velocidad | 0.32 |
| Intervalo de disparo | 1900 ms |
| Puntos | 800 |
| Munición al destruir | 6 |
| Curación al destruir | 120 |
| Tamaño | 78 px |

## Mecánica del blindaje

- **Cada impacto está limitado a 1,6 de daño.** El multiplicador es `min(1, 1.6 / bulletDamage)`, así que el daño real es `min(damage, 1.6)`.
- Una bala de daño 1 impacta con toda su fuerza. Una bala de daño 5 impacta igual que una de 1,6.
- En resumen: una bala pesada no hace más de 1,6. Las balas pequeñas y rápidas aplican todo su daño en cada impacto.

## Disparo

Cinco balas a -30, -15, 0, 15 y 30 grados. Daño 16, velocidad 3.8.

## Consejos

- No confíes en una sola bala grande: no hará más de 1,6 de daño.
- Es muy lento, así que puedes colocarte debajo y disparar a un ritmo constante.

## Enlaces

[Enemigos](Enemies) · [Sanguijuela](Enemy-Leech) · [Habilidad: Infierno del dragón](Ability-Dragon-Inferno)
