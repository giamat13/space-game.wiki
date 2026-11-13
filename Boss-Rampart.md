# בונה החומות

![בונה החומות](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-rampart.png)

> לבנה אחרי לבנה

**רמז במשחק:** פרוץ חור בחומה ועמוד בתוכו

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 475 |
| צבע | `#ffb347` |
| גודל | 170 px |
| מכפיל HP | ×0.7 |
| הפסקה בסיסית בין התקפות | 1700 ms |
| טריקים שהוא לא לוקח בעלייה | `bricks` |

## פאזות
- פאזה 1 (מעל 66% HP): `wall`, `snipe`, `fan`
- פאזה 2 (33%–66%): `wall`, `snipe`, `fan`, `snipe`
- פאזה 3 (מתחת ל-33%): `wall`, `fan`, `snipe`, `wall`, `snipe`, `fan`

## מכניקה
- `wall`: שורה של 8 לבנים (גובה 26 px) יורדת לעבר הספינה. הלבנים חוסמות את הירי שלך. חיים: 1 × כוח הספינה ללבנה רגילה, 3 × ללבנה קשה. הפסקה 1700 ms.
- סיכוי ללבנה קשה: 0 בפאזה 1, 0.28 בפאזה 2, 0.42 בפאזה 3.
- מהירות ירידה (px לפריים): 1.0 בפאזה 1, 1.1 בפאזה 2, 1.2 בפאזה 3.
- לבנה שמגיעה לתחתית הזירה פוגעת בספינה (נזק 55) רק אם הספינה נמצאת בטווח של כ-43 px ממרכז הלבנה, ונעלמת בכל מקרה.
- `snipe`: 3 / 4 / 5 ירי `lance` בודדים (לפי הפאזה), אחד כל 320 ms, מהירות 4.2, מכוונים לספינה.
- `fan`: מניפה של 5 ירי, פיזור 60°, מהירות 3.4.

## איך מנצחים
- חתכו חור בשורה לפני שהיא יורדת, ועמדו מתחתיו; לבנה שלא מעליכם לא פוגעת.
- בפאזות 2 ו-3 יש לבנים קשות (3 × כוח הספינה), אז התחילו לחתוך מוקדם.
- ב-`snipe` המשיכו לזוז, כי כל ירי מכוון אליכם.

## קישורים
[Bosses](Bosses)

---

# Rampart

![Rampart](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-rampart.png)

> Brick by brick

**In-game hint:** Cut a hole in the wall and stand in it

| Item | Value |
|---|---|
| First appears at level | 475 |
| Colour | `#ffb347` |
| Size | 170 px |
| HP factor | ×0.7 |
| Base pause between attacks | 1700 ms |
| Tricks it never borrows (when ascended) | `bricks` |

## Phases
- Phase 1 (above 66% HP): `wall`, `snipe`, `fan`
- Phase 2 (33%–66%): `wall`, `snipe`, `fan`, `snipe`
- Phase 3 (below 33%): `wall`, `fan`, `snipe`, `wall`, `snipe`, `fan`

## Mechanic
- `wall`: a row of 8 bricks (26 px tall) sinks toward the ship. Bricks block your shots. HP: 1 × ship power for a normal brick, 3 × for a tough one. Pause 1700 ms.
- Chance of a tough brick: 0 in phase 1, 0.28 in phase 2, 0.42 in phase 3.
- Sinking speed (px per frame): 1.0 in phase 1, 1.1 in phase 2, 1.2 in phase 3.
- A brick that reaches the bottom of the arena hurts the ship (damage 55) only if the ship is within about 43 px of the brick's centre, and it disappears either way.
- `snipe`: 3 / 4 / 5 single `lance` shots (by phase), one every 320 ms, speed 4.2, aimed at the ship.
- `fan`: fan of 5 shots, spread 60°, speed 3.4.

## How to beat it
- Cut a hole in the row before it comes down and stand under it; a brick that is not above you does not hurt.
- Phases 2 and 3 have tough bricks (3 × ship power), so start cutting early.
- During `snipe` keep moving, because every shot is aimed at you.

## Links
[Bosses](Bosses)

---

