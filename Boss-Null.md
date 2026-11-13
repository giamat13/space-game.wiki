# נאל

![נאל](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-null.png)

> השקט שבין היריות

**רמז במשחק:** התחמושת נטענת לאט — שמור אותה לרגע שהוא חשוף

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 450 |
| צבע | `#9d7dff` |
| גודל | 150 px |
| מכפיל HP | ×0.8 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | אין הגבלה |

## פאזות
- פאזה 1 (מעל 66% HP): `fan`, `window`, `emp`, `fan`
- פאזה 2 (33%–66%): `spiral`, `window`, `emp`, `fan`
- פאזה 3 (מתחת ל-33%): `emp`, `window`, `spiral`, `emp`, `fan`

## מכניקה
- חסימת ירי: בקרב הזה `ammoRate` הוא 0.5, כך שקצב הירי שלך חוזר לקצב רגיל (בבוסים אחרים הוא מוכפל ב-2).
- נזק לבוס: ×0.18 מחוץ לחלון, ×4 בתוך חלון החשיפה (×2 של הבוס הזה כפול ×2 של חשיפה).
- `window`: חושף את הבוס ל-3600 ms, ובמשך 2000 ms הראשונים הוא לא תוקף. הפסקה 3600 ms.
- `emp`: מסמן עיגול ברדיוס 120 סביב מיקום הספינה. אחרי 1150 ms הוא מכה (נזק 25), ואם הספינה נמצאת במרחק של פחות מ-128 מהמרכז התחמושת שלה מתאפסת ל-0. הפסקה 1500 ms.
- `fan`: מניפה של 3–5 ירי `void`, פיזור 44°, מהירות 3.6.
- `spiral`: 14 ירי `void`, צעד 26°, אחד כל 70 ms, מהירות 3.5.

## איך מנצחים
- אל תבזבזו תחמושת מחוץ לחלון; הנזק שם כמעט אפסי (×0.18).
- פתחו באש כשמופיע `window`: זה הזמן לפגוע (×4).
- ב-`emp` צאו מהעיגול תוך 1150 ms כדי לא לאבד את התחמושת ולא לספוג 25 נזק.

## קישורים
[Bosses](Bosses)

---

# Null

![Null](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-null.png)

> The silence between shots

**In-game hint:** Ammo returns slowly — save it for when it is exposed

| Item | Value |
|---|---|
| First appears at level | 450 |
| Colour | `#9d7dff` |
| Size | 150 px |
| HP factor | ×0.8 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | none |

## Phases
- Phase 1 (above 66% HP): `fan`, `window`, `emp`, `fan`
- Phase 2 (33%–66%): `spiral`, `window`, `emp`, `fan`
- Phase 3 (below 33%): `emp`, `window`, `spiral`, `emp`, `fan`

## Mechanic
- Gun jam: in this fight `ammoRate` is 0.5, so your fire rate falls back to the normal rate (in other boss fights it is doubled).
- Damage to the boss: ×0.18 outside the window, ×4 inside the exposed window (×2 from this boss times ×2 from being exposed).
- `window`: exposes the boss for 3600 ms; for the first 2000 ms it does not attack. Pause 3600 ms.
- `emp`: marks a circle of radius 120 around the ship's position. After 1150 ms it strikes (damage 25), and if the ship is less than 128 from the centre, its ammo is set to 0. Pause 1500 ms.
- `fan`: fan of 3–5 `void` shots, spread 44°, speed 3.6.
- `spiral`: 14 `void` shots, step 26°, one every 70 ms, speed 3.5.

## How to beat it
- Do not waste ammo outside the window; damage there is almost nothing (×0.18).
- Open fire when `window` appears: that is the time to hit (×4).
- During `emp`, leave the circle within 1150 ms to keep your ammo and avoid the 25 damage.

## Links
[Bosses](Bosses)

---

# العدم

![العدم](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-null.png)

> الصمت بين الطلقات

**تلميح في اللعبة:** الذخيرة تعود ببطء — احفظها للحظة انكشافه

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 450 |
| اللون | `#9d7dff` |
| الحجم | 150 px |
| معامل الصحة | ×0.8 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | بلا قيود |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `fan`, `window`, `emp`, `fan`
- الطور 2 (33%–66%): `spiral`, `window`, `emp`, `fan`
- الطور 3 (تحت 33%): `emp`, `window`, `spiral`, `emp`, `fan`

## الآلية
- تعطيل الأسلحة: في هذا القتال تكون قيمة `ammoRate` هي 0.5، فيعود معدل إطلاقك إلى المعدل العادي (في بقية الزعماء يتضاعف).
- الضرر على الزعيم: ×0.18 خارج النافذة، و×4 داخل نافذة الانكشاف (×2 من هذا الزعيم مضروبة في ×2 من الانكشاف).
- `window`: يكشف الزعيم لمدة 3600 ms، ولا يهاجم خلال أول 2000 ms. وقفة 3600 ms.
- `emp`: يعلّم دائرة نصف قطرها 120 حول موضع السفينة. بعد 1150 ms يضرب (الضرر 25)، وإذا كانت السفينة على بُعد أقل من 128 من المركز تصبح ذخيرتها 0. وقفة 1500 ms.
- `fan`: مروحة من 3–5 طلقات `void`، انتشار 44°، السرعة 3.6.
- `spiral`: 14 طلقة `void`، الخطوة 26°، طلقة كل 70 ms، السرعة 3.5.

## كيف تهزمه
- لا تهدر الذخيرة خارج النافذة؛ الضرر هناك شبه معدوم (×0.18).
- افتح النار عند ظهور `window`: هذا وقت الإصابة (×4).
- أثناء `emp` اخرج من الدائرة خلال 1150 ms لتحتفظ بذخيرتك وتتجنب 25 ضررًا.

