# ליקוי

![ליקוי](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-eclipse.png)

> יום ולילה בגוף אחד

**רמז במשחק:** ביום פגע בירח, בלילה פגע בשמש

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 750 |
| צבע | `#ffcf5c` |
| גודל | 290 px |
| מכפיל HP | ×1.7 |
| הפסקה בסיסית בין התקפות | 1400 ms |
| טריקים שהוא לא לוקח בעלייה | `dusk` |
| פרס | 15000 ניקוד, 42000 מטבעות (+7500 בהריגה ראשונה), +60 HP מקסימלי עד סוף הריצה |

## פאזות
- פאזה 1 (מעל 66% HP): `day`, `flare`, `night`, `veil`
- פאזה 2 (33%–66%): `day`, `flare`, `night`, `veil`, `flare`
- פאזה 3 (מתחת ל-33%): `day`, `night`, `flare`, `veil`

## מכניקה
- הגוף מחולק לשמש (חצי שמאל) ולירח (חצי ימין). רק החצי "הדלוק" נפגע: נזק ×1.25. פגיעה בחצי השני לא עושה נזק. יכולות מיוחדות פוגעות בכוח ×0.5.
- `day`: יום, הירח נפגע. נובה: כל הזירה נשרפת אחרי 3200 ms ופוגעת ב-220 נזק, חוץ ממי שעומד בצל של אחד משני סלעים (ברוחב 92) שנעים בזירה. הפסקה של 3800 ms. אחרי הנובה הוא לא נחשף.
- `night`: לילה, השמש נפגעת. הזירה חשוכה 5000 ms מלבד עיגול אור סביב הספינה. הירח יורה מניפה של 3 קליעים (40°, מהירות 2.9) אחרי 1400 ms וטבעת של 8 קליעים (מהירות 2.8) אחרי 3100 ms.
- `flare`: מהשמש, מניפה של 5 קליעים (56°, מהירות 3.6). הפסקה של 400 ms.
- `veil`: מהירח, ספירלה של 14 קליעים (צעד 26°, מרווח 70 ms, מהירות 3.2).

## איך מנצחים
- ביום ירו בחצי הימני (הירח), בלילה בחצי השמאלי (השמש). הירי בחצי הלא נכון לא עושה כלום.
- ב-`day` היכנסו מתחת לצל של סלע לפני שעוברים 3200 ms.
- בלילה, כשהזירה חשוכה, הסתמכו על עיגול האור סביב הספינה.

## קישורים
[Bosses](Bosses)

---

# Eclipse

![Eclipse](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-eclipse.png)

> Day and night in one

**In-game hint:** By day hit the Moon, by night hit the Sun

| Item | Value |
|---|---|
| First appears at level | 750 |
| Colour | `#ffcf5c` |
| Size | 290 px |
| HP factor | ×1.7 |
| Base pause between attacks | 1400 ms |
| Tricks it never borrows (when ascended) | `dusk` |
| Reward | 15000 score, 42000 coins (+7500 on first kill), +60 max HP until the end of the run |

## Phases
- Phase 1 (above 66% HP): `day`, `flare`, `night`, `veil`
- Phase 2 (33%–66%): `day`, `flare`, `night`, `veil`, `flare`
- Phase 3 (below 33%): `day`, `night`, `flare`, `veil`

## Mechanic
- The body is split into the Sun (left half) and the Moon (right half). Only the "lit" half can be hurt: damage ×1.25. Hitting the other half does no damage. Special abilities hit with ×0.5 power.
- `day`: day, the Moon can be hurt. A nova: the whole arena burns after 3200 ms for 220 damage, except for whoever stands in the shadow of one of the 2 rocks (92 wide) drifting in the arena. Pause of 3800 ms. After the nova it is not exposed.
- `night`: night, the Sun can be hurt. The arena is dark for 5000 ms except for a pool of light around the ship. The Moon fires a fan of 3 shots (40°, speed 2.9) after 1400 ms and a ring of 8 shots (speed 2.8) after 3100 ms.
- `flare`: from the Sun, a fan of 5 shots (56°, speed 3.6). Pause of 400 ms.
- `veil`: from the Moon, a spiral of 14 shots (step 26°, gap 70 ms, speed 3.2).

## How to beat it
- By day shoot the right half (the Moon), by night the left half (the Sun). Shooting the wrong half does nothing.
- During `day`, get under a rock's shadow before 3200 ms pass.
- At night, when the arena is dark, rely on the pool of light around your ship.

## Links
[Bosses](Bosses)

---

# الكسوف

![الكسوف](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-eclipse.png)

> نهار وليل في جسد واحد