# باني الأسوار

![باني الأسوار](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-rampart.png)

> لبنة فوق لبنة

**تلميح في اللعبة:** افتح ثغرة في الجدار وقف فيها

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 475 |
| اللون | `#ffb347` |
| الحجم | 170 px |
| معامل الصحة | ×0.7 |
| الوقفة الأساسية بين الهجمات | 1700 ms |
| حيل لا يستعيرها (عند الصعود) | `bricks` |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `wall`, `snipe`, `fan`
- الطور 2 (33%–66%): `wall`, `snipe`, `fan`, `snipe`
- الطور 3 (تحت 33%): `wall`, `fan`, `snipe`, `wall`, `snipe`, `fan`

## الآلية
- `wall`: صف من 8 لبنات (ارتفاعها 26 px) ينزل نحو السفينة. اللبنات تحجب طلقاتك. صحتها: 1 × قوة السفينة للبنة العادية، و3 × للبنة القاسية. وقفة 1700 ms.
- احتمال اللبنة القاسية: 0 في الطور 1، و0.28 في الطور 2، و0.42 في الطور 3.
- سرعة النزول (px في الإطار): 1.0 في الطور 1، و1.1 في الطور 2، و1.2 في الطور 3.
- اللبنة التي تبلغ أسفل الساحة تصيب السفينة (الضرر 55) فقط إذا كانت السفينة على بُعد نحو 43 px من مركز اللبنة، وتختفي في كل الأحوال.
- `snipe`: 3 / 4 / 5 طلقات `lance` منفردة (حسب الطور)، طلقة كل 320 ms، السرعة 4.2، موجّهة نحو السفينة.
- `fan`: مروحة من 5 طلقات، انتشار 60°، السرعة 3.4.

## كيف تهزمه
- افتح ثغرة في الصف قبل أن ينزل، ثم قف تحتها؛ اللبنة التي ليست فوقك لا تؤذيك.
- في الطورين 2 و3 توجد لبنات قاسية (3 × قوة السفينة)، فابدأ الحفر مبكرًا.
- أثناء `snipe` واصل الحركة لأن كل طلقة موجّهة إليك.

## روابط
[Bosses](Bosses)

---

# Каменщик

![Каменщик](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-rampart.png)

> Кирпич за кирпичом

**Подсказка в игре:** Пробей дыру в стене и встань в неё

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 475 |
| Цвет | `#ffb347` |
| Размер | 170 px |
| Множитель HP | ×0.7 |
| Базовая пауза между атаками | 1700 ms |
| Приёмы, которые он не заимствует (при возвышении) | `bricks` |

## Фазы
- Фаза 1 (выше 66% HP): `wall`, `snipe`, `fan`
- Фаза 2 (33%–66%): `wall`, `snipe`, `fan`, `snipe`
- Фаза 3 (ниже 33%): `wall`, `fan`, `snipe`, `wall`, `snipe`, `fan`

## Механика
- `wall`: ряд из 8 кирпичей (высота 26 px) опускается к кораблю. Кирпичи блокируют твои выстрелы. HP: 1 × мощность корабля у обычного кирпича, 3 × у прочного. Пауза 1700 ms.
- Шанс прочного кирпича: 0 в фазе 1, 0.28 в фазе 2, 0.42 в фазе 3.
- Скорость спуска (px за кадр): 1.0 в фазе 1, 1.1 в фазе 2, 1.2 в фазе 3.
- Кирпич, достигший низа арены, ранит корабль (урон 55) только если корабль в пределах примерно 43 px от центра кирпича; в любом случае кирпич исчезает.
- `snipe`: 3 / 4 / 5 одиночных выстрелов `lance` (по фазе), один каждые 320 ms, скорость 4.2, прицельно по кораблю.
- `fan`: веер из 5 выстрелов, разброс 60°, скорость 3.4.

## Как победить
- Пробейте дыру в ряду до его спуска и встаньте под неё; кирпич не над вами не ранит.
- В фазах 2 и 3 есть прочные кирпичи (3 × мощность корабля), так что начинайте пробивать заранее.
- Во время `snipe` продолжайте двигаться, ведь каждый выстрел нацелен в вас.

