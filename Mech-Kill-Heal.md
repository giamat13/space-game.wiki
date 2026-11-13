# מכניקה: ריפוי בהריגה (Kill Heal)

**מוגדר ב:** `js/updates.js` (הריגת יריב בכדור, בערך שורה 511 ואילך).

## הכלל

כשיריב נהרג בכדור של השחקן, קורים שני דברים, בסדר הזה:

1. **ריפוי קבוע לפי היריב**: אם ל-[היריב](Enemies) יש ערך `heal` גדול מאפס, השחקן מתרפא מיד בכמות הזו (למשל Blue: 75 HP). זה לא תלוי בניקוד.
2. **ריפוי בחציית סף של 300 נקודות**: אם ההריגה חוצה סף של 300 (כלומר `floor(score / 300)` גדל):
   - ליריב עם `heal` גדול מאפס: השחקן מתרפא **75% מה-HP המרבי** במקום הריפוי הקבוע.
   - ליריב עם `heal` = 0: השחקן מתרפא **20 HP**.
   - מופיעה הודעה `msgCritRepair` (וביריב בלי ריפוי: `msgRepairFlat`).
   - כשאין חציית סף ויש ריפוי קבוע, מופיעה הודעה עם הריפוי והנקודות (`msgRepairPts`).

## אילו יריבים מזכים בריפוי

| יריב | ערך `heal` |
|---|---|
| [Red](Enemy-Red) | 0 (לא מזכה) |
| [Orange](Enemy-Orange) | 50 |
| [Green](Enemy-Green) | 35 |
| [Blue](Enemy-Blue) | 75 |
| [Wasp](Enemy-Wasp) | 20 |
| [Splitter](Enemy-Splitter) | 25 |
| [Shard](Enemy-Shard) | 0 |
| [Warden](Enemy-Warden) | 40 |
| [Sniper](Enemy-Sniper) | 30 |
| [Diver](Enemy-Diver) | 25 |
| [Medic](Enemy-Medic) | 60 |
| [Layer](Enemy-Layer) | 35 |
| [Phase](Enemy-Phase) | 30 |
| [Carrier](Enemy-Carrier) | 90 |
| [Fighter](Enemy-Fighter) | 0 |
| [Orbiter](Enemy-Orbiter) | 40 |
| [Leech](Enemy-Leech) | 40 |
| [Juggernaut](Enemy-Juggernaut) | 120 |
| [Swarm](Enemy-Swarm) | 0 |
| [Wraith](Enemy-Wraith) | 60 |

ערך `heal` הוא הכמות הקבועה לכל הריגה. יריב עם 0 לא מרפא בהריגה רגילה, אבל מקבל 20 HP כשההריגה חוצה סף של 300.

## טיפים

- כשההריגה חוצה את סף ה-300, הריפוי הוא 75% מה-HP המרבי, והוא הרבה יותר גדול מהריפוי הקבוע. תכננו את ההריגות סביב הסף.
- אחרי בוס מתקבל [שריון](Mech-Boss-Plating) נוסף, כך שה-HP המרבי גדל.

## קישורים

[Pickups](Pickups) · [Scoring](Scoring) · [Gameplay-Basics](Gameplay-Basics)

---

# Mechanic: Kill Heal

**Defined in:** `js/updates.js` (an enemy killed by a bullet, around line 511 onwards).

## The rule

When an enemy is killed by the player's bullet, two things can happen, in this order:

1. **Flat heal per enemy**: if the [enemy](Enemies) has a `heal` value above 0, the player heals that amount straight away (for example, Blue: 75 HP). This does not depend on points.
2. **Heal on crossing a 300-point threshold**: if the kill takes the score across a 300 boundary (that is, `floor(score / 300)` goes up):
   - Enemy with `heal` above 0: the player heals **75% of max HP** instead of the flat heal.
   - Enemy with `heal` = 0: the player heals **20 HP**.
   - The message `msgCritRepair` appears (for an enemy with no heal: `msgRepairFlat`).
   - When there is no threshold crossing and there is a flat heal, a message shows the heal and the points (`msgRepairPts`).

## Which enemies heal

