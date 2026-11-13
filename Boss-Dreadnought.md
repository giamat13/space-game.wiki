# הדרדנוט

![הדרדנוט](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-dreadnought.png)

> אוניית הדגל של הצי

**רמז במשחק:** השמד את ארבעת הצריחים כדי לפתוח את הכור

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 100 |
| צבע | `#ff5c5c` |
| גודל | 290 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | `escort` |
| פרס | 15000 ניקוד, 10800 מטבעות (+7500 בהריגה ראשונה), +60 HP מקסימלי עד סוף הריצה |

## פאזות
- פאזה 1 (מעל 66% HP): `salvo`, `ring`, `salvo`
- פאזה 2 (33%–66%): `salvo`, `spiral`, `wall`, `salvo`
- פאזה 3 (מתחת ל-33%): `spiral`, `wall`, `ring`, `salvo`, `beam`

## מכניקה
- ארבעה צריחים נבנים בתחילת הקרב ובכל מעבר פאזה. כל עוד נשאר צריח אחד לפחות, הדרדנוט חסין. HP של צריח: 5 + מספר הפאזה, כפול העוצמה של הספינה שלכם.
- כשהצריח האחרון נהרס, הכור נפתח והדרדנוט נחשף ל-2500 ms (נזק ×2).
- הצריחים יורים כל 2300 − 250×מספר הפאזה ms (2050 / 1800 / 1550). צריחים 0 ו-3: קליע מכוון במהירות 4.0. צריח 1: מניפה של 3 קליעים (30°, מהירות 3.5). צריח 2: טיל מונחה.
- `salvo`: מניפה של 5 קליעים (60°, מהירות 3.5). בזמן שהוא חסין הוא לא יורה אותה.
- `ring`: טבעת של 12 קליעים (מהירות 3.3). בזמן שהוא חסין הוא לא יורה אותה.
- `spiral`: ספירלה של 18 קליעים (צעד 24°, מרווח 65 ms, מהירות 3.5). בזמן שהוא חסין: 8 קליעים.
- `wall`: קיר קליעים עם פתח ברוחב 5.
- `beam`: קרן אנכית ברוחב 90 עם אזהרה.

## איך מנצחים
- הרסו קודם את הצריחים. ירי על הגוף כשהצריחים חיים לא עושה נזק.
- בזמן שהצריחים חיים הוא יורה פחות (אין `salvo` ו-`ring`, ו-`spiral` קצרה יותר), אז זה זמן טוב לטפל בהם.
- ברגע שהכור נפתח, התרכזו בו: 2500 ms של נזק כפול.

## קישורים
[Bosses](Bosses) · [Mut-Escort](Mut-Escort)

---

# Dreadnought

![Dreadnought](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-dreadnought.png)

> Flagship of the fleet

**In-game hint:** Destroy all four turrets to open the reactor

| Item | Value |
|---|---|
| First appears at level | 100 |
| Colour | `#ff5c5c` |
| Size | 290 px |
| HP factor | ×1 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | `escort` |
| Reward | 15000 score, 10800 coins (+7500 on first kill), +60 max HP until the end of the run |

## Phases
- Phase 1 (above 66% HP): `salvo`, `ring`, `salvo`
- Phase 2 (33%–66%): `salvo`, `spiral`, `wall`, `salvo`
- Phase 3 (below 33%): `spiral`, `wall`, `ring`, `salvo`, `beam`

## Mechanic
- Four turrets are built at the start of the fight and again at every phase change. While at least one turret is alive, the Dreadnought is invulnerable. Turret HP: 5 + phase number, multiplied by your ship's power.
- When the last turret dies, the reactor opens and the Dreadnought is exposed for 2500 ms (damage ×2).
- Turrets fire every 2300 − 250×phase number ms (2050 / 1800 / 1550). Turrets 0 and 3: aimed shot, speed 4.0. Turret 1: fan of 3 shots (30°, speed 3.5). Turret 2: homing missile.
- `salvo`: fan of 5 shots (60°, speed 3.5). It does not fire it while invulnerable.
- `ring`: ring of 12 shots (speed 3.3). It does not fire it while invulnerable.
- `spiral`: spiral of 18 shots (step 24°, gap 65 ms, speed 3.5). While invulnerable: 8 shots.
- `wall`: wall of shots with a gap 5 wide.
- `beam`: vertical beam 90 wide with a warning.

## How to beat it
- Destroy the turrets first. Shooting the hull while turrets are alive does no damage.
- While the turrets live it attacks less (no `salvo` or `ring`, and a shorter `spiral`), so that is the safest time to deal with them.
- As soon as the reactor opens, focus on it: 2500 ms of double damage.

## Links
[Bosses](Bosses) · [Mut-Escort](Mut-Escort)

---

# المدرّعة

