# קורא הסערה

![קורא הסערה](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-storm.png)

> קול הרעם

**רמז במשחק:** פגיע רק בזמן הטעינה — ואז ברח לנתיב הבטוח

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 225 |
| צבע | `#ffe45c` |
| גודל | 160 px |
| מכפיל HP | ×0.85 |
| הפסקה בסיסית בין התקפות | 1300 ms |
| טריקים שהוא לא לוקח בעלייה | `storm` |

## פאזות
- פאזה 1 (מעל 66% HP): `lanes`, `rain`, `lanes`
- פאזה 2 (33%–66%): `lanes`, `zaps`, `lanes`, `rain`
- פאזה 3 (מתחת ל-33%): `lanes`, `zaps`, `lanes`, `rain`, `zaps`

## מכניקה
- **`lanes`:** המסך מחולק ל-5 נתיבים אנכיים. כל נתיב שאינו בטוח נפגע מקרן אחרי אזהרה, בנזק 150 ובמשך 420 ms. האזהרה נמשכת 1500 − 120 × מספר הפאזה: 1380 ms / 1260 ms / 1140 ms.
- בפאזה 1 יש שני נתיבים בטוחים (נתיב אקראי והנתיב שנמצא שני נתיבים ממנו, בצורה מעגלית). בפאזות 2 ו-3 יש נתיב בטוח אחד.
- **טעינה:** בזמן האזהרה של `lanes` הבוס "טוען", והנזק שהוא סופג הוא ×1.7. בכל שאר הזמן הנזק שהוא סופג הוא ×0.4.
- **`zaps`:** 3 + מספר הפאזה מכות ברק (4 / 5 / 6), אחת כל 380 ms, כל אחת במיקום הספינה ברגע היצירה. רדיוס 46 px, אזהרה 900 ms, נזק 70.
- **`rain`:** 9–13 ניצוצות (+1 לכל דרגת עלייה) נופלים מהקצה העליון, אחד כל 130 ms, מהירות 3.7.

## איך מנצחים
- ירה בבוס בזמן שהאזהרה של `lanes` מוצגת, כי אז הנזק גבוה פי 4.25 לעומת שאר הזמן (×1.7 מול ×0.4).
- אל תישאר בנתיב לא בטוח עד סוף האזהרה. עבור לנתיב בטוח לפני הקרן.
- ב-`zaps` המכה מסומנת במקום שבו עמדת. זוז הצידה לפני תום 900 ms.

## קישורים
[בוסים](Bosses) · [Mut-Storm](Mut-Storm)

---

# Storm Caller

![Storm Caller](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-storm.png)

> Voice of thunder

**In-game hint:** Soft only while charging — then run to the safe lane

| Item | Value |
|---|---|
| First appears at level | 225 |
| Colour | `#ffe45c` |
| Size | 160 px |
| HP factor | ×0.85 |
| Base pause between attacks | 1300 ms |
| Tricks it never borrows (when ascended) | `storm` |

## Phases
- Phase 1 (above 66% HP): `lanes`, `rain`, `lanes`
- Phase 2 (33%–66%): `lanes`, `zaps`, `lanes`, `rain`
- Phase 3 (below 33%): `lanes`, `zaps`, `lanes`, `rain`, `zaps`

## Mechanic
- **`lanes`:** the screen is cut into 5 vertical lanes. Every lane that is not safe is struck by a beam after a warning, for 150 damage, lasting 420 ms. The warning lasts 1500 − 120 × phase number: 1380 ms / 1260 ms / 1140 ms.
- In phase 1 there are two safe lanes (a random lane and the lane two places from it, wrapping around). In phases 2 and 3 there is one safe lane.
- **Charging:** during the `lanes` warning the boss is "charging" and takes ×1.7 damage. The rest of the time it takes ×0.4.
- **`zaps`:** 3 + phase number lightning strikes (4 / 5 / 6), one every 380 ms, each at the ship's position at the moment it is created. Radius 46 px, 900 ms warning, 70 damage.
- **`rain`:** 9–13 sparks (+1 per ascension tier) fall from the top edge, one every 130 ms, speed 3.7.

## How to beat it
- Shoot the boss while the `lanes` warning is showing: damage is then 4.25 times what it is the rest of the time (×1.7 against ×0.4).
- Do not stay in an unsafe lane until the end of the warning. Move to a safe lane before the beam.
- In `zaps` the strike is marked where you were standing. Move sideways before the 900 ms end.

## Links
[Bosses](Bosses) · [Mut-Storm](Mut-Storm)

---

# مستدعي العاصفة

