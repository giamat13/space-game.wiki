# מגנטר

![מגנטר](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-magnetar.png)

> הלב המושך

**רמז במשחק:** הוא מושך אותך — התנגד והתרחק מהקרן

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 150 |
| צבע | `#4de1ff` |
| גודל | 150 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | `gravity` |

## פאזות
- פאזה 1 (מעל 66% HP): `fan`, `pull`, `ring`, `fan`
- פאזה 2 (33%–66%): `pull`, `spiral`, `repel`, `ring`
- פאזה 3 (מתחת ל-33%): `pull`, `spiral`, `repel`, `ring`, `pull`

## מכניקה
- **`pull`:** במשך 2.6 שניות משיכה צדית מושכת את הספינה אל הבוס. העוצמה עולה עם הפאזה (2.4 בפאזה 1, 3.0 בפאזה 3). לפני המשיכה נגלית קרן ארוכה שיורדת מתחת לבוס, ומי שנמשך אליה נפגע.
- **`repel`:** משיכה הפוכה למשך 2.2 שניות, ואחריה חמישה נתיבים. שלושת הנתיבים באמצע בטוחים.
- **`spiral`:** ספירלה של יריות: 20 בפאזה 2 ו-23 בפאזה 3.
- אחרי `pull` הבוס חשוף במשך 1.3 שניות.

## איך מנצחים
- המשיכה לא נשברת בתנועה. אם אתה לא רוצה להיכנס לקרן, כוון מחוץ לה ורק בתחילת המשיכה.
- חכה ל-`repel` ועבור לנתיב הבטוח לפני שהנתיבים מופעלים.
- אל תשחק קרוב מדי לבוס בזמן המשיכה, כי שם הקרן מסתיימת.

## קישורים
[בוסים](Bosses) · [Mech-Pull](Mech-Pull) · [Mut-Gravity](Mut-Gravity)

---

# Magnetar

![Magnetar](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-magnetar.png)

> The pulling heart

**In-game hint:** It pulls you — fight it and stay out of the beam

| Item | Value |
|---|---|
| First appears at level | 150 |
| Colour | `#4de1ff` |
| Size | 150 px |
| HP factor | ×1 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | `gravity` |

## Phases
- Phase 1 (above 66% HP): `fan`, `pull`, `ring`, `fan`
- Phase 2 (33%–66%): `pull`, `spiral`, `repel`, `ring`
- Phase 3 (below 33%): `pull`, `spiral`, `repel`, `ring`, `pull`

## Mechanic
- **`pull`:** for 2.6 seconds a sideways pull drags the ship toward the boss. Its strength rises with the phase (2.4 in phase 1, 3.0 in phase 3). Before the pull, a long beam drops straight down from the boss, and anything caught in it is hit.
- **`repel`:** the reverse pull for 2.2 seconds, followed by five lanes. The three middle lanes are safe.
- **`spiral`:** a spiral of shots: 20 in phase 2 and 23 in phase 3.
- After `pull`, the boss is exposed for 1.3 seconds.

## How to beat it
- The pull does not stop when you move. If you want to stay out of the beam, aim to the side of it and only at the start of the pull.
- Wait for `repel`, then move into a safe lane before the lanes fire.
- Do not stay close to the boss during a pull: that is where the beam lands.

## Links
[Bosses](Bosses) · [Mech-Pull](Mech-Pull) · [Mut-Gravity](Mut-Gravity)

---

# ماغنيتار

![ماغنيتار](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-magnetar.png)

> القلب الجاذب

**تلميح في اللعبة:** يجذبك — قاوم وابتعد عن الشعاع

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 150 |
| اللون | `#4de1ff` |
| الحجم | 150 بكسل |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | `gravity` |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `fan`، `pull`، `ring`، `fan`
- الطور 2 (33%–66%): `pull`، `spiral`، `repel`، `ring`
- الطور 3 (تحت 33%): `pull`، `spiral`، `repel`، `ring`، `pull`

## الآلية
- **`pull`:** لمدة 2.6 ثانية تسحب قوة جانبية السفينة نحو الزعيم. تزداد قوتها مع الطور (2.4 في الطور 1، و3.0 في الطور 3). قبل السحب يهبط شعاع طويل مباشرة من أسفل الزعيم، ومن يُلتقط فيه يُصاب.
- **`repel`:** سحب معاكس لمدة 2.2 ثانية، يليه خمسة ممرات. الممرات الثلاثة في المنتصف آمنة.
- **`spiral`:** دوامة من الطلقات: 20 في الطور 2 و23 في الطور 3.
- بعد `pull` يصبح الزعيم مكشوفًا لمدة 1.3 ثانية.

## كيف تهزمه
- السحب لا يتوقف بتحريك السفينة. إذا أردت البقاء خارج الشعاع فصوّب إلى جانبه وفي بداية السحب فقط.
- انتظر `repel` ثم انتقل إلى الممر الآمن قبل أن تُطلق الممرات.
- لا تقف قريبًا من الزعيم أثناء السحب، فهناك يقع الشعاع.