**تلميح في اللعبة:** نهارًا اضرب القمر وليلًا اضرب الشمس

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 750 |
| اللون | `#ffcf5c` |
| الحجم | 290 px |
| معامل الصحة | ×1.7 |
| الوقفة الأساسية بين الهجمات | 1400 ms |
| حيل لا يستعيرها (عند الصعود) | `dusk` |
| المكافأة | 15000 نقطة، 42000 عملة (+7500 عند القتل الأول)، +60 صحة قصوى حتى نهاية الجولة |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `day`، `flare`، `night`، `veil`
- الطور 2 (33%–66%): `day`، `flare`، `night`، `veil`، `flare`
- الطور 3 (تحت 33%): `day`، `night`، `flare`، `veil`

## الآلية
- ينقسم الجسد إلى الشمس (النصف الأيسر) والقمر (النصف الأيمن). النصف "المضاء" فقط يمكن إصابته: الضرر ×1.25. إصابة النصف الآخر لا تسبّب ضررًا. القدرات الخاصة تصيب بقوة ×0.5.
- `day`: نهار، القمر هو الذي يُصاب. نوفا: تحترق الساحة كلها بعد 3200 ms بضرر 220، إلا من يقف في ظل إحدى الصخرتين (بعرض 92) اللتين تنجرفان في الساحة. وقفة 3800 ms. بعد النوفا لا ينكشف.
- `night`: ليل، الشمس هي التي تُصاب. تظلم الساحة 5000 ms إلا دائرة ضوء حول السفينة. يطلق القمر مروحة من 3 طلقات (40°، سرعة 2.9) بعد 1400 ms وحلقة من 8 طلقات (سرعة 2.8) بعد 3100 ms.
- `flare`: من الشمس، مروحة من 5 طلقات (56°، سرعة 3.6). وقفة 400 ms.
- `veil`: من القمر، حلزون من 14 طلقة (خطوة 26°، فاصل 70 ms، سرعة 3.2).

## كيف تهزمه
- نهارًا أطلق النار على النصف الأيمن (القمر)، وليلًا على النصف الأيسر (الشمس). إطلاق النار على النصف الخطأ لا يفعل شيئًا.
- أثناء `day` اختبئ في ظل صخرة قبل مرور 3200 ms.
- ليلًا، حين تظلم الساحة، اعتمد على دائرة الضوء حول سفينتك.

## روابط
[Bosses](Bosses)

---

# Затмение

![Затмение](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-eclipse.png)

> День и ночь в одном

**Подсказка в игре:** Днём бей Луну, ночью — Солнце

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 750 |
| Цвет | `#ffcf5c` |
| Размер | 290 px |
| Множитель HP | ×1.7 |
| Базовая пауза между атаками | 1400 ms |
| Приёмы, которые он не заимствует (при возвышении) | `dusk` |
| Награда | 15000 очков, 42000 монет (+7500 за первое убийство), +60 макс. HP до конца забега |

## Фазы
- Фаза 1 (выше 66% HP): `day`, `flare`, `night`, `veil`
- Фаза 2 (33%–66%): `day`, `flare`, `night`, `veil`, `flare`
- Фаза 3 (ниже 33%): `day`, `night`, `flare`, `veil`

## Механика
- Тело делится на Солнце (левая половина) и Луну (правая половина). Уязвима только «освещённая» половина: урон ×1.25. Попадание в другую половину урона не наносит. Особые способности бьют с силой ×0.5.
- `day`: день, уязвима Луна. Нова: вся арена сгорает через 3200 ms, нанося 220 урона, кроме тех, кто стоит в тени одного из 2 камней (шириной 92), дрейфующих по арене. Пауза 3800 ms. После новы он не раскрывается.
- `night`: ночь, уязвимо Солнце. Арена темнеет на 5000 ms, остаётся только круг света вокруг корабля. Луна стреляет веером из 3 снарядов (40°, скорость 2.9) через 1400 ms и кольцом из 8 снарядов (скорость 2.8) через 3100 ms.
- `flare`: от Солнца, веер из 5 снарядов (56°, скорость 3.6). Пауза 400 ms.
- `veil`: от Луны, спираль из 14 снарядов (шаг 26°, интервал 70 ms, скорость 3.2).

## Как победить
- Днём стреляйте в правую половину (Луну), ночью в левую (Солнце). Выстрелы по неверной половине ничего не дают.
- Во время `day` встаньте в тень камня, пока не прошло 3200 ms.
- Ночью, когда арена тёмная, ориентируйтесь по кругу света вокруг корабля.

## Ссылки
[Bosses](Bosses)

---

# Éclipse

![Éclipse](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-eclipse.png)

> Jour et nuit en un

