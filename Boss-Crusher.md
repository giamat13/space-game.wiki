# המועך

![המועך](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-crusher.png)

> אין לאן לברוח

**רמז במשחק:** הקירות נסגרים — היכנס למסדרון המסומן

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 550 |
| צבע | `#ff6b4a` |
| גודל | 170 px |
| מכפיל HP | ×1 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | אין הגבלה |

## פאזות
- פאזה 1 (מעל 66% HP): `fan`, `crush`, `fan`
- פאזה 2 (33%–66%): `slam`, `crush`, `fan`, `ring`
- פאזה 3 (מתחת ל-33%): `crush`, `slam`, `ring`, `crush`, `fan`

## מכניקה
- `fan`: מניפה של 3 ירי (עד 5) בפיזור 44°, במהירות 3.6, מכוונת אל הספינה.
- `ring`: טבעת של 9 ירי (עד 12), במהירות 3.3.
- `slam`: סימון על הרצפה בעמודת הספינה ו-900 ms אזהרה, ואז הבוס צולל, פוגע 430 ms אחר כך (נזק 90 אם הספינה מתחתיו) וחוזר למעלה. אחרי הנחיתה הוא חשוף ל-1000 ms.
- `crush`: שני קירות נסגרים על מסדרון מסומן ב-2600 ms, מחזיקים 3600 ms ונפתחים ב-700 ms. הספינה לא יכולה לצאת מהמסדרון. רוחב המסדרון 160 פחות 10 לכל פאזה: 150 / 140 / 130 px.
- בזמן שהמסדרון סגור הבוס עומד מעליו ומפיל ברקים: כל 930 / 810 / 690 ms (לפי הפאזה), במיקום אקראי עד ±52 px ממרכז המסדרון, רדיוס 24 px, אזהרה 800 ms, נזק 60.

## איך מנצחים
- ב-`crush` היכנסו למסדרון המסומן לפני שהקירות נסגרים, והישארו בתנועה בתוכו בין הברקים: כל ברק מסומן 800 ms מראש.
- ב-`slam` צאו מהעמודה המסומנת בתוך 900 ms, ואז ירו על הבוס: הוא חשוף 1000 ms וסופג כפול נזק.

## קישורים
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Echo](Boss-Echo) · [Boss-Shardkeeper](Boss-Shardkeeper)

---

# Crusher

![Crusher](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-crusher.png)

> Nowhere left to run

**In-game hint:** The walls close — get into the marked corridor

| Item | Value |
|---|---|
| First appears at level | 550 |
| Colour | `#ff6b4a` |
| Size | 170 px |
| HP factor | ×1 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | none |

## Phases
- Phase 1 (above 66% HP): `fan`, `crush`, `fan`
- Phase 2 (33%–66%): `slam`, `crush`, `fan`, `ring`
- Phase 3 (below 33%): `crush`, `slam`, `ring`, `crush`, `fan`

## Mechanic
- `fan`: a fan of 3 shots (up to 5), spread 44°, speed 3.6, aimed at the ship.
- `ring`: a ring of 9 shots (up to 12), speed 3.3.
- `slam`: a floor mark appears on the ship's column with a 900 ms warning, then the boss dives and lands 430 ms later (damage 90 if the ship is under it) and climbs back. After landing it is exposed for 1000 ms.
- `crush`: two walls close on a marked corridor over 2600 ms, hold for 3600 ms and open over 700 ms. The ship cannot leave the corridor. Corridor width is 160 minus 10 per phase: 150 / 140 / 130 px.
- While the corridor is closed the boss stands above it and drops lightning: every 930 / 810 / 690 ms (by phase), at a random spot up to ±52 px from the corridor centre, radius 24 px, 800 ms warning, damage 60.

## How to beat it
- In `crush`, get into the marked corridor before the walls close and keep moving inside it between strikes: every strike is marked 800 ms ahead.
- In `slam`, leave the marked column within 900 ms, then shoot the boss: it is exposed for 1000 ms and takes double damage.

## Links
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Echo](Boss-Echo) · [Boss-Shardkeeper](Boss-Shardkeeper)

---

# الساحق

![الساحق](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-crusher.png)

> لا مفرّ