![مستدعي العاصفة](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-storm.png)

> صوت الرعد

**تلميح في اللعبة:** ضعيف أثناء الشحن فقط — ثم اهرب للممر الآمن

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 225 |
| اللون | `#ffe45c` |
| الحجم | 160 px |
| معامل الصحة | ×0.85 |
| الوقفة الأساسية بين الهجمات | 1300 ms |
| حيل لا يستعيرها (عند الصعود) | `storm` |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `lanes`, `rain`, `lanes`
- الطور 2 (33%–66%): `lanes`, `zaps`, `lanes`, `rain`
- الطور 3 (تحت 33%): `lanes`, `zaps`, `lanes`, `rain`, `zaps`

## الآلية
- **`lanes`:** تنقسم الشاشة إلى 5 ممرات عمودية. كل ممر غير آمن يصيبه شعاع بعد تحذير، بضرر 150 ولمدة 420 ms. يستمر التحذير 1500 − 120 × رقم الطور: 1380 ms / 1260 ms / 1140 ms.
- في الطور 1 يوجد ممران آمنان (ممر عشوائي والممر الذي يبعد عنه ممرين، بالتفاف دائري). في الطورين 2 و3 يوجد ممر آمن واحد.
- **الشحن:** أثناء تحذير `lanes` يكون الزعيم "يشحن" ويتلقى ضررًا ×1.7. وفي بقية الوقت يتلقى ×0.4.
- **`zaps`:** 3 + رقم الطور من ضربات البرق (4 / 5 / 6)، ضربة كل 380 ms، كل واحدة في موضع السفينة لحظة إنشائها. نصف القطر 46 px، التحذير 900 ms، الضرر 70.
- **`rain`:** 9–13 شرارة (+1 لكل مستوى صعود) تسقط من الحافة العلوية، شرارة كل 130 ms، السرعة 3.7.

## كيف تهزمه
- أطلق النار على الزعيم أثناء ظهور تحذير `lanes`: يكون الضرر حينها 4.25 ضعف ما هو عليه في بقية الوقت (×1.7 مقابل ×0.4).
- لا تبقَ في ممر غير آمن حتى نهاية التحذير. انتقل إلى ممر آمن قبل الشعاع.
- في `zaps` تُعلَّم الضربة حيث كنت واقفًا. تحرك جانبًا قبل انتهاء 900 ms.

## روابط
[Bosses](Bosses) · [Mut-Storm](Mut-Storm)

---

# Призыватель Бури

![Призыватель Бури](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-storm.png)

> Голос грома

**Подсказка в игре:** Уязвим только при зарядке — потом беги в безопасную полосу

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 225 |
| Цвет | `#ffe45c` |
| Размер | 160 px |
| Множитель HP | ×0.85 |
| Базовая пауза между атаками | 1300 ms |
| Приёмы, которые он не заимствует (при возвышении) | `storm` |

## Фазы
- Фаза 1 (выше 66% HP): `lanes`, `rain`, `lanes`
- Фаза 2 (33%–66%): `lanes`, `zaps`, `lanes`, `rain`
- Фаза 3 (ниже 33%): `lanes`, `zaps`, `lanes`, `rain`, `zaps`

## Механика
- **`lanes`:** экран делится на 5 вертикальных полос. Каждая небезопасная полоса поражается лучом после предупреждения, урон 150, длительность 420 ms. Предупреждение длится 1500 − 120 × номер фазы: 1380 ms / 1260 ms / 1140 ms.
- В фазе 1 две безопасные полосы (случайная и полоса через одну от неё, по кругу). В фазах 2 и 3 безопасная полоса одна.
- **Зарядка:** во время предупреждения `lanes` босс «заряжается» и получает ×1.7 урона. Всё остальное время он получает ×0.4.
- **`zaps`:** 3 + номер фазы ударов молнии (4 / 5 / 6), один каждые 380 ms, каждый в точке, где находился корабль в момент создания. Радиус 46 px, предупреждение 900 ms, урон 70.
- **`rain`:** 9–13 искр (+1 за каждый уровень возвышения) падают с верхнего края, по одной каждые 130 ms, скорость 3.7.

## Как победить
- Стреляй по боссу, пока показано предупреждение `lanes`: тогда урон в 4.25 раза выше, чем в остальное время (×1.7 против ×0.4).
- Не оставайся в небезопасной полосе до конца предупреждения. Перейди в безопасную до удара луча.
- При `zaps` удар отмечается там, где ты стоял. Сместись в сторону до окончания 900 ms.

