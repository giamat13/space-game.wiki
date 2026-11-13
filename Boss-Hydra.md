# הידרה

![הידרה](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-hydra.png)

> אש, קרח ורעל

**רמז במשחק:** רק ראש ער נפגע

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 250 |
| צבע | `#35e0a1` |
| גודל | 280 px |
| מכפיל HP | ×1.5 |
| הפסקה בסיסית בין התקפות | 1300 ms |
| טריקים שהוא לא לוקח בעלייה | אין הגבלה |
| פרס | 15000 ניקוד, 18000 מטבעות (+7500 בהריגה ראשונה), +60 HP מקסימלי עד סוף הריצה |

## פאזות
- פאזה 1 (מעל 66% HP): `wake`, `strike`, `strike` (ראש אחד ער)
- פאזה 2 (33%–66%): `wake`, `strike`, `strike`, `strike` (שני ראשים ערים)
- פאזה 3 (מתחת ל-33%): `wake`, `strike`, `strike`, `strike`, `strike` (שלושה ראשים ערים)

## מכניקה
- הגוף לא נפגע מירי רגיל. רק ראש ער מקבל נזק. יכולות מיוחדות פוגעות בגוף בכוח ×0.6.
- `wake`: מעיר מספר ראשים שווה למספר הפאזה, ומתחיל מהראש הבא אחרי הראש שהיה ער ראשון. הפסקה של 900 ms.
- `strike`: הראשים הערים תוקפים לפי הסדר. ראש 0 (אש): מניפה של 5 קליעים (זווית 54°, מהירות 3.6) ואחריה, 450 ms אחר כך, מניפה של 4 קליעים (40°, מהירות 3.6).
- ראש 1 (קרח): קיר קליעים עם פתח ברוחב 7 (מהירות 2.8). בנוסף, השליטה בספינה "מחליקה" (`lag` 0.92) למשך 2600 ms.
- ראש 2 (רעל): 4 מכות ברק על העמודה שלך, כל 330 ms, ברדיוס 44, אזהרה 900 ms, נזק 70.

## איך מנצחים
- ירו רק בראש הער (הוא מוגבה וזוהר). ירי בגוף או בראש ישן לא עושה נזק.
- מול ראש הקרח התחילו לזוז לפני שהקיר יורד, כי ההחלקה נמשכת 2600 ms.
- מול ראש הרעל אל תעמדו במקום: המכה נופלת על העמודה שבה עמדתם בזמן הסימון.

## קישורים
[Bosses](Bosses)

---

# Hydra

![Hydra](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-hydra.png)

> Fire, ice and venom

**In-game hint:** Only a head that is awake can be hurt

| Item | Value |
|---|---|
| First appears at level | 250 |
| Colour | `#35e0a1` |
| Size | 280 px |
| HP factor | ×1.5 |
| Base pause between attacks | 1300 ms |
| Tricks it never borrows (when ascended) | none |
| Reward | 15000 score, 18000 coins (+7500 on first kill), +60 max HP for the rest of the run |

## Phases
- Phase 1 (above 66% HP): `wake`, `strike`, `strike` (one head awake)
- Phase 2 (33%–66%): `wake`, `strike`, `strike`, `strike` (two heads awake)
- Phase 3 (below 33%): `wake`, `strike`, `strike`, `strike`, `strike` (three heads awake)

## Mechanic
- The body takes no damage from normal shots. Only an awake head is hurt. Special abilities hit the body at ×0.6 strength.
- `wake`: wakes as many heads as the phase number, starting from the head after the one that was first awake. Pause 900 ms.
- `strike`: the awake heads attack in turn. Head 0 (fire): a fan of 5 shots (54° spread, speed 3.6), then 450 ms later a fan of 4 shots (40°, speed 3.6).
- Head 1 (ice): a wall of shots with a gap 7 wide (speed 2.8). Your ship also slides (`lag` 0.92) for 2600 ms.
- Head 2 (venom): 4 lightning strikes on your column, one every 330 ms, radius 44, warning 900 ms, damage 70.

## How to beat it
- Shoot only the awake head (it is raised and glowing). Shots at the body or a sleeping head do no damage.
- Against the ice head, start moving before the wall drops: the slide lasts 2600 ms.
- Against the venom head do not stand still: each strike lands on the column you were in when it was marked.

## Links
[Bosses](Bosses)

---

# الهيدرا

![الهيدرا](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-hydra.png)

> نار وجليد وسمّ

