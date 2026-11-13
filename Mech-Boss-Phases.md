# מכניקה: פאזות בוס (Boss Phases)

**מוגדר ב:** `js/bosses.js` (זיהוי הפאזה לפי HP, `runCards`, `heal`).

## הפאזות
| פאזה | HP שנותר | תקרת ריפוי | מכפיל קצב |
|---|---|---|---|
| 1 | מעל 66% | 100% מה-HP המרבי | ×1 |
| 2 | 33%–66% | 66% מה-HP המרבי | ×0.86 |
| 3 | מתחת ל-33% | 33% מה-HP המרבי | ×0.74 |

## מה קורה במעבר פאזה
- הבוס מפעיל את ה-`onPhase` שלו, אם יש לו (למשל הקיסר מנקה את הרסיסים שלו).
- המסך מהבהב ורועד, ומופיע באנר גדול למשך 1.8 שניות (`bossPhase2` או `bossPhase3`).
- השחקן מקבל ריפוי של 25% מה-HP המרבי, עם הודעה `+N HP`.

## קצב ההתקפות
אחרי כל כרטיס (טריק) הבוס ממתין:

`gap × מכפיל_פאזה × (1 − 0.22 × d) / (1 + 0.12 × (tier − 1))`

- `gap`: ההפסקה הבסיסית של הבוס (ברירת מחדל 1500 ms).
- `d`: קושי הבוס בין 0 ל-1. בבוסים הרגילים הוא המיקום ברשימה חלקי 24. בבוסי אבן הדרך הוא תמיד 1.
- `tier`: דרגת העלייה של הבוס (ראו למטה).

## תקרת הריפוי
ריפוי של בוס ממכניקה שמזינה אותו (למשל עמודי הריפוי) לא עובר את התקרה של הפאזה הנוכחית. התקרה יורדת בכל פאזה, כך שריפוי לא מבטל מעבר פאזה.

## עלייה בדרגה (tier)
- אחרי כל מעבר שלם על 25 הבוסים הרגילים, ה-tier עולה ב-1.
- כל tier מוסיף 10% ל-HP המרבי של הבוס.
- כל tier מקצר את ההמתנה בין הטריקים (מחלק ב-`1 + 0.12 × (tier − 1)`).
- מ-tier 2 הבוס לוקח טריק מוטציה אחד, וכל tier נוסף מוסיף טריק, עד 3 (`min(3, tier − 1)`). ראו [Mut-Storm](Mut-Storm), [Mut-Bricks](Mut-Bricks), [Mut-Shards](Mut-Shards) ושאר דפי ה-Mut.

## קישורים
[Bosses](Bosses) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Rewards](Mech-Boss-Rewards) · [Mut-Storm](Mut-Storm)

---

# Mechanic: Boss Phases

**Defined in:** `js/bosses.js` (phase from HP, `runCards`, `heal`).

## Phases
| Phase | HP left | Heal cap | Pace factor |
|---|---|---|---|
| 1 | above 66% | 100% of max HP | ×1 |
| 2 | 33%–66% | 66% of max HP | ×0.86 |
| 3 | below 33% | 33% of max HP | ×0.74 |

## When the phase changes
- The boss runs its own `onPhase` hook, if it has one (for example, the Emperor clears its shards).
- The screen flashes and shakes, and a large banner shows for 1.8 seconds (`bossPhase2` or `bossPhase3`).
- The player gets back 25% of max HP, shown as `+N HP`.

## Attack pace
After each card (trick) the boss waits:

`gap × phase factor × (1 − 0.22 × d) / (1 + 0.12 × (tier − 1))`

- `gap`: the boss's base pause (default 1500 ms).
- `d`: boss difficulty from 0 to 1. For the regular bosses it is the boss's position in the list divided by 24. Milestone bosses are always 1.
- `tier`: the boss's ascension tier (see below).

## Heal cap
A boss healed by a mechanic that feeds it (for example, the pylons) never goes above the cap for its current phase. The cap drops in each phase, so healing cannot undo a phase change.

## Ascension (tier)
- After each full pass of the 25 regular bosses, the tier goes up by 1.
- Each tier adds 10% to the boss's max HP.
- Each tier shortens the wait between cards (divided by `1 + 0.12 × (tier − 1)`).
- From tier 2 the boss borrows one mutation trick. Each higher tier adds one more, up to 3 (`min(3, tier − 1)`). See [Mut-Storm](Mut-Storm), [Mut-Bricks](Mut-Bricks), [Mut-Shards](Mut-Shards) and the other Mut pages.

## Links
[Bosses](Bosses) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Rewards](Mech-Boss-Rewards) · [Mut-Storm](Mut-Storm)

---

# الميكانيكا: مراحل الزعيم (Boss Phases)