## روابط
[الزعماء](Bosses) · [Mech-Pull](Mech-Pull) · [Mut-Gravity](Mut-Gravity)

---

# Магнетар

![Магнетар](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-magnetar.png)

> Притягивающее сердце

**Подсказка в игре:** Он притягивает — сопротивляйся и уходи из луча

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 150 |
| Цвет | `#4de1ff` |
| Размер | 150 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | `gravity` |

## Фазы
- Фаза 1 (выше 66% HP): `fan`, `pull`, `ring`, `fan`
- Фаза 2 (33%–66%): `pull`, `spiral`, `repel`, `ring`
- Фаза 3 (ниже 33%): `pull`, `spiral`, `repel`, `ring`, `pull`

## Механика
- **`pull`:** в течение 2.6 секунды боковая тяга тянет корабль к боссу. Её сила растёт с фазой (2.4 в фазе 1, 3.0 в фазе 3). Перед тягой от босса вниз падает длинный луч, и кто в него попал — получает урон.
- **`repel`:** тяга в обратную сторону на 2.2 секунды, затем пять полос. Три средние полосы безопасны.
- **`spiral`:** спираль выстрелов: 20 в фазе 2 и 23 в фазе 3.
- После `pull` босс уязвим 1.3 секунды.

## Как победить
- Тяга не прекращается, если ты двигаешься. Чтобы не попасть в луч, целься сбоку от него и только в начале тяги.
- Дождись `repel`, затем уйди в безопасную полосу до того, как полосы выстрелят.
- Во время тяги не стой близко к боссу: именно туда падает луч.

## Ссылки
[Боссы](Bosses) · [Mech-Pull](Mech-Pull) · [Mut-Gravity](Mut-Gravity)

---

# Magnétar

![Magnétar](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-magnetar.png)

> Le cœur qui attire

**Indice en jeu :** Il t’attire — résiste et évite le rayon

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 150 |
| Couleur | `#4de1ff` |
| Taille | 150 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | `gravity` |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `fan`, `pull`, `ring`, `fan`
- Phase 2 (33 %–66 %) : `pull`, `spiral`, `repel`, `ring`
- Phase 3 (en dessous de 33 %) : `pull`, `spiral`, `repel`, `ring`, `pull`

## Mécanique
- **`pull`** : pendant 2,6 secondes, une traction latérale attire le vaisseau vers le boss. Sa force augmente avec la phase (2,4 en phase 1, 3,0 en phase 3). Avant la traction, un long rayon tombe droit sous le boss, et tout ce qu’il touche est frappé.
- **`repel`** : la traction inverse pendant 2,2 secondes, suivie de cinq couloirs. Les trois couloirs du milieu sont sûrs.
- **`spiral`** : une spirale de 20 tirs en phase 2 et de 23 en phase 3.
- Après `pull`, le boss est exposé pendant 1,3 seconde.

## Comment le vaincre
- La traction ne s’arrête pas quand tu bouges. Pour rester hors du rayon, vise à côté de lui et seulement au début de la traction.
- Attends `repel`, puis rejoins un couloir sûr avant que les couloirs ne tirent.
- Ne reste pas près du boss pendant une traction : c’est là que tombe le rayon.

## Liens
[Boss](Bosses) · [Mech-Pull](Mech-Pull) · [Mut-Gravity](Mut-Gravity)

---

# Magnetar

![Magnetar](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-magnetar.png)

> El corazón que atrae

**Pista en el juego:** Te atrae: resiste y evita el rayo

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 150 |
| Color | `#4de1ff` |
| Tamaño | 150 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | `gravity` |

## Fases
- Fase 1 (por encima del 66 % de HP): `fan`, `pull`, `ring`, `fan`
- Fase 2 (33 %–66 %): `pull`, `spiral`, `repel`, `ring`
- Fase 3 (por debajo del 33 %): `pull`, `spiral`, `repel`, `ring`, `pull`

## Mecánica
- **`pull`:** durante 2,6 segundos un tirón lateral arrastra la nave hacia el jefe. Su fuerza aumenta con la fase (2,4 en la fase 1, 3,0 en la fase 3). Antes del tirón cae desde el jefe un rayo largo, y quien queda atrapado en él recibe daño.
- **`repel`:** el tirón contrario durante 2,2 segundos, seguido de cinco carriles. Los tres carriles centrales son seguros.
- **`spiral`:** una espiral de 20 disparos en la fase 2 y de 23 en la fase 3.
- Tras `pull`, el jefe queda expuesto durante 1,3 segundos.

## Cómo vencerlo
- El tirón no se detiene porque te muevas. Si quieres evitar el rayo, apunta a su lado y solo al principio del tirón.
- Espera a `repel` y pasa a un carril seguro antes de que los carriles disparen.
- No te quedes cerca del jefe durante un tirón: ahí cae el rayo.

## Enlaces
[Jefes](Bosses) · [Mech-Pull](Mech-Pull) · [Mut-Gravity](Mut-Gravity)