**تلميح في اللعبة:** الجدران تنغلق — ادخل الممر المحدد

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 550 |
| اللون | `#ff6b4a` |
| الحجم | 170 px |
| معامل الصحة | ×1 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | بلا قيود |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `fan`, `crush`, `fan`
- الطور 2 (33%–66%): `slam`, `crush`, `fan`, `ring`
- الطور 3 (تحت 33%): `crush`, `slam`, `ring`, `crush`, `fan`

## الآلية
- `fan`: مروحة من 3 طلقات (حتى 5) بانتشار 44° وسرعة 3.6 باتجاه السفينة.
- `ring`: حلقة من 9 طلقات (حتى 12) بسرعة 3.3.
- `slam`: علامة على الأرض في عمود السفينة مع تحذير 900 ms، ثم ينقضّ الزعيم ويصطدم بعد 430 ms (ضرر 90 إن كانت السفينة تحته) ثم يصعد. بعد الهبوط يكون مكشوفًا لمدة 1000 ms.
- `crush`: جداران ينغلقان على ممر محدد خلال 2600 ms، ويثبتان 3600 ms ثم ينفتحان خلال 700 ms. لا تستطيع السفينة مغادرة الممر. عرض الممر 160 ناقص 10 لكل طور: 150 / 140 / 130 px.
- أثناء إغلاق الممر يقف الزعيم فوقه ويُسقط صواعق: كل 930 / 810 / 690 ms (بحسب الطور)، في موضع عشوائي حتى ±52 px من مركز الممر، نصف القطر 24 px، تحذير 800 ms، ضرر 60.

## كيف تهزمه
- في `crush` ادخل الممر المحدد قبل انغلاق الجدران وواصل الحركة داخله بين الضربات: كل ضربة معلَّمة قبل 800 ms.
- في `slam` اترك العمود المحدد خلال 900 ms ثم أطلق على الزعيم: يكون مكشوفًا 1000 ms ويتلقى ضررًا مضاعفًا.

## روابط
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Echo](Boss-Echo) · [Boss-Shardkeeper](Boss-Shardkeeper)

---

# Дробитель

![Дробитель](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-crusher.png)

> Бежать некуда

**Подсказка в игре:** Стены сходятся — войди в отмеченный коридор

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 550 |
| Цвет | `#ff6b4a` |
| Размер | 170 px |
| Множитель HP | ×1 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | без ограничений |

## Фазы
- Фаза 1 (выше 66% HP): `fan`, `crush`, `fan`
- Фаза 2 (33%–66%): `slam`, `crush`, `fan`, `ring`
- Фаза 3 (ниже 33%): `crush`, `slam`, `ring`, `crush`, `fan`

## Механика
- `fan`: веер из 3 выстрелов (до 5), разброс 44°, скорость 3.6, целится в корабль.
- `ring`: кольцо из 9 выстрелов (до 12), скорость 3.3.
- `slam`: на полу появляется метка в колонке корабля с предупреждением 900 ms, затем босс пикирует и приземляется через 430 ms (урон 90, если корабль под ним) и поднимается обратно. После приземления он уязвим 1000 ms.
- `crush`: две стены смыкаются вокруг отмеченного коридора за 2600 ms, держатся 3600 ms и раскрываются за 700 ms. Корабль не может выйти из коридора. Ширина коридора 160 минус 10 на каждую фазу: 150 / 140 / 130 px.
- Пока коридор закрыт, босс стоит над ним и роняет молнии: каждые 930 / 810 / 690 ms (по фазе), в случайной точке до ±52 px от центра коридора, радиус 24 px, предупреждение 800 ms, урон 60.

## Как победить
- В `crush` войдите в отмеченный коридор до того, как стены сомкнутся, и двигайтесь внутри него между ударами: каждый удар отмечается за 800 ms.
- В `slam` покиньте отмеченную колонку за 900 ms, затем стреляйте по боссу: он уязвим 1000 ms и получает двойной урон.

## Ссылки
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Echo](Boss-Echo) · [Boss-Shardkeeper](Boss-Shardkeeper)

---

# Broyeur

![Broyeur](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-crusher.png)

> Nulle part où fuir

