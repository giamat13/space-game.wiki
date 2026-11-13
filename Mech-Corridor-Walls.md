# קירות המסדרון

> שני קירות צד נסגרים על מסדרון מסומן על הרצפה, מחזיקים, ונפתחים שוב.

| פרט | ערך |
|---|---|
| כרטיס התקפה | `crush` |
| זמן הסגירה | 2600 ms |
| זמן החזקה | 3600 ms (ברירת מחדל) |
| זמן הפתיחה | 700 ms |
| רוחב המסדרון | 130–150 px |
| בוסים | המועך, קיסר הריק |

## איך זה עובד
- הכרטיס `crush` מצייר פס סימון על הרצפה (גובה 24 px) במקום אקראי, ושני קירות מתחילים להיכנס מהצדדים.
- במשך זמן הסגירה הקירות מצמצמים את תחום התנועה של הספינה. בסוף הסגירה אפשר להיות רק בתוך המסדרון.
- אחרי ההחזקה הקירות נפתחים תוך 700 ms והמגבלה מוסרת. מעבר פאזה מסיר את הקירות מיד ומשחרר את הספינה.
- ההמועך עובר אל מרכז המסדרון בזמן ההחזקה ויורה לתוכו עמודי ברק (`zap`) עם אזהרה. קיסר הריק משתמש באותם קירות בלי הירי הזה.

## מספרים
- מרכז המסדרון אקראי בין 110 ל-390 px (מתוך רוחב זירה 500), ומוגבל כך שהמסדרון נשאר בתוך הזירה.
- רוחב המסדרון בהמועך: 160 − 10 × פאזה, כלומר 150 / 140 / 130 px. בקיסר הריק: 150 px והחזקה של 3000 ms.
- כשהקירות סגורים לגמרי, ה-x של הספינה (הקצה השמאלי) יכול להיות בין L − 8 ל-R − 42, כאשר L ו-R הם קצות המסדרון.
- הכרטיס תופס 2600 + החזקה + 700 ms: בהמועך 6900 ms, בקיסר הריק 6300 ms.
- ירי ההמועך: מתחיל כשהקירות סגורים, נפסק 500 ms לפני הפתיחה, ובין עמודים 1050 − 120 × פאזה ms (930 / 810 / 690). כל עמוד: מיקום מרכזי = מרכז המסדרון ± 52 px, רדיוס 24 px, אזהרה 800 ms, נזק 60.

## איך מתמודדים
- היכנס למסדרון המסומן לפני שהקירות נסגרים (2600 ms).
- נגד ההמועך: הסתכל על עמודי האזהרה, ובמשך 800 ms זוז לצד. פגיעה קורית אם הספינה בטווח של 32 px ממרכז העמוד.
- אחרי 700 ms של פתיחה אפשר לזוז חופשי שוב.

## קישורים
[Bosses](Bosses) · [Boss-Crusher](Boss-Crusher) · [Boss-Emperor](Boss-Emperor)

---

# Corridor Walls

> Two side walls close in on a corridor marked on the floor, hold, then open again.

| Item | Value |
|---|---|
| Attack card | `crush` |
| Closing time | 2600 ms |
| Hold time | 3600 ms (default) |
| Opening time | 700 ms |
| Corridor width | 130–150 px |
| Bosses | Crusher, Void Emperor |

## How it works
- The `crush` card draws a marker strip on the floor (24 px high) at a random spot, and two walls start sliding in from the sides.
- During the closing time the walls narrow the ship's movement range. When they are fully closed you can only be inside the corridor.
- After the hold the walls open within 700 ms and the limit is removed. A phase change removes the walls at once and frees the ship.
- The Crusher moves to the middle of the corridor during the hold and fires warned lightning columns (`zap`) into it. The Void Emperor uses the same walls without this fire.

## Numbers
- The corridor centre is random between 110 and 390 px (arena width 500), clamped so the corridor stays inside the arena.
- Corridor width for the Crusher: 160 − 10 × phase, that is 150 / 140 / 130 px. For the Void Emperor: 150 px with a hold of 3000 ms.
- With the walls fully closed, the ship's x (left edge) can be between L − 8 and R − 42, where L and R are the corridor edges.
- The card lasts 2600 + hold + 700 ms: 6900 ms for the Crusher, 6300 ms for the Void Emperor.
- Crusher fire: starts once the walls are closed, stops 500 ms before they open, with 1050 − 120 × phase ms between columns (930 / 810 / 690). Each column: centre = corridor centre ± 52 px, radius 24 px, warning 800 ms, damage 60.

## How to deal with it
- Get into the marked corridor before the walls close (2600 ms).
- Against the Crusher: watch the warning columns and step aside during the 800 ms. You are hit if the ship is within 32 px of the column centre.
- After the 700 ms opening you can move freely again.

## Links
[Bosses](Bosses) · [Boss-Crusher](Boss-Crusher) · [Boss-Emperor](Boss-Emperor)

---

# جدران الممر

> جداران جانبيان ينغلقان على ممر محدد على الأرض، ويثبتان، ثم ينفتحان من جديد.

