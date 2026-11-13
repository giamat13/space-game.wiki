# מכניקה: פצצת זמן

> הבוס מניח פצצה עם ספירה לאחור: אם משמידים אותה בזמן הבוס נחשף, ואם לא היא מתפוצצת ופוגעת בכם.

| פרט | ערך |
|---|---|
| בוסים | [Chrono](Boss-Chrono) (שלב 675), [Emperor](Boss-Emperor) (שלב 1000, פאזה 3 בלבד) |
| נזק בפיצוץ (Chrono) | 240 |
| נזק בפיצוץ (Emperor) | 320 |
| חשיפה אחרי נטרול (Chrono) | 2200 ms |
| חשיפה אחרי נטרול (Emperor) | 3000 ms |
| גודל | 64×64 px |

## איך זה עובד
- הפצצה מופיעה במיקום אופקי אקראי בין 40 ל-(רוחב הזירה פחות 104) px, בגובה 42% מגובה הזירה, וסופרת לאחור בשניות על פני השטח שלה.
- כדורים שלכם פוגעים בה. ה-HP שלה הוא `9` כפול עוצמת הספינה (`bulletDamage × fireRate`, לפחות 1), מעוגל. בספינה Classic זה 9. ב-Emperor זה `10` כפול עוצמת הספינה.
- אם הספירה מגיעה לאפס: הבוס פוגע בכם בנזק מלא, בלי קשר למיקום שלכם, ויש הבהוב מסך ורעידה של 700 ms.
- אם משמידים אותה: מוצגת ההודעה "נוטרלה!" והבוס נחשף (נזק פי 2).
- יכולה להיות רק פצצה אחת בכל רגע. קלף `bomb` כשפצצה כבר קיימת לא עושה כלום.
- הספירה רצה על שעון הבוס, אז עצירת המשחק עוצרת גם אותה. מעבר פאזה מסלק פצצה קיימת בלי פיצוץ.
- ב-Emperor הקלף `bomb` מניח פצצה רק כשה-HP של הבוס הגיע ל-18% או פחות. אחרת הוא יורה טבעת של 13 קליעים במהירות 3.4 במקום.

## מספרים
- Chrono: ספירה של `6400 − 400 × פאזה` ms, כלומר `6000` / `5600` / `5200` ms בפאזות 1 / 2 / 3.
- Chrono: במהלך הספירה הבוס יורה מניפה של 3 קליעים (פיזור 40, מהירות 3.2) ב-1500 ms וב-3400 ms אחרי הנחת הפצצה. משך הקלף 2500 ms.
- Emperor: ספירה של `6500` ms.
- חשיפה מכפילה נזק פי 2, ראו [Mech-Boss-Exposed](Mech-Boss-Exposed).

## איך מתמודדים
- הפנו את האש לפצצה מיד כשהיא מופיעה, והתחמקו מהמניפות של הבוס בזמן שאתם יורים.
- ככל שהספינה חזקה יותר גם הפצצה עמידה יותר, אז התחילו מוקדם.
- אחרי הנטרול נצלו את החשיפה: במהלכה הנזק לבוס כפול.

## קישורים
[Bosses](Bosses) · [Boss-Chrono](Boss-Chrono) · [Boss-Emperor](Boss-Emperor) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# Mechanic: Time Bomb

> The boss plants a bomb with a countdown: destroy it in time and the boss is exposed, fail and it explodes in your face.

| Item | Value |
|---|---|
| Bosses | [Chrono](Boss-Chrono) (level 675), [Emperor](Boss-Emperor) (level 1000, phase 3 only) |
| Explosion damage (Chrono) | 240 |
| Explosion damage (Emperor) | 320 |
| Exposure after defusing (Chrono) | 2200 ms |
| Exposure after defusing (Emperor) | 3000 ms |
| Size | 64×64 px |

## How it works
- The bomb appears at a random horizontal position between 40 and (arena width minus 104) px, at 42% of the arena height, and counts down in seconds on its surface.
- Your bullets hit it. Its HP is `9` times the ship's power (`bulletDamage × fireRate`, at least 1), rounded. With the Classic ship that is 9. For Emperor it is `10` times the ship's power.
- If the countdown reaches zero: the boss hits you for full damage no matter where you stand, with a screen flash and a 700 ms shake.
- If you destroy it: the message "DEFUSED!" shows and the boss is exposed (double damage).
- Only one bomb can exist at a time. A `bomb` card played while a bomb is alive does nothing.
- The countdown runs on the boss clock, so pausing the game pauses it too. A phase change removes an existing bomb without an explosion.
- Emperor's `bomb` card only plants a bomb when the boss HP is at 18% or lower. Otherwise it fires a ring of 13 shots at speed 3.4 instead.

