# עותקים (Clones)

> הבוס נעלם ומופיע שוב בין עותקי הטעיה שלו. פגיעה בעותק נענשת, פגיעה בבוס האמיתי מבטלת את כולם.

| פרט | ערך |
|---|---|
| הוק | `clones` (הקלף `vanish` אצל Phantom) |
| זמן היעלמות לפני ההופעה | 650 ms |
| משך ברירת מחדל | 5200 ms |
| ירי של כל עותק | כל 1700 ms, מהירות 3.3, נזק 30 |
| חשיפה אחרי ביטול העותקים | 1700 ms |

## איך זה עובד
- הבוס נעלם ל-650 ms. אחר כך הוא והעותקים מופיעים בעמדות שוות-מרחק לרוחב הזירה, והבוס האמיתי תופס עמדה אקראית.
- בזמן שהעותקים חיים הבוס קפוא ולא מפעיל קלפי התקפה.
- העותקים מצוירים חיוורים יותר מהבוס (הליבה שלהם עמומה).
- ירי רגיל בעותק מסיר אותו, לא פוגע בבוס (נזק 0) וגורם לטבעת של 7 קליעי רפאים (מהירות 3.4).
- ירי רגיל בבוס האמיתי מסיר את כל העותקים, מפשיר אותו וחושף אותו ל-1700 ms (נזק כפול). יכולות מיוחדות לא מבטלות את העותקים.

## מספרים
- Phantom `vanish`: מספר העותקים = הקטן מבין 1 + מספר הפאזה (2 / 3 / 3), 3, ומה שנכנס ברוחב הזירה (לפחות 1). משך 5200 ms.
- Emperor `clones` (פאזה 2): עותק אחד, 4800 ms. בפאזה 2 נזק לבוס מוכפל ב-0.45.
- ההתקפה תופסת משך + 650 ms.

## איך מתמודדים
- אל תירו בעותקים: כל פגיעה מחזירה טבעת של 7 קליעים. חפשו את הדמות הבהירה יותר.
- ברגע שפגעתם בבוס האמיתי העותקים נעלמים והוא חשוף ל-1700 ms: המשיכו לירות.

## קישורים
[Bosses](Bosses) · [Boss-Phantom](Boss-Phantom) · [Boss-Emperor](Boss-Emperor)

---

# Clones

> The boss vanishes and reappears among decoy copies of itself. Hitting a copy is punished; hitting the real boss dispels them all.

