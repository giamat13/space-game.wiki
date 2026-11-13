# אדון העלוקות

![אדון העלוקות](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-leech.png)

> הרעב שלא נגמר

**רמז במשחק:** שבור את העמודים בצדדים — הם מרפאים אותו

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 425 |
| צבע | `#7dffb0` |
| גודל | 150 px |
| מכפיל HP | ×0.85 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | אין הגבלה |

## פאזות
- פאזה 1 (מעל 66% HP): `fan`, `tendril`, `pylons`, `fan`
- פאזה 2 (33%–66%): `tendril`, `pylons`, `ring`, `fan`
- פאזה 3 (מתחת ל-33%): `pylons`, `tendril`, `ring`, `fan`, `tendril`

## מכניקה
- עמוד: שני עמודים בשולי הזירה (שמאל וימין), 44×64 px. חיים: 5 × כוח הספינה. העמודים חוסמים את הירי שלך.
- כל עמוד משחרר עלוקה כל 700 ms; היא טסה לבוס במהירות 5 ומרפאה אותו ב-0.3% מה-HP המרבי כשהיא מגיעה.
- הריפוי לא עובר את תקרת הפאזה: 100% בפאזה 1, 66% בפאזה 2, 33% בפאזה 3.
- כשהעמוד האחרון נהרס, הבוס חשוף ל-1500 ms (נזק ×2).
- `pylons`: אם יש פחות משני עמודים, בונה מחדש את החסרים. הפסקה 500 ms.
- `fan`: מניפה של 3–5 ירי `venom`, פיזור 40°, מהירות 3.6.
- `ring`: טבעת של 9–12 ירי `venom`, מהירות 3.3.
- `tendril`: 4 / 5 / 6 מכות (לפי הפאזה) על העמודה שבה עומדת הספינה, אחת כל 360 ms. רדיוס 44, אזהרה 900 ms, נזק 70.

## איך מנצחים
- הפילו את שני העמודים; כל עוד הם חיים העלוקות מרפאות את הבוס.
- אחרי שהעמוד השני נופל יש חלון של 1500 ms עם נזק כפול.
- ב-`tendril` זוזו מהעמודה שסומנה בתוך 900 ms.
- `pylons` בונה עמודים חדשים, אז הרסו אותם שוב אם הם חוזרים.

## קישורים
[Bosses](Bosses)

---

# Leech Lord

![Leech Lord](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-leech.png)

> The endless hunger

**In-game hint:** Break the pylons at the edges — they heal it

| Item | Value |
|---|---|
| First appears at level | 425 |
| Colour | `#7dffb0` |
| Size | 150 px |
| HP factor | ×0.85 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | none |

## Phases
- Phase 1 (above 66% HP): `fan`, `tendril`, `pylons`, `fan`
- Phase 2 (33%–66%): `tendril`, `pylons`, `ring`, `fan`
- Phase 3 (below 33%): `pylons`, `tendril`, `ring`, `fan`, `tendril`

## Mechanic
- Pylon: two pylons at the arena edges (left and right), 44×64 px. HP: 5 × ship power. Pylons block your shots.
- Each pylon releases a leech every 700 ms; it flies to the boss at speed 5 and heals it for 0.3% of max HP on arrival.
- Healing never goes above the phase cap: 100% in phase 1, 66% in phase 2, 33% in phase 3.
- When the last pylon is destroyed the boss is exposed for 1500 ms (damage ×2).
- `pylons`: if fewer than two pylons remain, rebuilds the missing ones. Pause 500 ms.
- `fan`: fan of 3–5 `venom` shots, spread 40°, speed 3.6.
- `ring`: ring of 9–12 `venom` shots, speed 3.3.
- `tendril`: 4 / 5 / 6 strikes (by phase) on the column where the ship stands, one every 360 ms. Radius 44, warning 900 ms, damage 70.

## How to beat it
- Destroy both pylons; while they live, the leeches keep healing the boss.
- After the second pylon falls there is a 1500 ms window with double damage.
- During `tendril`, leave the marked column within 900 ms.
- `pylons` rebuilds missing pylons, so destroy them again if they return.

## Links
[Bosses](Bosses)

---

# سيد العلق

![سيد العلق](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-leech.png)