## Numbers
- Chrono: countdown of `6400 − 400 × phase` ms, which is `6000` / `5600` / `5200` ms in phases 1 / 2 / 3.
- Chrono: during the countdown the boss fires a fan of 3 shots (spread 40, speed 3.2) at 1500 ms and at 3400 ms after planting. Card length is 2500 ms.
- Emperor: countdown of `6500` ms.
- Exposure doubles damage, see [Mech-Boss-Exposed](Mech-Boss-Exposed).

## How to deal with it
- Aim at the bomb the moment it appears, and dodge the boss fans while you shoot.
- The stronger your ship, the tougher the bomb, so start early.
- After defusing, use the exposure: damage to the boss is doubled during it.

## Links
[Bosses](Bosses) · [Boss-Chrono](Boss-Chrono) · [Boss-Emperor](Boss-Emperor) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# الآلية: قنبلة موقوتة

> يزرع الزعيم قنبلة بعدّ تنازلي: إن دمّرتها في الوقت ينكشف الزعيم، وإلا انفجرت فيك.

| البند | القيمة |
|---|---|
| الزعماء | [Chrono](Boss-Chrono) (المرحلة 675)، [Emperor](Boss-Emperor) (المرحلة 1000، الطور 3 فقط) |
| ضرر الانفجار (Chrono) | 240 |
| ضرر الانفجار (Emperor) | 320 |
| الكشف بعد التفكيك (Chrono) | 2200 ms |
| الكشف بعد التفكيك (Emperor) | 3000 ms |
| الحجم | 64×64 px |

## كيف تعمل
- تظهر القنبلة في موضع أفقي عشوائي بين 40 و(عرض الساحة ناقص 104) px، على ارتفاع 42% من ارتفاع الساحة، وتعدّ تنازليًا بالثواني على سطحها.
- رصاصاتك تصيبها. صحتها `9` مضروبة في قوة السفينة (`bulletDamage × fireRate`، وبحدّ أدنى 1) مع التقريب. مع سفينة Classic تساوي 9. أما عند Emperor فهي `10` مضروبة في قوة السفينة.
- إذا وصل العدّ إلى الصفر: يصيبك الزعيم بضرر كامل بغض النظر عن مكانك، مع وميض للشاشة واهتزاز 700 ms.
- إذا دمّرتها: تظهر رسالة "تم التفكيك!" وينكشف الزعيم (ضرر مضاعف).
- لا يمكن أن توجد إلا قنبلة واحدة في كل لحظة. بطاقة `bomb` أثناء وجود قنبلة لا تفعل شيئًا.
- يعمل العدّ على ساعة الزعيم، فإيقاف اللعبة يوقفه أيضًا. تغيّر الطور يزيل القنبلة الموجودة دون انفجار.
- عند Emperor لا تزرع بطاقة `bomb` قنبلة إلا إذا بلغت صحة الزعيم 18% أو أقل. وإلا يطلق حلقة من 13 طلقة بسرعة 3.4 بدلًا من ذلك.

## الأرقام
- Chrono: عدّ تنازلي `6400 − 400 × الطور` ms، أي `6000` / `5600` / `5200` ms في الأطوار 1 / 2 / 3.
- Chrono: أثناء العدّ يطلق الزعيم مروحة من 3 طلقات (انتشار 40، سرعة 3.2) عند 1500 ms وعند 3400 ms بعد زرع القنبلة. مدة البطاقة 2500 ms.
- Emperor: عدّ تنازلي `6500` ms.
- الكشف يضاعف الضرر مرتين، انظر [Mech-Boss-Exposed](Mech-Boss-Exposed).

## كيف تتعامل معها
- صوّب على القنبلة لحظة ظهورها، وتفادَ مراوح الزعيم أثناء إطلاقك النار.
- كلما كانت سفينتك أقوى كانت القنبلة أصلب، فابدأ مبكرًا.
- بعد التفكيك استغل الكشف: يتضاعف خلاله الضرر على الزعيم.

