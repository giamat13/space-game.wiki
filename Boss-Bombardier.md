# המפציץ

![המפציץ](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-bombardier.png)

> גשם של ברזל

**רמז במשחק:** פוצץ את המוקשים שלו לידו

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 200 |
| צבע | `#c7d36a` |
| גודל | 170 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | `mines` |

## פאזות
- פאזה 1 (מעל 66% HP): `mines`, `fan`, `mines`
- פאזה 2 (33%–66%): `mines`, `carpet`, `fan`, `mines`
- פאזה 3 (מתחת ל-33%): `mines`, `carpet`, `mines`, `ring`, `fan`

## מכניקה
- **פגיעות ישירות:** כל פגיעה ישירה בבוס גורמת רק ×0.22 מהנזק.
- **`mines`:** 2 + מספר הפאזה מוקשים (3 / 4 / 5), אחד כל 240 ms. מוקש נעצר 20–90 px מתחת לבוס, ואחרי 4200 ms הוא שוקע לכיוון תחתית המסך. הוא נעלם אחרי 12000 ms.
- המוקש מתפוצץ כשיורים בו, או 650 ms אחרי שהספינה התקרבה אליו למרחק 76 px. רדיוס הפיצוץ 95 px, נזק 45 לספינה.
- פיצוץ מוקש במרחק של עד 190 px ממרכז הבוס פוגע בבוס ב-6.2% מה-HP המקסימלי שלו.
- **`fan`:** 3–5 יריות (+1 לכל דרגת עלייה), פיזור 44°, מהירות 3.5.
- **`ring`:** 10 יריות, מהירות 3.2.
- **`carpet`:** 4 מטאורים, אחד כל 260 ms, פרוסים לרוחב המסך. לכל אחד אזהרה של 850 ms ונזק 60.

## איך מנצחים
- אל תירה בבוס עצמו. חכה שמוקש יתקרב אליו וירה במוקש.
- המוקשים עוצרים מתחת לבוס, אז הם קרובים אליו בדיוק ברגע הנכון. אחרי 4200 ms הם שוקעים, ואז הפיצוץ כבר רחוק מדי.
- שמור מרחק של יותר מ-76 px מכל מוקש שלא ירית בו, כדי שלא יידלק לך.

## קישורים
[בוסים](Bosses) · [Mut-Mines](Mut-Mines)

---

# Bombardier

![Bombardier](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-bombardier.png)

> Rain of iron

**In-game hint:** Blow up its mines right next to it

| Item | Value |
|---|---|
| First appears at level | 200 |
| Colour | `#c7d36a` |
| Size | 170 px |
| HP factor | ×1 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | `mines` |

## Phases
- Phase 1 (above 66% HP): `mines`, `fan`, `mines`
- Phase 2 (33%–66%): `mines`, `carpet`, `fan`, `mines`
- Phase 3 (below 33%): `mines`, `carpet`, `mines`, `ring`, `fan`

## Mechanic
- **Direct hits:** every direct hit on the boss deals only ×0.22 damage.
- **`mines`:** 2 + phase number mines (3 / 4 / 5), one every 240 ms. A mine stops 20–90 px below the boss, and after 4200 ms it sinks toward the bottom of the screen. It disappears after 12000 ms.
- A mine explodes when shot, or 650 ms after the ship comes within 76 px of it. Blast radius 95 px, 45 damage to the ship.
- A mine blast within 190 px of the boss centre hits the boss for 6.2% of its max HP.
- **`fan`:** 3–5 shots (+1 per ascension tier), spread 44°, speed 3.5.
- **`ring`:** 10 shots, speed 3.2.
- **`carpet`:** 4 meteors, one every 260 ms, spread across the screen width. Each has an 850 ms warning and deals 60 damage.

## How to beat it
- Do not shoot the boss itself. Wait for a mine to get close to it and shoot the mine.
- Mines stop right under the boss, so they are next to it at the right moment. After 4200 ms they sink, and the blast is too far away.
- Stay more than 76 px away from any mine you did not shoot, so it does not light its fuse.

## Links
[Bosses](Bosses) · [Mut-Mines](Mut-Mines)

