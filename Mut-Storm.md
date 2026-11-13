# סערה (storm)

> טריק שבוסים בעלייה לוקחים: הזירה נחתכת ל-5 עמודות וכולן מוכות חוץ מעמודה בטוחה אחת או שתיים.

| פרט | ערך |
|---|---|
| מפתח | `storm` |
| עמודות | 5 |
| עמודות בטוחות | עד 2 (נבחרות באקראי) |
| אזהרה | 1300 ms |
| פגיעה | 420 ms, נזק 150 |
| בוסים שלא לוקחים אותו | `storm`, `architect` |

## איך זה עובד
- בוס שעלה בדרגה (tier 2 ומעלה) לוקח עד 3 טריקים (`min(3, tier-1)`) ומפעיל אותם לסירוגין ליד ההתקפות הרגילות שלו.
- הטריק מסמן עמודות באזהרה, ואחרי האזהרה כל עמודה לא בטוחה נפגעת בקרן.
- שתי העמודות הבטוחות נבחרות בהגרלה בלתי תלויה, ולכן לפעמים הן אותה עמודה ונשארת רק אחת.

## מספרים
- 5 עמודות, רוחב כל עמודה הוא רוחב הזירה חלקי 5.
- אזהרה 1300 ms, קרן 420 ms, נזק 150 לשחקן שנמצא בעמודה.
- הטריק נמשך 1720 ms, ואחריו ההמתנה היא 6500 ms חלקי (1 + 0.15 × (tier − 2)).

## איך מתמודדים
- בזמן האזהרה עוברים לעמודה שלא מסומנת.
- אחרי הקרן אפשר לחזור, יש המתנה ארוכה עד הפעם הבאה.

## קישורים
[Bosses](Bosses) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# Storm (storm)

> A trick that ranked-up bosses borrow: the arena is cut into 5 columns and all are struck except one or two safe ones.

| Item | Value |
|---|---|
| Key | `storm` |
| Columns | 5 |
| Safe columns | up to 2 (random) |
| Warning | 1300 ms |
| Strike | 420 ms, damage 150 |
| Bosses that never borrow it | `storm`, `architect` |

## How it works
- A ranked-up boss (tier 2 or higher) borrows up to 3 tricks (`min(3, tier-1)`) and cycles through them alongside its normal attacks.
- The trick marks columns with a warning, then every unsafe column is hit by a beam.
- The two safe columns are drawn independently, so sometimes they are the same column and only one is safe.

## Numbers
- 5 columns, each as wide as the arena divided by 5.
- Warning 1300 ms, beam 420 ms, damage 150 to a player standing in the column.
- The trick lasts 1720 ms; the wait after it is 6500 ms divided by (1 + 0.15 × (tier − 2)).

## How to deal with it
- During the warning, move to a column that is not marked.
- After the beam you can move back; the next use is a long wait away.

## Links
[Bosses](Bosses) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# العاصفة (storm)

> حيلة يستعيرها الزعماء المترقّون: تُقسَّم الساحة إلى 5 أعمدة ويُضرب كلها عدا عمود آمن واحد أو اثنين.

| البند | القيمة |
|---|---|
| المفتاح | `storm` |
| الأعمدة | 5 |
| الأعمدة الآمنة | حتى 2 (عشوائية) |
| التحذير | 1300 ms |
| الضربة | 420 ms، ضرر 150 |
| زعماء لا يستعيرونها | `storm`, `architect` |

## كيف تعمل
- الزعيم المترقّي (tier 2 فأكثر) يستعير حتى 3 حيل (`min(3, tier-1)`) ويشغّلها بالتناوب بجانب هجماته العادية.
- تعلّم الحيلة الأعمدة بتحذير، ثم يُضرب كل عمود غير آمن بشعاع.
- يُسحب العمودان الآمنان بشكل مستقل، فأحيانًا يكونان العمود نفسه فيبقى عمود آمن واحد فقط.

## الأرقام
- 5 أعمدة، عرض كل عمود هو عرض الساحة مقسومًا على 5.
- التحذير 1300 ms، الشعاع 420 ms، الضرر 150 للاعب الواقف في العمود.
- تستغرق الحيلة 1720 ms، والانتظار بعدها 6500 ms مقسومًا على (1 + 0.15 × (tier − 2)).

## كيف تتعامل معها
- أثناء التحذير انتقل إلى عمود غير مُعلَّم.
- بعد الشعاع يمكنك العودة، فالمرة التالية بعد انتظار طويل.

