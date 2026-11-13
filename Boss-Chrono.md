# שומר הזמן

![שומר הזמן](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-chrono.png)

> השעון מתקתק

**רמז במשחק:** השמד את הפצצה לפני שהספירה נגמרת

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 675 |
| צבע | `#ffd76a` |
| גודל | 160 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | אין הגבלה |

## פאזות
- פאזה 1 (מעל 66% HP): `fan`, `bomb`, `fan`
- פאזה 2 (33%–66%): `hands`, `bomb`, `fan`, `ring`
- פאזה 3 (מתחת ל-33%): `bomb`, `hands`, `ring`, `bomb`, `fan`

## מכניקה
- `bomb`: פצצת זמן בגודל 64 px מופיעה במקום אקראי. היא חוסמת את הירי שלך ויש לה `9` נקודות חיים בספינה בסיסית (מתכוונן לפי עוצמת הספינה). הספירה לאחור: 6000 ms בפאזה 1, 5600 ms בפאזה 2, 5200 ms בפאזה 3. אם הספירה נגמרת, הפצצה מתפוצצת ופוגעת בך בנזק 240. רק פצצה אחת בו-זמנית.
- בזמן שהפצצה דולקת הבוס ממשיך לירות: 3 ירי (פיזור 40, מהירות 3.2) כעבור 1500 ms וכעבור 3400 ms מהנחת הפצצה.
- השמדת הפצצה חושפת את הבוס ל-2200 ms (נזק ×2).
- `hands`: שלוש קרניים ברוחב 90 px ללא מעקב, אזהרה של 1100 ms כל אחת, ב-x = 125, אחר כך x = 375 (אחרי 800 ms), ואז x = 250 (אחרי 1600 ms).
- `fan`: מניפה של 3 עד 5 ירי, פיזור 46, מהירות 3.5.
- `ring`: טבעת של 9 עד 12 ירי, מהירות 3.2.

## איך מנצחים
- בכל פעם שמופיעה פצצה, כוונו אליה קודם: השמדתה מונעת נזק של 240 ונותנת 2200 ms של נזק כפול על הבוס.
- התחמקו מהירי הנוסף שהבוס משגר באמצע הספירה (בשנייה 1.5 ובשנייה 3.4).
- ב-`hands` הקרניים לא עוקבות: עמדו מחוץ לשלושת העמודים לפי הסדר 125, 375, 250.

## קישורים
[Bosses](Bosses)

---

# Time Warden

![Time Warden](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-chrono.png)

> The clock is ticking

**In-game hint:** Destroy the bomb before the count ends

| Item | Value |
|---|---|
| First appears at level | 675 |
| Colour | `#ffd76a` |
| Size | 160 px |
| HP factor | ×1 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | none |

## Phases
- Phase 1 (above 66% HP): `fan`, `bomb`, `fan`
- Phase 2 (33%–66%): `hands`, `bomb`, `fan`, `ring`
- Phase 3 (below 33%): `bomb`, `hands`, `ring`, `bomb`, `fan`