**معرّف في:** `js/bosses.js` (تحديد الطور من الصحة، و`runCards`، و`heal`).

## الأطوار
| الطور | الصحة المتبقية | سقف الشفاء | معامل الإيقاع |
|---|---|---|---|
| 1 | فوق 66% | 100% من أقصى صحة | ×1 |
| 2 | 33%–66% | 66% من أقصى صحة | ×0.86 |
| 3 | تحت 33% | 33% من أقصى صحة | ×0.74 |

## ماذا يحدث عند تغيّر الطور
- يشغّل الزعيم دالة `onPhase` الخاصة به إن وُجدت (مثلًا يمسح الإمبراطور شظاياه).
- تومض الشاشة وتهتز، ويظهر شعار كبير لمدة 1.8 ثانية (`bossPhase2` أو `bossPhase3`).
- يحصل اللاعب على شفاء بقدر 25% من أقصى صحة، مع النص `+N HP`.

## إيقاع الهجمات
بعد كل بطاقة (حيلة) ينتظر الزعيم:

`gap × معامل_الطور × (1 − 0.22 × d) / (1 + 0.12 × (tier − 1))`

- `gap`: الوقفة الأساسية للزعيم (الافتراضي 1500 ms).
- `d`: صعوبة الزعيم من 0 إلى 1. للزعماء العاديين هي موقعه في القائمة مقسومًا على 24. زعماء المعالم قيمتها دائمًا 1.
- `tier`: مستوى صعود الزعيم (انظر أدناه).

## سقف الشفاء
الزعيم الذي تغذّيه آلية معينة (مثل أعمدة الشفاء) لا يتجاوز سقف طوره الحالي. يتناقص السقف في كل طور، لذلك لا يمكن للشفاء أن يلغي تغيير الطور.

## الصعود (tier)
- بعد كل دورة كاملة على الزعماء العاديين الـ25، يزداد الـ tier بمقدار 1.
- كل tier يضيف 10% إلى أقصى صحة للزعيم.
- كل tier يقصّر الانتظار بين البطاقات (يُقسم على `1 + 0.12 × (tier − 1)`).
- من tier 2 يستعير الزعيم حيلة موتاتيون واحدة، وكل tier أعلى يضيف حيلة أخرى حتى 3 (`min(3, tier − 1)`). انظر [Mut-Storm](Mut-Storm) و[Mut-Bricks](Mut-Bricks) و[Mut-Shards](Mut-Shards) وصفحات Mut الأخرى.

## روابط
[Bosses](Bosses) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Rewards](Mech-Boss-Rewards) · [Mut-Storm](Mut-Storm)

---

# Механика: фазы босса (Boss Phases)

**Определено в:** `js/bosses.js` (определение фазы по HP, `runCards`, `heal`).

## Фазы
| Фаза | Осталось HP | Потолок лечения | Множитель темпа |
|---|---|---|---|
| 1 | выше 66% | 100% макс. HP | ×1 |
| 2 | 33%–66% | 66% макс. HP | ×0.86 |
| 3 | ниже 33% | 33% макс. HP | ×0.74 |

## Что происходит при смене фазы
- Босс запускает свой хук `onPhase`, если он есть (например, Император убирает свои осколки).
- Экран мигает и трясётся, а большой баннер показывается 1.8 с (`bossPhase2` или `bossPhase3`).
- Игрок восстанавливает 25% макс. HP, отображается как `+N HP`.

## Темп атак
После каждой карточки (приёма) босс ждёт:

`gap × множитель_фазы × (1 − 0.22 × d) / (1 + 0.12 × (tier − 1))`

- `gap`: базовая пауза босса (по умолчанию 1500 ms).
- `d`: сложность босса от 0 до 1. Для обычных боссов это позиция в списке, делённая на 24. Боссы-вехи всегда имеют 1.
- `tier`: ступень возвышения босса (см. ниже).

## Потолок лечения
Лечение босса от механики, которая его подпитывает (например, опоры), не поднимает HP выше потолка текущей фазы. Потолок снижается в каждой фазе, поэтому лечение не отменяет смену фазы.

## Возвышение (tier)
- После каждого полного круга из 25 обычных боссов tier растёт на 1.
- Каждый tier добавляет 10% к макс. HP босса.
- Каждый tier сокращает паузу между карточками (делится на `1 + 0.12 × (tier − 1)`).
- Начиная с tier 2 босс заимствует один приём мутации; каждый следующий tier добавляет ещё один, до 3 (`min(3, tier − 1)`). См. [Mut-Storm](Mut-Storm), [Mut-Bricks](Mut-Bricks), [Mut-Shards](Mut-Shards) и другие страницы Mut.

## Ссылки
[Bosses](Bosses) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Rewards](Mech-Boss-Rewards) · [Mut-Storm](Mut-Storm)

