# מיטוזיס

![מיטוזיס](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-mitosis.png)

> אחד שהוא רבים

**רמז במשחק:** הרוג את הנבגים — רק אז הוא נפגע

| פרט | ערך |
|---|---|
| מופיע לראשונה בשלב | 375 |
| צבע | `#8dff6a` |
| גודל | 160 px |
| מכפיל HP | ×0.65 |
| הפסקה בסיסית בין התקפות | 1500 ms |
| טריקים שהוא לא לוקח בעלייה | אין הגבלה |

## פאזות
- פאזה 1 (מעל 66% HP): `spit`, `bud`, `spit`, `ooze`, `spit`
- פאזה 2 (33%–66%): `spit`, `bud`, `ooze`, `spit`, `ring`
- פאזה 3 (מתחת ל-33%): `bud`, `spit`, `ooze`, `ring`, `spit`, `ooze`

## מכניקה
- נבג: מתחיל קרב עם נבג אחד. חיים: 3 × כוח הספינה. קופץ בין הקירות, יורה ירייה מונחית של `venom` כל 1900 ms (נזק 30, מהירות 3.4).
- כל עוד נבג אחד חי, הבוס לא מקבל נזק בכלל (מוגן).
- כשהנבג האחרון מת, הבוס חשוף ל-1600 ms (נזק ×2).
- `bud`: מוסיף נבגים עד מספר הפאזה (1 / 2 / 3). הפסקה 900 ms.
- `spit`: מניפה של 3–5 ירי `venom`, פיזור 40°, מהירות 3.5.
- `ring`: טבעת של 11 ירי `venom`, מהירות 3.2.
- `ooze`: גשם של 7–11 ירי `venom`, אחד כל 170 ms, מהירות 3.2.

## איך מנצחים
- הפילו את כל הנבגים לפני שאתם יורים על הבוס; ירי עליו בזמן שנבג חי לא עושה כלום.
- אחרי הנבג האחרון יש חלון של 1600 ms עם נזק כפול — נצלו אותו.
- `bud` מחזיר נבגים לפי הפאזה, אז בפאזה 3 צפו ל-3 נבגים בבת אחת.

## קישורים
[Bosses](Bosses)

---

# Mitosis

![Mitosis](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-mitosis.png)

> One that is many

**In-game hint:** Kill the spores — only then can it be hurt

| Item | Value |
|---|---|
| First appears at level | 375 |
| Colour | `#8dff6a` |
| Size | 160 px |
| HP factor | ×0.65 |
| Base pause between attacks | 1500 ms |
| Tricks it never borrows (when ascended) | none |

## Phases
- Phase 1 (above 66% HP): `spit`, `bud`, `spit`, `ooze`, `spit`
- Phase 2 (33%–66%): `spit`, `bud`, `ooze`, `spit`, `ring`
- Phase 3 (below 33%): `bud`, `spit`, `ooze`, `ring`, `spit`, `ooze`

## Mechanic
- Spore: the fight starts with one spore. HP: 3 × ship power. It bounces around the arena and fires an aimed `venom` shot every 1900 ms (damage 30, speed 3.4).
- While any spore is alive the boss takes no damage at all (shielded).
- When the last spore dies the boss is exposed for 1600 ms (damage ×2).
- `bud`: adds spores up to the phase number (1 / 2 / 3). Pause 900 ms.
- `spit`: fan of 3–5 `venom` shots, spread 40°, speed 3.5.
- `ring`: ring of 11 `venom` shots, speed 3.2.
- `ooze`: rain of 7–11 `venom` shots, one every 170 ms, speed 3.2.

## How to beat it
- Destroy every spore before shooting the boss; shots at the boss do nothing while a spore lives.
- After the last spore there is a 1600 ms window with double damage — use it.
- `bud` brings spores back according to the phase, so expect 3 spores at once in phase 3.

## Links
[Bosses](Bosses)

---

# ميتوسيس

![ميتوسيس](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-mitosis.png)

> واحد هو كثير

**تلميح في اللعبة:** اقتل الأبواغ — عندها فقط يتضرر

