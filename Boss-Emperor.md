# קיסר הריק

![קיסר הריק](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-emperor.png)

> סוף המסע

**רמז במשחק:** כל שלב הוא קרב אחר. השתמשו בכל מה שלמדתם

הבוס הסופי במשחק, בשלב 1000. זהו בוס אבן דרך.

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 1000 |
| צבע | `#ff3df0` |
| גודל | 260 px רוחב, 200 px גובה |
| מכפיל HP | ×2.2 |
| הפסקה בסיסית בין התקפות | 1300 ms |
| טריקים שהוא לא לוקח בעלייה | `gravity`, `shards`, `orbs`, `dusk` |

## פאזות
- פאזה 1 (מעל 66% HP): `fan`, `pull`, `ring`, `beam`
- פאזה 2 (33%–66%): `orb`, `clones`, `orb`, `crush`
- פאזה 3 (מתחת ל-33%): `dusk`, `lanes`, `nova`, `spiral`, `bomb`

## מכניקה
- **רסיסים:** בתחילת הקרב נבנית טבעת של 5 רסיסים (ראו [Mech-Shard-Ring](Mech-Shard-Ring)). בכל פאזה הרסיסים נמחקים. בפאזה 3, 1.6 שניות אחרי המעבר, נבנית טבעת של 4 רסיסים שמסתובבת לכיוון ההפוך.
- **מגן פאזה 2:** בפאזה 2 כל פגיעה, רגילה או יכולת, עושה 45% מהנזק.
- **שיבוטים:** ירי רגיל מסיר את כל השיבוטים. יכולות לא.
- **תנועה:** הקיסר מתנדנד ימינה ושמאלה בראש המסך, במחזור של כ-2.1 שניות.
- **התקפות:**
  - `fan`: 5 ירי, פיזור 60, מהירות 3.7.
  - `pull`: משיכה אליו למשך 2.6 שניות ([Mech-Pull](Mech-Pull)), ואחריה קרן של 110 px אל מרכזו.
  - `ring`: 13 ירי, מהירות 3.4.
  - `beam`: קרן של 96 px שעוקבת אחריכם לזמן קצר, ואחריה חשיפה של 1.2 שניות.
  - `spiral`: 22 ירי בספירלה.
  - `orb`: כדורים יוצאים אליכם וחוזרים אליו, ופוגעים בו בחזרה ([Mech-Orb](Mech-Orb)).
  - `clones`: הקיסר מתחבא, ושיבוטים מופיעים במקומות אחרים למשך 4.8 שניות ([Mech-Clones](Mech-Clones)).
  - `crush`: שני קירות נסגרים מהצדדים ומשאירים פתח של 150 px. הפתח מסומן על הרצפה, הקירות נסגרים תוך 2.6 שניות ונשארים סגורים 3 שניות.
  - `dusk`: חושך למשך 4.2 שניות ([Mech-Darkness](Mech-Darkness)), ואחריו טבעת של 9 ירי.
  - `lanes`: הזירה מחולקת ל-5 עמודות, ורק אחת בטוחה. אזהרה של 1.25 שניות.
  - `nova`: סלע שנע על המסך ([Mech-Nova](Mech-Nova)), אזהרה של 3 שניות.
  - `bomb`: כשהקיסר נמצא ב-18% HP או פחות, הוא מפעיל פצצת זמן. יש 6.5 שניות להשמיד אותה. אם לא, היא מתפוצצת ועושה 320 נזק. השמדה שלה חושפת את הקיסר 3 שניות. פצצה אחת בכל רגע ([Mech-Time-Bomb](Mech-Time-Bomb)).

## איך מנצחים
- כל פאזה היא קרב אחר. למדו את הקלפים לפני שאתם מתחייבים.
- בפאזה 2 כל מה שאתם עושים מתבטא ב-45%, לכן היו סבלניים וכוונו לחלונות החשיפה.
- ירי רגיל מסיר שיבוטים.
- השמידו את הפצצה לפני שהטיימר נגמר.
- ירו דרך הפערים בטבעת הרסיסים.

