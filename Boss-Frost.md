# מלך הכפור

![מלך הכפור](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-frost.png)

> שקט לבן

**רמז במשחק:** על הקרח החללית מחליקה — תכנן מראש

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 300 |
| צבע | `#a8ecff` |
| גודל | 150 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | אין הגבלה |

## פאזות
- פאזה 1 (מעל 66% HP): `shards`, `blizzard`, `shards`
- פאזה 2 (33%–66%): `icicles`, `blizzard`, `shards`, `ring`
- פאזה 3 (מתחת ל-33%): `blizzard`, `icicles`, `ring`, `blizzard`, `shards`

## מכניקה
- `shards`: מניפה של 4 קליעי קרח (בקרב הראשון), פיזור 40°, מהירות 3.6.
- `ring`: טבעת של 10 קליעים (בקרב הראשון), מהירות 3.2.
- `icicles`: 3 + מספר הפאזה פגיעות (4 / 5 / 6), במרווח 300 ms. כל אחת מסומנת בעמודה עד 130 px מהחללית, ואחרי 850 ms יורד נטיף (מהירות 8, נזק 60). אפשר להפיל אותו בירי.
- `blizzard`: נמשך 4600 ms. ב-700 ms החללית מתחילה להחליק (`lag` 0.93). ב-1500 ms וב-3200 ms מגיעה חומה של קליעים עם מעבר ברוחב 7 עמודות (38 px לעמודה), מהירות 2.8. ב-4600 ms ההחלקה נגמרת והבוס חשוף ל-1400 ms (נזק ×2).

## איך מנצחים
- תמקם את החללית לפני ש-`blizzard` מתחיל: ב-700 ms היא כבר מחליקה, והמעבר בחומה נפתח קרוב לחללית (עד 80 px ממנה).
- אל תעשה תנועות גדולות בזמן ההחלקה; תכוון מראש לאמצע המעבר.
- אחרי שההחלקה נגמרת יש 1400 ms של נזק כפול. זה הזמן לירות.

## קישורים
[Bosses](Bosses)

---

# Frost Monarch

![Frost Monarch](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-frost.png)

> White silence

**In-game hint:** On ice the ship slides — plan ahead

| Item | Value |
|---|---|
| First appears at level | 300 |
| Colour | `#a8ecff` |
| Size | 150 px |
| HP factor | ×1 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | none |

## Phases
- Phase 1 (above 66% HP): `shards`, `blizzard`, `shards`
- Phase 2 (33%–66%): `icicles`, `blizzard`, `shards`, `ring`
- Phase 3 (below 33%): `blizzard`, `icicles`, `ring`, `blizzard`, `shards`

## Mechanic
- `shards`: a fan of 4 ice shots (first fight), spread 40°, speed 3.6.
- `ring`: a ring of 10 shots (first fight), speed 3.2.
- `icicles`: 3 + phase number strikes (4 / 5 / 6), 300 ms apart. Each one marks a column up to 130 px from the ship, and 850 ms later an icicle falls (speed 8, damage 60). It can be shot down.
- `blizzard`: lasts 4600 ms. At 700 ms the ship starts to slide (`lag` 0.93). At 1500 ms and 3200 ms a wall of shots arrives with a gap 7 columns wide (38 px per column), speed 2.8. At 4600 ms the sliding ends and the boss is exposed for 1400 ms (damage ×2).

## How to beat it
- Get into position before `blizzard` starts: by 700 ms you are already sliding, and the gap in each wall opens near the ship (within 80 px of it).
- Avoid big movements while sliding; aim for the middle of the gap ahead of time.
- When the sliding ends there are 1400 ms of double damage. That is the time to fire.

## Links
[Bosses](Bosses)

---

# ملك الصقيع

![ملك الصقيع](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-frost.png)

> الصمت الأبيض

**تلميح في اللعبة:** على الجليد تنزلق السفينة — خطّط مسبقًا

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 300 |
| اللون | `#a8ecff` |
| الحجم | 150 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | بلا قيود |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `shards`, `blizzard`, `shards`
- الطور 2 (33%–66%): `icicles`, `blizzard`, `shards`, `ring`
- الطور 3 (تحت 33%): `blizzard`, `icicles`, `ring`, `blizzard`, `shards`

## الآلية
- `shards`: مروحة من 4 طلقات جليدية (في المواجهة الأولى)، انتشار 40°، السرعة 3.6.
- `ring`: حلقة من 10 طلقات (في المواجهة الأولى)، السرعة 3.2.
- `icicles`: 3 + رقم الطور ضربات (4 / 5 / 6) بفارق 300 ms. تُعلَّم كل واحدة بعمود على بُعد 130 px على الأكثر من السفينة، وبعد 850 ms يسقط نصل جليدي (السرعة 8، الضرر 60). يمكن إسقاطه بالرصاص.
- `blizzard`: يستمر 4600 ms. عند 700 ms تبدأ السفينة بالانزلاق (`lag` 0.93). عند 1500 ms و3200 ms يصل جدار من الطلقات بفجوة عرضها 7 أعمدة (38 px للعمود)، السرعة 2.8. عند 4600 ms ينتهي الانزلاق ويصبح الزعيم مكشوفًا لمدة 1400 ms (الضرر ×2).

## كيف تهزمه
- خذ موقعك قبل أن يبدأ `blizzard`: عند 700 ms تكون قد بدأت تنزلق، وتنفتح فجوة كل جدار قرب السفينة (ضمن 80 px منها).
- تجنّب الحركات الكبيرة أثناء الانزلاق؛ صوّب نحو منتصف الفجوة مسبقًا.
- عند انتهاء الانزلاق تأتي 1400 ms من الضرر المضاعف. هذا وقت الإطلاق.

