# בקרה (Controls)

המשחק תומך בעכבר, מקלדת (שני מצבי תזוזה), בקר משחק (Gamepad) ומסך מגע. ברירות המחדל נשמרות ב-`js/data.js` (`keyBindings`).

## מקלדת

| מקש | פעולה |
|---|---|
| `Space` | ירי (ברירת מחדל; ניתן לשינוי בהגדרות) |
| `B` (`KeyB`) | יכולת מיוחדת של הספינה (ברירת מחדל; ניתן לשינוי) |
| `Esc` | השהיה / חזרה מתפריט (לוח תוצאות או הגדרות) |
| `←` `→` או `A` `D` | תזוזה, **רק במצב "חצים"** |
| `↑` | לא מזיז. אפשר להגדיר אותו כמקש ירי |

ירי מתחיל בלחיצה ומתמשך כל עוד המקש לחוץ, לפי קצב האש של הספינה ([Ship-Classic](Ship-Classic)).

## עכבר

- **מצב עכבר** (ברירת מחדל): הספינה עוקבת אחרי המצביע בקו האופקי.
- **לחיצה על הכפתור השמאלי**: ירי.
- **לחיצה ימנית**: יכולת מיוחדת (ברירת מחדל: `rightClickAbility = true`).

## בקר משחק (Gamepad)

מופעל אוטומטית כשמחברים בקר. המיפוי מתועד בראש `pollGamepad()` ב-`js/main.js`:

| כפתור | פעולה |
|---|---|
| Left stick X / D-pad ◄ ► | תזוזה אופקית (אנלוגי: הדחיפה יחסית לעוצמה) |
| `A` (Cross) | ירי רציף |
| Right Trigger (RT) | ירי אנלוגי: לחיצה קלה = ירי איטי, לחיצה חזקה = ירי מהיר |
| `B` / `X` / `LB` / `RB` | יכולת מיוחדת |
| Left stick / D-pad | ניווט בתפריטים |

## מסך מגע וטלפון

- ב**מצב טלפון** (`deviceMode.isMobile`) הספינה זזה לפי מיקום האצבע.
- במצב טלפון יש תקרה נמוכה יותר ליריבים על המסך: **35** במקום **70**, ותקרה נמוכה יותר לחלקיקים (`particleCap`).
- המצב מזוהה אוטומטית (מסך מגע ורוחב עד 768 פיקסלים), וניתן לשנות ידנית בהגדרות ([Settings](Settings)).

## קישורים

- [Gameplay-Basics](Gameplay-Basics), [Settings](Settings), [Ammo](Ammo)

---

# Controls (Controls)

The game supports mouse, keyboard (two movement modes), gamepad and touch screen. The defaults are stored in `js/data.js` (`keyBindings`).

## Keyboard

| Key | Action |
|---|---|
| `Space` | Fire (default; can be changed in settings) |
| `B` (`KeyB`) | Ship special ability (default; can be changed) |
| `Esc` | Pause / back from a menu (results or settings) |
| `←` `→` or `A` `D` | Movement, **only in "arrows" mode** |
| `↑` | Does not move. It can be set as the fire key |

Firing starts on press and continues while the key is held, at the ship's fire rate ([Ship-Classic](Ship-Classic)).

## Mouse

- **Mouse mode** (default): the ship follows the pointer along the horizontal line.
- **Left button**: fire.
- **Right button**: special ability (default: `rightClickAbility = true`).

## Gamepad

Turned on automatically when a controller is connected. The mapping is documented at the top of `pollGamepad()` in `js/main.js`:

| Button | Action |
|---|---|
| Left stick X / D-pad ◄ ► | Horizontal movement (analog: push depends on strength) |
| `A` (Cross) | Continuous fire |
| Right Trigger (RT) | Analog fire: light press = slow fire, hard press = fast fire |
| `B` / `X` / `LB` / `RB` | Special ability |
| Left stick / D-pad | Menu navigation |

## Touch and phone

- In **phone mode** (`deviceMode.isMobile`) the ship moves to follow the finger.
- In phone mode there is a lower cap on enemies on screen: **35** instead of **70**, and a lower cap on particles (`particleCap`).
- The mode is detected automatically (touch screen and width up to 768 px). It can be changed manually in settings ([Settings](Settings)).

## Links

- [Gameplay-Basics](Gameplay-Basics), [Settings](Settings), [Ammo](Ammo)

---

# التحكم (Controls)

تدعم اللعبة الفأرة ولوحة المفاتيح (وضعان للحركة)، وذراع ألعاب (Gamepad)، وشاشة اللمس. تُحفظ الإعدادات الافتراضية في `js/data.js` (`keyBindings`).