## Mechanic
- `bomb`: a 64 px time bomb appears at a random spot. It blocks your shots and has `9` hit points with a base ship (scaled to your ship's power). Countdown: 6000 ms in phase 1, 5600 ms in phase 2, 5200 ms in phase 3. If the count ends, the bomb explodes and hits you for 240 damage. Only one bomb at a time.
- While the bomb is ticking the boss keeps shooting: 3 shots (spread 40, speed 3.2) at 1500 ms and again at 3400 ms after the bomb is planted.
- Destroying the bomb exposes the boss for 2200 ms (damage ×2).
- `hands`: three beams 90 px wide with no tracking, each with a 1100 ms warning, at x = 125, then x = 375 (after 800 ms), then x = 250 (after 1600 ms).
- `fan`: a fan of 3 to 5 shots, spread 46, speed 3.5.
- `ring`: a ring of 9 to 12 shots, speed 3.2.

## How to beat it
- Whenever a bomb appears, aim at it first: destroying it prevents 240 damage and gives 2200 ms of double damage on the boss.
- Dodge the extra shots the boss fires mid-countdown (at 1.5 s and 3.4 s).
- In `hands` the beams do not track you: stay out of the three columns in the order 125, 375, 250.

## Links
[Bosses](Bosses)

---

# حارس الزمن

![حارس الزمن](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-chrono.png)

> الساعة تدق

**تلميح في اللعبة:** دمّر القنبلة قبل انتهاء العد

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 675 |
| اللون | `#ffd76a` |
| الحجم | 160 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | بلا قيود |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `fan`, `bomb`, `fan`
- الطور 2 (33%–66%): `hands`, `bomb`, `fan`, `ring`
- الطور 3 (تحت 33%): `bomb`, `hands`, `ring`, `bomb`, `fan`

## الآلية
- `bomb`: قنبلة موقوتة بحجم 64 px تظهر في مكان عشوائي. تحجب طلقاتك ولها `9` نقاط صحة مع سفينة أساسية (يتناسب مع قوة سفينتك). العد التنازلي: 6000 ms في الطور 1، و5600 ms في الطور 2، و5200 ms في الطور 3. إذا انتهى العد تنفجر القنبلة وتصيبك بضرر 240. قنبلة واحدة فقط في الوقت نفسه.
- أثناء عمل القنبلة يواصل الزعيم الإطلاق: 3 طلقات (انتشار 40، سرعة 3.2) بعد 1500 ms ومرة أخرى بعد 3400 ms من زرع القنبلة.
- تدمير القنبلة يكشف الزعيم لمدة 2200 ms (ضرر ×2).
- `hands`: ثلاثة أشعة بعرض 90 px دون تتبع، لكل منها تحذير 1100 ms، عند x = 125 ثم x = 375 (بعد 800 ms) ثم x = 250 (بعد 1600 ms).
- `fan`: مروحة من 3 إلى 5 طلقات، انتشار 46، سرعة 3.5.
- `ring`: حلقة من 9 إلى 12 طلقة، سرعة 3.2.

## كيف تهزمه
- كلما ظهرت قنبلة، صوّب عليها أولًا: تدميرها يمنع ضررًا قدره 240 ويمنح 2200 ms من الضرر المضاعف على الزعيم.
- تفادَ الطلقات الإضافية التي يطلقها الزعيم أثناء العد (عند الثانية 1.5 والثانية 3.4).
- في `hands` لا تتبعك الأشعة: ابتعد عن الأعمدة الثلاثة بالترتيب 125 ثم 375 ثم 250.

## روابط
[Bosses](Bosses)

---

# Страж Времени

![Страж Времени](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-chrono.png)

> Часы тикают

**Подсказка в игре:** Уничтожь бомбу до конца отсчёта

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 675 |
| Цвет | `#ffd76a` |
| Размер | 160 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | без ограничений |

## Фазы
- Фаза 1 (выше 66% HP): `fan`, `bomb`, `fan`
- Фаза 2 (33%–66%): `hands`, `bomb`, `fan`, `ring`
- Фаза 3 (ниже 33%): `bomb`, `hands`, `ring`, `bomb`, `fan`

## Механика
- `bomb`: бомба с таймером размером 64 px появляется в случайном месте. Она блокирует ваши выстрелы и имеет `9` очков прочности для базового корабля (масштабируется по мощности вашего корабля). Отсчёт: 6000 ms в фазе 1, 5600 ms в фазе 2, 5200 ms в фазе 3. Если отсчёт закончился, бомба взрывается и наносит вам урон 240. Одновременно только одна бомба.
- Пока бомба тикает, босс продолжает стрелять: 3 выстрела (разброс 40, скорость 3.2) через 1500 ms и ещё раз через 3400 ms после установки бомбы.
- Уничтожение бомбы открывает босса на 2200 ms (урон ×2).
- `hands`: три луча шириной 90 px без слежения, у каждого предупреждение 1100 ms, на x = 125, затем x = 375 (через 800 ms), затем x = 250 (через 1600 ms).
- `fan`: веер из 3–5 выстрелов, разброс 46, скорость 3.5.
- `ring`: кольцо из 9–12 выстрелов, скорость 3.2.

## Как победить
- Когда появляется бомба, цельтесь в неё в первую очередь: её уничтожение предотвращает урон 240 и даёт 2200 ms двойного урона по боссу.
- Уворачивайтесь от дополнительных выстрелов босса в середине отсчёта (на 1.5 и 3.4 секунде).
- В `hands` лучи не следят за вами: держитесь вне трёх столбцов в порядке 125, 375, 250.

## Ссылки
[Bosses](Bosses)

---

# Gardien du Temps

![Gardien du Temps](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-chrono.png)

> L’horloge tourne

**Indice en jeu :** Détruis la bombe avant la fin du compte

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 675 |
| Couleur | `#ffd76a` |
| Taille | 160 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune restriction |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `fan`, `bomb`, `fan`
- Phase 2 (33 %–66 %) : `hands`, `bomb`, `fan`, `ring`
- Phase 3 (en dessous de 33 %) : `bomb`, `hands`, `ring`, `bomb`, `fan`

## Mécanique
- `bomb` : une bombe à retardement de 64 px apparaît à un endroit aléatoire. Elle bloque tes tirs et a `9` points de vie avec un vaisseau de base (ajusté à la puissance de ton vaisseau). Compte à rebours : 6000 ms en phase 1, 5600 ms en phase 2, 5200 ms en phase 3. Si le compte se termine, la bombe explose et t’inflige 240 de dégâts. Une seule bombe à la fois.
- Tant que la bombe tourne, le boss continue de tirer : 3 tirs (écart 40, vitesse 3.2) à 1500 ms puis à 3400 ms après la pose de la bombe.
- Détruire la bombe expose le boss pendant 2200 ms (dégâts ×2).
- `hands` : trois rayons larges de 90 px sans suivi, chacun avec un avertissement de 1100 ms, en x = 125, puis x = 375 (après 800 ms), puis x = 250 (après 1600 ms).
- `fan` : un éventail de 3 à 5 tirs, écart 46, vitesse 3.5.
- `ring` : un anneau de 9 à 12 tirs, vitesse 3.2.

## Comment le vaincre
- Dès qu’une bombe apparaît, vise-la en premier : la détruire évite 240 de dégâts et donne 2200 ms de dégâts doublés sur le boss.
- Esquive les tirs supplémentaires du boss en plein compte à rebours (à 1.5 s et 3.4 s).
- Dans `hands`, les rayons ne te suivent pas : reste hors des trois colonnes dans l’ordre 125, 375, 250.

## Liens
[Bosses](Bosses)

---

# Guardián del Tiempo

![Guardián del Tiempo](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-chrono.png)

> El reloj corre

**Pista en el juego:** Destruye la bomba antes de que acabe la cuenta

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 675 |
| Color | `#ffd76a` |
| Tamaño | 160 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | sin restricción |

## Fases
- Fase 1 (por encima del 66 % de HP): `fan`, `bomb`, `fan`
- Fase 2 (33 %–66 %): `hands`, `bomb`, `fan`, `ring`
- Fase 3 (por debajo del 33 %): `bomb`, `hands`, `ring`, `bomb`, `fan`

## Mecánica
- `bomb`: una bomba de relojería de 64 px aparece en un lugar aleatorio. Bloquea tus disparos y tiene `9` puntos de vida con una nave base (se ajusta a la potencia de tu nave). Cuenta atrás: 6000 ms en la fase 1, 5600 ms en la fase 2, 5200 ms en la fase 3. Si la cuenta termina, la bomba explota y te hace 240 de daño. Solo una bomba a la vez.
- Mientras la bomba corre, el jefe sigue disparando: 3 disparos (apertura 40, velocidad 3.2) a los 1500 ms y otra vez a los 3400 ms de colocar la bomba.
- Destruir la bomba expone al jefe durante 2200 ms (daño ×2).
- `hands`: tres rayos de 90 px de ancho sin seguimiento, cada uno con aviso de 1100 ms, en x = 125, luego x = 375 (tras 800 ms) y después x = 250 (tras 1600 ms).
- `fan`: un abanico de 3 a 5 disparos, apertura 46, velocidad 3.5.
- `ring`: un anillo de 9 a 12 disparos, velocidad 3.2.

## Cómo vencerlo
- Cuando aparezca una bomba, apunta primero a ella: destruirla evita 240 de daño y da 2200 ms de daño doble al jefe.
- Esquiva los disparos extra que el jefe lanza a mitad de la cuenta (a 1.5 s y 3.4 s).
- En `hands` los rayos no te siguen: mantente fuera de las tres columnas en el orden 125, 375, 250.

## Enlaces
[Bosses](Bosses)
