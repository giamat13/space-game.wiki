# נובה (Nova)

> כל הזירה נשרפת אחרי התראה ארוכה. המקום היחיד הבטוח הוא צל של סלע נע.

| פרט | ערך |
|---|---|
| הוק | `nova` |
| התראה רגילה | 3200 ms |
| נזק רגיל | 220 |
| סלעים רגילים | 2, בגודל 92×46 |
| חשיפת הבוס אחרי הפיצוץ | 1600 ms (אלא אם צוין אחרת) |

## איך זה עובד
- מופיעים סלעים בגובה חצי הזירה. כל סלע נע לצדדים במהירות 0.5–1.1 לצעד משחק ומתהפך כשהוא מגיע ל-8 px מהקיר.
- הזוהר מתחזק לאורך זמן ההתראה. בסיומה הזירה מתפוצצת.
- הספינה בטוחה אם מרכזה במרחק פחות מ-50 px ממרכז סלע (חצי רוחב 46 + 4). אחרת היא סופגת נזק.
- אחרי הפיצוץ הבוס נחשף (נזק כפול), בין אם פגעתם ובין אם לא.

## מספרים
- Suneater `nova`: 2 סלעים (סלע אחד בפאזה 3), התראה 3400 − 250 × מספר הפאזה (3150 / 2900 / 2650 ms), נזק 220, חשיפה 1600 ms.
- Eclipse `day`: 2 סלעים, התראה 3200 ms, נזק 220, בלי חשיפה.
- Emperor `nova` (פאזה 3): סלע אחד, התראה 3000 ms, נזק 220, חשיפה 1600 ms.
- ההתקפה תופסת התראה + 600 ms לפני שהבוס עובר להתקפה הבאה.

## איך מתמודדים
- בחרו סלע מיד אחרי שהוא מופיע ועמדו מתחתיו עד הפיצוץ. הסלעים נעים, לכן עקבו אחריהם.
- לפני סיום ההתראה אל תיפרדו מהסלע: הבדיקה נעשית ברגע הפיצוץ בלבד.
- אצל Suneater ו-Emperor הבוס נחשף 1600 ms אחרי הנובה: חזרו לירות.

## קישורים
[Bosses](Bosses) · [Boss-Suneater](Boss-Suneater) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor)

---

# Nova

> After a long warning the whole arena burns. The only safe place is the shadow of a drifting rock.

| Item | Value |
|---|---|
| Hook | `nova` |
| Default warning | 3200 ms |
| Default damage | 220 |
| Default rocks | 2, size 92×46 |
| Boss exposed after the blast | 1600 ms (unless stated otherwise) |

## How it works
- Rocks appear at half the arena height. Each rock drifts sideways at 0.5–1.1 per game tick and turns around 8 px from a wall.
- The glow grows over the warning time. When it ends the arena blasts.
- The ship is safe if its centre is less than 50 px from a rock's centre (half width 46 + 4). Otherwise it takes the damage.
- After the blast the boss is exposed (double damage), whether you were hit or not.

## Numbers
- Suneater `nova`: 2 rocks (1 rock in phase 3), warning 3400 − 250 × phase number (3150 / 2900 / 2650 ms), damage 220, exposure 1600 ms.
- Eclipse `day`: 2 rocks, warning 3200 ms, damage 220, no exposure.
- Emperor `nova` (phase 3): 1 rock, warning 3000 ms, damage 220, exposure 1600 ms.
- The attack takes the warning + 600 ms before the boss moves on to its next attack.

## How to deal with it
- Pick a rock as soon as it appears and stand under it until the blast. The rocks move, so follow them.
- Do not leave the rock before the warning ends: the check is made only at the moment of the blast.
- With Suneater and Emperor the boss is exposed for 1600 ms after the nova: get back to shooting.

## Links
[Bosses](Bosses) · [Boss-Suneater](Boss-Suneater) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor)

---

# النوفا (Nova)

> بعد تحذير طويل تحترق الساحة كلها. المكان الآمن الوحيد هو ظل صخرة متحركة.