## لوحة المفاتيح

| المفتاح | الإجراء |
|---|---|
| `Space` | إطلاق النار (الافتراضي؛ يمكن تغييره في الإعدادات) |
| `B` (`KeyB`) | القدرة الخاصة للسفينة (الافتراضي؛ قابل للتغيير) |
| `Esc` | إيقاف مؤقت / الرجوع من القائمة (النتائج أو الإعدادات) |
| `←` `→` أو `A` `D` | الحركة، **فقط في وضع "الأسهم"** |
| `↑` | لا يحرك السفينة. يمكن تعيينه كمفتاح إطلاق |

يبدأ الإطلاق عند الضغط ويستمر ما دام المفتاح مضغوطًا، حسب معدل إطلاق السفينة ([Ship-Classic](Ship-Classic)).

## الفأرة

- **وضع الفأرة** (الافتراضي): السفينة تتبع المؤشر على الخط الأفقي.
- **الزر الأيسر**: إطلاق النار.
- **الزر الأيمن**: القدرة الخاصة (الافتراضي: `rightClickAbility = true`).

## ذراع الألعاب (Gamepad)

يُفعَّل تلقائيًا عند توصيل وحدة تحكم. التعيين موثق في أعلى `pollGamepad()` في `js/main.js`:

| الزر | الإجراء |
|---|---|
| Left stick X / D-pad ◄ ► | حركة أفقية (تناظرية: الدفع يعتمد على القوة) |
| `A` (Cross) | إطلاق متواصل |
| Right Trigger (RT) | إطلاق تناظري: ضغطة خفيفة = إطلاق بطيء، ضغطة قوية = إطلاق سريع |
| `B` / `X` / `LB` / `RB` | القدرة الخاصة |
| Left stick / D-pad | التنقل في القوائم |

## اللمس والهاتف

- في **وضع الهاتف** (`deviceMode.isMobile`) تتحرك السفينة وفق موضع الإصبع.
- في وضع الهاتف يوجد حد أدنى لعدد الأعداء على الشاشة: **35** بدلًا من **70**، وحد أدنى للجزيئات (`particleCap`).
- يُكتشف الوضع تلقائيًا (شاشة لمس وعرض حتى 768 بكسل)، ويمكن تغييره يدويًا في الإعدادات ([Settings](Settings)).

## الروابط

- [أساسيات اللعب](Gameplay-Basics)، [الإعدادات](Settings)، [الذخيرة](Ammo)

---

# Управление (Controls)

Игра поддерживает мышь, клавиатуру (два режима движения), геймпад и сенсорный экран. Значения по умолчанию хранятся в `js/data.js` (`keyBindings`).

## Клавиатура

| Клавиша | Действие |
|---|---|
| `Space` | Стрельба (по умолчанию; можно изменить в настройках) |
| `B` (`KeyB`) | Особая способность корабля (по умолчанию; можно изменить) |
| `Esc` | Пауза / возврат из меню (результаты или настройки) |
| `←` `→` или `A` `D` | Движение, **только в режиме "стрелки"** |
| `↑` | Не двигает корабль. Можно назначить как клавишу стрельбы |

Стрельба начинается при нажатии и продолжается, пока клавиша удерживается, с учётом скорострельности корабля ([Ship-Classic](Ship-Classic)).

## Мышь

- **Режим мыши** (по умолчанию): корабль следует за указателем по горизонтали.
- **Левая кнопка**: стрельба.
- **Правая кнопка**: особая способность (по умолчанию: `rightClickAbility = true`).

## Геймпад

Включается автоматически при подключении контроллера. Назначение кнопок описано в начале `pollGamepad()` в `js/main.js`:

| Кнопка | Действие |
|---|---|
| Left stick X / D-pad ◄ ► | Движение по горизонтали (аналоговое: сила отклонения) |
| `A` (Cross) | Непрерывная стрельба |
| Right Trigger (RT) | Аналоговая стрельба: лёгкое нажатие = медленная, сильное = быстрая |
| `B` / `X` / `LB` / `RB` | Особая способность |
| Left stick / D-pad | Навигация по меню |

## Сенсорный экран и телефон

- В **режиме телефона** (`deviceMode.isMobile`) корабль движется за пальцем.
- В режиме телефона на экране допускается меньше врагов: **35** вместо **70**, а также меньше частиц (`particleCap`).
- Режим определяется автоматически (сенсорный экран и ширина до 768 px). Его можно переключить вручную в настройках ([Settings](Settings)).

## Ссылки