## روابط
[Bosses](Bosses)

---

# Нуль

![Нуль](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-null.png)

> Тишина между выстрелами

**Подсказка в игре:** Боезапас копится медленно — береги до уязвимости

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 450 |
| Цвет | `#9d7dff` |
| Размер | 150 px |
| Множитель HP | ×0.8 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | без ограничений |

## Фазы
- Фаза 1 (выше 66% HP): `fan`, `window`, `emp`, `fan`
- Фаза 2 (33%–66%): `spiral`, `window`, `emp`, `fan`
- Фаза 3 (ниже 33%): `emp`, `window`, `spiral`, `emp`, `fan`

## Механика
- Заглушение оружия: в этом бою `ammoRate` равен 0.5, поэтому твоя скорострельность возвращается к обычной (в других боях с боссами она удвоена).
- Урон боссу: ×0.18 вне окна, ×4 внутри окна уязвимости (×2 от этого босса, умноженное на ×2 от уязвимости).
- `window`: делает босса уязвимым на 3600 ms, первые 2000 ms он не атакует. Пауза 3600 ms.
- `emp`: отмечает круг радиусом 120 вокруг позиции корабля. Через 1150 ms бьёт (урон 25), и если корабль ближе 128 к центру, его боезапас обнуляется до 0. Пауза 1500 ms.
- `fan`: веер из 3–5 выстрелов `void`, разброс 44°, скорость 3.6.
- `spiral`: 14 выстрелов `void`, шаг 26°, один каждые 70 ms, скорость 3.5.

## Как победить
- Не тратьте боезапас вне окна; урон там почти нулевой (×0.18).
- Открывайте огонь, когда появляется `window`: именно тогда надо бить (×4).
- Во время `emp` выйдите из круга за 1150 ms, чтобы сохранить боезапас и не получить 25 урона.

## Ссылки
[Bosses](Bosses)

---

# Néant

![Néant](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-null.png)

> Le silence entre les tirs

**Indice en jeu :** Les munitions reviennent lentement — garde-les pour l’ouverture

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 450 |
| Couleur | `#9d7dff` |
| Taille | 150 px |
| Multiplicateur de PV | ×0.8 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune restriction |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `fan`, `window`, `emp`, `fan`
- Phase 2 (33 %–66 %) : `spiral`, `window`, `emp`, `fan`
- Phase 3 (en dessous de 33 %) : `emp`, `window`, `spiral`, `emp`, `fan`

## Mécanique
- Armes brouillées : dans ce combat `ammoRate` vaut 0.5, donc ta cadence de tir revient à la cadence normale (contre les autres boss elle est doublée).
- Dégâts au boss : ×0.18 hors fenêtre, ×4 dans la fenêtre d’exposition (×2 de ce boss multiplié par ×2 de l’exposition).
- `window` : expose le boss 3600 ms ; pendant les 2000 premières ms il n’attaque pas. Pause 3600 ms.
- `emp` : marque un cercle de rayon 120 autour de la position du vaisseau. Après 1150 ms il frappe (dégâts 25), et si le vaisseau est à moins de 128 du centre, ses munitions passent à 0. Pause 1500 ms.
- `fan` : éventail de 3–5 tirs `void`, dispersion 44°, vitesse 3.6.
- `spiral` : 14 tirs `void`, pas de 26°, un toutes les 70 ms, vitesse 3.5.

## Comment le vaincre
- Ne gaspille pas tes munitions hors fenêtre ; les dégâts y sont presque nuls (×0.18).
- Ouvre le feu quand `window` apparaît : c’est le moment de toucher (×4).
- Pendant `emp`, sors du cercle en moins de 1150 ms pour garder tes munitions et éviter 25 dégâts.

## Liens
[Bosses](Bosses)

---

# Nulo

![Nulo](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-null.png)

> El silencio entre disparos

**Pista en el juego:** La munición vuelve lento: guárdala para cuando esté expuesto

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 450 |
| Color | `#9d7dff` |
| Tamaño | 150 px |
| Factor de HP | ×0.8 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | sin restricción |

## Fases
- Fase 1 (por encima del 66 % de HP): `fan`, `window`, `emp`, `fan`
- Fase 2 (33 %–66 %): `spiral`, `window`, `emp`, `fan`
- Fase 3 (por debajo del 33 %): `emp`, `window`, `spiral`, `emp`, `fan`

## Mecánica
- Armas bloqueadas: en este combate `ammoRate` es 0.5, así que tu cadencia de disparo vuelve a la normal (contra otros jefes se duplica).
- Daño al jefe: ×0.18 fuera de la ventana, ×4 dentro de la ventana de exposición (×2 de este jefe por ×2 de la exposición).
- `window`: expone al jefe 3600 ms; durante los primeros 2000 ms no ataca. Pausa 3600 ms.
- `emp`: marca un círculo de radio 120 alrededor de la posición de la nave. A los 1150 ms golpea (daño 25), y si la nave está a menos de 128 del centro, su munición pasa a 0. Pausa 1500 ms.
- `fan`: abanico de 3–5 disparos `void`, dispersión 44°, velocidad 3.6.
- `spiral`: 14 disparos `void`, paso de 26°, uno cada 70 ms, velocidad 3.5.

## Cómo vencerlo
- No malgastes munición fuera de la ventana; allí el daño es casi nulo (×0.18).
- Abre fuego cuando aparezca `window`: es el momento de golpear (×4).
- Durante `emp`, sal del círculo en menos de 1150 ms para conservar la munición y evitar 25 de daño.

## Enlaces
[Bosses](Bosses)