## קישורים
[Bosses](Bosses) · [Mech-Boss-Phases](Mech-Boss-Phases) · [Mech-Shard-Ring](Mech-Shard-Ring) · [Mech-Time-Bomb](Mech-Time-Bomb)

---

# Void Emperor

![Void Emperor](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-emperor.png)

> The end of the journey

**In-game hint:** Every phase is a different fight. Use everything you learned

The final boss of the game, at level 1000. It is a milestone boss.

| Item | Value |
|---|---|
| First appears at level | 1000 |
| Colour | `#ff3df0` |
| Size | 260 px wide, 200 px tall |
| HP factor | ×2.2 |
| Base pause between attacks | 1300 ms |
| Tricks it never borrows (when ascended) | `gravity`, `shards`, `orbs`, `dusk` |

## Phases
- Phase 1 (above 66% HP): `fan`, `pull`, `ring`, `beam`
- Phase 2 (33%–66%): `orb`, `clones`, `orb`, `crush`
- Phase 3 (below 33%): `dusk`, `lanes`, `nova`, `spiral`, `bomb`

## Mechanic
- **Shards:** the fight starts with a ring of 5 shards (see [Mech-Shard-Ring](Mech-Shard-Ring)). Each phase clears them. In phase 3, 1.6 s after the change, a ring of 4 shards starts turning the other way.
- **Phase 2 shield:** in phase 2 every hit, normal or ability, does 45% damage.
- **Clones:** a normal shot removes all clones. Abilities do not.
- **Movement:** the Emperor sways left and right across the top of the screen, one full cycle about every 2.1 s.
- **Attacks:**
  - `fan`: 5 shots, spread 60, speed 3.7.
  - `pull`: pulls you toward it for 2.6 s ([Mech-Pull](Mech-Pull)), then a 110 px beam aimed at its centre.
  - `ring`: 13 shots, speed 3.4.
  - `beam`: a 96 px beam that tracks you briefly, then 1.2 s of exposure.
  - `spiral`: 22 shots in a spiral.
  - `orb`: orbs fly out at you and come back to the Emperor, hitting it on the way back ([Mech-Orb](Mech-Orb)).
  - `clones`: the Emperor hides and clones appear in other spots for 4.8 s ([Mech-Clones](Mech-Clones)).
  - `crush`: two walls close in from the sides, leaving a 150 px gap. The gap is marked on the floor, the walls shut within 2.6 s and stay shut for 3 s.
  - `dusk`: darkness for 4.2 s ([Mech-Darkness](Mech-Darkness)), then a ring of 9 shots.
  - `lanes`: the arena is cut into 5 columns and only one is safe. 1.25 s warning.
  - `nova`: a rock sweeps across the screen ([Mech-Nova](Mech-Nova)), 3 s warning.
  - `bomb`: once the Emperor is at 18% HP or less, it arms a time bomb. You have 6.5 s to destroy it. If you do not, it explodes for 320 damage. Destroying it exposes the Emperor for 3 s. Only one bomb at a time ([Mech-Time-Bomb](Mech-Time-Bomb)).

## How to beat it
- Each phase is a different fight. Learn the attack deck before you commit.
- In phase 2 everything you do counts for 45%, so be patient and aim for the exposed windows.
- Normal shots clear clones.
- Destroy the bomb before its timer runs out.
- Shoot through the gaps in the shard ring.

## Links
[Bosses](Bosses) · [Mech-Boss-Phases](Mech-Boss-Phases) · [Mech-Shard-Ring](Mech-Shard-Ring) · [Mech-Time-Bomb](Mech-Time-Bomb)

---

# إمبراطور الفراغ

![إمبراطور الفراغ](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-emperor.png)

> نهاية الرحلة

