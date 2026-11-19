<a name="lang-he"></a>

# 🔊 אפקטים קוליים

**קפיצה לשפה:** [עברית](#lang-he) · [English](#lang-en) · [العربية](#lang-ar) · [Русский](#lang-ru) · [Français](#lang-fr) · [Español](#lang-es)

לכל דבר במשחק יש צליל. כל הצלילים נוצרים בזמן אמת ב-Web Audio API (`js/sfx.js`), בלי קובצי שמע. כל צליל ממוקם שמאלה או ימינה לפי מקום המקור על המסך, עם הד חללי, ובכל השמעה הגובה משתנה מעט כדי שצליל חוזר לא יישמע זהה.

| קבוצה | צלילים |
|---|---|
| ירי | ירייה לכל סוג ספינה (רגילה, כבדה, אש, Joker, Ivory), אין תחמושת, ירי אויבים |
| פגיעות | פגיעה באויב, פיצוץ, פגיעה בסלע, התנגשות בסלע, פגיעה בשחקן, חסימה, פגיעה בשן ושבירתה, סוף משחק |
| איסוף ופרסים | ריפוי, רכיב, המבורגר, השמנה והרזיה, ברק (תחמושת מלאה), מטבע, עליית שלב, ספינה חדשה, הישג, שיא עולמי |
| יכולות | Phoenix, Vortex, Joker, משרתי Joker, Dragon, שן Ivory, יכולת מוכנה, יכולת עוד לא מוכנה |
| בוסים | אזעקת כניסה, אזהרת התקפה, קרן ופגיעה, שלב חדש, פגיעה בבוס, מגן, חשיפה, טילים, מוקשים, מטאורים, מוות, ניצחון |
| תפריטים | כל כפתור, מתג ושדה טקסט, התחלת משחק, השהיה והמשך, קנייה ומכירה בחנות, שגיאה, שאלה במצב חינוכי (נכון / לא נכון) |

## הגדרות

בלשונית **📱 מכשיר** בהגדרות: הפעלה או כיבוי, מחוון עוצמה (0–100, ברירת מחדל 60) וכפתור **🔔 בדיקה**. ההגדרות נשמרות במכשיר (`sfxSettings_v1`).

- הצלילים מתחילים אחרי הלחיצה או המקש הראשון (דרישת הדפדפן).
- כשהלשונית מוסתרת, השמע מושהה.
- כדי שלא יהיה רעש, אותו צליל לא מושמע שוב לפני פרק זמן קצר (למשל 45 מ"ש לירייה, 70 מ"ש לפיצוץ), ולכל היותר 28 צלילים מושמעים יחד.

## קישורים
[Settings](Settings) · [Home](Home)

---

<a name="lang-en"></a>

# 🔊 Sound Effects

Everything in the game has a sound. All sounds are synthesized live with the Web Audio API (`js/sfx.js`), with no audio files. Each sound is placed left or right by where its source is on the screen, with a space-hall reverb, and every play changes the pitch slightly so a repeated sound never sounds identical.

| Group | Sounds |
|---|---|
| Shooting | a shot for each kind of ship (normal, heavy, fire, Joker, Ivory), out of ammo, enemy shots |
| Impacts | enemy hit, explosion, asteroid hit, asteroid crash, player hit, blocked, tooth hit and break, game over |
| Pickups and rewards | heal, ingredient, burger, getting fat and slim, lightning (full ammo), coin, level up, new ship, achievement, world record |
| Abilities | Phoenix, Vortex, Joker, Joker servants, Dragon, Ivory tooth, ability ready, ability not ready yet |
| Bosses | entrance alarm, attack warning, beam and strike, new phase, boss hit, shield, exposed, missiles, mines, meteors, death, victory |
| Menus | every button, toggle and text field, game start, pause and resume, shop buy and sell, error, education-mode question (correct / wrong) |

## Settings

In the **📱 Device** tab of the settings: on or off, a volume slider (0–100, default 60) and a **🔔 Test** button. The settings are saved on the device (`sfxSettings_v1`).

- Sounds start after the first click or key press (a browser rule).
- When the tab is hidden, audio is paused.
- To keep the mix clear, the same sound is not played again within a short time (for example 45 ms for a shot, 70 ms for an explosion), and at most 28 sounds play at once.

## Links
[Settings](Settings) · [Home](Home)

---

<a name="lang-ar"></a>

# 🔊 المؤثرات الصوتية

لكل شيء في اللعبة صوت. كل الأصوات تُولَّد مباشرة باستخدام Web Audio API (`js/sfx.js`) دون ملفات صوتية. يوضع كل صوت يسارًا أو يمينًا حسب مكان مصدره على الشاشة، مع صدى فضائي، وفي كل تشغيل تتغير طبقة الصوت قليلًا حتى لا يبدو الصوت المتكرر متطابقًا.

| المجموعة | الأصوات |
|---|---|
| الإطلاق | طلقة لكل نوع سفينة (عادية، ثقيلة، نار، Joker، Ivory)، نفاد الذخيرة، طلقات الأعداء |
| الإصابات | إصابة عدو، انفجار، إصابة صخرة، اصطدام بصخرة، إصابة اللاعب، صد، إصابة السن وكسره، نهاية اللعبة |
| الالتقاط والمكافآت | علاج، مكوّن، برغر، السمنة والنحافة، برق (ذخيرة كاملة)، عملة، رفع المستوى، سفينة جديدة، إنجاز، رقم قياسي عالمي |
| القدرات | Phoenix، Vortex، Joker، خدم Joker، Dragon، سن Ivory، القدرة جاهزة، القدرة غير جاهزة بعد |
| الزعماء | إنذار الدخول، تحذير الهجوم، الشعاع والضربة، مرحلة جديدة، إصابة الزعيم، الدرع، الانكشاف، الصواريخ، الألغام، النيازك، الموت، النصر |
| القوائم | كل زر ومفتاح وحقل نص، بدء اللعبة، الإيقاف والاستئناف، الشراء والبيع في المتجر، خطأ، سؤال الوضع التعليمي (صحيح / خطأ) |

## الإعدادات

في تبويب **📱 الجهاز** في الإعدادات: تشغيل أو إيقاف، شريط مستوى الصوت (0–100، الافتراضي 60) وزر **🔔 تجربة**. تُحفظ الإعدادات على الجهاز (`sfxSettings_v1`).

- تبدأ الأصوات بعد أول نقرة أو ضغطة مفتاح (قاعدة المتصفح).
- عند إخفاء التبويب يتوقف الصوت مؤقتًا.
- لإبقاء الصوت واضحًا، لا يُعاد الصوت نفسه خلال وقت قصير (مثلًا 45 مللي ثانية للطلقة، 70 مللي ثانية للانفجار)، ويُشغَّل 28 صوتًا معًا على الأكثر.

## روابط
[Settings](Settings) · [Home](Home)

---

<a name="lang-ru"></a>

# 🔊 Звуковые эффекты

У всего в игре есть звук. Все звуки синтезируются в реальном времени через Web Audio API (`js/sfx.js`), без аудиофайлов. Каждый звук звучит слева или справа в зависимости от положения источника на экране, с космической реверберацией, а при каждом воспроизведении высота слегка меняется, чтобы повторяющийся звук не звучал одинаково.

| Группа | Звуки |
|---|---|
| Стрельба | выстрел для каждого типа корабля (обычный, тяжёлый, огонь, Joker, Ivory), нет патронов, выстрелы врагов |
| Попадания | попадание во врага, взрыв, попадание в астероид, столкновение с астероидом, попадание в игрока, блок, удар по зубу и его разрушение, конец игры |
| Подборы и награды | лечение, ингредиент, бургер, толстение и похудение, молния (полный боезапас), монета, новый уровень, новый корабль, достижение, мировой рекорд |
| Способности | Phoenix, Vortex, Joker, слуги Joker, Dragon, зуб Ivory, способность готова, способность ещё не готова |
| Боссы | сирена появления, предупреждение об атаке, луч и удар, новая фаза, попадание в босса, щит, уязвимость, ракеты, мины, метеоры, смерть, победа |
| Меню | каждая кнопка, переключатель и текстовое поле, старт игры, пауза и продолжение, покупка и продажа в магазине, ошибка, вопрос учебного режима (верно / неверно) |

## Настройки

На вкладке **📱 Устройство** в настройках: вкл. или выкл., ползунок громкости (0–100, по умолчанию 60) и кнопка **🔔 Проверка**. Настройки сохраняются на устройстве (`sfxSettings_v1`).

- Звуки начинаются после первого щелчка или нажатия клавиши (правило браузера).
- Когда вкладка скрыта, звук приостанавливается.
- Чтобы звук оставался чистым, один и тот же звук не повторяется в течение короткого времени (например, 45 мс для выстрела, 70 мс для взрыва), и одновременно звучит не более 28 звуков.

## Ссылки
[Settings](Settings) · [Home](Home)

---

<a name="lang-fr"></a>

# 🔊 Effets sonores

Tout dans le jeu a un son. Tous les sons sont synthétisés en direct avec la Web Audio API (`js/sfx.js`), sans fichier audio. Chaque son est placé à gauche ou à droite selon la position de sa source à l'écran, avec une réverbération spatiale, et chaque lecture change un peu la hauteur pour qu'un son répété ne soit jamais identique.

| Groupe | Sons |
|---|---|
| Tir | un tir pour chaque type de vaisseau (normal, lourd, feu, Joker, Ivory), plus de munitions, tirs ennemis |
| Impacts | ennemi touché, explosion, astéroïde touché, collision avec un astéroïde, joueur touché, blocage, dent touchée et brisée, fin de partie |
| Ramassages et récompenses | soin, ingrédient, burger, grossir et maigrir, éclair (munitions pleines), pièce, niveau supérieur, nouveau vaisseau, succès, record mondial |
| Capacités | Phoenix, Vortex, Joker, serviteurs du Joker, Dragon, dent d'Ivory, capacité prête, capacité pas encore prête |
| Boss | alarme d'arrivée, alerte d'attaque, rayon et frappe, nouvelle phase, boss touché, bouclier, exposition, missiles, mines, météores, mort, victoire |
| Menus | chaque bouton, interrupteur et champ de texte, début de partie, pause et reprise, achat et vente en boutique, erreur, question du mode éducatif (juste / faux) |

## Réglages

Dans l'onglet **📱 Appareil** des réglages : activé ou désactivé, un curseur de volume (0–100, 60 par défaut) et un bouton **🔔 Tester**. Les réglages sont enregistrés sur l'appareil (`sfxSettings_v1`).

- Les sons démarrent après le premier clic ou la première touche (règle du navigateur).
- Quand l'onglet est masqué, le son est mis en pause.
- Pour garder un mix clair, un même son n'est pas rejoué avant un court délai (par exemple 45 ms pour un tir, 70 ms pour une explosion), et au plus 28 sons jouent en même temps.

## Liens
[Settings](Settings) · [Home](Home)

---

<a name="lang-es"></a>

# 🔊 Efectos de sonido

Todo en el juego tiene sonido. Todos los sonidos se sintetizan en vivo con la Web Audio API (`js/sfx.js`), sin archivos de audio. Cada sonido se coloca a la izquierda o a la derecha según dónde esté su origen en la pantalla, con reverberación espacial, y en cada reproducción el tono cambia un poco para que un sonido repetido nunca suene idéntico.

| Grupo | Sonidos |
|---|---|
| Disparos | un disparo para cada tipo de nave (normal, pesada, fuego, Joker, Ivory), sin munición, disparos enemigos |
| Impactos | enemigo alcanzado, explosión, asteroide alcanzado, choque con asteroide, jugador alcanzado, bloqueo, golpe al diente y rotura, fin del juego |
| Recogidas y premios | curación, ingrediente, hamburguesa, engordar y adelgazar, rayo (munición llena), moneda, subir de nivel, nave nueva, logro, récord mundial |
| Habilidades | Phoenix, Vortex, Joker, sirvientes del Joker, Dragon, diente de Ivory, habilidad lista, habilidad aún no lista |
| Jefes | alarma de entrada, aviso de ataque, rayo y golpe, nueva fase, jefe alcanzado, escudo, expuesto, misiles, minas, meteoros, muerte, victoria |
| Menús | cada botón, interruptor y campo de texto, inicio del juego, pausa y reanudar, compra y venta en la tienda, error, pregunta del modo educativo (correcta / incorrecta) |

## Ajustes

En la pestaña **📱 Dispositivo** de los ajustes: activado o desactivado, un control de volumen (0–100, 60 por defecto) y un botón **🔔 Probar**. Los ajustes se guardan en el dispositivo (`sfxSettings_v1`).

- Los sonidos empiezan tras el primer clic o pulsación de tecla (regla del navegador).
- Cuando la pestaña está oculta, el audio se pausa.
- Para que el sonido se mantenga claro, el mismo sonido no se repite en poco tiempo (por ejemplo 45 ms para un disparo, 70 ms para una explosión), y suenan como máximo 28 sonidos a la vez.

## Enlaces
[Settings](Settings) · [Home](Home)