| البند | القيمة |
|---|---|
| أول ظهور عند المرحلة | 375 |
| اللون | `#8dff6a` |
| الحجم | 160 px |
| معامل الصحة | ×0.65 |
| الوقفة الأساسية بين الهجمات | 1500 ms |
| حيل لا يستعيرها (عند الصعود) | بلا قيود |

## الأطوار
- الطور 1 (فوق 66% من الصحة): `spit`, `bud`, `spit`, `ooze`, `spit`
- الطور 2 (33%–66%): `spit`, `bud`, `ooze`, `spit`, `ring`
- الطور 3 (تحت 33%): `bud`, `spit`, `ooze`, `ring`, `spit`, `ooze`

## الآلية
- البوغ: يبدأ القتال ببوغ واحد. صحته: 3 × قوة السفينة. يرتد في الساحة ويطلق طلقة `venom` موجّهة كل 1900 ms (الضرر 30، السرعة 3.4).
- ما دام أي بوغ حيًّا لا يتلقى الزعيم أي ضرر (محمي).
- عندما يموت آخر بوغ ينكشف الزعيم لمدة 1600 ms (الضرر ×2).
- `bud`: يضيف أبواغًا حتى رقم الطور (1 / 2 / 3). وقفة 900 ms.
- `spit`: مروحة من 3–5 طلقات `venom`، انتشار 40°، السرعة 3.5.
- `ring`: حلقة من 11 طلقة `venom`، السرعة 3.2.
- `ooze`: مطر من 7–11 طلقة `venom`، طلقة كل 170 ms، السرعة 3.2.

## كيف تهزمه
- دمّر كل الأبواغ قبل إطلاق النار على الزعيم؛ الطلقات عليه لا تفعل شيئًا ما دام بوغ حيًّا.
- بعد آخر بوغ تأتي نافذة 1600 ms بضرر مضاعف — استغلها.
- `bud` يعيد الأبواغ حسب الطور، لذا توقع 3 أبواغ معًا في الطور 3.

## روابط
[Bosses](Bosses)

---

# Митоз

![Митоз](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-mitosis.png)

> Один, что многие

**Подсказка в игре:** Убей споры — только тогда он уязвим

| Параметр | Значение |
|---|---|
| Первое появление (уровень) | 375 |
| Цвет | `#8dff6a` |
| Размер | 160 px |
| Множитель HP | ×0.65 |
| Базовая пауза между атаками | 1500 ms |
| Приёмы, которые он не заимствует (при возвышении) | без ограничений |

## Фазы
- Фаза 1 (выше 66% HP): `spit`, `bud`, `spit`, `ooze`, `spit`
- Фаза 2 (33%–66%): `spit`, `bud`, `ooze`, `spit`, `ring`
- Фаза 3 (ниже 33%): `bud`, `spit`, `ooze`, `ring`, `spit`, `ooze`

## Механика
- Спора: бой начинается с одной споры. HP: 3 × мощность корабля. Она отскакивает от стен и каждые 1900 ms стреляет прицельным `venom` (урон 30, скорость 3.4).
- Пока жива хоть одна спора, босс вообще не получает урона (защищён).
- Когда умирает последняя спора, босс уязвим 1600 ms (урон ×2).
- `bud`: добавляет споры до номера фазы (1 / 2 / 3). Пауза 900 ms.
- `spit`: веер из 3–5 выстрелов `venom`, разброс 40°, скорость 3.5.
- `ring`: кольцо из 11 выстрелов `venom`, скорость 3.2.
- `ooze`: дождь из 7–11 выстрелов `venom`, один каждые 170 ms, скорость 3.2.

## Как победить
- Уничтожайте все споры, прежде чем стрелять по боссу; пока спора жива, выстрелы по нему бесполезны.
- После последней споры открывается окно 1600 ms с двойным уроном — используйте его.
- `bud` возвращает споры по номеру фазы, так что в фазе 3 ждите 3 споры одновременно.

## Ссылки
[Bosses](Bosses)

---

# Mitose

![Mitose](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-mitosis.png)

> Un qui est plusieurs