**تلميح في اللعبة:** كل طور قتال مختلف. استخدم كل ما تعلمته

الزعيم النهائي في اللعبة، عند المرحلة 1000. وهو زعيم معلم.

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 1000 |
| اللون | `#ff3df0` |
| الحجم | 260 px عرضًا، 200 px ارتفاعًا |
| معامل الصحة | ×2.2 |
| الوقفة الأساسية بين الهجمات | 1300 ms |
| حيل لا يستعيرها عند الصعود | `gravity`, `shards`, `orbs`, `dusk` |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `fan`, `pull`, `ring`, `beam`
- الطور 2 (33%–66%): `orb`, `clones`, `orb`, `crush`
- الطور 3 (تحت 33%): `dusk`, `lanes`, `nova`, `spiral`, `bomb`

## الآلية
- **الشظايا:** يبدأ القتال بحلقة من 5 شظايا (انظر [Mech-Shard-Ring](Mech-Shard-Ring)). تُمحى الشظايا في كل طور. في الطور 3، بعد 1.6 ثانية من التغيير، تُبنى حلقة من 4 شظايا تدور في الاتجاه المعاكس.
- **درع الطور 2:** في الطور 2 كل إصابة، عادية أو قدرة، تُحسب بنسبة 45% من الضرر.
- **النسخ:** الطلقة العادية تزيل كل النسخ. القدرات لا تزيلها.
- **الحركة:** يتأرجح الإمبراطور يمينًا ويسارًا في أعلى الشاشة، بدورة كاملة كل نحو 2.1 ثانية.
- **الهجمات:**
  - `fan`: 5 طلقات، انتشار 60، سرعة 3.7.
  - `pull`: يسحبك نحوه لمدة 2.6 ثانية ([Mech-Pull](Mech-Pull))، ثم شعاع بعرض 110 px نحو مركزه.
  - `ring`: 13 طلقة، سرعة 3.4.
  - `beam`: شعاع بعرض 96 px يتتبعك لفترة قصيرة، ثم 1.2 ثانية من الكشف.
  - `spiral`: 22 طلقة في لولب.
  - `orb`: كرات تنطلق نحوك ثم تعود إليه، فتصيبه في طريق العودة ([Mech-Orb](Mech-Orb)).
  - `clones`: يختبئ الإمبراطور وتظهر نسخ في أماكن أخرى لمدة 4.8 ثانية ([Mech-Clones](Mech-Clones)).
  - `crush`: جداران يقتربان من الجانبين ويتركان فجوة بعرض 150 px. تُعلَّم الفجوة على الأرض، ويُغلق الجداران خلال 2.6 ثانية ويبقيان مغلقين 3 ثوان.
  - `dusk`: ظلام لمدة 4.2 ثانية ([Mech-Darkness](Mech-Darkness))، ثم حلقة من 9 طلقات.
  - `lanes`: تُقسَّم الساحة إلى 5 أعمدة، ولا يبقى إلا عمود آمن واحد. تحذير 1.25 ثانية.
  - `nova`: صخرة تمر عبر الشاشة ([Mech-Nova](Mech-Nova))، تحذير 3 ثوان.
  - `bomb`: عندما يصل الإمبراطور إلى 18% من الصحة أو أقل، يُفعّل قنبلة موقوتة. لديك 6.5 ثانية لتدميرها، وإلا انفجرت وسببت 320 ضررًا. تدميرها يكشف الإمبراطور 3 ثوان. قنبلة واحدة في كل لحظة ([Mech-Time-Bomb](Mech-Time-Bomb)).

## كيف تهزمه
- كل طور قتال مختلف. تعلّم مجموعة الهجمات قبل أن تلتزم.
- في الطور 2 كل ما تفعله يُحسب بنسبة 45%، فكن صبورًا وركّز على نوافذ الكشف.
- الطلقات العادية تزيل النسخ.
- دمّر القنبلة قبل انتهاء مؤقتها.
- أطلق عبر فجوات حلقة الشظايا.