![المدرّعة](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-dreadnought.png)

> سفينة قيادة الأسطول

**تلميح في اللعبة:** دمّر الأبراج الأربعة لفتح المفاعل

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 100 |
| اللون | `#ff5c5c` |
| الحجم | 290 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | `escort` |
| المكافأة | 15000 نقطة، 10800 عملة (+7500 عند القتل الأول)، +60 صحة قصوى حتى نهاية الجولة |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `salvo`، `ring`، `salvo`
- الطور 2 (33%–66%): `salvo`، `spiral`، `wall`، `salvo`
- الطور 3 (تحت 33%): `spiral`، `wall`، `ring`، `salvo`، `beam`

## الآلية
- تُبنى أربعة أبراج في بداية المعركة وعند كل تغيّر في الطور. ما دام برج واحد على الأقل حيًّا فالمدرّعة منيعة. صحة البرج: 5 + رقم الطور، مضروبة في قوة سفينتك.
- عند تدمير آخر برج يُفتح المفاعل وتنكشف المدرّعة لمدة 2500 ms (الضرر ×2).
- تطلق الأبراج النار كل 2300 − 250×رقم الطور ms (2050 / 1800 / 1550). البرجان 0 و3: طلقة موجّهة بسرعة 4.0. البرج 1: مروحة من 3 طلقات (30°، سرعة 3.5). البرج 2: صاروخ موجّه.
- `salvo`: مروحة من 5 طلقات (60°، سرعة 3.5). لا تُطلقها وهي منيعة.
- `ring`: حلقة من 12 طلقة (سرعة 3.3). لا تُطلقها وهي منيعة.
- `spiral`: حلزون من 18 طلقة (خطوة 24°، فاصل 65 ms، سرعة 3.5). وهي منيعة: 8 طلقات.
- `wall`: جدار طلقات بثغرة عرضها 5.
- `beam`: شعاع عمودي بعرض 90 مع تحذير.

## كيف تهزمه
- دمّر الأبراج أولًا. إطلاق النار على الهيكل والأبراج حيّة لا يسبّب ضررًا.
- ما دامت الأبراج حيّة تهاجم أقل (بلا `salvo` و`ring`، و`spiral` أقصر)، فهذا أأمن وقت للتعامل معها.
- حالما يُفتح المفاعل ركّز عليه: 2500 ms من الضرر المضاعف.

## روابط
[Bosses](Bosses) · [Mut-Escort](Mut-Escort)

---

# Дредноут

![Дредноут](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-dreadnought.png)

> Флагман флота

**Подсказка в игре:** Уничтожь четыре турели, чтобы открыть реактор

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 100 |
| Цвет | `#ff5c5c` |
| Размер | 290 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | `escort` |
| Награда | 15000 очков, 10800 монет (+7500 за первое убийство), +60 макс. HP до конца забега |

## Фазы
- Фаза 1 (выше 66% HP): `salvo`, `ring`, `salvo`
- Фаза 2 (33%–66%): `salvo`, `spiral`, `wall`, `salvo`
- Фаза 3 (ниже 33%): `spiral`, `wall`, `ring`, `salvo`, `beam`

## Механика
- Четыре турели строятся в начале боя и при каждой смене фазы. Пока жива хотя бы одна турель, Дредноут неуязвим. HP турели: 5 + номер фазы, умноженное на мощность вашего корабля.
- Когда гибнет последняя турель, реактор открывается и Дредноут уязвим 2500 ms (урон ×2).
- Турели стреляют каждые 2300 − 250×номер фазы ms (2050 / 1800 / 1550). Турели 0 и 3: прицельный выстрел, скорость 4.0. Турель 1: веер из 3 снарядов (30°, скорость 3.5). Турель 2: самонаводящаяся ракета.
- `salvo`: веер из 5 снарядов (60°, скорость 3.5). Пока он неуязвим, он её не использует.
- `ring`: кольцо из 12 снарядов (скорость 3.3). Пока он неуязвим, он его не использует.
- `spiral`: спираль из 18 снарядов (шаг 24°, интервал 65 ms, скорость 3.5). Пока он неуязвим: 8 снарядов.
- `wall`: стена снарядов с проходом шириной 5.
- `beam`: вертикальный луч шириной 90 с предупреждением.

## Как победить
- Сначала уничтожьте турели. Стрельба по корпусу при живых турелях урона не наносит.
- Пока турели живы, он атакует реже (нет `salvo` и `ring`, а `spiral` короче), так что это самое безопасное время, чтобы с ними разобраться.
- Как только реактор откроется, сосредоточьтесь на нём: 2500 ms двойного урона.

## Ссылки
[Bosses](Bosses) · [Mut-Escort](Mut-Escort)

---

# Cuirassé

![Cuirassé](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-dreadnought.png)