**تلميح في اللعبة:** الرأس المستيقظ فقط يتضرر

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 250 |
| اللون | `#35e0a1` |
| الحجم | 280 px |
| معامل الصحة | ×1.5 |
| الوقفة الأساسية بين الهجمات | 1300 ms |
| حيل لا يستعيرها (عند الصعود) | بلا قيود |
| المكافأة | 15000 نقطة، 18000 عملة (+7500 عند القتل الأول)، +60 صحة قصوى حتى نهاية الجولة |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `wake`, `strike`, `strike` (رأس واحد مستيقظ)
- الطور 2 (33%–66%): `wake`, `strike`, `strike`, `strike` (رأسان مستيقظان)
- الطور 3 (تحت 33%): `wake`, `strike`, `strike`, `strike`, `strike` (ثلاثة رؤوس مستيقظة)

## الآلية
- الجسد لا يتضرر من الطلقات العادية. الرأس المستيقظ فقط يتضرر. القدرات الخاصة تصيب الجسد بقوة ×0.6.
- `wake`: يوقظ عدداً من الرؤوس يساوي رقم الطور، بدءاً من الرأس التالي للرأس الذي كان مستيقظاً أولاً. توقف 900 ms.
- `strike`: الرؤوس المستيقظة تهاجم بالتناوب. الرأس 0 (نار): مروحة من 5 طلقات (انتشار 54°، سرعة 3.6) ثم بعد 450 ms مروحة من 4 طلقات (40°، سرعة 3.6).
- الرأس 1 (جليد): جدار طلقات بفجوة عرضها 7 (سرعة 2.8). وتنزلق سفينتك أيضاً (`lag` 0.92) لمدة 2600 ms.
- الرأس 2 (سمّ): 4 ضربات برق على عمودك، واحدة كل 330 ms، نصف القطر 44، تحذير 900 ms، ضرر 70.

## كيف تهزمه
- أطلق النار على الرأس المستيقظ فقط (يكون مرتفعاً ومتوهجاً). الطلقات على الجسد أو على رأس نائم لا تسبب ضرراً.
- أمام رأس الجليد ابدأ بالتحرك قبل أن ينزل الجدار، فالانزلاق يدوم 2600 ms.
- أمام رأس السمّ لا تقف ثابتاً: كل ضربة تسقط على العمود الذي كنت فيه عند التعليم.

## روابط
[Bosses](Bosses)

---

# Гидра

![Гидра](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-hydra.png)

> Огонь, лёд и яд

**Подсказка в игре:** Уязвима только бодрствующая голова

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 250 |
| Цвет | `#35e0a1` |
| Размер | 280 px |
| Множитель HP | ×1.5 |
| Базовая пауза между атаками | 1300 ms |
| Приёмы, которые он не заимствует (при возвышении) | без ограничений |
| Награда | 15000 очков, 18000 монет (+7500 за первое убийство), +60 к макс. HP до конца забега |

## Фазы
- Фаза 1 (выше 66% HP): `wake`, `strike`, `strike` (одна голова бодрствует)
- Фаза 2 (33%–66%): `wake`, `strike`, `strike`, `strike` (две головы бодрствуют)
- Фаза 3 (ниже 33%): `wake`, `strike`, `strike`, `strike`, `strike` (три головы бодрствуют)

## Механика
- Тело не получает урона от обычных выстрелов. Урон получает только бодрствующая голова. Особые способности бьют по телу с силой ×0.6.
- `wake`: будит столько голов, каков номер фазы, начиная с головы после той, что бодрствовала первой. Пауза 900 ms.
- `strike`: бодрствующие головы атакуют по очереди. Голова 0 (огонь): веер из 5 снарядов (разброс 54°, скорость 3.6), через 450 ms веер из 4 снарядов (40°, скорость 3.6).
- Голова 1 (лёд): стена снарядов с проходом шириной 7 (скорость 2.8). Корабль также скользит (`lag` 0.92) в течение 2600 ms.
- Голова 2 (яд): 4 удара молнии по вашему столбцу, каждые 330 ms, радиус 44, предупреждение 900 ms, урон 70.

## Как победить
- Стреляйте только по бодрствующей голове (она приподнята и светится). Выстрелы в тело или спящую голову урона не наносят.
- Против ледяной головы начинайте двигаться до того, как стена опустится: скольжение длится 2600 ms.
- Против ядовитой головы не стойте на месте: удар падает на столбец, в котором вы были в момент отметки.

## Ссылки
[Bosses](Bosses)