## روابط
[Bosses](Bosses)

---

# Владыка Мороза

![Владыка Мороза](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-frost.png)

> Белое безмолвие

**Подсказка в игре:** На льду корабль скользит — думай заранее

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 300 |
| Цвет | `#a8ecff` |
| Размер | 150 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | без ограничений |

## Фазы
- Фаза 1 (выше 66% HP): `shards`, `blizzard`, `shards`
- Фаза 2 (33%–66%): `icicles`, `blizzard`, `shards`, `ring`
- Фаза 3 (ниже 33%): `blizzard`, `icicles`, `ring`, `blizzard`, `shards`

## Механика
- `shards`: веер из 4 ледяных снарядов (в первом бою), разброс 40°, скорость 3.6.
- `ring`: кольцо из 10 снарядов (в первом бою), скорость 3.2.
- `icicles`: 3 + номер фазы ударов (4 / 5 / 6) с интервалом 300 ms. Каждый отмечает колонку не дальше 130 px от корабля, и через 850 ms падает сосулька (скорость 8, урон 60). Её можно сбить выстрелом.
- `blizzard`: длится 4600 ms. На 700 ms корабль начинает скользить (`lag` 0.93). На 1500 ms и 3200 ms приходит стена снарядов с проходом шириной 7 колонок (38 px на колонку), скорость 2.8. На 4600 ms скольжение заканчивается, и босс открыт на 1400 ms (урон ×2).

## Как победить
- Займи позицию до начала `blizzard`: к 700 ms ты уже скользишь, а проход в каждой стене открывается рядом с кораблём (в пределах 80 px).
- Не делай резких движений при скольжении; заранее целься в середину прохода.
- Когда скольжение заканчивается, наступают 1400 ms двойного урона. Самое время стрелять.

## Ссылки
[Bosses](Bosses)

---

# Monarque du Givre

![Monarque du Givre](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-frost.png)

> Silence blanc

**Indice en jeu :** Sur la glace le vaisseau glisse — anticipe

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 300 |
| Couleur | `#a8ecff` |
| Taille | 150 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune restriction |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `shards`, `blizzard`, `shards`
- Phase 2 (33 %–66 %) : `icicles`, `blizzard`, `shards`, `ring`
- Phase 3 (en dessous de 33 %) : `blizzard`, `icicles`, `ring`, `blizzard`, `shards`

## Mécanique
- `shards` : un éventail de 4 tirs de glace (premier combat), écart 40°, vitesse 3.6.
- `ring` : un anneau de 10 tirs (premier combat), vitesse 3.2.
- `icicles` : 3 + numéro de phase frappes (4 / 5 / 6), espacées de 300 ms. Chacune marque une colonne à 130 px au plus du vaisseau, et 850 ms plus tard une stalactite tombe (vitesse 8, dégâts 60). On peut l’abattre en tirant.
- `blizzard` : dure 4600 ms. À 700 ms le vaisseau se met à glisser (`lag` 0.93). À 1500 ms et 3200 ms arrive un mur de tirs avec une brèche de 7 colonnes de large (38 px par colonne), vitesse 2.8. À 4600 ms la glisse s’arrête et le boss est exposé 1400 ms (dégâts ×2).

## Comment le vaincre
- Place-toi avant le début de `blizzard` : à 700 ms tu glisses déjà, et la brèche de chaque mur s’ouvre près du vaisseau (à moins de 80 px).
- Évite les grands mouvements pendant la glisse ; vise à l’avance le milieu de la brèche.
- Quand la glisse s’arrête, il y a 1400 ms de dégâts doublés. C’est le moment de tirer.

## Liens
[Bosses](Bosses)

---

# Monarca de Escarcha

![Monarca de Escarcha](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-frost.png)

> Silencio blanco

**Pista en el juego:** En el hielo la nave resbala: anticipa

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 300 |
| Color | `#a8ecff` |
| Tamaño | 150 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | sin restricción |

## Fases
- Fase 1 (por encima del 66 % de HP): `shards`, `blizzard`, `shards`
- Fase 2 (33 %–66 %): `icicles`, `blizzard`, `shards`, `ring`
- Fase 3 (por debajo del 33 %): `blizzard`, `icicles`, `ring`, `blizzard`, `shards`

## Mecánica
- `shards`: un abanico de 4 disparos de hielo (primer combate), apertura 40°, velocidad 3.6.
- `ring`: un anillo de 10 disparos (primer combate), velocidad 3.2.
- `icicles`: 3 + número de fase golpes (4 / 5 / 6), separados 300 ms. Cada uno marca una columna a un máximo de 130 px de la nave, y 850 ms después cae un carámbano (velocidad 8, daño 60). Se puede derribar a tiros.
- `blizzard`: dura 4600 ms. A los 700 ms la nave empieza a resbalar (`lag` 0.93). A los 1500 ms y 3200 ms llega un muro de disparos con un hueco de 7 columnas de ancho (38 px por columna), velocidad 2.8. A los 4600 ms termina el deslizamiento y el jefe queda expuesto 1400 ms (daño ×2).

## Cómo vencerlo
- Colócate antes de que empiece `blizzard`: a los 700 ms ya resbalas, y el hueco de cada muro se abre cerca de la nave (a menos de 80 px).
- Evita movimientos grandes mientras resbalas; apunta antes al centro del hueco.
- Cuando termina el deslizamiento hay 1400 ms de daño doble. Es el momento de disparar.

## Enlaces
[Bosses](Bosses)
