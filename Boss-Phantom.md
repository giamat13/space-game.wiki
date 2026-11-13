# הרוח

![הרוח](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-phantom.png)

> אלף פנים, אמת אחת

**רמז במשחק:** אל תירה בהעתקים — מצא את האמיתי

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 275 |
| צבע | `#7df9ff` |
| גודל | 140 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | אין הגבלה |

## פאזות
- פאזה 1 (מעל 66% HP): `fan`, `vanish`, `fan`
- פאזה 2 (33%–66%): `fan`, `vanish`, `ring`, `fan`
- פאזה 3 (מתחת ל-33%): `vanish`, `ring`, `fan`, `vanish`, `spiral`

## מכניקה
- **`vanish`:** הבוס נעלם ל-650 ms וחוזר באחד ממקומות שמחולקים שווה לרוחב המסך, ביניהם גם המקומות של ההעתקים. מספר ההעתקים: 1 + מספר הפאזה, עד 3 (2 / 3 / 3), ופחות אם המסך צר. הבוס קפוא במקומו וההעתקים נשארים 5200 ms.
- כל העתק יורה יריית רפאים אחת כל 1700 ms, נזק 30, מהירות 3.3.
- ירי על העתק מעלים אותו, לא פוגע בבוס ומשחרר טבעת של 7 יריות, מהירות 3.4.
- פגיעה רגילה בבוס האמיתי (לא יכולת מיוחדת) מעלימה את כל ההעתקים ומחשפת את הבוס ל-1700 ms, שבהם הנזק כפול (×2).
- **`fan`:** 3–5 יריות (+1 לכל דרגת עלייה), פיזור 36°, מהירות 3.6.
- **`ring`:** 9–11 יריות (+1 לכל דרגת עלייה), מהירות 3.3.
- **`spiral`:** 18 יריות, כל אחת מסובבת ב-22° מהקודמת, אחת כל 60 ms, מהירות 3.5.

## איך מנצחים
- ירה על הבוס האמיתי ולא על ההעתקים. פגיעה בו מעלימה את ההעתקים ופותחת חלון של נזק כפול.
- העתק שנפגע לא מזיק לבוס, אבל משחרר טבעת יריות, אז אל תירה בו בלי סיבה.
- יכולות מיוחדות לא מעלימות את ההעתקים.

## קישורים
[בוסים](Bosses)

---

# Phantom

![Phantom](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-phantom.png)

> A thousand faces, one truth

**In-game hint:** Do not shoot the copies — find the real one

| Item | Value |
|---|---|
| First appears at level | 275 |
| Colour | `#7df9ff` |
| Size | 140 px |
| HP factor | ×1 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | none |

## Phases
- Phase 1 (above 66% HP): `fan`, `vanish`, `fan`
- Phase 2 (33%–66%): `fan`, `vanish`, `ring`, `fan`
- Phase 3 (below 33%): `vanish`, `ring`, `fan`, `vanish`, `spiral`

## Mechanic
- **`vanish`:** the boss disappears for 650 ms and returns at one of several evenly spaced spots across the screen, the same spots the copies take. Number of copies: 1 + phase number, up to 3 (2 / 3 / 3), and fewer on a narrow screen. The boss is frozen in place and the copies stay for 5200 ms.
- Each copy fires one ghost shot every 1700 ms, 30 damage, speed 3.3.
- Shooting a copy removes it, does not hurt the boss and releases a ring of 7 shots, speed 3.4.
- A normal hit on the real boss (not a special ability) removes all copies and exposes the boss for 1700 ms, during which damage is doubled (×2).
- **`fan`:** 3–5 shots (+1 per ascension tier), spread 36°, speed 3.6.
- **`ring`:** 9–11 shots (+1 per ascension tier), speed 3.3.
- **`spiral`:** 18 shots, each turned 22° from the previous one, one every 60 ms, speed 3.5.

## How to beat it
- Shoot the real boss, not the copies. Hitting it removes the copies and opens a double-damage window.
- A copy that is hit does not hurt the boss but releases a ring of shots, so do not shoot it for no reason.
- Special abilities do not remove the copies.

## Links
[Bosses](Bosses)

---

# الشبح

