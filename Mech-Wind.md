# מכניקה: רוח

> הרוח גוררת את הספינה הצידה ומסיטה כל ירייה של הבוס, ומדי פעם היא מתהפכת.

| פרט | ערך |
|---|---|
| בוס | [Gale](Boss-Gale), מופיע לראשונה בשלב 650 |
| דחיפת הספינה | 1.5 px לכל טיק משחק |
| גבול ההיסט (שליטה במצביע) | 110 px |
| הסטת ירי הבוס | 0.55 px לכל טיק משחק |
| כיוון | `-1` שמאלה או `1` ימינה, נבחר אקראית בתחילת הקרב |

## איך זה עובד
- בכל טיק משחק הרוח דוחפת את הספינה בכיוון שלה ומזיזה הצידה כל ירייה של הבוס שכבר באוויר.
- בשליטה במצביע או במגע ההיסט מהמצביע מוגבל ל-110 px. בשליטה במקשי חצים אין הגבלת היסט, ואם לא מכוונים נגד הרוח הספינה נדחפת עד הקיר.
- הקלף `turn` מכבה את הרוח ל-900 ms (הבוס רגוע בזמן הזה), ואז מפעיל אותה בכיוון ההפוך. ברגע ההיפוך הבוס חשוף ל-1000 ms.
- אם מעבר פאזה מבטל `turn` באמצע, הרוח חוזרת ונושבת ימינה (`1`).

## מספרים
- דחיפה: `1.5` px לטיק לספינה, עד היסט של `110` px.
- ירי הבוס: `0.55` px לטיק בכיוון הרוח.
- `turn`: הפסקה של `900` ms, חשיפה של `1000` ms, משך הקלף `1000` ms.
- חשיפה מכפילה נזק פי 2, ראו [Mech-Boss-Exposed](Mech-Boss-Exposed).

## איך מתמודדים
- הסיטו את הספינה נגד כיוון הרוח כל הזמן, ולא רק כשיורים.
- קחו בחשבון שהירי של הבוס מוסט עם הרוח: מי שנמצא בקצה שאליו נושבת הרוח עלול לקבל ירי שהוסט אליו.
- נצלו את החשיפה של 1000 ms אחרי היפוך הרוח כדי להפעיל נזק כפול.

## קישורים
[Bosses](Bosses) · [Boss-Gale](Boss-Gale) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# Mechanic: Wind

> The wind drags the ship sideways and bends every boss shot, and now and then it turns around.

| Item | Value |
|---|---|
| Boss | [Gale](Boss-Gale), first appears at level 650 |
| Ship push | 1.5 px per game tick |
| Offset limit (pointer control) | 110 px |
| Boss shot drift | 0.55 px per game tick |
| Direction | `-1` left or `1` right, chosen at random when the fight starts |

## How it works
- Every game tick the wind pushes the ship in its direction and shifts every boss shot already in the air sideways.
- With pointer or touch control, the offset from your pointer is capped at 110 px. With arrow keys there is no offset cap, so if you do not steer against it the ship is pushed to the wall.
- The `turn` card switches the wind off for 900 ms (the boss is calm meanwhile), then turns it on in the opposite direction. At the moment of the reversal the boss is exposed for 1000 ms.
- If a phase change cancels a `turn` midway, the wind comes back blowing right (`1`).

## Numbers
- Push: `1.5` px per tick on the ship, up to an offset of `110` px.
- Boss shots: `0.55` px per tick in the wind direction.
- `turn`: `900` ms pause, `1000` ms exposure, card length `1000` ms.
- Exposure doubles damage, see [Mech-Boss-Exposed](Mech-Boss-Exposed).

## How to deal with it
- Keep steering against the wind all the time, not only when you shoot.
- Remember that boss shots drift with the wind: standing on the side the wind blows toward can bring shots to you.
- Use the 1000 ms exposure after the wind reverses to deal double damage.

## Links
[Bosses](Bosses) · [Boss-Gale](Boss-Gale) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# الآلية: الريح

> تجرّ الريح السفينة جانبًا وتحرف كل طلقة للزعيم، وتنقلب بين حين وآخر.