---

# Mécanique : phases du boss (Boss Phases)

**Défini dans :** `js/bosses.js` (phase selon les PV, `runCards`, `heal`).

## Phases
| Phase | PV restants | Plafond de soin | Facteur de rythme |
|---|---|---|---|
| 1 | au-dessus de 66 % | 100 % des PV max | ×1 |
| 2 | 33 %–66 % | 66 % des PV max | ×0.86 |
| 3 | en dessous de 33 % | 33 % des PV max | ×0.74 |

## Ce qui se passe au changement de phase
- Le boss déclenche son crochet `onPhase`, s’il en a un (par exemple, l’Empereur retire ses éclats).
- L’écran clignote et tremble, et une grande bannière s’affiche pendant 1.8 s (`bossPhase2` ou `bossPhase3`).
- Le joueur récupère 25 % des PV max, affiché sous la forme `+N HP`.

## Rythme des attaques
Après chaque carte (technique), le boss attend :

`gap × facteur_phase × (1 − 0.22 × d) / (1 + 0.12 × (tier − 1))`

- `gap` : la pause de base du boss (1500 ms par défaut).
- `d` : difficulté du boss de 0 à 1. Pour les boss réguliers, c’est sa position dans la liste divisée par 24. Les boss-jalons valent toujours 1.
- `tier` : le palier d’élévation du boss (voir plus bas).

## Plafond de soin
Un boss soigné par un mécanisme qui le nourrit (par exemple les pylônes) ne dépasse jamais le plafond de sa phase actuelle. Le plafond baisse à chaque phase, donc le soin ne peut pas annuler un changement de phase.

## Élévation (tier)
- Après chaque tour complet des 25 boss réguliers, le tier augmente de 1.
- Chaque tier ajoute 10 % aux PV max du boss.
- Chaque tier raccourcit l’attente entre les cartes (divisée par `1 + 0.12 × (tier − 1)`).
- À partir du tier 2, le boss emprunte une technique de mutation. Chaque tier supérieur en ajoute une, jusqu’à 3 (`min(3, tier − 1)`). Voir [Mut-Storm](Mut-Storm), [Mut-Bricks](Mut-Bricks), [Mut-Shards](Mut-Shards) et les autres pages Mut.

## Liens
[Bosses](Bosses) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Rewards](Mech-Boss-Rewards) · [Mut-Storm](Mut-Storm)

---

# Mecánica: fases del jefe (Boss Phases)

**Definido en:** `js/bosses.js` (fase según el HP, `runCards`, `heal`).

## Fases
| Fase | HP restante | Límite de curación | Factor de ritmo |
|---|---|---|---|
| 1 | por encima del 66 % | 100 % del HP máx. | ×1 |
| 2 | 33 %–66 % | 66 % del HP máx. | ×0.86 |
| 3 | por debajo del 33 % | 33 % del HP máx. | ×0.74 |

## Qué pasa al cambiar de fase
- El jefe ejecuta su gancho `onPhase`, si tiene uno (por ejemplo, el Emperador borra sus esquirlas).
- La pantalla parpadea y tiembla, y aparece un gran cartel durante 1.8 s (`bossPhase2` o `bossPhase3`).
- El jugador recupera el 25 % del HP máx., que se muestra como `+N HP`.

## Ritmo de ataques
Tras cada carta (truco), el jefe espera:

`gap × factor_fase × (1 − 0.22 × d) / (1 + 0.12 × (tier − 1))`

- `gap`: la pausa base del jefe (por defecto 1500 ms).
- `d`: dificultad del jefe de 0 a 1. En los jefes normales es su posición en la lista dividida entre 24. Los jefes de hito valen siempre 1.
- `tier`: el nivel de ascenso del jefe (ver abajo).

## Límite de curación
Un jefe curado por una mecánica que lo alimenta (por ejemplo, los pilones) nunca supera el límite de su fase actual. El límite baja en cada fase, así que la curación no puede deshacer un cambio de fase.

## Ascenso (tier)
- Tras cada vuelta completa a los 25 jefes normales, el tier sube en 1.
- Cada tier añade el 10 % al HP máx. del jefe.
- Cada tier acorta la espera entre cartas (se divide entre `1 + 0.12 × (tier − 1)`).
- Desde el tier 2 el jefe toma prestado un truco de mutación; cada tier superior añade otro, hasta 3 (`min(3, tier − 1)`). Ver [Mut-Storm](Mut-Storm), [Mut-Bricks](Mut-Bricks), [Mut-Shards](Mut-Shards) y las demás páginas Mut.

## Enlaces
[Bosses](Bosses) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Rewards](Mech-Boss-Rewards) · [Mut-Storm](Mut-Storm)