---

# Hydre

![Hydre](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-hydra.png)

> Feu, glace et venin

**Indice en jeu :** Seule une tête éveillée est vulnérable

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 250 |
| Couleur | `#35e0a1` |
| Taille | 280 px |
| Multiplicateur de PV | ×1.5 |
| Pause de base entre attaques | 1300 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune restriction |
| Récompense | 15000 points, 18000 pièces (+7500 au premier kill), +60 PV max jusqu’à la fin de la partie |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `wake`, `strike`, `strike` (une tête éveillée)
- Phase 2 (33 %–66 %) : `wake`, `strike`, `strike`, `strike` (deux têtes éveillées)
- Phase 3 (en dessous de 33 %) : `wake`, `strike`, `strike`, `strike`, `strike` (trois têtes éveillées)

## Mécanique
- Le corps ne subit aucun dégât des tirs normaux. Seule une tête éveillée est touchée. Les capacités spéciales frappent le corps à ×0.6.
- `wake` : réveille autant de têtes que le numéro de la phase, en partant de la tête qui suit celle qui était éveillée en premier. Pause 900 ms.
- `strike` : les têtes éveillées attaquent à tour de rôle. Tête 0 (feu) : un éventail de 5 tirs (ouverture 54°, vitesse 3.6), puis 450 ms plus tard un éventail de 4 tirs (40°, vitesse 3.6).
- Tête 1 (glace) : un mur de tirs avec une brèche de 7 de large (vitesse 2.8). Votre vaisseau glisse aussi (`lag` 0.92) pendant 2600 ms.
- Tête 2 (venin) : 4 foudres sur votre colonne, une toutes les 330 ms, rayon 44, avertissement 900 ms, dégâts 70.

## Comment le vaincre
- Tirez uniquement sur la tête éveillée (elle est relevée et lumineuse). Les tirs sur le corps ou sur une tête endormie ne font aucun dégât.
- Face à la tête de glace, commencez à bouger avant que le mur ne descende : la glisse dure 2600 ms.
- Face à la tête de venin, ne restez pas immobile : chaque foudre frappe la colonne où vous étiez au moment du marquage.

## Liens
[Bosses](Bosses)

---

# Hidra

![Hidra](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-hydra.png)

> Fuego, hielo y veneno

**Pista en el juego:** Solo una cabeza despierta recibe daño

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 250 |
| Color | `#35e0a1` |
| Tamaño | 280 px |
| Factor de HP | ×1.5 |
| Pausa base entre ataques | 1300 ms |
| Trucos que nunca toma prestados (si asciende) | sin restricción |
| Recompensa | 15000 puntos, 18000 monedas (+7500 en la primera muerte), +60 HP máx. hasta el final de la partida |

## Fases
- Fase 1 (por encima del 66 % de HP): `wake`, `strike`, `strike` (una cabeza despierta)
- Fase 2 (33 %–66 %): `wake`, `strike`, `strike`, `strike` (dos cabezas despiertas)
- Fase 3 (por debajo del 33 %): `wake`, `strike`, `strike`, `strike`, `strike` (tres cabezas despiertas)

## Mecánica
- El cuerpo no recibe daño de los disparos normales. Solo una cabeza despierta recibe daño. Las habilidades especiales golpean el cuerpo con fuerza ×0.6.
- `wake`: despierta tantas cabezas como el número de la fase, empezando por la cabeza siguiente a la que estaba despierta primero. Pausa 900 ms.
- `strike`: las cabezas despiertas atacan por turnos. Cabeza 0 (fuego): un abanico de 5 disparos (apertura 54°, velocidad 3.6) y 450 ms después otro de 4 disparos (40°, velocidad 3.6).
- Cabeza 1 (hielo): un muro de disparos con un hueco de 7 de ancho (velocidad 2.8). Tu nave también resbala (`lag` 0.92) durante 2600 ms.
- Cabeza 2 (veneno): 4 rayos sobre tu columna, uno cada 330 ms, radio 44, aviso 900 ms, daño 70.

## Cómo vencerlo
- Dispara solo a la cabeza despierta (está levantada y brilla). Los disparos al cuerpo o a una cabeza dormida no hacen daño.
- Contra la cabeza de hielo empieza a moverte antes de que caiga el muro: el resbalón dura 2600 ms.
- Contra la cabeza de veneno no te quedes quieto: cada rayo cae en la columna donde estabas al marcarse.

## Enlaces
[Bosses](Bosses)