---

# القاذف

![القاذف](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-bombardier.png)

> مطر من حديد

**تلميح في اللعبة:** فجّر ألغامه بجانبه

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 200 |
| اللون | `#c7d36a` |
| الحجم | 170 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | `mines` |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `mines`, `fan`, `mines`
- الطور 2 (33%–66%): `mines`, `carpet`, `fan`, `mines`
- الطور 3 (تحت 33%): `mines`, `carpet`, `mines`, `ring`, `fan`

## الآلية
- **الإصابات المباشرة:** كل إصابة مباشرة للزعيم تسبب ×0.22 فقط من الضرر.
- **`mines`:** 2 + رقم الطور من الألغام (3 / 4 / 5)، لغم كل 240 ms. يتوقف اللغم على بعد 20–90 px تحت الزعيم، وبعد 4200 ms يغوص نحو أسفل الشاشة. ويختفي بعد 12000 ms.
- ينفجر اللغم عند إطلاق النار عليه، أو بعد 650 ms من اقتراب السفينة منه إلى مسافة 76 px. نصف قطر الانفجار 95 px والضرر 45 للسفينة.
- انفجار لغم على بعد 190 px أو أقل من مركز الزعيم يصيبه بنسبة 6.2% من صحته القصوى.
- **`fan`:** 3–5 طلقات (+1 لكل مستوى صعود)، انتشار 44°، السرعة 3.5.
- **`ring`:** 10 طلقات، السرعة 3.2.
- **`carpet`:** 4 نيازك، نيزك كل 260 ms، موزعة على عرض الشاشة. لكل منها تحذير 850 ms وضرر 60.

## كيف تهزمه
- لا تطلق النار على الزعيم نفسه. انتظر اقتراب لغم منه ثم أطلق على اللغم.
- تتوقف الألغام تحت الزعيم مباشرة، فتكون بجانبه في اللحظة المناسبة. بعد 4200 ms تغوص ويصبح الانفجار بعيدًا جدًا.
- ابتعد أكثر من 76 px عن أي لغم لم تطلق عليه، حتى لا يشتعل فتيله.

## روابط
[Bosses](Bosses) · [Mut-Mines](Mut-Mines)

---

# Бомбардир

![Бомбардир](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-bombardier.png)

> Железный дождь

**Подсказка в игре:** Взрывай его мины рядом с ним

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 200 |
| Цвет | `#c7d36a` |
| Размер | 170 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | `mines` |

## Фазы
- Фаза 1 (выше 66% HP): `mines`, `fan`, `mines`
- Фаза 2 (33%–66%): `mines`, `carpet`, `fan`, `mines`
- Фаза 3 (ниже 33%): `mines`, `carpet`, `mines`, `ring`, `fan`

## Механика
- **Прямые попадания:** каждое прямое попадание по боссу наносит лишь ×0.22 урона.
- **`mines`:** 2 + номер фазы мин (3 / 4 / 5), одна каждые 240 ms. Мина останавливается на 20–90 px под боссом, а через 4200 ms опускается к низу экрана. Через 12000 ms она исчезает.
- Мина взрывается, если по ней выстрелить, или через 650 ms после того, как корабль подошёл к ней на 76 px. Радиус взрыва 95 px, урон кораблю 45.
- Взрыв мины в пределах 190 px от центра босса наносит ему 6.2% от максимального HP.
- **`fan`:** 3–5 выстрелов (+1 за каждый уровень возвышения), разброс 44°, скорость 3.5.
- **`ring`:** 10 выстрелов, скорость 3.2.
- **`carpet`:** 4 метеора, по одному каждые 260 ms, по всей ширине экрана. У каждого предупреждение 850 ms и урон 60.

## Как победить
- Не стреляй по самому боссу. Подожди, пока мина окажется рядом с ним, и стреляй по мине.
- Мины останавливаются прямо под боссом, поэтому в нужный момент они рядом с ним. Через 4200 ms они опускаются, и взрыв оказывается слишком далеко.
- Держись дальше 76 px от любой мины, по которой не стрелял, чтобы не зажечь её запал.