## روابط
[Bosses](Bosses) · [Mech-Boss-Phases](Mech-Boss-Phases) · [Mech-Shard-Ring](Mech-Shard-Ring) · [Mech-Time-Bomb](Mech-Time-Bomb)

---

# Император Пустоты

![Император Пустоты](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-emperor.png)

> Конец пути

**Подсказка в игре:** Каждая фаза — другой бой. Используйте всё, что вы узнали

Финальный босс игры, на уровне 1000. Это босс-веха.

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 1000 |
| Цвет | `#ff3df0` |
| Размер | 260 px в ширину, 200 px в высоту |
| Множитель HP | ×2.2 |
| Базовая пауза между атаками | 1300 ms |
| Приёмы, которые он не заимствует (при возвышении) | `gravity`, `shards`, `orbs`, `dusk` |

## Фазы
- Фаза 1 (выше 66% HP): `fan`, `pull`, `ring`, `beam`
- Фаза 2 (33%–66%): `orb`, `clones`, `orb`, `crush`
- Фаза 3 (ниже 33%): `dusk`, `lanes`, `nova`, `spiral`, `bomb`

## Механика
- **Осколки:** бой начинается с кольца из 5 осколков (см. [Mech-Shard-Ring](Mech-Shard-Ring)). В каждой фазе осколки исчезают. В фазе 3, через 1.6 с после смены фазы, появляется кольцо из 4 осколков, вращающееся в обратную сторону.
- **Защита фазы 2:** в фазе 2 каждое попадание, обычное или способностью, наносит 45% урона.
- **Клоны:** обычный выстрел убирает все клоны. Способности — нет.
- **Движение:** Император покачивается влево и вправо в верхней части экрана, полный цикл около 2.1 с.
- **Атаки:**
  - `fan`: 5 выстрелов, разброс 60, скорость 3.7.
  - `pull`: тянет вас к себе на 2.6 с ([Mech-Pull](Mech-Pull)), затем луч шириной 110 px в его центр.
  - `ring`: 13 выстрелов, скорость 3.4.
  - `beam`: луч шириной 96 px, ненадолго следящий за вами, затем 1.2 с открытости.
  - `spiral`: 22 выстрела по спирали.
  - `orb`: сферы летят в вашу сторону и возвращаются к нему, раня его на обратном пути ([Mech-Orb](Mech-Orb)).
  - `clones`: Император прячется, а клоны появляются в других местах на 4.8 с ([Mech-Clones](Mech-Clones)).
  - `crush`: две стены сходятся с боков, оставляя проём 150 px. Проём отмечен на полу, стены смыкаются за 2.6 с и держатся 3 с.
  - `dusk`: тьма на 4.2 с ([Mech-Darkness](Mech-Darkness)), затем кольцо из 9 выстрелов.
  - `lanes`: арена делится на 5 колонн, безопасна только одна. Предупреждение 1.25 с.
  - `nova`: скала проносится по экрану ([Mech-Nova](Mech-Nova)), предупреждение 3 с.
  - `bomb`: когда Император на 18% HP или ниже, он запускает бомбу с таймером. У вас 6.5 с, чтобы её уничтожить. Иначе она взрывается и наносит 320 урона. Уничтожение бомбы открывает Императора на 3 с. Одновременно только одна бомба ([Mech-Time-Bomb](Mech-Time-Bomb)).

## Как победить
- Каждая фаза — другой бой. Изучите колоду приёмов, прежде чем вкладываться.
- В фазе 2 всё, что вы делаете, засчитывается на 45%, поэтому терпите и целитесь в окна открытости.
- Обычные выстрелы убирают клоны.
- Уничтожьте бомбу до конца таймера.
- Стреляйте сквозь просветы в кольце осколков.

