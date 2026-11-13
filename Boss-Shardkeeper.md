# שומר הרסיסים

![שומר הרסיסים](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-shardkeeper.png)

> הטבעת השבורה

**רמז במשחק:** ירה דרך הרווחים בטבעת

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 600 |
| צבע | `#b9f3ff` |
| גודל | 130 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | `shards` |

## פאזות
- פאזה 1 (מעל 66% HP): `fan`, `throw`, `fan`, `regrow`
- פאזה 2 (33%–66%): `ring`, `throw`, `fan`, `regrow`
- פאזה 3 (מתחת ל-33%): `throw`, `ring`, `regrow`, `throw`, `spiral`

## מכניקה
- טבעת של 6 רסיסים (34 px כל אחד) מקיפה את הבוס ברדיוס של כ-94 px. הרסיסים חוסמים את הירי שלך. כל רסיס נשבר אחרי `3` פגיעות בספינה בסיסית (מתכוונן לפי עוצמת הספינה).
- מהירות הסיבוב גדלה ב-25% בכל פאזה.
- `fan`: מניפה של 3 עד 5 ירי, פיזור 44, מהירות 3.6.
- `ring`: טבעת של 9 עד 12 ירי, מהירות 3.3.
- `spiral`: 16 ירי, צעד 24, מרווח 65 ms, מהירות 3.5.
- `throw`: 1 + מספר הפאזה רסיסים נזרקים אליך, בהפרש של 260 ms ביניהם, מהירות 4.6, נזק 55. הרסיס שנזרק נעלם מהטבעת.
- `regrow`: אם נשארו פחות מ-4 + מספר הפאזה רסיסים, נבנית טבעת חדשה של 5 + מספר הפאזה רסיסים.

## איך מנצחים
- ירו דרך הרווחים בטבעת, או שברו רסיסים כדי להרחיב את הרווחים.
- כל `throw` מקטין את הטבעת, אבל `regrow` יבנה אותה מחדש כשיישארו מעט רסיסים.
- הבוס נע לאורך המסך בתנועה גלית, אז תכננו את הירי לפי המיקום שלו.

## קישורים
[Bosses](Bosses)

---

# Shardkeeper

![Shardkeeper](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-shardkeeper.png)

> The broken ring

**In-game hint:** Shoot through the gaps in the ring

| Item | Value |
|---|---|
| First appears at level | 600 |
| Colour | `#b9f3ff` |
| Size | 130 px |
| HP factor | ×1 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | `shards` |

## Phases
- Phase 1 (above 66% HP): `fan`, `throw`, `fan`, `regrow`
- Phase 2 (33%–66%): `ring`, `throw`, `fan`, `regrow`
- Phase 3 (below 33%): `throw`, `ring`, `regrow`, `throw`, `spiral`