## روابط
[Bosses](Bosses) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# Шторм (storm)

> Приём, который заимствуют возвышенные боссы: арена делится на 5 колонн, и бьют по всем, кроме одной или двух безопасных.

| Параметр | Значение |
|---|---|
| Ключ | `storm` |
| Колонны | 5 |
| Безопасные колонны | до 2 (случайно) |
| Предупреждение | 1300 ms |
| Удар | 420 ms, урон 150 |
| Боссы, которые его не заимствуют | `storm`, `architect` |

## Как работает
- Возвышенный босс (tier 2 и выше) заимствует до 3 приёмов (`min(3, tier-1)`) и чередует их с обычными атаками.
- Приём отмечает колонны предупреждением, затем каждая небезопасная колонна поражается лучом.
- Две безопасные колонны выбираются независимо, поэтому иногда это одна и та же колонна, и безопасна только она.

## Числа
- 5 колонн, ширина каждой равна ширине арены, делённой на 5.
- Предупреждение 1300 ms, луч 420 ms, урон 150 игроку в колонне.
- Приём длится 1720 ms, затем пауза 6500 ms, делённая на (1 + 0.15 × (tier − 2)).

## Как с этим справиться
- Во время предупреждения перейдите в неотмеченную колонну.
- После луча можно вернуться: до следующего раза долгая пауза.

## Ссылки
[Bosses](Bosses) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# Tempête (storm)

> Une technique empruntée par les boss élevés : l'arène est coupée en 5 colonnes et toutes sont frappées sauf une ou deux colonnes sûres.

| Élément | Valeur |
|---|---|
| Clé | `storm` |
| Colonnes | 5 |
| Colonnes sûres | jusqu'à 2 (aléatoires) |
| Avertissement | 1300 ms |
| Frappe | 420 ms, dégâts 150 |
| Boss qui ne l'empruntent jamais | `storm`, `architect` |

## Fonctionnement
- Un boss élevé (tier 2 ou plus) emprunte jusqu'à 3 techniques (`min(3, tier-1)`) et les alterne avec ses attaques normales.
- La technique marque les colonnes par un avertissement, puis chaque colonne non sûre est frappée par un rayon.
- Les deux colonnes sûres sont tirées indépendamment : parfois c'est la même, et une seule est sûre.

## Chiffres
- 5 colonnes, chacune large comme l'arène divisée par 5.
- Avertissement 1300 ms, rayon 420 ms, dégâts 150 au joueur dans la colonne.
- La technique dure 1720 ms ; l'attente suivante est 6500 ms divisé par (1 + 0.15 × (tier − 2)).

## Comment s'en sortir
- Pendant l'avertissement, passez dans une colonne non marquée.
- Après le rayon, vous pouvez revenir : la prochaine fois est loin.

## Liens
[Bosses](Bosses) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)

---

# Tormenta (storm)

> Un truco que toman prestado los jefes ascendidos: la arena se corta en 5 columnas y se golpean todas salvo una o dos seguras.

| Elemento | Valor |
|---|---|
| Clave | `storm` |
| Columnas | 5 |
| Columnas seguras | hasta 2 (al azar) |
| Aviso | 1300 ms |
| Golpe | 420 ms, daño 150 |
| Jefes que nunca lo toman prestado | `storm`, `architect` |

## Cómo funciona
- Un jefe ascendido (tier 2 o más) toma prestados hasta 3 trucos (`min(3, tier-1)`) y los alterna con sus ataques normales.
- El truco marca columnas con un aviso y luego cada columna no segura recibe un rayo.
- Las dos columnas seguras se sortean de forma independiente, así que a veces coinciden y solo una es segura.

## Números
- 5 columnas, cada una del ancho de la arena dividido entre 5.
- Aviso 1300 ms, rayo 420 ms, daño 150 al jugador en la columna.
- El truco dura 1720 ms; la espera posterior es 6500 ms dividido entre (1 + 0.15 × (tier − 2)).

## Cómo afrontarlo
- Durante el aviso, muévete a una columna sin marcar.
- Tras el rayo puedes volver: el siguiente uso tarda mucho.

## Enlaces
[Bosses](Bosses) · [Mut-Mines](Mut-Mines) · [Mut-Missiles](Mut-Missiles) · [Mut-Meteors](Mut-Meteors)