## Ссылки
[Bosses](Bosses) · [Mech-Boss-Phases](Mech-Boss-Phases) · [Mech-Shard-Ring](Mech-Shard-Ring) · [Mech-Time-Bomb](Mech-Time-Bomb)

---

# Empereur du Vide

![Empereur du Vide](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-emperor.png)

> La fin du voyage

**Indice en jeu :** Chaque phase est un combat différent. Utilise tout ce que tu as appris

Le boss final du jeu, au niveau 1000. C’est un boss-jalon.

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 1000 |
| Couleur | `#ff3df0` |
| Taille | 260 px de large, 200 px de haut |
| Multiplicateur de PV | ×2.2 |
| Pause de base entre attaques | 1300 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | `gravity`, `shards`, `orbs`, `dusk` |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `fan`, `pull`, `ring`, `beam`
- Phase 2 (33 %–66 %) : `orb`, `clones`, `orb`, `crush`
- Phase 3 (en dessous de 33 %) : `dusk`, `lanes`, `nova`, `spiral`, `bomb`

## Mécanique
- **Éclats :** le combat commence avec un anneau de 5 éclats (voir [Mech-Shard-Ring](Mech-Shard-Ring)). Chaque phase les supprime. En phase 3, 1.6 s après le changement, un anneau de 4 éclats se met à tourner en sens inverse.
- **Bouclier de phase 2 :** en phase 2, chaque coup, normal ou capacité, inflige 45 % des dégâts.
- **Clones :** un tir normal supprime tous les clones. Les capacités ne le font pas.
- **Mouvement :** l’Empereur se balance de gauche à droite en haut de l’écran, un cycle complet d’environ 2.1 s.
- **Attaques :**
  - `fan` : 5 tirs, écart 60, vitesse 3.7.
  - `pull` : t’attire vers lui pendant 2.6 s ([Mech-Pull](Mech-Pull)), puis un rayon de 110 px visant son centre.
  - `ring` : 13 tirs, vitesse 3.4.
  - `beam` : un rayon de 96 px qui te suit brièvement, puis 1.2 s d’exposition.
  - `spiral` : 22 tirs en spirale.
  - `orb` : des orbes partent vers toi puis reviennent vers lui, le blessant au retour ([Mech-Orb](Mech-Orb)).
  - `clones` : l’Empereur se cache et des clones apparaissent ailleurs pendant 4.8 s ([Mech-Clones](Mech-Clones)).
  - `crush` : deux murs se referment depuis les côtés en laissant un passage de 150 px. Le passage est marqué au sol, les murs se referment en 2.6 s et restent fermés 3 s.
  - `dusk` : obscurité pendant 4.2 s ([Mech-Darkness](Mech-Darkness)), puis un anneau de 9 tirs.
  - `lanes` : l’arène est coupée en 5 colonnes, une seule est sûre. Avertissement de 1.25 s.
  - `nova` : un rocher traverse l’écran ([Mech-Nova](Mech-Nova)), avertissement de 3 s.
  - `bomb` : quand l’Empereur tombe à 18 % des PV ou moins, il arme une bombe à retardement. Tu as 6.5 s pour la détruire, sinon elle explose et inflige 320 dégâts. La détruire expose l’Empereur pendant 3 s. Une seule bombe à la fois ([Mech-Time-Bomb](Mech-Time-Bomb)).

## Comment le vaincre
- Chaque phase est un combat différent : apprends le jeu d’attaques avant de t’engager.
- En phase 2, tout ce que tu fais compte pour 45 % : sois patient et vise les fenêtres d’exposition.
- Les tirs normaux suppriment les clones.
- Détruis la bombe avant la fin de son compte à rebours.
- Tire à travers les trous de l’anneau d’éclats.

## Liens
[Bosses](Bosses) · [Mech-Boss-Phases](Mech-Boss-Phases) · [Mech-Shard-Ring](Mech-Shard-Ring) · [Mech-Time-Bomb](Mech-Time-Bomb)