| Enemy | `heal` value |
|---|---|
| [Red](Enemy-Red) | 0 (no heal) |
| [Orange](Enemy-Orange) | 50 |
| [Green](Enemy-Green) | 35 |
| [Blue](Enemy-Blue) | 75 |
| [Wasp](Enemy-Wasp) | 20 |
| [Splitter](Enemy-Splitter) | 25 |
| [Shard](Enemy-Shard) | 0 |
| [Warden](Enemy-Warden) | 40 |
| [Sniper](Enemy-Sniper) | 30 |
| [Diver](Enemy-Diver) | 25 |
| [Medic](Enemy-Medic) | 60 |
| [Layer](Enemy-Layer) | 35 |
| [Phase](Enemy-Phase) | 30 |
| [Carrier](Enemy-Carrier) | 90 |
| [Fighter](Enemy-Fighter) | 0 |
| [Orbiter](Enemy-Orbiter) | 40 |
| [Leech](Enemy-Leech) | 40 |
| [Juggernaut](Enemy-Juggernaut) | 120 |
| [Swarm](Enemy-Swarm) | 0 |
| [Wraith](Enemy-Wraith) | 60 |

The `heal` value is the fixed amount for each kill. An enemy with 0 gives no heal on a normal kill, but it gives 20 HP when the kill crosses a 300 threshold.

## Tips

- When a kill crosses the 300 threshold, the heal is 75% of max HP, which is much more than the flat heal. Plan your kills around the threshold.
- After a boss you receive extra [plating](Mech-Boss-Plating), so max HP grows.

## Links

[Pickups](Pickups) · [Scoring](Scoring) · [Gameplay-Basics](Gameplay-Basics)

---

# الميكانيكا: الشفاء عند القتل (Kill Heal)

**معرّف في:** `js/updates.js` (قتل عدو بالرصاص، حوالي السطر 511 وما بعده).

## القاعدة

عندما يُقتل عدو برصاص اللاعب، يحدث أمران، بهذا الترتيب:

1. **شفاء ثابت لكل عدو**: إذا كان [العدو](Enemies) له قيمة `heal` أكبر من صفر، يُشفى اللاعب فورًا بهذه الكمية (مثلًا Blue: 75 HP). هذا لا يعتمد على النقاط.
2. **شفاء عند عبور حد 300 نقطة**: إذا وصل القتل بالنقاط إلى حد 300 (أي أن `floor(score / 300)` زاد):
   - للعدو الذي له `heal` أكبر من صفر: يُشفى اللاعب **75% من أقصى صحة** بدلًا من الشفاء الثابت.
   - للعدو الذي له `heal` = 0: يُشفى اللاعب **20 HP**.
   - تظهر الرسالة `msgCritRepair` (وللعدو بلا شفاء: `msgRepairFlat`).
   - عند عدم عبور الحد مع وجود شفاء ثابت، تظهر رسالة فيها الشفاء والنقاط (`msgRepairPts`).

## الأعداء الذين يمنحون الشفاء

| العدو | قيمة `heal` |
|---|---|
| [Red](Enemy-Red) | 0 (لا يمنح شفاءً) |
| [Orange](Enemy-Orange) | 50 |
| [Green](Enemy-Green) | 35 |
| [Blue](Enemy-Blue) | 75 |
| [Wasp](Enemy-Wasp) | 20 |
| [Splitter](Enemy-Splitter) | 25 |
| [Shard](Enemy-Shard) | 0 |
| [Warden](Enemy-Warden) | 40 |
| [Sniper](Enemy-Sniper) | 30 |
| [Diver](Enemy-Diver) | 25 |
| [Medic](Enemy-Medic) | 60 |
| [Layer](Enemy-Layer) | 35 |
| [Phase](Enemy-Phase) | 30 |
| [Carrier](Enemy-Carrier) | 90 |
| [Fighter](Enemy-Fighter) | 0 |
| [Orbiter](Enemy-Orbiter) | 40 |
| [Leech](Enemy-Leech) | 40 |
| [Juggernaut](Enemy-Juggernaut) | 120 |
| [Swarm](Enemy-Swarm) | 0 |
| [Wraith](Enemy-Wraith) | 60 |

قيمة `heal` هي الكمية الثابتة لكل قتل. العدو الذي قيمته 0 لا يمنح شفاءً في القتل العادي، لكنه يمنح 20 HP عندما يعبر القتل حد 300.

## نصائح

- عندما يعبر القتل حد 300، يكون الشفاء 75% من أقصى صحة، وهو أكبر بكثير من الشفاء الثابت. خطّط قتلاتك حول هذا الحد.
- بعد الزعيم تحصل على [درع](Mech-Boss-Plating) إضافي، فتكبر أقصى صحة.

## الروابط