| البند | القيمة |
|---|---|
| الزعيم | [Gale](Boss-Gale)، أول ظهور عند المرحلة 650 |
| دفع السفينة | 1.5 px لكل نبضة لعب |
| حدّ الإزاحة (التحكم بالمؤشر) | 110 px |
| انحراف طلقات الزعيم | 0.55 px لكل نبضة لعب |
| الاتجاه | `-1` يسارًا أو `1` يمينًا، يُختار عشوائيًا عند بدء المعركة |

## كيف تعمل
- في كل نبضة لعب تدفع الريح السفينة في اتجاهها وتزيح جانبًا كل طلقة للزعيم في الهواء.
- مع التحكم بالمؤشر أو باللمس تُحدّ الإزاحة عن المؤشر بـ 110 px. مع أزرار الأسهم لا يوجد حدّ للإزاحة، فإن لم توجّه السفينة عكس الريح تُدفع إلى الجدار.
- بطاقة `turn` توقف الريح لمدة 900 ms (يكون الزعيم هادئًا خلالها)، ثم تشغّلها في الاتجاه المعاكس. لحظة الانقلاب يكون الزعيم مكشوفًا لمدة 1000 ms.
- إذا ألغى تغيّر الطور بطاقة `turn` في منتصفها، تعود الريح وتهبّ نحو اليمين (`1`).

## الأرقام
- الدفع: `1.5` px لكل نبضة على السفينة، حتى إزاحة `110` px.
- طلقات الزعيم: `0.55` px لكل نبضة في اتجاه الريح.
- `turn`: وقفة `900` ms، كشف `1000` ms، مدة البطاقة `1000` ms.
- الكشف يضاعف الضرر مرتين، انظر [Mech-Boss-Exposed](Mech-Boss-Exposed).

## كيف تتعامل معها
- وجّه السفينة عكس الريح طوال الوقت، وليس عند إطلاق النار فقط.
- تذكّر أن طلقات الزعيم تنجرف مع الريح: الوقوف في الجهة التي تهبّ نحوها الريح قد يجلب الطلقات إليك.
- استغل الكشف لمدة 1000 ms بعد انقلاب الريح لتوجيه ضرر مضاعف.

## روابط
[Bosses](Bosses) · [Boss-Gale](Boss-Gale) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# Механика: Ветер

> Ветер сносит корабль вбок и искривляет каждый выстрел босса, а время от времени разворачивается.

| Параметр | Значение |
|---|---|
| Босс | [Gale](Boss-Gale), первое появление на уровне 650 |
| Снос корабля | 1.5 px за игровой тик |
| Предел смещения (управление указателем) | 110 px |
| Снос выстрелов босса | 0.55 px за игровой тик |
| Направление | `-1` влево или `1` вправо, выбирается случайно в начале боя |

## Как работает
- Каждый игровой тик ветер толкает корабль в своём направлении и сдвигает вбок все выстрелы босса, уже находящиеся в воздухе.
- При управлении указателем или касанием смещение от указателя ограничено 110 px. При управлении стрелками предела смещения нет, и если не рулить против ветра, корабль прижмёт к стене.
- Карта `turn` выключает ветер на 900 ms (босс в это время спокоен), затем включает его в обратную сторону. В момент разворота босс уязвим 1000 ms.
- Если смена фазы прервала `turn` на полпути, ветер возвращается и дует вправо (`1`).

## Числа
- Снос: `1.5` px за тик для корабля, до смещения `110` px.
- Выстрелы босса: `0.55` px за тик по направлению ветра.
- `turn`: пауза `900` ms, уязвимость `1000` ms, длительность карты `1000` ms.
- Уязвимость удваивает урон, см. [Mech-Boss-Exposed](Mech-Boss-Exposed).

## Как с этим справиться
- Постоянно рулите против ветра, а не только во время стрельбы.
- Помните, что выстрелы босса сносит ветром: если стоять с той стороны, куда дует, выстрелы могут прийти к вам.
- Используйте уязвимость в 1000 ms после разворота ветра, чтобы наносить двойной урон.

## Ссылки
[Bosses](Bosses) · [Boss-Gale](Boss-Gale) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# Mécanique : Vent

