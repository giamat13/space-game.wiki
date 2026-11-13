# אורקל הפריזמה

![אורקל הפריזמה](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-prism.png)

> כל אור חוזר

**רמז במשחק:** כשהוא זורח — הפסיקו לירות!

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 350 |
| צבע | `#ff7df2` |
| גודל | 150 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | אין |

## פאזות
- פאזה 1 (מעל 66% HP): `spectrum`, `mirror`, `spectrum`
- פאזה 2 (33%–66%): `refract`, `mirror`, `spectrum`, `ring`
- פאזה 3 (מתחת ל-33%): `mirror`, `refract`, `ring`, `mirror`, `spectrum`

## מכניקה
- `spectrum`: מניפה של 4 עד 6 ירי, פיזור 52, מהירות 3.6. בקרבות קשים יותר יורים יותר.
- `ring`: טבעת של 9 עד 12 ירי, מהירות 3.3.
- `refract`: שלוש קרניים שמכוונות למקום שבו הייתם כשהטריק התחיל: אחת עליכם ושתיים במרחק 150 px מכל צד, בהפרש של 350 ms. לכל קרן אזהרה של 1000 ms ונזק של 200.
- `mirror`: קודם הבוס נוצץ (אזהרה של 650 ms), ואז הוא מחזיר ירי למשך 2600 ms + 300 ms לכל פאזה. בזמן הזה:
  - ירי רגיל חוזר אליכם (`reflect`);
  - יכולות לא פוגעות בו כלל.
- אחרי `mirror` הבוס נחשף למשך 1300 ms (ראו [Mech-Boss-Exposed](Mech-Boss-Exposed)).

## איך מנצחים
- כשהוא נוצץ, הפסיקו לירות. הירי יחזור אליכם, והיכולות לא יעשו כלום.
- חכו לחלון החשיפה אחרי `mirror` וירו אז.
- ב-`refract` זוזו בין הקרניים לפני שהן נורות.

## קישורים
[Bosses](Bosses) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# Prism Oracle

![Prism Oracle](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-prism.png)

> All light returns

**In-game hint:** When it shines — stop firing!

| Item | Value |
|---|---|
| First appears at level | 350 |
| Colour | `#ff7df2` |
| Size | 150 px |
| HP factor | ×1 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | none |

## Phases
- Phase 1 (above 66% HP): `spectrum`, `mirror`, `spectrum`
- Phase 2 (33%–66%): `refract`, `mirror`, `spectrum`, `ring`
- Phase 3 (below 33%): `mirror`, `refract`, `ring`, `mirror`, `spectrum`

## Mechanic
- `spectrum`: a fan of 4 to 6 shots, spread 52, speed 3.6. Harder encounters fire more shots.
- `ring`: a ring of 9 to 12 shots, speed 3.3.
- `refract`: three beams aimed at where you were when the trick started: one on you and two 150 px to either side, 350 ms apart. Each beam has a 1000 ms warning and deals 200 damage.
- `mirror`: the boss glints first (a 650 ms warning), then reflects for 2600 ms + 300 ms per phase. While it does:
  - normal shots come straight back at you (`reflect`);
  - abilities do no damage to it.
- After `mirror` the boss is exposed for 1300 ms (see [Mech-Boss-Exposed](Mech-Boss-Exposed)).

## How to beat it
- When it glints, stop firing. Your shots will return to you, and abilities will do nothing.
- Wait for the exposed window after `mirror`, then fire.
- In `refract`, move between the beams before they land.

## Links
[Bosses](Bosses) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# عرّاف المنشور

![عرّاف المنشور](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-prism.png)

> كل نور يعود

**تلميح في اللعبة:** عندما يلمع — توقف عن الإطلاق!

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 350 |
| اللون | `#ff7df2` |
| الحجم | 150 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها عند الصعود | لا يوجد |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `spectrum`, `mirror`, `spectrum`
- الطور 2 (33%–66%): `refract`, `mirror`, `spectrum`, `ring`
- الطور 3 (تحت 33%): `mirror`, `refract`, `ring`, `mirror`, `spectrum`

## الآلية
- `spectrum`: مروحة من 4 إلى 6 طلقات، انتشار 52، سرعة 3.6. في المواجهات الأصعب يطلق أكثر.
- `ring`: حلقة من 9 إلى 12 طلقة، سرعة 3.3.
- `refract`: ثلاثة أشعة تُوجَّه إلى مكانك لحظة بدء الحيلة: واحد عليك واثنان على بعد 150 px من كل جانب، بفارق 350 ms. لكل شعاع تحذير 1000 ms وضرر 200.
- `mirror`: يلمع الزعيم أولًا (تحذير 650 ms)، ثم يعكس الطلقات لمدة 2600 ms + 300 ms عن كل طور. خلال ذلك:
  - الطلقات العادية ترتد إليك (`reflect`)؛
  - القدرات لا تُلحق به أي ضرر.
- بعد `mirror` يُكشف الزعيم لمدة 1300 ms (انظر [Mech-Boss-Exposed](Mech-Boss-Exposed)).

## كيف تهزمه
- عندما يلمع، توقف عن الإطلاق. ستعود طلقاتك إليك، ولن تفعل القدرات شيئًا.
- انتظر نافذة الكشف بعد `mirror` ثم أطلق.
- في `refract` تحرّك بين الأشعة قبل أن تصيبك.

