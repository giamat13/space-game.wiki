# בולע השמש

![בולע השמש](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-suneater.png)

> סוף כל הצללים

**רמז במשחק:** כשהנובה נטענת — הסתתר בצל של סלע

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 325 |
| צבע | `#ffb347` |
| גודל | 170 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | אין הגבלה |

## פאזות
- פאזה 1 (מעל 66% HP): `flare`, `nova`, `flare`
- פאזה 2 (33%–66%): `flare`, `corona`, `nova`, `spit`
- פאזה 3 (מתחת ל-33%): `nova`, `corona`, `flare`, `nova`, `spit`

## מכניקה
- `flare`: מניפה של 4 קליעים (בקרב הראשון), פיזור 46°, מהירות 3.6.
- `corona`: שתי טבעות של 10 קליעים, מהירות 3.2. השנייה באה 500 ms אחרי הראשונה ומוסטת ב-18°.
- `spit`: גשם של 10 קליעים (בקרב הראשון) מהקצה העליון, אחד כל 150 ms, מהירות 3.5.
- `nova`: האזור כולו נטען, ובסוף ההטענה נגרם נזק 220 לחללית שלא מתחת לסלע. זמן ההטענה 3400 − 250 × מספר הפאזה ms (3150 / 2900 / 2650). יש 2 סלעים בפאזות 1 ו-2, וסלע אחד בפאזה 3. הסלעים ברוחב 92 px, נעים הצידה במהירות 0.5–1.1 לצעד. החללית מוגנת אם היא במרחק של פחות מ-50 px ממרכז סלע. אחרי הנובה הבוס חשוף ל-1600 ms (נזק ×2).

## איך מנצחים
- כשמופיעה ההודעה על הנובה, עבור מתחת לסלע והישאר איתו עד הפיצוץ. הסלע זז, אז עקוב אחריו.
- בפאזה 3 יש סלע אחד בלבד, אז החלט על הסלע מוקדם.
- ירה בחלון של 1600 ms אחרי הנובה, כשהנזק כפול.

## קישורים
[Bosses](Bosses)

---

# Sun Eater

![Sun Eater](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-suneater.png)

> The end of all shadows

**In-game hint:** When the nova charges, hide in a rock’s shadow

| Item | Value |
|---|---|
| First appears at level | 325 |
| Colour | `#ffb347` |
| Size | 170 px |
| HP factor | ×1 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | none |

## Phases
- Phase 1 (above 66% HP): `flare`, `nova`, `flare`
- Phase 2 (33%–66%): `flare`, `corona`, `nova`, `spit`
- Phase 3 (below 33%): `nova`, `corona`, `flare`, `nova`, `spit`

## Mechanic
- `flare`: a fan of 4 shots (first fight), spread 46°, speed 3.6.
- `corona`: two rings of 10 shots, speed 3.2. The second comes 500 ms after the first, rotated by 18°.
- `spit`: a rain of 10 shots (first fight) from the top edge, one every 150 ms, speed 3.5.
- `nova`: the whole arena charges, and when the charge ends a ship that is not under a rock takes 220 damage. Charge time is 3400 − 250 × phase number ms (3150 / 2900 / 2650). There are 2 rocks in phases 1 and 2 and 1 rock in phase 3. Rocks are 92 px wide and drift sideways at 0.5–1.1 per step. The ship is safe if it is less than 50 px from a rock’s centre. After the nova the boss is exposed for 1600 ms (damage ×2).

## How to beat it
- When the nova warning appears, move under a rock and stay with it until the blast. The rock moves, so follow it.
- In phase 3 there is only one rock, so choose it early.
- Fire during the 1600 ms window after the nova, when damage is doubled.

## Links
[Bosses](Bosses)

---

# آكل الشمس

![آكل الشمس](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-suneater.png)

> نهاية كل الظلال

**تلميح في اللعبة:** عند شحن النوفا اختبئ في ظل صخرة

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 325 |
| اللون | `#ffb347` |
| الحجم | 170 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | بلا قيود |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `flare`, `nova`, `flare`
- الطور 2 (33%–66%): `flare`, `corona`, `nova`, `spit`
- الطور 3 (تحت 33%): `nova`, `corona`, `flare`, `nova`, `spit`

## الآلية
- `flare`: مروحة من 4 طلقات (في المواجهة الأولى)، انتشار 46°، السرعة 3.6.
- `corona`: حلقتان من 10 طلقات، السرعة 3.2. تأتي الثانية بعد الأولى بـ 500 ms وتدور 18°.
- `spit`: مطر من 10 طلقات (في المواجهة الأولى) من الحافة العلوية، طلقة كل 150 ms، السرعة 3.5.
- `nova`: تُشحن الساحة كلها، وعند انتهاء الشحن تتلقى السفينة التي ليست تحت صخرة ضررًا قدره 220. مدة الشحن 3400 − 250 × رقم الطور ms (3150 / 2900 / 2650). هناك صخرتان في الطورين 1 و2 وصخرة واحدة في الطور 3. عرض الصخرة 92 px وتنجرف جانبيًا بسرعة 0.5–1.1 للخطوة. تكون السفينة آمنة إذا كانت على بُعد أقل من 50 px من مركز صخرة. بعد النوفا يصبح الزعيم مكشوفًا لمدة 1600 ms (الضرر ×2).

## كيف تهزمه
- عند ظهور تحذير النوفا، انتقل تحت صخرة وابقَ معها حتى الانفجار. الصخرة تتحرك، فتابعها.
- في الطور 3 توجد صخرة واحدة فقط، فاختَرها مبكرًا.
- أطلق النار في نافذة 1600 ms بعد النوفا حيث يكون الضرر مضاعفًا.