## Ссылки
[Bosses](Bosses) · [Mut-Mines](Mut-Mines)

---

# Bombardier

![Bombardier](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-bombardier.png)

> Pluie de fer

**Indice en jeu :** Fais exploser ses mines près de lui

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 200 |
| Couleur | `#c7d36a` |
| Taille | 170 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | `mines` |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `mines`, `fan`, `mines`
- Phase 2 (33 %–66 %) : `mines`, `carpet`, `fan`, `mines`
- Phase 3 (en dessous de 33 %) : `mines`, `carpet`, `mines`, `ring`, `fan`

## Mécanique
- **Tirs directs :** chaque tir direct sur le boss n’inflige que ×0.22 de dégâts.
- **`mines` :** 2 + numéro de phase mines (3 / 4 / 5), une toutes les 240 ms. Une mine s’arrête 20–90 px sous le boss, puis après 4200 ms elle descend vers le bas de l’écran. Elle disparaît après 12000 ms.
- Une mine explose si on lui tire dessus, ou 650 ms après que le vaisseau s’est approché à 76 px. Rayon d’explosion 95 px, 45 dégâts au vaisseau.
- Une explosion de mine à moins de 190 px du centre du boss lui inflige 6.2 % de ses PV max.
- **`fan` :** 3–5 tirs (+1 par niveau d’élévation), dispersion 44°, vitesse 3.5.
- **`ring` :** 10 tirs, vitesse 3.2.
- **`carpet` :** 4 météores, un toutes les 260 ms, répartis sur la largeur de l’écran. Chacun a un avertissement de 850 ms et inflige 60 dégâts.

## Comment le vaincre
- Ne tire pas sur le boss lui-même. Attends qu’une mine s’approche de lui et tire sur la mine.
- Les mines s’arrêtent juste sous le boss, donc elles sont près de lui au bon moment. Après 4200 ms elles descendent et l’explosion est trop loin.
- Reste à plus de 76 px de toute mine sur laquelle tu n’as pas tiré, pour qu’elle n’allume pas sa mèche.

## Liens
[Bosses](Bosses) · [Mut-Mines](Mut-Mines)

---

# Bombardero

![Bombardero](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-bombardier.png)

> Lluvia de hierro

**Pista en el juego:** Explota sus minas junto a él

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 200 |
| Color | `#c7d36a` |
| Tamaño | 170 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | `mines` |

## Fases
- Fase 1 (por encima del 66 % de HP): `mines`, `fan`, `mines`
- Fase 2 (33 %–66 %): `mines`, `carpet`, `fan`, `mines`
- Fase 3 (por debajo del 33 %): `mines`, `carpet`, `mines`, `ring`, `fan`

## Mecánica
- **Impactos directos:** cada impacto directo al jefe solo causa ×0.22 de daño.
- **`mines`:** 2 + número de fase minas (3 / 4 / 5), una cada 240 ms. Una mina se detiene 20–90 px bajo el jefe y, tras 4200 ms, se hunde hacia el fondo de la pantalla. Desaparece tras 12000 ms.
- Una mina explota si se le dispara, o 650 ms después de que la nave se acerque a 76 px. Radio de explosión 95 px, 45 de daño a la nave.
- La explosión de una mina a menos de 190 px del centro del jefe le quita el 6.2 % de su HP máximo.
- **`fan`:** 3–5 disparos (+1 por nivel de ascenso), dispersión 44°, velocidad 3.5.
- **`ring`:** 10 disparos, velocidad 3.2.
- **`carpet`:** 4 meteoros, uno cada 260 ms, repartidos por el ancho de la pantalla. Cada uno tiene un aviso de 850 ms y causa 60 de daño.

## Cómo vencerlo
- No dispares al jefe mismo. Espera a que una mina se acerque a él y dispara a la mina.
- Las minas se detienen justo bajo el jefe, así que están junto a él en el momento adecuado. Tras 4200 ms se hunden y la explosión queda demasiado lejos.
- Mantente a más de 76 px de cualquier mina a la que no hayas disparado, para que no encienda su mecha.

## Enlaces
[Bosses](Bosses) · [Mut-Mines](Mut-Mines)