## Mechanic
- A ring of 6 shards (34 px each) circles the boss at a radius of about 94 px. The shards block your shots. Each shard breaks after `3` hits with a base ship (scaled to your ship's power).
- The ring spins 25% faster in each phase.
- `fan`: a fan of 3 to 5 shots, spread 44, speed 3.6.
- `ring`: a ring of 9 to 12 shots, speed 3.3.
- `spiral`: 16 shots, step 24, 65 ms apart, speed 3.5.
- `throw`: 1 + phase number shards are thrown at you, 260 ms apart, speed 4.6, damage 55. A thrown shard leaves the ring.
- `regrow`: if fewer than 4 + phase number shards remain, a new ring of 5 + phase number shards is built.

## How to beat it
- Shoot through the gaps in the ring, or break shards to widen the gaps.
- Each `throw` thins the ring, but `regrow` rebuilds it when few shards are left.
- The boss sweeps across the screen in a wave, so time your shots to its position.

## Links
[Bosses](Bosses)

---

# حارس الشظايا

![حارس الشظايا](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-shardkeeper.png)

> الحلقة المكسورة

**تلميح في اللعبة:** أطلق عبر فجوات الحلقة

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 600 |
| اللون | `#b9f3ff` |
| الحجم | 130 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | `shards` |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `fan`, `throw`, `fan`, `regrow`
- الطور 2 (33%–66%): `ring`, `throw`, `fan`, `regrow`
- الطور 3 (تحت 33%): `throw`, `ring`, `regrow`, `throw`, `spiral`

## الآلية
- حلقة من 6 شظايا (34 px لكل واحدة) تدور حول الزعيم بنصف قطر نحو 94 px. الشظايا تحجب طلقاتك. تتحطم كل شظية بعد `3` إصابات بسفينة أساسية (يتناسب مع قوة سفينتك).
- تزداد سرعة الدوران 25% في كل طور.
- `fan`: مروحة من 3 إلى 5 طلقات، انتشار 44، سرعة 3.6.
- `ring`: حلقة من 9 إلى 12 طلقة، سرعة 3.3.
- `spiral`: 16 طلقة، خطوة 24، بفارق 65 ms، سرعة 3.5.
- `throw`: تُرمى نحوك شظايا عددها 1 + رقم الطور، بفارق 260 ms بينها، سرعة 4.6، ضرر 55. الشظية المرمية تغادر الحلقة.
- `regrow`: إذا بقي أقل من 4 + رقم الطور من الشظايا، تُبنى حلقة جديدة من 5 + رقم الطور شظايا.

## كيف تهزمه
- أطلق عبر فجوات الحلقة، أو حطّم الشظايا لتوسيع الفجوات.
- كل `throw` يُقلّل الحلقة، لكن `regrow` يعيد بناءها حين تبقى شظايا قليلة.
- يتحرك الزعيم عبر الشاشة بحركة موجية، فاضبط توقيت إطلاقك حسب موضعه.

## روابط
[Bosses](Bosses)

---

# Хранитель Осколков

![Хранитель Осколков](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-shardkeeper.png)

> Разбитое кольцо

**Подсказка в игре:** Стреляй через просветы в кольце

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 600 |
| Цвет | `#b9f3ff` |
| Размер | 130 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | `shards` |

## Фазы
- Фаза 1 (выше 66% HP): `fan`, `throw`, `fan`, `regrow`
- Фаза 2 (33%–66%): `ring`, `throw`, `fan`, `regrow`
- Фаза 3 (ниже 33%): `throw`, `ring`, `regrow`, `throw`, `spiral`

## Механика
- Кольцо из 6 осколков (по 34 px) вращается вокруг босса на радиусе около 94 px. Осколки блокируют ваши выстрелы. Каждый осколок разрушается после `3` попаданий базового корабля (масштабируется по мощности вашего корабля).
- Скорость вращения растёт на 25% в каждой фазе.
- `fan`: веер из 3–5 выстрелов, разброс 44, скорость 3.6.
- `ring`: кольцо из 9–12 выстрелов, скорость 3.3.
- `spiral`: 16 выстрелов, шаг 24, интервал 65 ms, скорость 3.5.
- `throw`: в вас бросают 1 + номер фазы осколков с интервалом 260 ms, скорость 4.6, урон 55. Брошенный осколок покидает кольцо.
- `regrow`: если осталось меньше 4 + номер фазы осколков, строится новое кольцо из 5 + номер фазы осколков.

## Как победить
- Стреляйте через просветы в кольце или разбивайте осколки, чтобы расширить просветы.
- Каждый `throw` прореживает кольцо, но `regrow` восстанавливает его, когда осколков мало.
- Босс плавно ходит по экрану волной, поэтому рассчитывайте выстрелы по его положению.

## Ссылки
[Bosses](Bosses)

---

# Gardien des Éclats

![Gardien des Éclats](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-shardkeeper.png)

> L’anneau brisé

**Indice en jeu :** Tire à travers les trous de l’anneau

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 600 |
| Couleur | `#b9f3ff` |
| Taille | 130 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | `shards` |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `fan`, `throw`, `fan`, `regrow`
- Phase 2 (33 %–66 %) : `ring`, `throw`, `fan`, `regrow`
- Phase 3 (en dessous de 33 %) : `throw`, `ring`, `regrow`, `throw`, `spiral`

## Mécanique
- Un anneau de 6 éclats (34 px chacun) tourne autour du boss sur un rayon d’environ 94 px. Les éclats bloquent tes tirs. Chaque éclat se brise après `3` impacts d’un vaisseau de base (ajusté à la puissance de ton vaisseau).
- L’anneau tourne 25 % plus vite à chaque phase.
- `fan` : un éventail de 3 à 5 tirs, écart 44, vitesse 3.6.
- `ring` : un anneau de 9 à 12 tirs, vitesse 3.3.
- `spiral` : 16 tirs, pas 24, espacés de 65 ms, vitesse 3.5.
- `throw` : 1 + numéro de phase éclats te sont lancés, à 260 ms d’intervalle, vitesse 4.6, dégâts 55. Un éclat lancé quitte l’anneau.
- `regrow` : s’il reste moins de 4 + numéro de phase éclats, un nouvel anneau de 5 + numéro de phase éclats est construit.

## Comment le vaincre
- Tire à travers les trous de l’anneau, ou brise des éclats pour agrandir les trous.
- Chaque `throw` éclaircit l’anneau, mais `regrow` le reconstruit quand il reste peu d’éclats.
- Le boss traverse l’écran en vague, alors cale tes tirs sur sa position.

## Liens
[Bosses](Bosses)

---

# Guardián de Esquirlas

![Guardián de Esquirlas](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-shardkeeper.png)

> El anillo roto

**Pista en el juego:** Dispara por los huecos del anillo

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 600 |
| Color | `#b9f3ff` |
| Tamaño | 130 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | `shards` |

## Fases
- Fase 1 (por encima del 66 % de HP): `fan`, `throw`, `fan`, `regrow`
- Fase 2 (33 %–66 %): `ring`, `throw`, `fan`, `regrow`
- Fase 3 (por debajo del 33 %): `throw`, `ring`, `regrow`, `throw`, `spiral`

## Mecánica
- Un anillo de 6 esquirlas (34 px cada una) gira alrededor del jefe a un radio de unos 94 px. Las esquirlas bloquean tus disparos. Cada esquirla se rompe tras `3` impactos de una nave base (se ajusta a la potencia de tu nave).
- El anillo gira un 25 % más rápido en cada fase.
- `fan`: un abanico de 3 a 5 disparos, apertura 44, velocidad 3.6.
- `ring`: un anillo de 9 a 12 disparos, velocidad 3.3.
- `spiral`: 16 disparos, paso 24, separados 65 ms, velocidad 3.5.
- `throw`: te lanzan 1 + número de fase esquirlas, con 260 ms de separación, velocidad 4.6, daño 55. Una esquirla lanzada sale del anillo.
- `regrow`: si quedan menos de 4 + número de fase esquirlas, se construye un anillo nuevo de 5 + número de fase esquirlas.

## Cómo vencerlo
- Dispara por los huecos del anillo, o rompe esquirlas para ensanchar los huecos.
- Cada `throw` aclara el anillo, pero `regrow` lo reconstruye cuando quedan pocas esquirlas.
- El jefe cruza la pantalla en ondas, así que ajusta tus disparos a su posición.

## Enlaces
[Bosses](Bosses)