| البند | القيمة |
|---|---|
| بطاقة الهجوم | `crush` |
| زمن الإغلاق | 2600 ms |
| زمن الثبات | 3600 ms (افتراضي) |
| زمن الفتح | 700 ms |
| عرض الممر | 130–150 px |
| الزعماء | الساحق، إمبراطور الفراغ |

## كيف تعمل
- ترسم البطاقة `crush` شريط علامة على الأرض (ارتفاعه 24 px) في موضع عشوائي، ويبدأ جداران بالدخول من الجانبين.
- خلال زمن الإغلاق يضيّق الجداران مجال حركة السفينة. وعند الإغلاق الكامل لا يمكنك البقاء إلا داخل الممر.
- بعد الثبات ينفتح الجداران خلال 700 ms وتُزال القيود. تغيّر الطور يزيل الجدارين فورًا ويحرّر السفينة.
- ينتقل الساحق إلى منتصف الممر أثناء الثبات ويطلق نحوه أعمدة برق (`zap`) مع تحذير. أما إمبراطور الفراغ فيستخدم الجدارين نفسيهما دون هذا الإطلاق.

## الأرقام
- مركز الممر عشوائي بين 110 و390 px (عرض الساحة 500)، ومقيّد ليبقى الممر داخل الساحة.
- عرض الممر عند الساحق: 160 − 10 × الطور، أي 150 / 140 / 130 px. وعند إمبراطور الفراغ: 150 px مع ثبات 3000 ms.
- عند الإغلاق الكامل يمكن أن يكون x السفينة (الحافة اليسرى) بين L − 8 وR − 42، حيث L وR حافتا الممر.
- تستغرق البطاقة 2600 + الثبات + 700 ms: 6900 ms عند الساحق و6300 ms عند إمبراطور الفراغ.
- إطلاق الساحق: يبدأ بعد الإغلاق، ويتوقف قبل الفتح بـ 500 ms، والفاصل بين الأعمدة 1050 − 120 × الطور ms (930 / 810 / 690). كل عمود: المركز = مركز الممر ± 52 px، نصف القطر 24 px، التحذير 800 ms، الضرر 60.

## كيف تتعامل معها
- ادخل الممر المحدد قبل أن ينغلق الجداران (2600 ms).
- ضد الساحق: راقب أعمدة التحذير وتحرك جانبًا خلال 800 ms. تُصاب إذا كانت السفينة ضمن 32 px من مركز العمود.
- بعد 700 ms من الفتح يمكنك التحرك بحرية من جديد.

## روابط
[Bosses](Bosses) · [Boss-Crusher](Boss-Crusher) · [Boss-Emperor](Boss-Emperor)

---

# Стены коридора

> Две боковые стены смыкаются на коридоре, отмеченном на полу, держатся и снова раскрываются.

| Параметр | Значение |
|---|---|
| Карта атаки | `crush` |
| Время закрытия | 2600 ms |
| Время удержания | 3600 ms (по умолчанию) |
| Время открытия | 700 ms |
| Ширина коридора | 130–150 px |
| Боссы | Дробитель, Император Пустоты |

## Как работает
- Карта `crush` рисует на полу полосу-метку (высота 24 px) в случайном месте, и две стены начинают двигаться с боков.
- Пока стены закрываются, они сужают зону движения корабля. Когда они закрыты полностью, находиться можно только в коридоре.
- После удержания стены раскрываются за 700 ms, и ограничение снимается. Смена фазы сразу убирает стены и освобождает корабль.
- Дробитель во время удержания переходит в середину коридора и стреляет в него столбами молний (`zap`) с предупреждением. Император Пустоты использует те же стены без этой стрельбы.

## Числа
- Центр коридора случаен от 110 до 390 px (ширина арены 500) и ограничен так, чтобы коридор оставался внутри арены.
- Ширина коридора у Дробитель: 160 − 10 × фаза, то есть 150 / 140 / 130 px. У Император Пустоты: 150 px и удержание 3000 ms.
- При полностью сомкнутых стенах x корабля (левый край) может быть от L − 8 до R − 42, где L и R края коридора.
- Карта длится 2600 + удержание + 700 ms: 6900 ms у Дробитель, 6300 ms у Император Пустоты.
- Стрельба Дробитель: начинается, когда стены сомкнуты, прекращается за 500 ms до открытия, интервал между столбами 1050 − 120 × фаза ms (930 / 810 / 690). Каждый столб: центр = центр коридора ± 52 px, радиус 24 px, предупреждение 800 ms, урон 60.

## Как с этим справиться
- Войди в отмеченный коридор до того, как стены сомкнутся (2600 ms).
- Против Дробитель: следи за столбами-предупреждениями и отходи в сторону в течение 800 ms. Попадание происходит, если корабль в пределах 32 px от центра столба.
- Через 700 ms открытия можно снова двигаться свободно.

## Ссылки
[Bosses](Bosses) · [Boss-Crusher](Boss-Crusher) · [Boss-Emperor](Boss-Emperor)

---

# Murs du couloir

