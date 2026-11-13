# שריון הצב

![שריון הצב](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-bastion.png)

> דלת בלי מפתח

**רמז במשחק:** ירה לתוך הלוע בזמן הטעינה כדי לבטל את הירייה

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 400 |
| צבע | `#59d6b0` |
| גודל | 170 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | אין הגבלה |

## פאזות
- פאזה 1 (מעל 66% HP): `spikes`, `charge`, `spikes`
- פאזה 2 (33%–66%): `spikes`, `charge`, `roll`, `charge`
- פאזה 3 (מתחת ל-33%): `charge`, `roll`, `spikes`, `charge`, `ring`

## מכניקה
- כשהקונכייה סגורה היא חסינה לגמרי (×0). כשהלוע פתוח הנזק ×1.6.
- `spikes`: מניפה של 4 קליעים (+2 לפי קושי הבוס, +1 לכל דרגה נוספת), פיזור 60°, מהירות 3.5.
- `ring`: טבעת של 12 קליעים, מהירות 3.2.
- `roll`: צלילה למקום שבו עומדת הספינה, סימון אזהרה של 900 ms, נזק 90 למי שמתחת.
- `charge`: הקונכייה נפתחת והבוס קופא במקומו. זמן האזהרה הוא 3000 − 200 × מספר הפאזה ms (2800 / 2600 / 2400). אחריו נורית קרן ברוחב 170 px, נמשכת 620 ms, נזק 280. הקרן עוקבת אחרי הספינה עד 320 ms האחרונות של האזהרה.
- אם הבוס ספג בזמן הטעינה נזק של 7% מה-HP המרבי שלו או יותר, הירייה מתבטלת, והוא חשוף (נזק ×2 נוסף) ולא תוקף למשך 2600 ms, ואז הקונכייה נסגרת. אם לא, הקונכייה נסגרת 640 ms אחרי תום האזהרה.

## איך מנצחים
- אל תבזבז תחמושת על קונכייה סגורה, היא חסינה. שמור אותה לטעינה.
- בזמן `charge` רכז אש בלוע עד שהירייה מתבטלת, ואז המשך לירות בחלון החשיפה.
- ב-`roll` צא מהעמודה המסומנת. ב-`charge` שבלי ביטול, זוז הצידה לפני שהקרן יורה.

## קישורים
[Bosses](Bosses) · [Boss-Leech](Boss-Leech)

---

# Iron Shell

![Iron Shell](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-bastion.png)

> A door with no key

**In-game hint:** Fire into the maw while it charges to cancel the shot

| Item | Value |
|---|---|
| First appears at level | 400 |
| Colour | `#59d6b0` |
| Size | 170 px |
| HP factor | ×1 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | none |

## Phases
- Phase 1 (above 66% HP): `spikes`, `charge`, `spikes`
- Phase 2 (33%–66%): `spikes`, `charge`, `roll`, `charge`
- Phase 3 (below 33%): `charge`, `roll`, `spikes`, `charge`, `ring`

## Mechanic
- While the shell is closed it is fully immune (×0). While the maw is open, damage is ×1.6.
- `spikes`: a fan of 4 shots (+2 scaled by boss difficulty, +1 per extra tier), spread 60°, speed 3.5.
- `ring`: a ring of 12 shots, speed 3.2.
- `roll`: a dive onto the ship's column, 900 ms warning mark, 90 damage if you are underneath.
- `charge`: the shell opens and the boss freezes. The warning lasts 3000 − 200 × phase number ms (2800 / 2600 / 2400). Then a beam 170 px wide fires for 620 ms, 280 damage. The beam follows the ship until the last 320 ms of the warning.
- If the boss takes 7% or more of its max HP in damage during the charge, the shot is cancelled, it is exposed (extra ×2 damage) and stops attacking for 2600 ms, then the shell closes. Otherwise the shell closes 640 ms after the warning ends.

## How to beat it
- Do not waste ammo on a closed shell, it is immune. Save it for the charge.
- During `charge`, focus fire into the maw until the shot is cancelled, then keep shooting through the exposed window.
- Leave the marked column on `roll`. On a `charge` that was not cancelled, step aside before the beam fires.

## Links
[Bosses](Bosses) · [Boss-Leech](Boss-Leech)

---

# الصدفة الحديدية

![الصدفة الحديدية](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-bastion.png)

> باب بلا مفتاح

