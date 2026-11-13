# נחש הריק

![נחש הריק](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-serpent.png)

> אורך ללא סוף

**רמז במשחק:** רק הראש נפגע

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 175 |
| צבע | `#3bd96b` |
| גודל | 96 px |
| מכפיל HP | ×0.7 |
| הפסקה בסיסית בין התקפות | 1400 ms |
| טריקים שהוא לא לוקח בעלייה | אין הגבלה |

## פאזות
- פאזה 1 (מעל 66% HP): `spit`, `scales`, `spit`
- פאזה 2 (33%–66%): `spit`, `scales`, `dive`, `spit`
- פאזה 3 (מתחת ל-33%): `dive`, `scales`, `spit`, `dive`, `ring`

## מכניקה
- גוף: 7 מקטעים שעוקבים אחרי הראש. לכל מקטע HP של 4 × עוצמת הספינה, והוא חוסם את הירי שלך. השמדת מקטע פוגעת בבוס ב-2.5% מה-HP המרבי שלו.
- `spit`: מניפת ירי ארסי, 3 כדורים (+2 לפי ההתקדמות), פיזור 34°, מהירות 3.7.
- `ring`: טבעת של 11 כדורים ארסיים, מהירות 3.4.
- `scales`: המקטעים יורים ישר למטה, אחד כל 170 ms, עד min(מקטעים שנותרו, 4 + פאזה) כדורים, מהירות 3.3.
- `dive`: סימון ברוחב 96 px על מיקומך. אחרי 900 ms הנחש צולל, וב-1320 ms הוא מתנגש. נזק 85 אם אתה במרחק של פחות מ-54 px ממרכזו. אחר כך הוא חשוף 1000 ms (נזק ×2).

## איך מנצחים
- הירי נחסם על ידי המקטעים, אז הזז את הספינה כדי לפתוח קו אל הראש או להשמיד מקטעים.
- ב-`dive` צא מהסימון לפני שחולפות 1320 ms.
- אחרי הצלילה הראש חשוף 1000 ms, אז זה זמן טוב לירות בו.

## קישורים
[Bosses](Bosses)

---

# Void Serpent

![Void Serpent](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-serpent.png)

> Length without end

**In-game hint:** Only the head can be hurt

| Item | Value |
|---|---|
| First appears at level | 175 |
| Colour | `#3bd96b` |
| Size | 96 px |
| HP factor | ×0.7 |
| Base pause between attacks | 1400 ms |
| Tricks it never borrows (when ascended) | none |

## Phases
- Phase 1 (above 66% HP): `spit`, `scales`, `spit`
- Phase 2 (33%–66%): `spit`, `scales`, `dive`, `spit`
- Phase 3 (below 33%): `dive`, `scales`, `spit`, `dive`, `ring`

## Mechanic
- Body: 7 segments that follow the head. Each segment has 4 × ship power HP and blocks your shots. Destroying a segment hurts the boss for 2.5% of its max HP.
- `spit`: a fan of venom shots, 3 shots (+2 scaled with progression), spread 34°, speed 3.7.
- `ring`: a ring of 11 venom shots, speed 3.4.
- `scales`: the segments fire straight down, one every 170 ms, up to min(segments left, 4 + phase) shots, speed 3.3.
- `dive`: a 96 px marker on your position. After 900 ms the serpent dives, and at 1320 ms it slams down. 85 damage if you are within 54 px of its centre. Afterwards it is exposed for 1000 ms (damage ×2).

## How to beat it
- Segments block your shots, so move to open a line to the head or to destroy segments.
- On `dive`, leave the marker before 1320 ms have passed.
- After the dive the head is exposed for 1000 ms, a good time to shoot it.

## Links
[Bosses](Bosses)

---

# أفعى الفراغ

![أفعى الفراغ](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-serpent.png)

> طول بلا نهاية

**تلميح في اللعبة:** الرأس فقط يتضرر

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 175 |
| اللون | `#3bd96b` |
| الحجم | 96 px |
| معامل الصحة | ×0.7 |
| الوقفة الأساسية بين الهجمات | 1400 ms |
| حيل لا يستعيرها (عند الصعود) | بلا قيود |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `spit`, `scales`, `spit`
- الطور 2 (33%–66%): `spit`, `scales`, `dive`, `spit`
- الطور 3 (تحت 33%): `dive`, `scales`, `spit`, `dive`, `ring`

## الآلية
- الجسم: 7 مقاطع تتبع الرأس. لكل مقطع صحة تساوي 4 × قوة السفينة، وهو يحجب طلقاتك. تدمير مقطع يضر الزعيم بنسبة 2.5% من صحته القصوى.
- `spit`: مروحة من الطلقات السامة، 3 طلقات (+2 بحسب التقدم)، انتشار 34°، السرعة 3.7.
- `ring`: حلقة من 11 طلقة سامة، السرعة 3.4.
- `scales`: تطلق المقاطع النار نحو الأسفل مباشرة، طلقة كل 170 ms، حتى min(المقاطع المتبقية، 4 + الطور) طلقات، السرعة 3.3.
- `dive`: علامة بعرض 96 px عند موقعك. بعد 900 ms تنقض الأفعى، وعند 1320 ms تضرب الأرض. ضرر 85 إن كنت على بعد أقل من 54 px من مركزها. بعد ذلك تنكشف 1000 ms (الضرر ×2).

## كيف تهزمه
- المقاطع تحجب طلقاتك، لذا تحرك لتفتح خطاً إلى الرأس أو لتدمّر المقاطع.
- عند `dive` اخرج من العلامة قبل مرور 1320 ms.
- بعد الانقضاض ينكشف الرأس 1000 ms، وهذا وقت مناسب لإطلاق النار عليه.