| Item | Value |
|---|---|
| Hook | `clones` (Phantom's `vanish` card) |
| Vanish time before reappearing | 650 ms |
| Default duration | 5200 ms |
| Each clone's fire | every 1700 ms, speed 3.3, damage 30 |
| Exposure after the clones are dispelled | 1700 ms |

## How it works
- The boss vanishes for 650 ms. Then it and the copies appear at evenly spaced positions across the arena, and the real boss takes a random one.
- While the clones live the boss is frozen and plays no attack cards.
- The clones are drawn paler than the boss (their core is dimmed).
- A normal shot at a clone removes it, does no damage to the boss (0) and releases a ring of 7 ghost shots (speed 3.4).
- A normal shot at the real boss removes all the clones, unfreezes it and exposes it for 1700 ms (double damage). Special abilities do not dispel the clones.

## Numbers
- Phantom `vanish`: number of clones = the smaller of 1 + phase number (2 / 3 / 3), 3, and what fits in the arena width (at least 1). Duration 5200 ms.
- Emperor `clones` (phase 2): 1 clone, 4800 ms. In phase 2 damage to the boss is multiplied by 0.45.
- The attack takes its duration + 650 ms.

## How to deal with it
- Do not shoot the clones: every hit returns a ring of 7 shots. Look for the brighter figure.
- The moment you hit the real boss the clones vanish and it is exposed for 1700 ms: keep shooting.

## Links
[Bosses](Bosses) · [Boss-Phantom](Boss-Phantom) · [Boss-Emperor](Boss-Emperor)

---

# النسخ (Clones)

> يختفي الزعيم ثم يظهر بين نسخ خادعة منه. إصابة النسخة تُعاقَب، وإصابة الزعيم الحقيقي تُبطل النسخ كلها.

| البند | القيمة |
|---|---|
| الخطاف | `clones` (بطاقة `vanish` لدى Phantom) |
| وقت الاختفاء قبل الظهور | 650 ms |
| المدة الافتراضية | 5200 ms |
| إطلاق كل نسخة | كل 1700 ms، السرعة 3.3، الضرر 30 |
| الانكشاف بعد إبطال النسخ | 1700 ms |

## كيف تعمل
- يختفي الزعيم لمدة 650 ms. ثم يظهر هو والنسخ في مواضع متساوية البُعد عبر الساحة، ويأخذ الزعيم الحقيقي موضعًا عشوائيًا.
- ما دامت النسخ حية يكون الزعيم مجمّدًا ولا يشغّل بطاقات الهجوم.
- النسخ مرسومة أشحب من الزعيم (قلبها خافت).
- الطلقة العادية على نسخة تزيلها ولا تضر الزعيم (0) وتطلق حلقة من 7 طلقات أشباح (السرعة 3.4).
- الطلقة العادية على الزعيم الحقيقي تزيل كل النسخ وتفك تجميده وتكشفه لمدة 1700 ms (ضرر مضاعف). القدرات الخاصة لا تُبطل النسخ.

## الأرقام
- `vanish` لدى Phantom: عدد النسخ = الأصغر من 1 + رقم الطور (2 / 3 / 3) و3 وما يتسع له عرض الساحة (واحدة على الأقل). المدة 5200 ms.
- `clones` لدى Emperor (الطور 2): نسخة واحدة، 4800 ms. في الطور 2 يُضرب الضرر على الزعيم في 0.45.
- يستغرق الهجوم مدته + 650 ms.

## كيف تتعامل معها
- لا تطلق على النسخ: كل إصابة تعيد حلقة من 7 طلقات. ابحث عن الشكل الأسطع.
- لحظة تصيب الزعيم الحقيقي تختفي النسخ وينكشف 1700 ms: واصل إطلاق النار.

## روابط
[Bosses](Bosses) · [Boss-Phantom](Boss-Phantom) · [Boss-Emperor](Boss-Emperor)

---

# Клоны (Clones)

> Босс исчезает и появляется среди своих обманных копий. Попадание по копии наказывается, попадание по настоящему боссу рассеивает все копии.

| Параметр | Значение |
|---|---|
| Хук | `clones` (карта `vanish` у Phantom) |
| Время исчезновения до появления | 650 ms |
| Длительность по умолчанию | 5200 ms |
| Стрельба каждого клона | каждые 1700 ms, скорость 3.3, урон 30 |
| Уязвимость после рассеивания клонов | 1700 ms |

## Как работает
- Босс исчезает на 650 ms. Затем он и копии появляются в равноудалённых позициях по ширине арены, настоящий босс занимает случайную.
- Пока клоны живы, босс заморожен и не играет карты атак.
- Клоны нарисованы бледнее босса (их ядро приглушено).
- Обычный выстрел по клону убирает его, не наносит урона боссу (0) и выпускает кольцо из 7 призрачных снарядов (скорость 3.4).
- Обычный выстрел по настоящему боссу убирает всех клонов, размораживает его и делает уязвимым на 1700 ms (двойной урон). Особые способности клонов не рассеивают.

## Числа
- `vanish` у Phantom: число клонов = меньшее из 1 + номер фазы (2 / 3 / 3), 3 и того, что помещается по ширине арены (минимум 1). Длительность 5200 ms.
- `clones` у Emperor (фаза 2): 1 клон, 4800 ms. В фазе 2 урон по боссу умножается на 0.45.
- Атака занимает свою длительность + 650 ms.

## Как с этим справиться
- Не стреляйте по клонам: каждое попадание возвращает кольцо из 7 снарядов. Ищите более яркую фигуру.
- Как только вы попали по настоящему боссу, клоны исчезают, а он уязвим 1700 ms: продолжайте стрелять.

## Ссылки
[Bosses](Bosses) · [Boss-Phantom](Boss-Phantom) · [Boss-Emperor](Boss-Emperor)

---

# Clones

> Le boss disparaît et réapparaît parmi des copies leurres de lui-même. Toucher une copie se paie ; toucher le vrai boss les dissipe toutes.

| Élément | Valeur |
|---|---|
| Hook | `clones` (carte `vanish` de Phantom) |
| Temps de disparition avant réapparition | 650 ms |
| Durée par défaut | 5200 ms |
| Tir de chaque clone | toutes les 1700 ms, vitesse 3.3, dégâts 30 |
| Exposition après dissipation des clones | 1700 ms |

## Fonctionnement
- Le boss disparaît 650 ms. Puis lui et les copies apparaissent à des positions régulièrement espacées sur la largeur de l’arène, le vrai boss en prenant une au hasard.
- Tant que les clones vivent, le boss est gelé et ne joue aucune carte d’attaque.
- Les clones sont dessinés plus pâles que le boss (leur noyau est atténué).
- Un tir normal sur un clone le supprime, n’inflige aucun dégât au boss (0) et libère un anneau de 7 tirs fantômes (vitesse 3.4).
- Un tir normal sur le vrai boss supprime tous les clones, le dégèle et l’expose 1700 ms (dégâts doublés). Les capacités spéciales ne dissipent pas les clones.

## Chiffres
- `vanish` de Phantom : nombre de clones = le plus petit entre 1 + numéro de phase (2 / 3 / 3), 3, et ce qui tient dans la largeur de l’arène (au moins 1). Durée 5200 ms.
- `clones` d’Emperor (phase 2) : 1 clone, 4800 ms. En phase 2, les dégâts au boss sont multipliés par 0.45.
- L’attaque dure sa durée + 650 ms.

## Comment s'en sortir
- Ne tire pas sur les clones : chaque coup renvoie un anneau de 7 tirs. Cherche la silhouette la plus vive.
- Dès que tu touches le vrai boss, les clones disparaissent et il est exposé 1700 ms : continue à tirer.

## Liens
[Bosses](Bosses) · [Boss-Phantom](Boss-Phantom) · [Boss-Emperor](Boss-Emperor)

---

# Clones

> El jefe desaparece y reaparece entre copias señuelo de sí mismo. Golpear una copia se castiga; golpear al jefe real las disipa todas.

| Elemento | Valor |
|---|---|
| Hook | `clones` (carta `vanish` de Phantom) |
| Tiempo de desaparición antes de reaparecer | 650 ms |
| Duración por defecto | 5200 ms |
| Disparo de cada clon | cada 1700 ms, velocidad 3.3, daño 30 |
| Exposición tras disipar los clones | 1700 ms |

## Cómo funciona
- El jefe desaparece 650 ms. Luego él y las copias aparecen en posiciones equidistantes a lo ancho de la arena, y el jefe real toma una al azar.
- Mientras los clones viven, el jefe está congelado y no juega cartas de ataque.
- Los clones se dibujan más pálidos que el jefe (su núcleo está atenuado).
- Un disparo normal a un clon lo elimina, no daña al jefe (0) y suelta un anillo de 7 disparos fantasma (velocidad 3.4).
- Un disparo normal al jefe real elimina todos los clones, lo descongela y lo expone 1700 ms (daño doble). Las habilidades especiales no disipan los clones.

## Números
- `vanish` de Phantom: número de clones = el menor entre 1 + número de fase (2 / 3 / 3), 3 y lo que cabe en el ancho de la arena (mínimo 1). Duración 5200 ms.
- `clones` de Emperor (fase 2): 1 clon, 4800 ms. En la fase 2 el daño al jefe se multiplica por 0.45.
- El ataque dura su duración + 650 ms.

## Cómo afrontarlo
- No dispares a los clones: cada golpe devuelve un anillo de 7 disparos. Busca la figura más brillante.
- En cuanto aciertas al jefe real, los clones desaparecen y queda expuesto 1700 ms: sigue disparando.

## Enlaces
[Bosses](Bosses) · [Boss-Phantom](Boss-Phantom) · [Boss-Emperor](Boss-Emperor)