## Ссылки
[Bosses](Bosses)

---

# Bâtisseur

![Bâtisseur](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-rampart.png)

> Brique après brique

**Indice en jeu :** Perce un trou dans le mur et tiens-toi dedans

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 475 |
| Couleur | `#ffb347` |
| Taille | 170 px |
| Multiplicateur de PV | ×0.7 |
| Pause de base entre attaques | 1700 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | `bricks` |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `wall`, `snipe`, `fan`
- Phase 2 (33 %–66 %) : `wall`, `snipe`, `fan`, `snipe`
- Phase 3 (en dessous de 33 %) : `wall`, `fan`, `snipe`, `wall`, `snipe`, `fan`

## Mécanique
- `wall` : une rangée de 8 briques (26 px de haut) descend vers le vaisseau. Les briques bloquent tes tirs. PV : 1 × puissance du vaisseau pour une brique normale, 3 × pour une brique solide. Pause 1700 ms.
- Chance d’une brique solide : 0 en phase 1, 0.28 en phase 2, 0.42 en phase 3.
- Vitesse de descente (px par image) : 1.0 en phase 1, 1.1 en phase 2, 1.2 en phase 3.
- Une brique qui atteint le bas de l’arène blesse le vaisseau (dégâts 55) seulement s’il est à environ 43 px du centre de la brique ; elle disparaît dans tous les cas.
- `snipe` : 3 / 4 / 5 tirs `lance` isolés (selon la phase), un toutes les 320 ms, vitesse 4.2, visés sur le vaisseau.
- `fan` : éventail de 5 tirs, dispersion 60°, vitesse 3.4.

## Comment le vaincre
- Perce un trou dans la rangée avant qu’elle ne descende et place-toi dessous ; une brique qui n’est pas au-dessus de toi ne blesse pas.
- Les phases 2 et 3 ont des briques solides (3 × puissance du vaisseau) : commence à percer tôt.
- Pendant `snipe`, continue de bouger, car chaque tir est visé sur toi.

## Liens
[Bosses](Bosses)

---

# Muralla

![Muralla](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-rampart.png)

> Ladrillo a ladrillo

**Pista en el juego:** Abre un hueco en el muro y quédate en él

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 475 |
| Color | `#ffb347` |
| Tamaño | 170 px |
| Factor de HP | ×0.7 |
| Pausa base entre ataques | 1700 ms |
| Trucos que nunca toma prestados (si asciende) | `bricks` |

## Fases
- Fase 1 (por encima del 66 % de HP): `wall`, `snipe`, `fan`
- Fase 2 (33 %–66 %): `wall`, `snipe`, `fan`, `snipe`
- Fase 3 (por debajo del 33 %): `wall`, `fan`, `snipe`, `wall`, `snipe`, `fan`

## Mecánica
- `wall`: una fila de 8 ladrillos (26 px de alto) desciende hacia la nave. Los ladrillos bloquean tus disparos. HP: 1 × poder de la nave en un ladrillo normal, 3 × en uno resistente. Pausa 1700 ms.
- Probabilidad de ladrillo resistente: 0 en la fase 1, 0.28 en la fase 2, 0.42 en la fase 3.
- Velocidad de descenso (px por fotograma): 1.0 en la fase 1, 1.1 en la fase 2, 1.2 en la fase 3.
- Un ladrillo que llega al fondo de la arena daña la nave (daño 55) solo si la nave está a unos 43 px del centro del ladrillo; desaparece en cualquier caso.
- `snipe`: 3 / 4 / 5 disparos `lance` sueltos (según la fase), uno cada 320 ms, velocidad 4.2, dirigidos a la nave.
- `fan`: abanico de 5 disparos, dispersión 60°, velocidad 3.4.

## Cómo vencerlo
- Abre un hueco en la fila antes de que baje y colócate debajo; un ladrillo que no está sobre ti no te daña.
- Las fases 2 y 3 tienen ladrillos resistentes (3 × poder de la nave): empieza a abrir pronto.
- Durante `snipe` sigue moviéndote, porque cada disparo va dirigido a ti.

## Enlaces
[Bosses](Bosses)