## روابط
[Bosses](Bosses)

---

# Змей Пустоты

![Змей Пустоты](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-serpent.png)

> Длина без конца

**Подсказка в игре:** Уязвима только голова

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 175 |
| Цвет | `#3bd96b` |
| Размер | 96 px |
| Множитель HP | ×0.7 |
| Базовая пауза между атаками | 1400 ms |
| Приёмы, которые он не заимствует (при возвышении) | без ограничений |

## Фазы
- Фаза 1 (выше 66% HP): `spit`, `scales`, `spit`
- Фаза 2 (33%–66%): `spit`, `scales`, `dive`, `spit`
- Фаза 3 (ниже 33%): `dive`, `scales`, `spit`, `dive`, `ring`

## Механика
- Тело: 7 сегментов, следующих за головой. У каждого сегмента 4 × мощность корабля HP, и он блокирует ваши выстрелы. Уничтожение сегмента наносит боссу 2.5% от его максимума HP.
- `spit`: веер ядовитых выстрелов, 3 снаряда (+2 по мере прогресса), разброс 34°, скорость 3.7.
- `ring`: кольцо из 11 ядовитых выстрелов, скорость 3.4.
- `scales`: сегменты стреляют строго вниз, один выстрел каждые 170 ms, до min(оставшиеся сегменты, 4 + фаза) выстрелов, скорость 3.3.
- `dive`: метка шириной 96 px на вашей позиции. Через 900 ms змей ныряет, а на 1320 ms бьёт в пол. Урон 85, если вы ближе 54 px к его центру. После этого он уязвим 1000 ms (урон ×2).

## Как победить
- Сегменты блокируют выстрелы, поэтому двигайтесь, чтобы открыть линию к голове или уничтожать сегменты.
- При `dive` уйдите с метки до истечения 1320 ms.
- После нырка голова уязвима 1000 ms, это хороший момент для стрельбы.

## Ссылки
[Bosses](Bosses)

---

# Serpent du Vide

![Serpent du Vide](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-serpent.png)

> Longueur sans fin

**Indice en jeu :** Seule la tête est vulnérable

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 175 |
| Couleur | `#3bd96b` |
| Taille | 96 px |
| Multiplicateur de PV | ×0.7 |
| Pause de base entre attaques | 1400 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune restriction |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `spit`, `scales`, `spit`
- Phase 2 (33 %–66 %) : `spit`, `scales`, `dive`, `spit`
- Phase 3 (en dessous de 33 %) : `dive`, `scales`, `spit`, `dive`, `ring`

## Mécanique
- Corps : 7 segments qui suivent la tête. Chaque segment a 4 × la puissance du vaisseau en PV et bloque vos tirs. Détruire un segment inflige 2.5 % de ses PV max au boss.
- `spit` : un éventail de tirs venimeux, 3 tirs (+2 selon la progression), écartement 34°, vitesse 3.7.
- `ring` : un anneau de 11 tirs venimeux, vitesse 3.4.
- `scales` : les segments tirent droit vers le bas, un tir toutes les 170 ms, jusqu’à min(segments restants, 4 + phase) tirs, vitesse 3.3.
- `dive` : un repère de 96 px sur votre position. Après 900 ms le serpent plonge, et à 1320 ms il s’écrase. 85 dégâts si vous êtes à moins de 54 px de son centre. Ensuite il est exposé 1000 ms (dégâts ×2).

## Comment le vaincre
- Les segments bloquent vos tirs : déplacez-vous pour ouvrir une ligne vers la tête ou détruire des segments.
- Pendant `dive`, quittez le repère avant la fin des 1320 ms.
- Après le plongeon, la tête est exposée 1000 ms, c’est le bon moment pour tirer.

## Liens
[Bosses](Bosses)

---

# Serpiente del Vacío

![Serpiente del Vacío](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-serpent.png)

> Largo sin fin

**Pista en el juego:** Solo la cabeza recibe daño

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 175 |
| Color | `#3bd96b` |
| Tamaño | 96 px |
| Factor de HP | ×0.7 |
| Pausa base entre ataques | 1400 ms |
| Trucos que nunca toma prestados (si asciende) | sin restricción |

## Fases
- Fase 1 (por encima del 66 % de HP): `spit`, `scales`, `spit`
- Fase 2 (33 %–66 %): `spit`, `scales`, `dive`, `spit`
- Fase 3 (por debajo del 33 %): `dive`, `scales`, `spit`, `dive`, `ring`

## Mecánica
- Cuerpo: 7 segmentos que siguen a la cabeza. Cada segmento tiene 4 × la potencia de la nave en HP y bloquea tus disparos. Destruir un segmento daña al jefe un 2.5 % de su HP máximo.
- `spit`: un abanico de disparos venenosos, 3 disparos (+2 según el progreso), apertura 34°, velocidad 3.7.
- `ring`: un anillo de 11 disparos venenosos, velocidad 3.4.
- `scales`: los segmentos disparan hacia abajo, un disparo cada 170 ms, hasta min(segmentos restantes, 4 + fase) disparos, velocidad 3.3.
- `dive`: una marca de 96 px en tu posición. A los 900 ms la serpiente se lanza, y a los 1320 ms se estrella. 85 de daño si estás a menos de 54 px de su centro. Después queda expuesta 1000 ms (daño ×2).

## Cómo vencerlo
- Los segmentos bloquean tus disparos: muévete para abrir una línea hacia la cabeza o para destruir segmentos.
- En `dive`, sal de la marca antes de que pasen 1320 ms.
- Tras la embestida la cabeza queda expuesta 1000 ms, buen momento para disparar.

## Enlaces
[Bosses](Bosses)