| البند | القيمة |
|---|---|
| الخطاف | `nova` |
| التحذير الافتراضي | 3200 ms |
| الضرر الافتراضي | 220 |
| الصخور الافتراضية | 2، بحجم 92×46 |
| انكشاف الزعيم بعد الانفجار | 1600 ms (ما لم يُذكر خلاف ذلك) |

## كيف تعمل
- تظهر صخور على ارتفاع نصف الساحة. تنجرف كل صخرة جانبيًا بسرعة 0.5–1.1 لكل خطوة لعب وتنعكس عند بُعد 8 px عن الجدار.
- يشتد التوهج خلال مدة التحذير. عند انتهائها تنفجر الساحة.
- تكون السفينة آمنة إذا كان مركزها على بُعد أقل من 50 px من مركز صخرة (نصف العرض 46 + 4). وإلا فإنها تتلقى الضرر.
- بعد الانفجار ينكشف الزعيم (ضرر مضاعف)، سواء أُصبتَ أم لا.

## الأرقام
- `nova` لدى Suneater: صخرتان (صخرة واحدة في الطور 3)، التحذير 3400 − 250 × رقم الطور (3150 / 2900 / 2650 ms)، الضرر 220، الانكشاف 1600 ms.
- `day` لدى Eclipse: صخرتان، التحذير 3200 ms، الضرر 220، بلا انكشاف.
- `nova` لدى Emperor (الطور 3): صخرة واحدة، التحذير 3000 ms، الضرر 220، الانكشاف 1600 ms.
- يستغرق الهجوم مدة التحذير + 600 ms قبل أن ينتقل الزعيم إلى هجومه التالي.

## كيف تتعامل معها
- اختر صخرة فور ظهورها وقف تحتها حتى الانفجار. الصخور تتحرك، فتابعها.
- لا تغادر الصخرة قبل انتهاء التحذير: الفحص يجري لحظة الانفجار فقط.
- مع Suneater وEmperor ينكشف الزعيم 1600 ms بعد النوفا: عد إلى إطلاق النار.

## روابط
[Bosses](Bosses) · [Boss-Suneater](Boss-Suneater) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor)

---

# Нова (Nova)

> После долгого предупреждения вся арена сгорает. Единственное безопасное место — тень дрейфующего камня.

| Параметр | Значение |
|---|---|
| Хук | `nova` |
| Предупреждение по умолчанию | 3200 ms |
| Урон по умолчанию | 220 |
| Камней по умолчанию | 2, размер 92×46 |
| Уязвимость босса после вспышки | 1600 ms (если не указано иное) |

## Как работает
- Камни появляются на половине высоты арены. Каждый камень дрейфует вбок со скоростью 0.5–1.1 за игровой тик и разворачивается в 8 px от стены.
- Свечение нарастает за время предупреждения. В конце арена вспыхивает.
- Корабль в безопасности, если его центр ближе 50 px к центру камня (полуширина 46 + 4). Иначе он получает урон.
- После вспышки босс уязвим (двойной урон), попали по вам или нет.

## Числа
- `nova` у Suneater: 2 камня (1 камень в фазе 3), предупреждение 3400 − 250 × номер фазы (3150 / 2900 / 2650 ms), урон 220, уязвимость 1600 ms.
- `day` у Eclipse: 2 камня, предупреждение 3200 ms, урон 220, без уязвимости.
- `nova` у Emperor (фаза 3): 1 камень, предупреждение 3000 ms, урон 220, уязвимость 1600 ms.
- Атака занимает предупреждение + 600 ms, прежде чем босс перейдёт к следующей.

## Как с этим справиться
- Выберите камень сразу после появления и стойте под ним до вспышки. Камни движутся, так что следуйте за ними.
- Не покидайте камень до конца предупреждения: проверка выполняется только в момент вспышки.
- У Suneater и Emperor босс уязвим 1600 ms после новы: возвращайтесь к стрельбе.

## Ссылки
[Bosses](Bosses) · [Boss-Suneater](Boss-Suneater) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor)