> الجوع الذي لا ينتهي

**تلميح في اللعبة:** اكسر الأبراج على الأطراف — إنها تشفيه

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 425 |
| اللون | `#7dffb0` |
| الحجم | 150 px |
| معامل الصحة | ×0.85 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | بلا قيود |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `fan`, `tendril`, `pylons`, `fan`
- الطور 2 (33%–66%): `tendril`, `pylons`, `ring`, `fan`
- الطور 3 (تحت 33%): `pylons`, `tendril`, `ring`, `fan`, `tendril`

## الآلية
- البرج: برجان على طرفي الساحة (يسار ويمين)، 44×64 px. صحة كل برج: 5 × قوة السفينة. الأبراج تحجب طلقاتك.
- يُطلق كل برج علقة كل 700 ms؛ تطير إلى الزعيم بسرعة 5 وتشفيه بنسبة 0.3% من أقصى صحته عند وصولها.
- الشفاء لا يتجاوز سقف الطور: 100% في الطور 1، و66% في الطور 2، و33% في الطور 3.
- عند تدمير آخر برج ينكشف الزعيم لمدة 1500 ms (الضرر ×2).
- `pylons`: إذا بقي أقل من برجين يعيد بناء الناقص. وقفة 500 ms.
- `fan`: مروحة من 3–5 طلقات `venom`، انتشار 40°، السرعة 3.6.
- `ring`: حلقة من 9–12 طلقة `venom`، السرعة 3.3.
- `tendril`: 4 / 5 / 6 ضربات (حسب الطور) على العمود الذي تقف فيه السفينة، ضربة كل 360 ms. نصف القطر 44، التحذير 900 ms، الضرر 70.

## كيف تهزمه
- دمّر البرجين؛ ما داما حيّين تواصل العلق شفاء الزعيم.
- بعد سقوط البرج الثاني تأتي نافذة 1500 ms بضرر مضاعف.
- أثناء `tendril` غادر العمود المعلَّم خلال 900 ms.
- `pylons` يعيد بناء الأبراج الناقصة، فدمّرها من جديد إذا عادت.

## روابط
[Bosses](Bosses)

---

# Владыка Пиявок

![Владыка Пиявок](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-leech.png)

> Бесконечный голод

**Подсказка в игре:** Сломай пилоны по краям — они его лечат

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 425 |
| Цвет | `#7dffb0` |
| Размер | 150 px |
| Множитель HP | ×0.85 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | без ограничений |

## Фазы
- Фаза 1 (выше 66% HP): `fan`, `tendril`, `pylons`, `fan`
- Фаза 2 (33%–66%): `tendril`, `pylons`, `ring`, `fan`
- Фаза 3 (ниже 33%): `pylons`, `tendril`, `ring`, `fan`, `tendril`

## Механика
- Пилон: два пилона по краям арены (слева и справа), 44×64 px. HP: 5 × мощность корабля. Пилоны блокируют твои выстрелы.
- Каждый пилон выпускает пиявку каждые 700 ms; она летит к боссу со скоростью 5 и по прибытии лечит его на 0.3% от максимума HP.
- Лечение не превышает предел фазы: 100% в фазе 1, 66% в фазе 2, 33% в фазе 3.
- Когда уничтожен последний пилон, босс уязвим 1500 ms (урон ×2).
- `pylons`: если пилонов меньше двух, достраивает недостающие. Пауза 500 ms.
- `fan`: веер из 3–5 выстрелов `venom`, разброс 40°, скорость 3.6.
- `ring`: кольцо из 9–12 выстрелов `venom`, скорость 3.3.
- `tendril`: 4 / 5 / 6 ударов (по фазе) по колонке, где стоит корабль, один каждые 360 ms. Радиус 44, предупреждение 900 ms, урон 70.

## Как победить
- Уничтожьте оба пилона; пока они живы, пиявки продолжают лечить босса.
- После падения второго пилона открывается окно 1500 ms с двойным уроном.
- Во время `tendril` покиньте отмеченную колонку за 900 ms.
- `pylons` достраивает пилоны, так что уничтожайте их снова, если они вернулись.

## Ссылки
[Bosses](Bosses)

---

# Seigneur Sangsue

![Seigneur Sangsue](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-leech.png)