**تلميح في اللعبة:** أطلق داخل الفم أثناء الشحن لإلغاء الطلقة

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 400 |
| اللون | `#59d6b0` |
| الحجم | 170 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | بلا قيود |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `spikes`, `charge`, `spikes`
- الطور 2 (33%–66%): `spikes`, `charge`, `roll`, `charge`
- الطور 3 (تحت 33%): `charge`, `roll`, `spikes`, `charge`, `ring`

## الآلية
- عندما تكون الصدفة مغلقة يكون محصّنًا تمامًا (×0). وعندما يكون الفم مفتوحًا يصبح الضرر ×1.6.
- `spikes`: مروحة من 4 طلقات (+2 بحسب صعوبة الزعيم، و+1 لكل مستوى إضافي)، انتشار 60°، سرعة 3.5.
- `ring`: حلقة من 12 طلقة، سرعة 3.2.
- `roll`: انقضاض على عمود السفينة، علامة تحذير 900 ms، ضرر 90 لمن يقف تحته.
- `charge`: تُفتح الصدفة ويتجمّد الزعيم. مدة التحذير 3000 − 200 × رقم الطور ms (2800 / 2600 / 2400). بعدها تنطلق حزمة بعرض 170 px لمدة 620 ms، ضرر 280. تتبع الحزمة السفينة حتى آخر 320 ms من التحذير.
- إذا تلقّى الزعيم أثناء الشحن ضررًا يساوي 7% أو أكثر من صحته القصوى تُلغى الطلقة، ويصبح مكشوفًا (ضرر ×2 إضافي) ويتوقف عن الهجوم لمدة 2600 ms، ثم تُغلق الصدفة. وإلا تُغلق الصدفة بعد انتهاء التحذير بـ 640 ms.

## كيف تهزمه
- لا تهدر الذخيرة على صدفة مغلقة، فهو محصّن. احفظها للشحن.
- أثناء `charge` ركّز النار داخل الفم حتى تُلغى الطلقة، ثم واصل الإطلاق خلال نافذة الانكشاف.
- في `roll` اخرج من العمود المعلَّم. وفي `charge` التي لم تُلغَ، ابتعد جانبًا قبل أن تنطلق الحزمة.

## روابط
[Bosses](Bosses) · [Boss-Leech](Boss-Leech)

---

# Железный Панцирь

![Железный Панцирь](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-bastion.png)

> Дверь без ключа

**Подсказка в игре:** Стреляй в пасть при зарядке, чтобы сорвать выстрел

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 400 |
| Цвет | `#59d6b0` |
| Размер | 170 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | без ограничений |

## Фазы
- Фаза 1 (выше 66% HP): `spikes`, `charge`, `spikes`
- Фаза 2 (33%–66%): `spikes`, `charge`, `roll`, `charge`
- Фаза 3 (ниже 33%): `charge`, `roll`, `spikes`, `charge`, `ring`

## Механика
- Пока панцирь закрыт, босс полностью неуязвим (×0). Когда пасть открыта, урон ×1.6.
- `spikes`: веер из 4 выстрелов (+2 по сложности босса, +1 за каждый дополнительный ранг), разброс 60°, скорость 3.5.
- `ring`: кольцо из 12 выстрелов, скорость 3.2.
- `roll`: пикирование на колонку корабля, метка-предупреждение 900 ms, урон 90, если стоишь под ним.
- `charge`: панцирь открывается, босс замирает. Предупреждение длится 3000 − 200 × номер фазы ms (2800 / 2600 / 2400). Затем бьёт луч шириной 170 px в течение 620 ms, урон 280. Луч следует за кораблём до последних 320 ms предупреждения.
- Если за время зарядки босс получил урон от 7% своего максимума HP, выстрел срывается, босс становится уязвимым (дополнительно урон ×2) и не атакует 2600 ms, затем панцирь закрывается. Иначе панцирь закрывается через 640 ms после конца предупреждения.

## Как победить
- Не трать боезапас на закрытый панцирь, он неуязвим. Береги его для зарядки.
- Во время `charge` концентрируй огонь в пасть, пока выстрел не сорван, затем продолжай стрелять в окне уязвимости.
- На `roll` уходи с отмеченной колонки. Если `charge` не сорван, отойди в сторону до выстрела луча.

## Ссылки
[Bosses](Bosses) · [Boss-Leech](Boss-Leech)

