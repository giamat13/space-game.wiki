# ג׳ין הסופה

![ג׳ין הסופה](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-gale.png)

> נשימת החלל

**רמז במשחק:** הרוח סוחפת אותך — ואז מתהפכת

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 650 |
| צבע | `#8fffe0` |
| גודל | 150 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | אין הגבלה |

## פאזות
- פאזה 1 (מעל 66% HP): `fan`, `turn`, `gust`, `fan`
- פאזה 2 (33%–66%): `twister`, `turn`, `gust`, `fan`
- פאזה 3 (מתחת ל-33%): `turn`, `gust`, `twister`, `turn`, `ring`

## מכניקה
- רוח קבועה (כיוון ראשוני אקראי) מסיטה את הספינה בכל פריים ב-1.5 px (עד 110 px במצב שליטה בעכבר או מגע) ומסיטה כל ירי של הבוס ב-0.55 px לפריים לאותו כיוון.
- `turn`: הרוח נעצרת, הבוס נח 900 ms ללא התקפות, ואז הרוח מתהפכת לכיוון ההפוך והבוס נחשף ל-1000 ms (נזק ×2).
- `fan`: מניפה של 3 עד 5 ירי, פיזור 46, מהירות 3.5.
- `gust`: קיר ירי עם רווח ברוחב 6 מקומות, מהירות 2.9.
- `twister`: ספירלה של 18 ירי, צעד 21, מרווח 60 ms, מהירות 3.4.
- `ring`: טבעת של 9 עד 12 ירי, מהירות 3.2 (רק בפאזה 3).

## איך מנצחים
- חכו ל-`turn`: זה החלון שבו הבוס חשוף ונזקו כפול.
- קחו בחשבון שהרוח מסיטה גם את הירי שלו, והתחשבו בכיוון כשאתם מחפשים את הרווח ב-`gust`.
- אחרי ההיפוך הרוח סוחפת אותך לצד השני, אז אל תישארו צמודים לקיר.

## קישורים
[Bosses](Bosses)

---

# Gale Djinn

![Gale Djinn](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-gale.png)

> Breath of the void

**In-game hint:** The wind drags you — then it turns

| Item | Value |
|---|---|
| First appears at level | 650 |
| Colour | `#8fffe0` |
| Size | 150 px |
| HP factor | ×1 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | none |

## Phases
- Phase 1 (above 66% HP): `fan`, `turn`, `gust`, `fan`
- Phase 2 (33%–66%): `twister`, `turn`, `gust`, `fan`
- Phase 3 (below 33%): `turn`, `gust`, `twister`, `turn`, `ring`

## Mechanic
- A steady wind (random starting direction) pushes your ship 1.5 px every frame (capped at 110 px with pointer or touch control) and shifts every boss shot 0.55 px per frame the same way.
- `turn`: the wind stops, the boss rests for 900 ms with no attacks, then the wind flips to the opposite direction and the boss is exposed for 1000 ms (damage ×2).
- `fan`: a fan of 3 to 5 shots, spread 46, speed 3.5.
- `gust`: a wall of shots with a gap 6 slots wide, speed 2.9.
- `twister`: a spiral of 18 shots, step 21, 60 ms apart, speed 3.4.
- `ring`: a ring of 9 to 12 shots, speed 3.2 (phase 3 only).

## How to beat it
- Wait for `turn`: that is the window where the boss is exposed and takes double damage.
- Remember the wind also bends its shots, so account for the direction when you look for the gap in `gust`.
- After the flip the wind drags you the other way, so do not hug a wall.

## Links
[Bosses](Bosses)

---

# جنّي العاصفة

![جنّي العاصفة](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-gale.png)

> نَفَس الفضاء

**تلميح في اللعبة:** الريح تسحبك — ثم تنقلب

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 650 |
| اللون | `#8fffe0` |
| الحجم | 150 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | بلا قيود |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `fan`, `turn`, `gust`, `fan`
- الطور 2 (33%–66%): `twister`, `turn`, `gust`, `fan`
- الطور 3 (تحت 33%): `turn`, `gust`, `twister`, `turn`, `ring`

## الآلية
- ريح ثابتة (اتجاه البداية عشوائي) تدفع سفينتك 1.5 px في كل إطار (بحد أقصى 110 px عند التحكم بالمؤشر أو اللمس) وتزيح كل طلقات الزعيم 0.55 px في الإطار نحو الاتجاه نفسه.
- `turn`: تتوقف الريح، ويستريح الزعيم 900 ms دون هجمات، ثم ينقلب اتجاه الريح ويصبح الزعيم مكشوفًا 1000 ms (ضرر ×2).
- `fan`: مروحة من 3 إلى 5 طلقات، انتشار 46، سرعة 3.5.
- `gust`: جدار من الطلقات بفجوة عرضها 6 خانات، سرعة 2.9.
- `twister`: حلزون من 18 طلقة، خطوة 21، بفارق 60 ms، سرعة 3.4.
- `ring`: حلقة من 9 إلى 12 طلقة، سرعة 3.2 (في الطور 3 فقط).

## كيف تهزمه
- انتظر `turn`: هذه هي النافذة التي يكون فيها الزعيم مكشوفًا ويتلقى ضررًا مضاعفًا.
- تذكّر أن الريح تحرف طلقاته أيضًا، فراعِ الاتجاه حين تبحث عن الفجوة في `gust`.
- بعد الانقلاب تسحبك الريح إلى الجهة الأخرى، فلا تلتصق بالجدار.