## روابط
[Bosses](Bosses)

---

# Пожиратель Солнца

![Пожиратель Солнца](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-suneater.png)

> Конец всех теней

**Подсказка в игре:** Когда заряжается нова — прячься в тени камня

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 325 |
| Цвет | `#ffb347` |
| Размер | 170 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | без ограничений |

## Фазы
- Фаза 1 (выше 66% HP): `flare`, `nova`, `flare`
- Фаза 2 (33%–66%): `flare`, `corona`, `nova`, `spit`
- Фаза 3 (ниже 33%): `nova`, `corona`, `flare`, `nova`, `spit`

## Механика
- `flare`: веер из 4 снарядов (в первом бою), разброс 46°, скорость 3.6.
- `corona`: два кольца по 10 снарядов, скорость 3.2. Второе идёт через 500 ms после первого, повёрнуто на 18°.
- `spit`: дождь из 10 снарядов (в первом бою) с верхнего края, по одному каждые 150 ms, скорость 3.5.
- `nova`: вся арена заряжается, и в конце заряда корабль вне тени камня получает урон 220. Время заряда: 3400 − 250 × номер фазы ms (3150 / 2900 / 2650). В фазах 1 и 2 два камня, в фазе 3 один. Камни шириной 92 px дрейфуют вбок со скоростью 0.5–1.1 за шаг. Корабль в безопасности, если он ближе 50 px к центру камня. После новы босс открыт на 1600 ms (урон ×2).

## Как победить
- Когда появилось предупреждение о нове, встань под камень и держись с ним до взрыва. Камень движется, так что следуй за ним.
- В фазе 3 камень только один, так что выбери его заранее.
- Стреляй в окно 1600 ms после новы, когда урон удвоен.

## Ссылки
[Bosses](Bosses)

---

# Dévoreur de Soleil

![Dévoreur de Soleil](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-suneater.png)

> La fin des ombres

**Indice en jeu :** Quand la nova charge, cache-toi dans l’ombre d’un rocher

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 325 |
| Couleur | `#ffb347` |
| Taille | 170 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune restriction |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `flare`, `nova`, `flare`
- Phase 2 (33 %–66 %) : `flare`, `corona`, `nova`, `spit`
- Phase 3 (en dessous de 33 %) : `nova`, `corona`, `flare`, `nova`, `spit`

## Mécanique
- `flare` : un éventail de 4 tirs (premier combat), écart 46°, vitesse 3.6.
- `corona` : deux anneaux de 10 tirs, vitesse 3.2. Le second arrive 500 ms après le premier, décalé de 18°.
- `spit` : une pluie de 10 tirs (premier combat) depuis le bord haut, un toutes les 150 ms, vitesse 3.5.
- `nova` : toute l’arène se charge, et à la fin de la charge un vaisseau hors de l’ombre d’un rocher subit 220 dégâts. Durée de charge : 3400 − 250 × numéro de phase ms (3150 / 2900 / 2650). Il y a 2 rochers en phases 1 et 2, et 1 rocher en phase 3. Les rochers font 92 px de large et dérivent sur le côté à 0.5–1.1 par pas. Le vaisseau est à l’abri s’il est à moins de 50 px du centre d’un rocher. Après la nova, le boss est exposé 1600 ms (dégâts ×2).

## Comment le vaincre
- Quand l’alerte de nova apparaît, glisse-toi sous un rocher et reste avec lui jusqu’à l’explosion. Le rocher bouge, suis-le.
- En phase 3 il n’y a qu’un rocher, choisis-le tôt.
- Tire pendant la fenêtre de 1600 ms après la nova, quand les dégâts sont doublés.

## Liens
[Bosses](Bosses)

---

# Devorador de Soles

![Devorador de Soles](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-suneater.png)

> El fin de las sombras

**Pista en el juego:** Cuando cargue la nova, escóndete a la sombra de una roca

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 325 |
| Color | `#ffb347` |
| Tamaño | 170 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | sin restricción |

## Fases
- Fase 1 (por encima del 66 % de HP): `flare`, `nova`, `flare`
- Fase 2 (33 %–66 %): `flare`, `corona`, `nova`, `spit`
- Fase 3 (por debajo del 33 %): `nova`, `corona`, `flare`, `nova`, `spit`

## Mecánica
- `flare`: un abanico de 4 disparos (primer combate), apertura 46°, velocidad 3.6.
- `corona`: dos anillos de 10 disparos, velocidad 3.2. El segundo llega 500 ms después del primero, girado 18°.
- `spit`: una lluvia de 10 disparos (primer combate) desde el borde superior, uno cada 150 ms, velocidad 3.5.
- `nova`: toda la arena se carga, y al terminar la carga una nave que no esté a la sombra de una roca recibe 220 de daño. Tiempo de carga: 3400 − 250 × número de fase ms (3150 / 2900 / 2650). Hay 2 rocas en las fases 1 y 2, y 1 roca en la fase 3. Las rocas miden 92 px de ancho y derivan de lado a 0.5–1.1 por paso. La nave está a salvo si está a menos de 50 px del centro de una roca. Tras la nova el jefe queda expuesto 1600 ms (daño ×2).

## Cómo vencerlo
- Cuando aparezca el aviso de la nova, métete bajo una roca y quédate con ella hasta la explosión. La roca se mueve, así que síguela.
- En la fase 3 solo hay una roca, elígela pronto.
- Dispara en la ventana de 1600 ms tras la nova, cuando el daño es doble.

## Enlaces
[Bosses](Bosses)