[التقاطات](Pickups) · [Scoring](Scoring) · [Gameplay-Basics](Gameplay-Basics)

---

# Механика: лечение за убийство (Kill Heal)

**Определено в:** `js/updates.js` (враг, убитый пулей, примерно со строки 511 и далее).

## Правило

Когда враг убит пулей игрока, происходят два действия, в таком порядке:

1. **Фиксированное лечение за врага**: если у [врага](Enemies) значение `heal` больше нуля, игрок сразу лечится на эту величину (например, Blue: 75 HP). Это не зависит от очков.
2. **Лечение при переходе порога 300 очков**: если убийство переводит счёт через границу 300 (то есть `floor(score / 300)` растёт):
   - У врага с `heal` больше нуля: игрок лечится на **75% макс. HP** вместо фиксированного лечения.
   - У врага с `heal` = 0: игрок лечится на **20 HP**.
   - Появляется сообщение `msgCritRepair` (для врага без лечения: `msgRepairFlat`).
   - Если порог не пересечён, но есть фиксированное лечение, появляется сообщение с лечением и очками (`msgRepairPts`).

## Какие враги лечат

| Враг | Значение `heal` |
|---|---|
| [Red](Enemy-Red) | 0 (не лечит) |
| [Orange](Enemy-Orange) | 50 |
| [Green](Enemy-Green) | 35 |
| [Blue](Enemy-Blue) | 75 |
| [Wasp](Enemy-Wasp) | 20 |
| [Splitter](Enemy-Splitter) | 25 |
| [Shard](Enemy-Shard) | 0 |
| [Warden](Enemy-Warden) | 40 |
| [Sniper](Enemy-Sniper) | 30 |
| [Diver](Enemy-Diver) | 25 |
| [Medic](Enemy-Medic) | 60 |
| [Layer](Enemy-Layer) | 35 |
| [Phase](Enemy-Phase) | 30 |
| [Carrier](Enemy-Carrier) | 90 |
| [Fighter](Enemy-Fighter) | 0 |
| [Orbiter](Enemy-Orbiter) | 40 |
| [Leech](Enemy-Leech) | 40 |
| [Juggernaut](Enemy-Juggernaut) | 120 |
| [Swarm](Enemy-Swarm) | 0 |
| [Wraith](Enemy-Wraith) | 60 |

Значение `heal` — это фиксированная величина за каждое убийство. Враг со значением 0 не лечит при обычном убийстве, но даёт 20 HP, когда убийство переходит порог 300.

## Советы

- Когда убийство переходит порог 300, лечение составляет 75% макс. HP, это намного больше фиксированного лечения. Планируйте убийства вокруг этого порога.
- После босса вы получаете дополнительную [броню](Mech-Boss-Plating), поэтому макс. HP растёт.

## Ссылки

[Бонусы и опасности](Pickups) · [Scoring](Scoring) · [Gameplay-Basics](Gameplay-Basics)

---

# Mécanique : soin à la destruction (Kill Heal)

**Défini dans :** `js/updates.js` (ennemi tué par une balle, vers la ligne 511 et au-delà).

## La règle

Quand un ennemi est tué par une balle du joueur, deux effets peuvent se produire, dans cet ordre :