![الشبح](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-phantom.png)

> ألف وجه وحقيقة واحدة

**تلميح في اللعبة:** لا تطلق على النسخ — جد الحقيقي

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 275 |
| اللون | `#7df9ff` |
| الحجم | 140 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | بلا قيود |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `fan`, `vanish`, `fan`
- الطور 2 (33%–66%): `fan`, `vanish`, `ring`, `fan`
- الطور 3 (تحت 33%): `vanish`, `ring`, `fan`, `vanish`, `spiral`

## الآلية
- **`vanish`:** يختفي الزعيم لمدة 650 ms ثم يعود في إحدى نقاط موزعة بالتساوي على عرض الشاشة، وهي نفسها النقاط التي تأخذها النسخ. عدد النسخ: 1 + رقم الطور، حتى 3 (2 / 3 / 3)، وأقل إذا كانت الشاشة ضيقة. يتجمد الزعيم في مكانه وتبقى النسخ 5200 ms.
- كل نسخة تطلق طلقة شبحية واحدة كل 1700 ms، الضرر 30، السرعة 3.3.
- إطلاق النار على نسخة يزيلها، ولا يؤذي الزعيم، ويطلق حلقة من 7 طلقات، السرعة 3.4.
- إصابة عادية للزعيم الحقيقي (ليست قدرة خاصة) تزيل كل النسخ وتكشف الزعيم لمدة 1700 ms يتضاعف خلالها الضرر (×2).
- **`fan`:** 3–5 طلقات (+1 لكل مستوى صعود)، انتشار 36°، السرعة 3.6.
- **`ring`:** 9–11 طلقة (+1 لكل مستوى صعود)، السرعة 3.3.
- **`spiral`:** 18 طلقة، كل طلقة مدارة 22° عن السابقة، طلقة كل 60 ms، السرعة 3.5.

## كيف تهزمه
- أطلق النار على الزعيم الحقيقي لا على النسخ. إصابته تزيل النسخ وتفتح نافذة ضرر مضاعف.
- النسخة المصابة لا تؤذي الزعيم لكنها تطلق حلقة من الطلقات، فلا تطلق عليها بلا سبب.
- القدرات الخاصة لا تزيل النسخ.

## روابط
[Bosses](Bosses)

---

# Фантом

![Фантом](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-phantom.png)

> Тысяча лиц, одна правда

**Подсказка в игре:** Не стреляй в копии — найди настоящего

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 275 |
| Цвет | `#7df9ff` |
| Размер | 140 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | без ограничений |

## Фазы
- Фаза 1 (выше 66% HP): `fan`, `vanish`, `fan`
- Фаза 2 (33%–66%): `fan`, `vanish`, `ring`, `fan`
- Фаза 3 (ниже 33%): `vanish`, `ring`, `fan`, `vanish`, `spiral`

## Механика
- **`vanish`:** босс исчезает на 650 ms и возвращается в одной из равномерно распределённых по ширине экрана точек, в тех же, что занимают копии. Число копий: 1 + номер фазы, максимум 3 (2 / 3 / 3), на узком экране меньше. Босс замирает на месте, копии остаются 5200 ms.
- Каждая копия стреляет одним призрачным выстрелом каждые 1700 ms, урон 30, скорость 3.3.
- Выстрел по копии убирает её, не вредит боссу и выпускает кольцо из 7 выстрелов, скорость 3.4.
- Обычное попадание по настоящему боссу (не особая способность) убирает все копии и открывает босса на 1700 ms, в течение которых урон удваивается (×2).
- **`fan`:** 3–5 выстрелов (+1 за каждый уровень возвышения), разброс 36°, скорость 3.6.
- **`ring`:** 9–11 выстрелов (+1 за каждый уровень возвышения), скорость 3.3.
- **`spiral`:** 18 выстрелов, каждый повёрнут на 22° относительно предыдущего, по одному каждые 60 ms, скорость 3.5.

## Как победить
- Стреляй по настоящему боссу, а не по копиям. Попадание убирает копии и открывает окно двойного урона.
- Копия, в которую попали, не вредит боссу, но выпускает кольцо выстрелов, поэтому не стреляй по ней без нужды.
- Особые способности копии не убирают.