## روابط
[Bosses](Bosses) · [Boss-Chrono](Boss-Chrono) · [Boss-Emperor](Boss-Emperor) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# Механика: Часовая бомба

> Босс ставит бомбу с обратным отсчётом: уничтожите вовремя, и босс станет уязвим, не успеете, и она взорвётся.

| Параметр | Значение |
|---|---|
| Боссы | [Chrono](Boss-Chrono) (уровень 675), [Emperor](Boss-Emperor) (уровень 1000, только фаза 3) |
| Урон от взрыва (Chrono) | 240 |
| Урон от взрыва (Emperor) | 320 |
| Уязвимость после обезвреживания (Chrono) | 2200 ms |
| Уязвимость после обезвреживания (Emperor) | 3000 ms |
| Размер | 64×64 px |

## Как работает
- Бомба появляется в случайной точке по горизонтали от 40 до (ширина арены минус 104) px, на высоте 42% от высоты арены, а отсчёт в секундах виден на ней самой.
- Ваши пули в неё попадают. Её HP равно `9`, умноженному на мощность корабля (`bulletDamage × fireRate`, минимум 1), с округлением. С кораблём Classic это 9. У Emperor это `10`, умноженное на мощность корабля.
- Если отсчёт дошёл до нуля: босс наносит полный урон независимо от того, где вы стоите, с вспышкой экрана и тряской 700 ms.
- Если вы её уничтожили: появляется надпись «ОБЕЗВРЕЖЕНА!», и босс становится уязвим (двойной урон).
- Одновременно может существовать только одна бомба. Карта `bomb`, сыгранная при живой бомбе, ничего не делает.
- Отсчёт идёт по часам босса, поэтому пауза в игре останавливает и его. Смена фазы убирает существующую бомбу без взрыва.
- Карта `bomb` у Emperor ставит бомбу только когда HP босса опустилось до 18% или ниже. Иначе он вместо этого выпускает кольцо из 13 снарядов со скоростью 3.4.

## Числа
- Chrono: отсчёт `6400 − 400 × фаза` ms, то есть `6000` / `5600` / `5200` ms в фазах 1 / 2 / 3.
- Chrono: во время отсчёта босс выпускает веер из 3 снарядов (разброс 40, скорость 3.2) через 1500 ms и через 3400 ms после установки. Длительность карты 2500 ms.
- Emperor: отсчёт `6500` ms.
- Уязвимость удваивает урон, см. [Mech-Boss-Exposed](Mech-Boss-Exposed).

## Как с этим справиться
- Цельтесь в бомбу сразу, как она появилась, и уворачивайтесь от вееров босса во время стрельбы.
- Чем сильнее ваш корабль, тем прочнее бомба, поэтому начинайте рано.
- После обезвреживания используйте уязвимость: урон по боссу в это время удваивается.

## Ссылки
[Bosses](Bosses) · [Boss-Chrono](Boss-Chrono) · [Boss-Emperor](Boss-Emperor) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# Mécanique : Bombe à retardement

> Le boss pose une bombe avec compte à rebours : détruisez-la à temps et le boss est exposé, sinon elle explose sur vous.

| Élément | Valeur |
|---|---|
| Boss | [Chrono](Boss-Chrono) (niveau 675), [Emperor](Boss-Emperor) (niveau 1000, phase 3 uniquement) |
| Dégâts de l'explosion (Chrono) | 240 |
| Dégâts de l'explosion (Emperor) | 320 |
| Exposition après désamorçage (Chrono) | 2200 ms |
| Exposition après désamorçage (Emperor) | 3000 ms |
| Taille | 64×64 px |