**Indice en jeu :** Le jour frappe la Lune, la nuit le Soleil

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 750 |
| Couleur | `#ffcf5c` |
| Taille | 290 px |
| Multiplicateur de PV | ×1.7 |
| Pause de base entre attaques | 1400 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | `dusk` |
| Récompense | 15000 points, 42000 pièces (+7500 au premier kill), +60 PV max jusqu’à la fin de la partie |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `day`, `flare`, `night`, `veil`
- Phase 2 (33 %–66 %) : `day`, `flare`, `night`, `veil`, `flare`
- Phase 3 (en dessous de 33 %) : `day`, `night`, `flare`, `veil`

## Mécanique
- Le corps est divisé en Soleil (moitié gauche) et Lune (moitié droite). Seule la moitié « éclairée » peut être touchée : dégâts ×1.25. Toucher l’autre moitié ne fait aucun dégât. Les capacités spéciales frappent à ×0.5.
- `day` : jour, la Lune est vulnérable. Une nova : toute l’arène brûle après 3200 ms pour 220 dégâts, sauf pour qui se tient dans l’ombre de l’un des 2 rochers (largeur 92) qui dérivent dans l’arène. Pause de 3800 ms. Après la nova, il n’est pas exposé.
- `night` : nuit, le Soleil est vulnérable. L’arène est sombre pendant 5000 ms, sauf un cercle de lumière autour du vaisseau. La Lune tire un éventail de 3 tirs (40°, vitesse 2.9) après 1400 ms et un anneau de 8 tirs (vitesse 2.8) après 3100 ms.
- `flare` : depuis le Soleil, un éventail de 5 tirs (56°, vitesse 3.6). Pause de 400 ms.
- `veil` : depuis la Lune, une spirale de 14 tirs (pas 26°, intervalle 70 ms, vitesse 3.2).

## Comment le vaincre
- De jour, tire sur la moitié droite (la Lune), de nuit sur la moitié gauche (le Soleil). Tirer sur la mauvaise moitié ne sert à rien.
- Pendant `day`, mets-toi à l’ombre d’un rocher avant que 3200 ms ne passent.
- De nuit, quand l’arène est sombre, fie-toi au cercle de lumière autour de ton vaisseau.

## Liens
[Bosses](Bosses)

---

# Eclipse

![Eclipse](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-eclipse.png)

> Día y noche en uno

**Pista en el juego:** De día golpea la Luna, de noche el Sol

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 750 |
| Color | `#ffcf5c` |
| Tamaño | 290 px |
| Factor de HP | ×1.7 |
| Pausa base entre ataques | 1400 ms |
| Trucos que nunca toma prestados (si asciende) | `dusk` |
| Recompensa | 15000 puntos, 42000 monedas (+7500 en la primera victoria), +60 HP máx. hasta el final de la partida |

## Fases
- Fase 1 (por encima del 66 % de HP): `day`, `flare`, `night`, `veil`
- Fase 2 (33 %–66 %): `day`, `flare`, `night`, `veil`, `flare`
- Fase 3 (por debajo del 33 %): `day`, `night`, `flare`, `veil`

## Mecánica
- El cuerpo se divide en el Sol (mitad izquierda) y la Luna (mitad derecha). Solo la mitad «iluminada» puede recibir daño: ×1.25. Golpear la otra mitad no hace daño. Las habilidades especiales golpean con ×0.5.
- `day`: día, la Luna es vulnerable. Una nova: toda la arena arde tras 3200 ms con 220 de daño, salvo quien esté en la sombra de una de las 2 rocas (ancho 92) que van a la deriva por la arena. Pausa de 3800 ms. Tras la nova no queda expuesto.
- `night`: noche, el Sol es vulnerable. La arena queda a oscuras 5000 ms, salvo un círculo de luz alrededor de la nave. La Luna dispara un abanico de 3 disparos (40°, velocidad 2.9) a los 1400 ms y un anillo de 8 disparos (velocidad 2.8) a los 3100 ms.
- `flare`: desde el Sol, un abanico de 5 disparos (56°, velocidad 3.6). Pausa de 400 ms.
- `veil`: desde la Luna, una espiral de 14 disparos (paso 26°, intervalo 70 ms, velocidad 3.2).

## Cómo vencerlo
- De día dispara a la mitad derecha (la Luna), de noche a la izquierda (el Sol). Disparar a la mitad equivocada no hace nada.
- Durante `day`, colócate bajo la sombra de una roca antes de que pasen 3200 ms.
- De noche, cuando la arena está a oscuras, guíate por el círculo de luz alrededor de tu nave.

## Enlaces
[Bosses](Bosses)