## Ссылки
[Bosses](Bosses)

---

# Fantôme

![Fantôme](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-phantom.png)

> Mille visages, une vérité

**Indice en jeu :** Ne tire pas sur les copies — trouve le vrai

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 275 |
| Couleur | `#7df9ff` |
| Taille | 140 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune restriction |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `fan`, `vanish`, `fan`
- Phase 2 (33 %–66 %) : `fan`, `vanish`, `ring`, `fan`
- Phase 3 (en dessous de 33 %) : `vanish`, `ring`, `fan`, `vanish`, `spiral`

## Mécanique
- **`vanish` :** le boss disparaît 650 ms et revient à l’un des emplacements répartis régulièrement sur la largeur de l’écran, les mêmes que ceux des copies. Nombre de copies : 1 + numéro de phase, jusqu’à 3 (2 / 3 / 3), et moins sur un écran étroit. Le boss est figé sur place et les copies restent 5200 ms.
- Chaque copie tire un tir fantôme toutes les 1700 ms, 30 dégâts, vitesse 3.3.
- Tirer sur une copie la supprime, ne blesse pas le boss et libère un anneau de 7 tirs, vitesse 3.4.
- Un tir normal sur le vrai boss (pas une capacité spéciale) supprime toutes les copies et expose le boss pendant 1700 ms, durant lesquelles les dégâts sont doublés (×2).
- **`fan` :** 3–5 tirs (+1 par niveau d’élévation), dispersion 36°, vitesse 3.6.
- **`ring` :** 9–11 tirs (+1 par niveau d’élévation), vitesse 3.3.
- **`spiral` :** 18 tirs, chacun tourné de 22° par rapport au précédent, un toutes les 60 ms, vitesse 3.5.

## Comment le vaincre
- Tire sur le vrai boss, pas sur les copies. Le toucher supprime les copies et ouvre une fenêtre de dégâts doublés.
- Une copie touchée ne blesse pas le boss mais libère un anneau de tirs, donc ne lui tire pas dessus sans raison.
- Les capacités spéciales ne suppriment pas les copies.

## Liens
[Bosses](Bosses)

---

# Fantasma

![Fantasma](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-phantom.png)

> Mil caras, una verdad

**Pista en el juego:** No dispares a las copias: halla al real

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 275 |
| Color | `#7df9ff` |
| Tamaño | 140 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | sin restricción |

## Fases
- Fase 1 (por encima del 66 % de HP): `fan`, `vanish`, `fan`
- Fase 2 (33 %–66 %): `fan`, `vanish`, `ring`, `fan`
- Fase 3 (por debajo del 33 %): `vanish`, `ring`, `fan`, `vanish`, `spiral`

## Mecánica
- **`vanish`:** el jefe desaparece 650 ms y regresa en uno de varios puntos repartidos por igual a lo ancho de la pantalla, los mismos que ocupan las copias. Número de copias: 1 + número de fase, hasta 3 (2 / 3 / 3), y menos en una pantalla estrecha. El jefe queda inmóvil y las copias permanecen 5200 ms.
- Cada copia dispara un tiro fantasma cada 1700 ms, 30 de daño, velocidad 3.3.
- Disparar a una copia la elimina, no daña al jefe y suelta un anillo de 7 disparos, velocidad 3.4.
- Un impacto normal al jefe real (no una habilidad especial) elimina todas las copias y deja al jefe expuesto 1700 ms, durante los cuales el daño se duplica (×2).
- **`fan`:** 3–5 disparos (+1 por nivel de ascenso), dispersión 36°, velocidad 3.6.
- **`ring`:** 9–11 disparos (+1 por nivel de ascenso), velocidad 3.3.
- **`spiral`:** 18 disparos, cada uno girado 22° respecto al anterior, uno cada 60 ms, velocidad 3.5.

## Cómo vencerlo
- Dispara al jefe real, no a las copias. Golpearlo elimina las copias y abre una ventana de daño doble.
- Una copia golpeada no daña al jefe, pero suelta un anillo de disparos, así que no le dispares sin motivo.
- Las habilidades especiales no eliminan las copias.

## Enlaces
[Bosses](Bosses)