## روابط
[Bosses](Bosses) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# Оракул Призмы

![Оракул Призмы](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-prism.png)

> Весь свет возвращается

**Подсказка в игре:** Когда он сияет — прекратите стрелять!

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 350 |
| Цвет | `#ff7df2` |
| Размер | 150 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | нет |

## Фазы
- Фаза 1 (выше 66% HP): `spectrum`, `mirror`, `spectrum`
- Фаза 2 (33%–66%): `refract`, `mirror`, `spectrum`, `ring`
- Фаза 3 (ниже 33%): `mirror`, `refract`, `ring`, `mirror`, `spectrum`

## Механика
- `spectrum`: веер из 4–6 выстрелов, разброс 52, скорость 3.6. На более сложных встречах стреляет больше.
- `ring`: кольцо из 9–12 выстрелов, скорость 3.3.
- `refract`: три луча, нацеленных туда, где вы были в начале приёма: один на вас и два на расстоянии 150 px с каждой стороны, с интервалом 350 ms. У каждого луча предупреждение 1000 ms и урон 200.
- `mirror`: сначала босс сверкает (предупреждение 650 ms), затем отражает выстрелы в течение 2600 ms + 300 ms за каждую фазу. Всё это время:
  - обычные выстрелы возвращаются к вам (`reflect`);
  - способности не наносят ему урона.
- После `mirror` босс открыт на 1300 ms (см. [Mech-Boss-Exposed](Mech-Boss-Exposed)).

## Как победить
- Когда он сверкает, перестаньте стрелять. Выстрелы вернутся к вам, а способности ничего не сделают.
- Дождитесь окна открытости после `mirror` и стреляйте тогда.
- В `refract` уходите между лучами, пока они не ударили.

## Ссылки
[Bosses](Bosses) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# Oracle du Prisme

![Oracle du Prisme](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-prism.png)

> Toute lumière revient

**Indice en jeu :** Quand il brille — arrête de tirer !

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 350 |
| Couleur | `#ff7df2` |
| Taille | 150 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `spectrum`, `mirror`, `spectrum`
- Phase 2 (33 %–66 %) : `refract`, `mirror`, `spectrum`, `ring`
- Phase 3 (en dessous de 33 %) : `mirror`, `refract`, `ring`, `mirror`, `spectrum`

## Mécanique
- `spectrum` : un éventail de 4 à 6 tirs, écart 52, vitesse 3.6. Les combats plus difficiles tirent davantage.
- `ring` : un anneau de 9 à 12 tirs, vitesse 3.3.
- `refract` : trois rayons visant ta position au début de la technique : un sur toi et deux à 150 px de chaque côté, à 350 ms d’intervalle. Chaque rayon a un avertissement de 1000 ms et inflige 200 dégâts.
- `mirror` : le boss scintille d’abord (avertissement de 650 ms), puis renvoie les tirs pendant 2600 ms + 300 ms par phase. Pendant ce temps :
  - les tirs normaux te reviennent (`reflect`) ;
  - les capacités ne lui infligent aucun dégât.
- Après `mirror`, le boss est exposé pendant 1300 ms (voir [Mech-Boss-Exposed](Mech-Boss-Exposed)).

## Comment le vaincre
- Quand il scintille, arrête de tirer. Tes tirs te reviendront, et les capacités ne feront rien.
- Attends la fenêtre d’exposition après `mirror`, puis tire.
- Dans `refract`, bouge entre les rayons avant qu’ils ne frappent.

## Liens
[Bosses](Bosses) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# Oráculo del Prisma

![Oráculo del Prisma](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-prism.png)

> Toda luz regresa

**Pista en el juego:** Cuando brilla, ¡deja de disparar!

| Dato | Valor |
|---|---|
| Primera aparición (nivel) | 350 |
| Color | `#ff7df2` |
| Tamaño | 150 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | ninguno |

## Fases
- Fase 1 (por encima del 66 % de HP): `spectrum`, `mirror`, `spectrum`
- Fase 2 (33 %–66 %): `refract`, `mirror`, `spectrum`, `ring`
- Fase 3 (por debajo del 33 %): `mirror`, `refract`, `ring`, `mirror`, `spectrum`

## Mecánica
- `spectrum`: un abanico de 4 a 6 disparos, apertura 52, velocidad 3.6. En los encuentros más difíciles dispara más.
- `ring`: un anillo de 9 a 12 disparos, velocidad 3.3.
- `refract`: tres rayos apuntados a donde estabas al empezar el truco: uno sobre ti y dos a 150 px a cada lado, separados 350 ms. Cada rayo tiene un aviso de 1000 ms y hace 200 de daño.
- `mirror`: primero el jefe destella (aviso de 650 ms) y luego refleja los disparos durante 2600 ms + 300 ms por fase. Mientras tanto:
  - los disparos normales te vuelven (`reflect`);
  - las habilidades no le hacen daño.
- Tras `mirror`, el jefe queda expuesto 1300 ms (ver [Mech-Boss-Exposed](Mech-Boss-Exposed)).

## Cómo vencerlo
- Cuando destelle, deja de disparar. Tus disparos volverán y las habilidades no harán nada.
- Espera la ventana de exposición tras `mirror` y dispara entonces.
- En `refract`, muévete entre los rayos antes de que caigan.

## Enlaces
[Bosses](Bosses) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)