**Indice en jeu :** Tue les spores — alors seulement il est vulnérable

| Élément | Valeur |
|---|---|
| Premier combat (niveau) | 375 |
| Couleur | `#8dff6a` |
| Taille | 160 px |
| Multiplicateur de PV | ×0.65 |
| Pause de base entre attaques | 1500 ms |
| Techniques qu’il n’emprunte jamais (si élevé) | aucune restriction |

## Phases
- Phase 1 (au-dessus de 66 % de PV) : `spit`, `bud`, `spit`, `ooze`, `spit`
- Phase 2 (33 %–66 %) : `spit`, `bud`, `ooze`, `spit`, `ring`
- Phase 3 (en dessous de 33 %) : `bud`, `spit`, `ooze`, `ring`, `spit`, `ooze`

## Mécanique
- Spore : le combat commence avec une spore. PV : 3 × puissance du vaisseau. Elle rebondit dans l’arène et tire un `venom` visé toutes les 1900 ms (dégâts 30, vitesse 3.4).
- Tant qu’une spore est en vie, le boss ne subit aucun dégât (protégé).
- Quand la dernière spore meurt, le boss est exposé 1600 ms (dégâts ×2).
- `bud` : ajoute des spores jusqu’au numéro de la phase (1 / 2 / 3). Pause 900 ms.
- `spit` : éventail de 3–5 tirs `venom`, dispersion 40°, vitesse 3.5.
- `ring` : anneau de 11 tirs `venom`, vitesse 3.2.
- `ooze` : pluie de 7–11 tirs `venom`, un toutes les 170 ms, vitesse 3.2.

## Comment le vaincre
- Détruis toutes les spores avant de tirer sur le boss ; tant qu’une spore vit, tes tirs sur lui ne servent à rien.
- Après la dernière spore, une fenêtre de 1600 ms à dégâts doublés s’ouvre — profites-en.
- `bud` ramène des spores selon la phase : attends-toi à 3 spores à la fois en phase 3.

## Liens
[Bosses](Bosses)

---

# Mitosis

![Mitosis](https://raw.githubusercontent.com/wiki/giamat13/space-game/images/boss-mitosis.png)

> Uno que es muchos

**Pista en el juego:** Mata las esporas: solo entonces recibe daño

| Elemento | Valor |
|---|---|
| Primer combate (nivel) | 375 |
| Color | `#8dff6a` |
| Tamaño | 160 px |
| Factor de HP | ×0.65 |
| Pausa base entre ataques | 1500 ms |
| Trucos que nunca toma prestados (si asciende) | sin restricción |

## Fases
- Fase 1 (por encima del 66 % de HP): `spit`, `bud`, `spit`, `ooze`, `spit`
- Fase 2 (33 %–66 %): `spit`, `bud`, `ooze`, `spit`, `ring`
- Fase 3 (por debajo del 33 %): `bud`, `spit`, `ooze`, `ring`, `spit`, `ooze`

## Mecánica
- Espora: el combate empieza con una espora. HP: 3 × poder de la nave. Rebota por la arena y dispara un `venom` dirigido cada 1900 ms (daño 30, velocidad 3.4).
- Mientras haya una espora viva, el jefe no recibe ningún daño (protegido).
- Cuando muere la última espora, el jefe queda expuesto 1600 ms (daño ×2).
- `bud`: añade esporas hasta el número de la fase (1 / 2 / 3). Pausa 900 ms.
- `spit`: abanico de 3–5 disparos `venom`, dispersión 40°, velocidad 3.5.
- `ring`: anillo de 11 disparos `venom`, velocidad 3.2.
- `ooze`: lluvia de 7–11 disparos `venom`, uno cada 170 ms, velocidad 3.2.

## Cómo vencerlo
- Destruye todas las esporas antes de disparar al jefe; mientras viva una espora, tus disparos contra él no sirven.
- Tras la última espora se abre una ventana de 1600 ms con daño doble: aprovéchala.
- `bud` devuelve esporas según la fase, así que en la fase 3 espera 3 esporas a la vez.

## Enlaces
[Bosses](Bosses)