---

# Nova

> Après un long avertissement, toute l’arène brûle. Le seul abri est l’ombre d’un rocher à la dérive.

| Élément | Valeur |
|---|---|
| Hook | `nova` |
| Alerte par défaut | 3200 ms |
| Dégâts par défaut | 220 |
| Rochers par défaut | 2, taille 92×46 |
| Boss exposé après l’explosion | 1600 ms (sauf indication contraire) |

## Fonctionnement
- Des rochers apparaissent à mi-hauteur de l’arène. Chaque rocher dérive latéralement à 0.5–1.1 par tick de jeu et fait demi-tour à 8 px d’un mur.
- La lueur grandit pendant l’alerte. À la fin, l’arène explose.
- Le vaisseau est à l’abri si son centre est à moins de 50 px du centre d’un rocher (demi-largeur 46 + 4). Sinon il subit les dégâts.
- Après l’explosion, le boss est exposé (dégâts doublés), que tu aies été touché ou non.

## Chiffres
- `nova` de Suneater : 2 rochers (1 rocher en phase 3), alerte 3400 − 250 × numéro de phase (3150 / 2900 / 2650 ms), dégâts 220, exposition 1600 ms.
- `day` d’Eclipse : 2 rochers, alerte 3200 ms, dégâts 220, sans exposition.
- `nova` d’Emperor (phase 3) : 1 rocher, alerte 3000 ms, dégâts 220, exposition 1600 ms.
- L’attaque dure l’alerte + 600 ms avant que le boss passe à la suivante.

## Comment s'en sortir
- Choisis un rocher dès qu’il apparaît et reste dessous jusqu’à l’explosion. Les rochers bougent, suis-les.
- Ne quitte pas le rocher avant la fin de l’alerte : la vérification n’a lieu qu’au moment de l’explosion.
- Avec Suneater et Emperor, le boss est exposé 1600 ms après la nova : reprends le tir.

## Liens
[Bosses](Bosses) · [Boss-Suneater](Boss-Suneater) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor)

---

# Nova

> Tras un largo aviso toda la arena arde. El único refugio es la sombra de una roca a la deriva.

| Elemento | Valor |
|---|---|
| Hook | `nova` |
| Aviso por defecto | 3200 ms |
| Daño por defecto | 220 |
| Rocas por defecto | 2, tamaño 92×46 |
| Jefe expuesto tras la explosión | 1600 ms (salvo que se indique otra cosa) |

## Cómo funciona
- Aparecen rocas a media altura de la arena. Cada roca deriva de lado a 0.5–1.1 por tick de juego y da la vuelta a 8 px de una pared.
- El resplandor crece durante el aviso. Al terminar, la arena estalla.
- La nave está a salvo si su centro está a menos de 50 px del centro de una roca (medio ancho 46 + 4). Si no, recibe el daño.
- Tras la explosión el jefe queda expuesto (daño doble), te hayan dado o no.

## Números
- `nova` de Suneater: 2 rocas (1 roca en la fase 3), aviso 3400 − 250 × número de fase (3150 / 2900 / 2650 ms), daño 220, exposición 1600 ms.
- `day` de Eclipse: 2 rocas, aviso 3200 ms, daño 220, sin exposición.
- `nova` de Emperor (fase 3): 1 roca, aviso 3000 ms, daño 220, exposición 1600 ms.
- El ataque dura el aviso + 600 ms antes de que el jefe pase al siguiente.

## Cómo afrontarlo
- Elige una roca en cuanto aparezca y quédate debajo hasta la explosión. Las rocas se mueven, así que síguelas.
- No abandones la roca antes de que acabe el aviso: la comprobación solo se hace en el instante de la explosión.
- Con Suneater y Emperor el jefe queda expuesto 1600 ms tras la nova: vuelve a disparar.

## Enlaces
[Bosses](Bosses) · [Boss-Suneater](Boss-Suneater) · [Boss-Eclipse](Boss-Eclipse) · [Boss-Emperor](Boss-Emperor)