## Ссылки
[Bosses](Bosses) · [Mut-Storm](Mut-Storm)

---

# Invocateur d’Orage

![Invocateur d’Orage](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-storm.png)

> Voix du tonnerre

**Indice en jeu :** Vulnérable en charge — puis file vers le couloir sûr

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 225 |
| Couleur | `#ffe45c` |
| Taille | 160 px |
| Multiplicateur de PV | ×0.85 |
| Pause de base entre attaques | 1300 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | `storm` |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `lanes`, `rain`, `lanes`
- Phase 2 (33 %–66 %) : `lanes`, `zaps`, `lanes`, `rain`
- Phase 3 (en dessous de 33 %) : `lanes`, `zaps`, `lanes`, `rain`, `zaps`

## Mécanique
- **`lanes` :** l’écran est découpé en 5 couloirs verticaux. Chaque couloir non sûr est frappé par un rayon après un avertissement, 150 dégâts, pendant 420 ms. L’avertissement dure 1500 − 120 × numéro de phase : 1380 ms / 1260 ms / 1140 ms.
- En phase 1 il y a deux couloirs sûrs (un couloir aléatoire et celui situé deux places plus loin, en bouclant). En phases 2 et 3 il y a un seul couloir sûr.
- **Charge :** pendant l’avertissement de `lanes`, le boss « charge » et subit ×1.7 de dégâts. Le reste du temps il subit ×0.4.
- **`zaps` :** 3 + numéro de phase éclairs (4 / 5 / 6), un toutes les 380 ms, chacun à la position du vaisseau au moment de sa création. Rayon 46 px, avertissement 900 ms, 70 dégâts.
- **`rain` :** 9–13 étincelles (+1 par niveau d’élévation) tombent du bord supérieur, une toutes les 130 ms, vitesse 3.7.

## Comment le vaincre
- Tire sur le boss pendant l’avertissement de `lanes` : les dégâts sont alors 4.25 fois ceux du reste du temps (×1.7 contre ×0.4).
- Ne reste pas dans un couloir non sûr jusqu’à la fin de l’avertissement. Passe dans un couloir sûr avant le rayon.
- Avec `zaps`, la frappe est marquée là où tu te trouvais. Déplace-toi sur le côté avant la fin des 900 ms.

## Liens
[Bosses](Bosses) · [Mut-Storm](Mut-Storm)

---

# Invocador de Tormentas

![Invocador de Tormentas](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-storm.png)

> Voz del trueno

**Pista en el juego:** Vulnerable al cargar: luego corre al carril seguro

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 225 |
| Color | `#ffe45c` |
| Tamaño | 160 px |
| Factor de HP | ×0.85 |
| Pausa base entre ataques | 1300 ms |
| Trucos que nunca toma prestados (si asciende) | `storm` |

## Fases
- Fase 1 (por encima del 66 % de HP): `lanes`, `rain`, `lanes`
- Fase 2 (33 %–66 %): `lanes`, `zaps`, `lanes`, `rain`
- Fase 3 (por debajo del 33 %): `lanes`, `zaps`, `lanes`, `rain`, `zaps`

## Mecánica
- **`lanes`:** la pantalla se divide en 5 carriles verticales. Cada carril no seguro recibe un rayo tras un aviso, con 150 de daño, durante 420 ms. El aviso dura 1500 − 120 × número de fase: 1380 ms / 1260 ms / 1140 ms.
- En la fase 1 hay dos carriles seguros (uno al azar y el que está dos puestos más allá, en círculo). En las fases 2 y 3 hay un solo carril seguro.
- **Carga:** durante el aviso de `lanes` el jefe "carga" y recibe ×1.7 de daño. El resto del tiempo recibe ×0.4.
- **`zaps`:** 3 + número de fase rayos (4 / 5 / 6), uno cada 380 ms, cada uno en la posición de la nave en el momento de crearse. Radio 46 px, aviso de 900 ms, 70 de daño.
- **`rain`:** 9–13 chispas (+1 por nivel de ascenso) caen desde el borde superior, una cada 130 ms, velocidad 3.7.

## Cómo vencerlo
- Dispara al jefe mientras se muestra el aviso de `lanes`: el daño es entonces 4.25 veces el del resto del tiempo (×1.7 frente a ×0.4).
- No te quedes en un carril no seguro hasta el final del aviso. Pasa a un carril seguro antes del rayo.
- En `zaps` el golpe se marca donde estabas. Muévete de lado antes de que terminen los 900 ms.

## Enlaces
[Bosses](Bosses) · [Mut-Storm](Mut-Storm)