---

# Carapace de Fer

![Carapace de Fer](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-bastion.png)

> Une porte sans clé

**Indice en jeu :** Tire dans la gueule pendant la charge pour annuler le tir

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 400 |
| Couleur | `#59d6b0` |
| Taille | 170 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune restriction |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `spikes`, `charge`, `spikes`
- Phase 2 (33 %–66 %) : `spikes`, `charge`, `roll`, `charge`
- Phase 3 (en dessous de 33 %) : `charge`, `roll`, `spikes`, `charge`, `ring`

## Mécanique
- Tant que la carapace est fermée, il est totalement immunisé (×0). Quand la gueule est ouverte, les dégâts sont ×1.6.
- `spikes` : un éventail de 4 tirs (+2 selon la difficulté du boss, +1 par rang supplémentaire), ouverture 60°, vitesse 3.5.
- `ring` : un anneau de 12 tirs, vitesse 3.2.
- `roll` : un plongeon sur la colonne du vaisseau, marque d’alerte de 900 ms, 90 dégâts si tu es dessous.
- `charge` : la carapace s’ouvre et le boss se fige. L’alerte dure 3000 − 200 × numéro de phase ms (2800 / 2600 / 2400). Ensuite un rayon de 170 px de large tire pendant 620 ms, 280 dégâts. Le rayon suit le vaisseau jusqu’aux 320 dernières ms de l’alerte.
- Si le boss subit pendant la charge des dégâts égaux ou supérieurs à 7 % de ses PV max, le tir est annulé, il est exposé (dégâts ×2 en plus) et n’attaque plus pendant 2600 ms, puis la carapace se ferme. Sinon elle se ferme 640 ms après la fin de l’alerte.

## Comment le vaincre
- Ne gaspille pas de munitions sur une carapace fermée, il est immunisé. Garde-les pour la charge.
- Pendant `charge`, concentre le feu dans la gueule jusqu’à l’annulation du tir, puis continue de tirer pendant la fenêtre d’exposition.
- Sur `roll`, quitte la colonne marquée. Sur une `charge` non annulée, écarte-toi avant que le rayon parte.

## Liens
[Bosses](Bosses) · [Boss-Leech](Boss-Leech)

---

# Caparazón de Hierro

![Caparazón de Hierro](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-bastion.png)

> Una puerta sin llave

**Pista en el juego:** Dispara a las fauces mientras carga para cancelar el tiro

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 400 |
| Color | `#59d6b0` |
| Tamaño | 170 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | sin restricción |

## Fases
- Fase 1 (por encima del 66 % de HP): `spikes`, `charge`, `spikes`
- Fase 2 (33 %–66 %): `spikes`, `charge`, `roll`, `charge`
- Fase 3 (por debajo del 33 %): `charge`, `roll`, `spikes`, `charge`, `ring`

## Mecánica
- Con el caparazón cerrado es totalmente inmune (×0). Con las fauces abiertas, el daño es ×1.6.
- `spikes`: un abanico de 4 disparos (+2 según la dificultad del jefe, +1 por cada rango extra), apertura 60°, velocidad 3.5.
- `ring`: un anillo de 12 disparos, velocidad 3.2.
- `roll`: una embestida sobre la columna de la nave, marca de aviso de 900 ms, 90 de daño si estás debajo.
- `charge`: el caparazón se abre y el jefe se congela. El aviso dura 3000 − 200 × número de fase ms (2800 / 2600 / 2400). Después dispara un rayo de 170 px de ancho durante 620 ms, 280 de daño. El rayo sigue a la nave hasta los últimos 320 ms del aviso.
- Si durante la carga el jefe recibe un daño igual o superior al 7 % de su HP máximo, el disparo se cancela, queda expuesto (daño ×2 adicional) y no ataca durante 2600 ms; luego el caparazón se cierra. Si no, se cierra 640 ms después de acabar el aviso.

## Cómo vencerlo
- No gastes munición en un caparazón cerrado, es inmune. Guárdala para la carga.
- Durante `charge`, concentra el fuego en las fauces hasta cancelar el disparo y sigue disparando durante la ventana de exposición.
- En `roll`, sal de la columna marcada. En un `charge` no cancelado, apártate antes de que dispare el rayo.

## Enlaces
[Bosses](Bosses) · [Boss-Leech](Boss-Leech)