> Le vent pousse le vaisseau sur le côté et courbe chaque tir du boss, puis il lui arrive de tourner.

| Élément | Valeur |
|---|---|
| Boss | [Gale](Boss-Gale), premier combat au niveau 650 |
| Poussée sur le vaisseau | 1.5 px par tick de jeu |
| Limite de décalage (contrôle au pointeur) | 110 px |
| Dérive des tirs du boss | 0.55 px par tick de jeu |
| Direction | `-1` gauche ou `1` droite, tirée au hasard au début du combat |

## Fonctionnement
- À chaque tick de jeu, le vent pousse le vaisseau dans sa direction et décale sur le côté chaque tir du boss déjà en l'air.
- Avec le pointeur ou le tactile, le décalage par rapport au pointeur est plafonné à 110 px. Avec les flèches du clavier, il n'y a pas de plafond : sans braquer contre le vent, le vaisseau finit contre le mur.
- La carte `turn` coupe le vent pendant 900 ms (le boss est calme pendant ce temps), puis le relance dans le sens opposé. Au moment du retournement, le boss est exposé 1000 ms.
- Si un changement de phase annule un `turn` en cours de route, le vent revient et souffle vers la droite (`1`).

## Chiffres
- Poussée : `1.5` px par tick sur le vaisseau, jusqu'à un décalage de `110` px.
- Tirs du boss : `0.55` px par tick dans le sens du vent.
- `turn` : pause de `900` ms, exposition de `1000` ms, durée de la carte `1000` ms.
- L'exposition double les dégâts, voir [Mech-Boss-Exposed](Mech-Boss-Exposed).

## Comment s'en sortir
- Braquez en permanence contre le vent, pas seulement quand vous tirez.
- N'oubliez pas que les tirs du boss dérivent avec le vent : se placer du côté vers lequel il souffle peut vous amener les tirs.
- Profitez des 1000 ms d'exposition après le retournement du vent pour infliger des dégâts doublés.

## Liens
[Bosses](Bosses) · [Boss-Gale](Boss-Gale) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)

---

# Mecánica: Viento

> El viento arrastra la nave de lado y curva cada disparo del jefe, y de vez en cuando cambia de sentido.

| Elemento | Valor |
|---|---|
| Jefe | [Gale](Boss-Gale), primer combate en el nivel 650 |
| Empuje sobre la nave | 1.5 px por tick de juego |
| Límite de desvío (control con puntero) | 110 px |
| Deriva de los disparos del jefe | 0.55 px por tick de juego |
| Dirección | `-1` izquierda o `1` derecha, elegida al azar al empezar el combate |

## Cómo funciona
- En cada tick de juego el viento empuja la nave en su dirección y desplaza de lado cada disparo del jefe que ya está en el aire.
- Con puntero o pantalla táctil, el desvío respecto al puntero está limitado a 110 px. Con las flechas del teclado no hay límite de desvío, así que si no se corrige contra el viento la nave acaba contra la pared.
- La carta `turn` apaga el viento durante 900 ms (el jefe está en calma mientras tanto) y luego lo enciende en sentido contrario. En el momento del giro el jefe queda expuesto 1000 ms.
- Si un cambio de fase cancela un `turn` a medias, el viento vuelve soplando hacia la derecha (`1`).

## Números
- Empuje: `1.5` px por tick sobre la nave, hasta un desvío de `110` px.
- Disparos del jefe: `0.55` px por tick en la dirección del viento.
- `turn`: pausa de `900` ms, exposición de `1000` ms, duración de la carta `1000` ms.
- La exposición duplica el daño, ver [Mech-Boss-Exposed](Mech-Boss-Exposed).

## Cómo afrontarlo
- Corrige contra el viento todo el tiempo, no solo cuando disparas.
- Recuerda que los disparos del jefe derivan con el viento: colocarte del lado hacia el que sopla puede traerte los disparos.
- Aprovecha la exposición de 1000 ms tras el giro del viento para hacer daño doble.

## Enlaces
[Bosses](Bosses) · [Boss-Gale](Boss-Gale) · [Mech-Boss-Exposed](Mech-Boss-Exposed) · [Mech-Boss-Phases](Mech-Boss-Phases)