**Indice en jeu :** Les murs se referment — entre dans le couloir marqué

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 550 |
| Couleur | `#ff6b4a` |
| Taille | 170 px |
| Multiplicateur de PV | ×1 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune restriction |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `fan`, `crush`, `fan`
- Phase 2 (33 %–66 %) : `slam`, `crush`, `fan`, `ring`
- Phase 3 (en dessous de 33 %) : `crush`, `slam`, `ring`, `crush`, `fan`

## Mécanique
- `fan` : un éventail de 3 tirs (jusqu’à 5), dispersion 44°, vitesse 3.6, visé sur le vaisseau.
- `ring` : un anneau de 9 tirs (jusqu’à 12), vitesse 3.3.
- `slam` : une marque au sol apparaît dans la colonne du vaisseau avec un avertissement de 900 ms, puis le boss plonge et s’écrase 430 ms plus tard (dégâts 90 si le vaisseau est dessous) avant de remonter. Après l’impact, il est exposé pendant 1000 ms.
- `crush` : deux murs se referment sur un couloir marqué en 2600 ms, tiennent 3600 ms et s’ouvrent en 700 ms. Le vaisseau ne peut pas quitter le couloir. Largeur du couloir : 160 moins 10 par phase, soit 150 / 140 / 130 px.
- Tant que le couloir est fermé, le boss reste au-dessus et lâche des éclairs : toutes les 930 / 810 / 690 ms (selon la phase), à un endroit aléatoire jusqu’à ±52 px du centre du couloir, rayon 24 px, avertissement 800 ms, dégâts 60.

## Comment le vaincre
- Pendant `crush`, entre dans le couloir marqué avant la fermeture des murs et reste en mouvement à l’intérieur entre les éclairs : chacun est annoncé 800 ms à l’avance.
- Pendant `slam`, quitte la colonne marquée dans les 900 ms, puis tire sur le boss : il est exposé 1000 ms et subit le double de dégâts.

## Liens
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Echo](Boss-Echo) · [Boss-Shardkeeper](Boss-Shardkeeper)

---

# Triturador

![Triturador](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-crusher.png)

> Sin escapatoria

**Pista en el juego:** Los muros se cierran: entra al pasillo marcado

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 550 |
| Color | `#ff6b4a` |
| Tamaño | 170 px |
| Factor de HP | ×1 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | sin restricción |

## Fases
- Fase 1 (por encima del 66 % de HP): `fan`, `crush`, `fan`
- Fase 2 (33 %–66 %): `slam`, `crush`, `fan`, `ring`
- Fase 3 (por debajo del 33 %): `crush`, `slam`, `ring`, `crush`, `fan`

## Mecánica
- `fan`: un abanico de 3 disparos (hasta 5), apertura de 44°, velocidad 3.6, apuntado a la nave.
- `ring`: un anillo de 9 disparos (hasta 12), velocidad 3.3.
- `slam`: aparece una marca en el suelo en la columna de la nave con 900 ms de aviso; luego el jefe se lanza en picado y aterriza 430 ms después (daño 90 si la nave está debajo) y vuelve a subir. Tras aterrizar queda expuesto 1000 ms.
- `crush`: dos muros se cierran sobre un pasillo marcado en 2600 ms, aguantan 3600 ms y se abren en 700 ms. La nave no puede salir del pasillo. El ancho del pasillo es 160 menos 10 por fase: 150 / 140 / 130 px.
- Mientras el pasillo está cerrado, el jefe se queda encima y suelta rayos: cada 930 / 810 / 690 ms (según la fase), en un punto aleatorio hasta ±52 px del centro del pasillo, radio 24 px, aviso de 800 ms, daño 60.

## Cómo vencerlo
- En `crush`, entra al pasillo marcado antes de que se cierren los muros y sigue moviéndote dentro entre rayos: cada uno se avisa 800 ms antes.
- En `slam`, sal de la columna marcada en 900 ms y luego dispara al jefe: queda expuesto 1000 ms y recibe el doble de daño.

## Enlaces
[Bosses](Bosses) · [Boss-Nightshade](Boss-Nightshade) · [Boss-Echo](Boss-Echo) · [Boss-Shardkeeper](Boss-Shardkeeper)