## روابط
[Bosses](Bosses)

---

# Джинн Шторма

![Джинн Шторма](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-gale.png)

> Дыхание космоса

**Подсказка в игре:** Ветер сносит — а потом меняется

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 650 |
| Цвет | `#8fffe0` |
| Размер | 150 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | без ограничений |

## Фазы
- Фаза 1 (выше 66% HP): `fan`, `turn`, `gust`, `fan`
- Фаза 2 (33%–66%): `twister`, `turn`, `gust`, `fan`
- Фаза 3 (ниже 33%): `turn`, `gust`, `twister`, `turn`, `ring`

## Механика
- Постоянный ветер (начальное направление случайное) сдвигает ваш корабль на 1.5 px за кадр (не более 110 px при управлении указателем или касанием) и так же сдвигает каждый выстрел босса на 0.55 px за кадр.
- `turn`: ветер стихает, босс 900 ms отдыхает без атак, затем ветер меняет направление на противоположное, а босс открыт 1000 ms (урон ×2).
- `fan`: веер из 3–5 выстрелов, разброс 46, скорость 3.5.
- `gust`: стена выстрелов с проходом шириной 6 ячеек, скорость 2.9.
- `twister`: спираль из 18 выстрелов, шаг 21, интервал 60 ms, скорость 3.4.
- `ring`: кольцо из 9–12 выстрелов, скорость 3.2 (только в фазе 3).

## Как победить
- Ждите `turn`: в этот момент босс открыт и получает двойной урон.
- Помните, что ветер сносит и его выстрелы, поэтому учитывайте направление, когда ищете проход в `gust`.
- После смены ветер несёт вас в другую сторону, так что не прижимайтесь к стене.

## Ссылки
[Bosses](Bosses)

---

# Djinn des Vents

![Djinn des Vents](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-gale.png)

> Souffle du vide

**Indice en jeu :** Le vent t’emporte — puis il tourne

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 650 |
| Couleur | `#8fffe0` |
| Taille | 150 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune restriction |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `fan`, `turn`, `gust`, `fan`
- Phase 2 (33 %–66 %) : `twister`, `turn`, `gust`, `fan`
- Phase 3 (en dessous de 33 %) : `turn`, `gust`, `twister`, `turn`, `ring`

## Mécanique
- Un vent constant (direction de départ aléatoire) pousse ton vaisseau de 1.5 px par image (plafonné à 110 px avec le pointeur ou le tactile) et décale chaque tir du boss de 0.55 px par image dans le même sens.
- `turn` : le vent s’arrête, le boss se repose 900 ms sans attaquer, puis le vent s’inverse et le boss est exposé pendant 1000 ms (dégâts ×2).
- `fan` : un éventail de 3 à 5 tirs, écart 46, vitesse 3.5.
- `gust` : un mur de tirs avec un passage large de 6 cases, vitesse 2.9.
- `twister` : une spirale de 18 tirs, pas 21, espacés de 60 ms, vitesse 3.4.
- `ring` : un anneau de 9 à 12 tirs, vitesse 3.2 (phase 3 uniquement).

## Comment le vaincre
- Attends `turn` : c’est la fenêtre où le boss est exposé et subit le double de dégâts.
- Rappelle-toi que le vent dévie aussi ses tirs : tiens-en compte pour trouver le passage dans `gust`.
- Après l’inversion, le vent t’emporte de l’autre côté, ne reste donc pas collé au mur.

## Liens
[Bosses](Bosses)

---

# Genio del Vendaval

![Genio del Vendaval](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-gale.png)

> Aliento del vacío

**Pista en el juego:** El viento te arrastra y luego gira

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 650 |
| Color | `#8fffe0` |
| Tamaño | 150 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | sin restricción |

## Fases
- Fase 1 (por encima del 66 % de HP): `fan`, `turn`, `gust`, `fan`
- Fase 2 (33 %–66 %): `twister`, `turn`, `gust`, `fan`
- Fase 3 (por debajo del 33 %): `turn`, `gust`, `twister`, `turn`, `ring`

## Mecánica
- Un viento constante (dirección inicial aleatoria) empuja tu nave 1.5 px por fotograma (con tope de 110 px con puntero o toque) y desplaza cada disparo del jefe 0.55 px por fotograma en la misma dirección.
- `turn`: el viento se detiene, el jefe descansa 900 ms sin atacar, luego el viento se invierte y el jefe queda expuesto 1000 ms (daño ×2).
- `fan`: un abanico de 3 a 5 disparos, apertura 46, velocidad 3.5.
- `gust`: un muro de disparos con un hueco de 6 casillas de ancho, velocidad 2.9.
- `twister`: una espiral de 18 disparos, paso 21, separados 60 ms, velocidad 3.4.
- `ring`: un anillo de 9 a 12 disparos, velocidad 3.2 (solo en la fase 3).

## Cómo vencerlo
- Espera a `turn`: es la ventana en que el jefe está expuesto y recibe doble daño.
- Recuerda que el viento también desvía sus disparos, así que cuéntalo al buscar el hueco en `gust`.
- Tras el giro el viento te arrastra al otro lado, así que no te pegues a una pared.

## Enlaces
[Bosses](Bosses)