## Fonctionnement
- La bombe apparaît à une position horizontale aléatoire entre 40 et (largeur de l'arène moins 104) px, à 42 % de la hauteur de l'arène, et affiche le compte à rebours en secondes sur sa surface.
- Vos tirs la touchent. Ses PV valent `9` fois la puissance du vaisseau (`bulletDamage × fireRate`, au minimum 1), arrondi. Avec le vaisseau Classic, cela donne 9. Pour Emperor, c'est `10` fois la puissance du vaisseau.
- Si le compte atteint zéro : le boss vous inflige les dégâts complets, où que vous soyez, avec un flash d'écran et une secousse de 700 ms.
- Si vous la détruisez : le message « DÉSAMORCÉE ! » s'affiche et le boss est exposé (dégâts doublés).
- Une seule bombe peut exister à la fois. Une carte `bomb` jouée alors qu'une bombe est en place ne fait rien.
- Le compte tourne sur l'horloge du boss : mettre le jeu en pause le met aussi en pause. Un changement de phase retire la bombe existante sans explosion.
- La carte `bomb` d'Emperor ne pose une bombe que lorsque les PV du boss sont à 18 % ou moins. Sinon il tire à la place un anneau de 13 projectiles à la vitesse 3.4.

## Chiffres
- Chrono : compte à rebours de `6400 − 400 × phase` ms, soit `6000` / `5600` / `5200` ms aux phases 1 / 2 / 3.
- Chrono : pendant le compte, le boss tire un éventail de 3 tirs (écart 40, vitesse 3.2) à 1500 ms et à 3400 ms après la pose. Durée de la carte : 2500 ms.
- Emperor : compte à rebours de `6500` ms.
- L'exposition double les dégâts, voir [Mech-Boss-Exposed](Mech-Boss-Exposed).

## Comment s'en sortir
- Visez la bombe dès son apparition et esquivez les éventails du boss pendant que vous tirez.
- Plus votre vaisseau est puissant, plus la bombe est résistante : commencez tôt.
- Après le désamorçage, profitez de l'exposition : les dégâts infligés au boss sont doublés pendant ce temps.

## Liens
[Bosses](Bosses) · [Boss-Chrono](Boss-Chrono) · [Boss-Emperor](Boss-Emperor) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# Mecánica: Bomba de relojería

> El jefe planta una bomba con cuenta atrás: si la destruyes a tiempo el jefe queda expuesto, y si no, te explota encima.

| Elemento | Valor |
|---|---|
| Jefes | [Chrono](Boss-Chrono) (nivel 675), [Emperor](Boss-Emperor) (nivel 1000, solo fase 3) |
| Daño de la explosión (Chrono) | 240 |
| Daño de la explosión (Emperor) | 320 |
| Exposición tras desactivarla (Chrono) | 2200 ms |
| Exposición tras desactivarla (Emperor) | 3000 ms |
| Tamaño | 64×64 px |

## Cómo funciona
- La bomba aparece en una posición horizontal aleatoria entre 40 y (ancho de la arena menos 104) px, al 42 % de la altura de la arena, y muestra la cuenta atrás en segundos sobre su superficie.
- Tus balas la golpean. Su HP es `9` veces la potencia de la nave (`bulletDamage × fireRate`, mínimo 1), redondeado. Con la nave Classic son 9. En Emperor es `10` veces la potencia de la nave.
- Si la cuenta llega a cero: el jefe te golpea con daño completo estés donde estés, con destello de pantalla y una sacudida de 700 ms.
- Si la destruyes: aparece el mensaje «¡DESACTIVADA!» y el jefe queda expuesto (daño doble).
- Solo puede existir una bomba a la vez. Una carta `bomb` jugada con una bomba viva no hace nada.
- La cuenta corre con el reloj del jefe, así que pausar el juego también la pausa. Un cambio de fase retira la bomba existente sin explosión.
- La carta `bomb` de Emperor solo planta una bomba cuando el HP del jefe está en 18 % o menos. Si no, dispara un anillo de 13 proyectiles a velocidad 3.4.

## Números
- Chrono: cuenta atrás de `6400 − 400 × fase` ms, es decir `6000` / `5600` / `5200` ms en las fases 1 / 2 / 3.
- Chrono: durante la cuenta el jefe dispara un abanico de 3 disparos (apertura 40, velocidad 3.2) a los 1500 ms y a los 3400 ms de plantar la bomba. Duración de la carta: 2500 ms.
- Emperor: cuenta atrás de `6500` ms.
- La exposición duplica el daño, ver [Mech-Boss-Exposed](Mech-Boss-Exposed).

## Cómo afrontarlo
- Apunta a la bomba en cuanto aparezca y esquiva los abanicos del jefe mientras disparas.
- Cuanto más potente es tu nave, más resistente es la bomba, así que empieza pronto.
- Tras desactivarla, aprovecha la exposición: el daño al jefe se duplica mientras dura.

## Enlaces
[Bosses](Bosses) · [Boss-Chrono](Boss-Chrono) · [Boss-Emperor](Boss-Emperor) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)