> Deux murs latéraux se referment sur un couloir marqué au sol, tiennent, puis s'ouvrent de nouveau.

| Élément | Valeur |
|---|---|
| Carte d'attaque | `crush` |
| Durée de fermeture | 2600 ms |
| Durée de maintien | 3600 ms (par défaut) |
| Durée d'ouverture | 700 ms |
| Largeur du couloir | 130–150 px |
| Boss | Broyeur, Empereur du Vide |

## Fonctionnement
- La carte `crush` trace au sol une bande de repère (24 px de haut) à un endroit aléatoire, et deux murs commencent à avancer depuis les côtés.
- Pendant la fermeture, les murs réduisent la zone de déplacement du vaisseau. Une fois fermés complètement, on ne peut rester que dans le couloir.
- Après le maintien, les murs s'ouvrent en 700 ms et la limite disparaît. Un changement de phase retire les murs aussitôt et libère le vaisseau.
- Pendant le maintien, Broyeur se place au milieu du couloir et y tire des colonnes de foudre (`zap`) annoncées. Empereur du Vide utilise les mêmes murs sans ces tirs.

## Chiffres
- Le centre du couloir est aléatoire entre 110 et 390 px (largeur de l'arène 500), borné pour que le couloir reste dans l'arène.
- Largeur du couloir pour Broyeur : 160 − 10 × phase, soit 150 / 140 / 130 px. Pour Empereur du Vide : 150 px avec un maintien de 3000 ms.
- Murs complètement fermés, le x du vaisseau (bord gauche) peut aller de L − 8 à R − 42, où L et R sont les bords du couloir.
- La carte dure 2600 + maintien + 700 ms : 6900 ms pour Broyeur, 6300 ms pour Empereur du Vide.
- Tirs de Broyeur : ils commencent une fois les murs fermés, s'arrêtent 500 ms avant l'ouverture, avec 1050 − 120 × phase ms entre deux colonnes (930 / 810 / 690). Chaque colonne : centre = centre du couloir ± 52 px, rayon 24 px, avertissement 800 ms, dégâts 60.

## Comment s'en sortir
- Entre dans le couloir marqué avant la fermeture des murs (2600 ms).
- Contre Broyeur : surveille les colonnes d'avertissement et écarte-toi pendant les 800 ms. Tu es touché si le vaisseau est à moins de 32 px du centre de la colonne.
- Après les 700 ms d'ouverture, tu peux de nouveau bouger librement.

## Liens
[Bosses](Bosses) · [Boss-Crusher](Boss-Crusher) · [Boss-Emperor](Boss-Emperor)

---

# Muros del pasillo

> Dos muros laterales se cierran sobre un pasillo marcado en el suelo, se mantienen y vuelven a abrirse.

| Elemento | Valor |
|---|---|
| Carta de ataque | `crush` |
| Tiempo de cierre | 2600 ms |
| Tiempo de espera | 3600 ms (por defecto) |
| Tiempo de apertura | 700 ms |
| Ancho del pasillo | 130–150 px |
| Jefes | Triturador, Emperador del Vacío |

## Cómo funciona
- La carta `crush` dibuja en el suelo una franja de marca (24 px de alto) en un lugar aleatorio, y dos muros empiezan a entrar desde los lados.
- Mientras se cierran, los muros reducen el rango de movimiento de la nave. Con el cierre completo solo puedes estar dentro del pasillo.
- Tras la espera los muros se abren en 700 ms y se quita el límite. Un cambio de fase quita los muros al instante y libera la nave.
- Durante la espera, Triturador se coloca en el centro del pasillo y dispara columnas de rayos (`zap`) avisadas. Emperador del Vacío usa los mismos muros sin esos disparos.

## Números
- El centro del pasillo es aleatorio entre 110 y 390 px (ancho de la arena 500), limitado para que el pasillo quede dentro de la arena.
- Ancho del pasillo en Triturador: 160 − 10 × fase, es decir 150 / 140 / 130 px. En Emperador del Vacío: 150 px con una espera de 3000 ms.
- Con los muros cerrados del todo, la x de la nave (borde izquierdo) puede ir de L − 8 a R − 42, donde L y R son los bordes del pasillo.
- La carta dura 2600 + espera + 700 ms: 6900 ms en Triturador, 6300 ms en Emperador del Vacío.
- Disparos de Triturador: empiezan con los muros cerrados, terminan 500 ms antes de abrir, con 1050 − 120 × fase ms entre columnas (930 / 810 / 690). Cada columna: centro = centro del pasillo ± 52 px, radio 24 px, aviso 800 ms, daño 60.

## Cómo afrontarlo
- Entra en el pasillo marcado antes de que se cierren los muros (2600 ms).
- Contra Triturador: vigila las columnas de aviso y hazte a un lado durante los 800 ms. Te golpea si la nave está a menos de 32 px del centro de la columna.
- Pasados los 700 ms de apertura puedes moverte libremente otra vez.

## Enlaces
[Bosses](Bosses) · [Boss-Crusher](Boss-Crusher) · [Boss-Emperor](Boss-Emperor)