---

# Emperador del Vacío

![Emperador del Vacío](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-emperor.png)

> El fin del viaje

**Pista en el juego:** Cada fase es una pelea distinta. Usa todo lo que aprendiste

El jefe final del juego, en el nivel 1000. Es un jefe de hito.

| Dato | Valor |
|---|---|
| Primera aparición (nivel) | 1000 |
| Color | `#ff3df0` |
| Tamaño | 260 px de ancho, 200 px de alto |
| Factor de HP | ×2.2 |
| Pausa base entre ataques | 1300 ms |
| Trucos que nunca toma prestados (si asciende) | `gravity`, `shards`, `orbs`, `dusk` |

## Fases
- Fase 1 (por encima del 66 % de HP): `fan`, `pull`, `ring`, `beam`
- Fase 2 (33 %–66 %): `orb`, `clones`, `orb`, `crush`
- Fase 3 (por debajo del 33 %): `dusk`, `lanes`, `nova`, `spiral`, `bomb`

## Mecánica
- **Esquirlas:** la pelea empieza con un anillo de 5 esquirlas (ver [Mech-Shard-Ring](Mech-Shard-Ring)). Cada fase las borra. En la fase 3, 1.6 s después del cambio, aparece un anillo de 4 esquirlas que gira en sentido contrario.
- **Escudo de fase 2:** en la fase 2 cada impacto, normal o de habilidad, hace el 45 % del daño.
- **Clones:** un disparo normal elimina todos los clones. Las habilidades no.
- **Movimiento:** el Emperador se balancea de izquierda a derecha por la parte superior, con un ciclo completo de unos 2.1 s.
- **Ataques:**
  - `fan`: 5 disparos, apertura 60, velocidad 3.7.
  - `pull`: te atrae hacia él durante 2.6 s ([Mech-Pull](Mech-Pull)), y luego un rayo de 110 px hacia su centro.
  - `ring`: 13 disparos, velocidad 3.4.
  - `beam`: un rayo de 96 px que te sigue brevemente, y después 1.2 s de exposición.
  - `spiral`: 22 disparos en espiral.
  - `orb`: orbes que salen hacia ti y vuelven hacia él, hiriéndolo al volver ([Mech-Orb](Mech-Orb)).
  - `clones`: el Emperador se oculta y aparecen clones en otros puntos durante 4.8 s ([Mech-Clones](Mech-Clones)).
  - `crush`: dos muros se cierran desde los lados dejando un hueco de 150 px. El hueco se marca en el suelo, los muros se cierran en 2.6 s y se mantienen cerrados 3 s.
  - `dusk`: oscuridad durante 4.2 s ([Mech-Darkness](Mech-Darkness)), y luego un anillo de 9 disparos.
  - `lanes`: la arena se divide en 5 columnas y solo una es segura. Aviso de 1.25 s.
  - `nova`: una roca cruza la pantalla ([Mech-Nova](Mech-Nova)), aviso de 3 s.
  - `bomb`: cuando el Emperador está al 18 % de HP o menos, arma una bomba temporizada. Tienes 6.5 s para destruirla; si no, explota con 320 de daño. Destruirla deja al Emperador expuesto 3 s. Solo una bomba a la vez ([Mech-Time-Bomb](Mech-Time-Bomb)).

## Cómo vencerlo
- Cada fase es una pelea distinta: aprende su mazo antes de comprometerte.
- En la fase 2 todo lo que haces cuenta el 45 %: sé paciente y apunta a las ventanas de exposición.
- Los disparos normales eliminan los clones.
- Destruye la bomba antes de que acabe su temporizador.
- Dispara por los huecos del anillo de esquirlas.

## Enlaces
[Bosses](Bosses) · [Mech-Boss-Phases](Mech-Boss-Phases) · [Mech-Shard-Ring](Mech-Shard-Ring) · [Mech-Time-Bomb](Mech-Time-Bomb)