> La faim sans fin

**Indice en jeu :** Brise les pylônes sur les côtés — ils le soignent

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 425 |
| Couleur | `#7dffb0` |
| Taille | 150 px |
| Multiplicateur de PV | ×0.85 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune restriction |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `fan`, `tendril`, `pylons`, `fan`
- Phase 2 (33 %–66 %) : `tendril`, `pylons`, `ring`, `fan`
- Phase 3 (en dessous de 33 %) : `pylons`, `tendril`, `ring`, `fan`, `tendril`

## Mécanique
- Pylône : deux pylônes aux bords de l’arène (gauche et droite), 44×64 px. PV : 5 × puissance du vaisseau. Les pylônes bloquent tes tirs.
- Chaque pylône lâche une sangsue toutes les 700 ms ; elle vole vers le boss à la vitesse 5 et le soigne de 0.3 % de ses PV max à l’arrivée.
- Le soin ne dépasse jamais le plafond de la phase : 100 % en phase 1, 66 % en phase 2, 33 % en phase 3.
- Quand le dernier pylône est détruit, le boss est exposé 1500 ms (dégâts ×2).
- `pylons` : s’il reste moins de deux pylônes, reconstruit les manquants. Pause 500 ms.
- `fan` : éventail de 3–5 tirs `venom`, dispersion 40°, vitesse 3.6.
- `ring` : anneau de 9–12 tirs `venom`, vitesse 3.3.
- `tendril` : 4 / 5 / 6 frappes (selon la phase) sur la colonne où se trouve le vaisseau, une toutes les 360 ms. Rayon 44, avertissement 900 ms, dégâts 70.

## Comment le vaincre
- Détruis les deux pylônes ; tant qu’ils vivent, les sangsues continuent de soigner le boss.
- Après la chute du second pylône, une fenêtre de 1500 ms à dégâts doublés s’ouvre.
- Pendant `tendril`, quitte la colonne marquée en moins de 900 ms.
- `pylons` reconstruit les pylônes manquants : détruis-les de nouveau s’ils reviennent.

## Liens
[Bosses](Bosses)

---

# Señor Sanguijuela

![Señor Sanguijuela](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-leech.png)

> El hambre sin fin

**Pista en el juego:** Rompe los pilones de los lados: lo curan

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 425 |
| Color | `#7dffb0` |
| Tamaño | 150 px |
| Factor de HP | ×0.85 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | sin restricción |

## Fases
- Fase 1 (por encima del 66 % de HP): `fan`, `tendril`, `pylons`, `fan`
- Fase 2 (33 %–66 %): `tendril`, `pylons`, `ring`, `fan`
- Fase 3 (por debajo del 33 %): `pylons`, `tendril`, `ring`, `fan`, `tendril`

## Mecánica
- Pilón: dos pilones en los bordes de la arena (izquierda y derecha), 44×64 px. HP: 5 × poder de la nave. Los pilones bloquean tus disparos.
- Cada pilón suelta una sanguijuela cada 700 ms; vuela hacia el jefe a velocidad 5 y, al llegar, lo cura un 0.3 % de su HP máximo.
- La curación nunca supera el tope de la fase: 100 % en la fase 1, 66 % en la fase 2, 33 % en la fase 3.
- Cuando se destruye el último pilón, el jefe queda expuesto 1500 ms (daño ×2).
- `pylons`: si quedan menos de dos pilones, reconstruye los que faltan. Pausa 500 ms.
- `fan`: abanico de 3–5 disparos `venom`, dispersión 40°, velocidad 3.6.
- `ring`: anillo de 9–12 disparos `venom`, velocidad 3.3.
- `tendril`: 4 / 5 / 6 golpes (según la fase) sobre la columna donde está la nave, uno cada 360 ms. Radio 44, aviso 900 ms, daño 70.

## Cómo vencerlo
- Destruye los dos pilones; mientras vivan, las sanguijuelas siguen curando al jefe.
- Tras caer el segundo pilón se abre una ventana de 1500 ms con daño doble.
- Durante `tendril`, sal de la columna marcada en menos de 900 ms.
- `pylons` reconstruye los pilones que faltan, así que destrúyelos de nuevo si vuelven.

## Enlaces
[Bosses](Bosses)