- [Основы игры](Gameplay-Basics), [Настройки](Settings), [Патроны](Ammo)

---

# Commandes (Controls)

Le jeu prend en charge la souris, le clavier (deux modes de déplacement), la manette et l'écran tactile. Les réglages par défaut sont stockés dans `js/data.js` (`keyBindings`).

## Clavier

| Touche | Action |
|---|---|
| `Space` | Tir (par défaut ; modifiable dans les paramètres) |
| `B` (`KeyB`) | Capacité spéciale du vaisseau (par défaut ; modifiable) |
| `Esc` | Pause / retour depuis un menu (résultats ou paramètres) |
| `←` `→` ou `A` `D` | Déplacement, **uniquement en mode "flèches"** |
| `↑` | Ne déplace pas le vaisseau. Peut être défini comme touche de tir |

Le tir commence à l'appui et continue tant que la touche est maintenue, au rythme de tir du vaisseau ([Ship-Classic](Ship-Classic)).

## Souris

- **Mode souris** (par défaut) : le vaisseau suit le pointeur sur la ligne horizontale.
- **Bouton gauche** : tir.
- **Bouton droit** : capacité spéciale (par défaut : `rightClickAbility = true`).

## Manette

Activée automatiquement lorsqu'une manette est connectée. Le mappage est documenté en haut de `pollGamepad()` dans `js/main.js` :

| Bouton | Action |
|---|---|
| Left stick X / D-pad ◄ ► | Déplacement horizontal (analogique : la poussée dépend de l'intensité) |
| `A` (Cross) | Tir continu |
| Right Trigger (RT) | Tir analogique : appui léger = tir lent, appui fort = tir rapide |
| `B` / `X` / `LB` / `RB` | Capacité spéciale |
| Left stick / D-pad | Navigation dans les menus |

## Tactile et téléphone

- En **mode téléphone** (`deviceMode.isMobile`), le vaisseau suit la position du doigt.
- En mode téléphone, le nombre d'ennemis à l'écran est plus limité : **35** au lieu de **70**, et les particules sont aussi plus limitées (`particleCap`).
- Le mode est détecté automatiquement (écran tactile et largeur jusqu'à 768 px). On peut le changer manuellement dans les paramètres ([Settings](Settings)).

## Liens

- [Bases du jeu](Gameplay-Basics), [Paramètres](Settings), [Munitions](Ammo)

---

# Controles (Controls)

El juego admite ratón, teclado (dos modos de movimiento), mando y pantalla táctil. Los valores predeterminados se guardan en `js/data.js` (`keyBindings`).

## Teclado

| Tecla | Acción |
|---|---|
| `Space` | Disparar (predeterminado; se puede cambiar en la configuración) |
| `B` (`KeyB`) | Habilidad especial de la nave (predeterminada; se puede cambiar) |
| `Esc` | Pausa / volver desde un menú (resultados o configuración) |
| `←` `→` o `A` `D` | Movimiento, **solo en el modo "flechas"** |
| `↑` | No mueve la nave. Se puede asignar como tecla de disparo |

El disparo empieza al pulsar y continúa mientras la tecla esté pulsada, a la cadencia de la nave ([Ship-Classic](Ship-Classic)).

## Ratón

- **Modo ratón** (predeterminado): la nave sigue al puntero en la línea horizontal.
- **Botón izquierdo**: disparar.
- **Botón derecho**: habilidad especial (predeterminado: `rightClickAbility = true`).

## Mando

Se activa automáticamente al conectar un mando. El mapeo está documentado al inicio de `pollGamepad()` en `js/main.js`:

| Botón | Acción |
|---|---|
| Left stick X / D-pad ◄ ► | Movimiento horizontal (analógico: el empuje depende de la fuerza) |
| `A` (Cross) | Disparo continuo |
| Right Trigger (RT) | Disparo analógico: pulsación suave = disparo lento, pulsación fuerte = disparo rápido |
| `B` / `X` / `LB` / `RB` | Habilidad especial |
| Left stick / D-pad | Navegación por los menús |

## Táctil y teléfono

- En el **modo teléfono** (`deviceMode.isMobile`) la nave se mueve siguiendo el dedo.
- En modo teléfono hay un límite menor de enemigos en pantalla: **35** en lugar de **70**, y también un límite menor de partículas (`particleCap`).
- El modo se detecta automáticamente (pantalla táctil y ancho de hasta 768 px). Se puede cambiar a mano en la configuración ([Settings](Settings)).

## Enlaces

- [Fundamentos](Gameplay-Basics), [Configuración](Settings), [Munición](Ammo)