1. **Soin fixe par ennemi** : si l'[ennemi](Enemies) a une valeur `heal` supérieure à 0, le joueur se soigne immédiatement de ce montant (par exemple, Blue : 75 PV). Cela ne dépend pas des points.
2. **Soin au franchissement d'un seuil de 300 points** : si la destruction fait passer le score au-dessus d'un palier de 300 (c'est-à-dire que `floor(score / 300)` augmente) :
   - Ennemi avec `heal` supérieur à 0 : le joueur se soigne de **75 % des PV max** à la place du soin fixe.
   - Ennemi avec `heal` = 0 : le joueur se soigne de **20 PV**.
   - Le message `msgCritRepair` apparaît (pour un ennemi sans soin : `msgRepairFlat`).
   - Sans franchissement de seuil mais avec un soin fixe, un message affiche le soin et les points (`msgRepairPts`).

## Quels ennemis soignent

| Ennemi | Valeur `heal` |
|---|---|
| [Red](Enemy-Red) | 0 (ne soigne pas) |
| [Orange](Enemy-Orange) | 50 |
| [Green](Enemy-Green) | 35 |
| [Blue](Enemy-Blue) | 75 |
| [Wasp](Enemy-Wasp) | 20 |
| [Splitter](Enemy-Splitter) | 25 |
| [Shard](Enemy-Shard) | 0 |
| [Warden](Enemy-Warden) | 40 |
| [Sniper](Enemy-Sniper) | 30 |
| [Diver](Enemy-Diver) | 25 |
| [Medic](Enemy-Medic) | 60 |
| [Layer](Enemy-Layer) | 35 |
| [Phase](Enemy-Phase) | 30 |
| [Carrier](Enemy-Carrier) | 90 |
| [Fighter](Enemy-Fighter) | 0 |
| [Orbiter](Enemy-Orbiter) | 40 |
| [Leech](Enemy-Leech) | 40 |
| [Juggernaut](Enemy-Juggernaut) | 120 |
| [Swarm](Enemy-Swarm) | 0 |
| [Wraith](Enemy-Wraith) | 60 |

La valeur `heal` est le montant fixe de chaque destruction. Un ennemi à 0 ne soigne pas lors d'une destruction normale, mais il rend 20 PV lorsque la destruction franchit un seuil de 300.

## Conseils

- Quand une destruction franchit le seuil de 300, le soin est de 75 % des PV max, bien plus que le soin fixe. Planifiez vos destructions autour de ce seuil.
- Après un boss, vous recevez un [blindage](Mech-Boss-Plating) supplémentaire, donc les PV max augmentent.

## Liens

[Bonus](Pickups) · [Score](Scoring) · [Gameplay-Basics](Gameplay-Basics)

---

# Mecánica: curación al destruir (Kill Heal)

**Definido en:** `js/updates.js` (enemigo destruido por una bala, alrededor de la línea 511 y siguientes).

## La regla

Cuando el jugador destruye un enemigo con una bala, pueden ocurrir dos cosas, en este orden:

1. **Curación fija por enemigo**: si el [enemigo](Enemies) tiene un valor `heal` mayor que 0, el jugador se cura inmediatamente esa cantidad (por ejemplo, Blue: 75 HP). No depende de los puntos.
2. **Curación al cruzar un umbral de 300 puntos**: si la destrucción lleva la puntuación a cruzar un límite de 300 (es decir, `floor(score / 300)` sube):
   - Enemigo con `heal` mayor que 0: el jugador se cura el **75 % del HP máximo** en lugar de la curación fija.
   - Enemigo con `heal` = 0: el jugador se cura **20 HP**.
   - Aparece el mensaje `msgCritRepair` (para un enemigo sin curación: `msgRepairFlat`).
   - Si no se cruza el umbral pero hay curación fija, aparece un mensaje con la curación y los puntos (`msgRepairPts`).

## Qué enemigos curan

| Enemigo | Valor de `heal` |
|---|---|
| [Red](Enemy-Red) | 0 (no cura) |
| [Orange](Enemy-Orange) | 50 |
| [Green](Enemy-Green) | 35 |
| [Blue](Enemy-Blue) | 75 |
| [Wasp](Enemy-Wasp) | 20 |
| [Splitter](Enemy-Splitter) | 25 |
| [Shard](Enemy-Shard) | 0 |
| [Warden](Enemy-Warden) | 40 |
| [Sniper](Enemy-Sniper) | 30 |
| [Diver](Enemy-Diver) | 25 |
| [Medic](Enemy-Medic) | 60 |
| [Layer](Enemy-Layer) | 35 |
| [Phase](Enemy-Phase) | 30 |
| [Carrier](Enemy-Carrier) | 90 |
| [Fighter](Enemy-Fighter) | 0 |
| [Orbiter](Enemy-Orbiter) | 40 |
| [Leech](Enemy-Leech) | 40 |
| [Juggernaut](Enemy-Juggernaut) | 120 |
| [Swarm](Enemy-Swarm) | 0 |
| [Wraith](Enemy-Wraith) | 60 |

El valor `heal` es la cantidad fija de cada destrucción. Un enemigo con 0 no cura en una destrucción normal, pero da 20 HP cuando la destrucción cruza un umbral de 300.

## Consejos

- Cuando una destrucción cruza el umbral de 300, la curación es el 75 % del HP máximo, mucho más que la curación fija. Planifica tus destrucciones alrededor de ese umbral.
- Después de un jefe recibes [blindaje](Mech-Boss-Plating) adicional, así que el HP máximo crece.

## Enlaces

[Objetos](Pickups) · [Scoring](Scoring) · [Gameplay-Basics](Gameplay-Basics)