> Vaisseau amiral

**Indice en jeu :** Détruis les quatre tourelles pour ouvrir le réacteur

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 100 |
| Couleur | `#ff5c5c` |
| Taille | 290 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | `escort` |
| Récompense | 15000 points, 10800 pièces (+7500 au premier kill), +60 PV max jusqu’à la fin de la partie |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `salvo`, `ring`, `salvo`
- Phase 2 (33 %–66 %) : `salvo`, `spiral`, `wall`, `salvo`
- Phase 3 (en dessous de 33 %) : `spiral`, `wall`, `ring`, `salvo`, `beam`

## Mécanique
- Quatre tourelles sont construites au début du combat et à chaque changement de phase. Tant qu’au moins une tourelle est en vie, le Cuirassé est invulnérable. PV d’une tourelle : 5 + numéro de phase, multiplié par la puissance de ton vaisseau.
- Quand la dernière tourelle tombe, le réacteur s’ouvre et le Cuirassé est exposé pendant 2500 ms (dégâts ×2).
- Les tourelles tirent toutes les 2300 − 250×numéro de phase ms (2050 / 1800 / 1550). Tourelles 0 et 3 : tir visé, vitesse 4.0. Tourelle 1 : éventail de 3 tirs (30°, vitesse 3.5). Tourelle 2 : missile à tête chercheuse.
- `salvo` : éventail de 5 tirs (60°, vitesse 3.5). Il ne le lance pas tant qu’il est invulnérable.
- `ring` : anneau de 12 tirs (vitesse 3.3). Il ne le lance pas tant qu’il est invulnérable.
- `spiral` : spirale de 18 tirs (pas 24°, intervalle 65 ms, vitesse 3.5). Tant qu’il est invulnérable : 8 tirs.
- `wall` : mur de tirs avec une brèche de largeur 5.
- `beam` : rayon vertical de largeur 90 avec avertissement.

## Comment le vaincre
- Détruis d’abord les tourelles. Tirer sur la coque quand les tourelles sont en vie ne fait aucun dégât.
- Tant que les tourelles vivent, il attaque moins (pas de `salvo` ni de `ring`, et une `spiral` plus courte) : c’est le moment le plus sûr pour s’en occuper.
- Dès que le réacteur s’ouvre, concentre-toi dessus : 2500 ms de dégâts doublés.

## Liens
[Bosses](Bosses) · [Mut-Escort](Mut-Escort)

---

# Acorazado

![Acorazado](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-dreadnought.png)

> Buque insignia

**Pista en el juego:** Destruye las cuatro torretas para abrir el reactor

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 100 |
| Color | `#ff5c5c` |
| Tamaño | 290 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | `escort` |
| Recompensa | 15000 puntos, 10800 monedas (+7500 en la primera victoria), +60 HP máx. hasta el final de la partida |

## Fases
- Fase 1 (por encima del 66 % de HP): `salvo`, `ring`, `salvo`
- Fase 2 (33 %–66 %): `salvo`, `spiral`, `wall`, `salvo`
- Fase 3 (por debajo del 33 %): `spiral`, `wall`, `ring`, `salvo`, `beam`

## Mecánica
- Se construyen cuatro torretas al inicio del combate y en cada cambio de fase. Mientras quede al menos una torreta viva, el Acorazado es invulnerable. HP de una torreta: 5 + número de fase, multiplicado por la potencia de tu nave.
- Cuando cae la última torreta, el reactor se abre y el Acorazado queda expuesto 2500 ms (daño ×2).
- Las torretas disparan cada 2300 − 250×número de fase ms (2050 / 1800 / 1550). Torretas 0 y 3: disparo dirigido, velocidad 4.0. Torreta 1: abanico de 3 disparos (30°, velocidad 3.5). Torreta 2: misil teledirigido.
- `salvo`: abanico de 5 disparos (60°, velocidad 3.5). No lo lanza mientras es invulnerable.
- `ring`: anillo de 12 disparos (velocidad 3.3). No lo lanza mientras es invulnerable.
- `spiral`: espiral de 18 disparos (paso 24°, intervalo 65 ms, velocidad 3.5). Mientras es invulnerable: 8 disparos.
- `wall`: muro de disparos con un hueco de ancho 5.
- `beam`: rayo vertical de ancho 90 con aviso.

## Cómo vencerlo
- Destruye primero las torretas. Disparar al casco con las torretas vivas no hace daño.
- Mientras las torretas viven ataca menos (sin `salvo` ni `ring`, y con una `spiral` más corta), así que es el momento más seguro para ocuparse de ellas.
- En cuanto se abra el reactor, concéntrate en él: 2500 ms de daño doble.

## Enlaces
[Bosses](Bosses) · [Mut-Escort](Mut-Escort)
