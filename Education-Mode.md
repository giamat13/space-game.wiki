# מצב חינוכי

המשחק יכול לדרוש תשובה לשאלה מ-`data/questions.json` בנקודות קבועות. הלוגיקה ב-`js/education.js` וב-`js/main.js`.

| פרט | ערך |
|---|---|
| נעילה מרחוק (מורה ← תלמיד) | נפתחת אוטומטית אחרי 45 דקות (`LOCK_DURATION_MS`) |
| מרווח בין שאלות | 10 שניות (`QUIZ_COOLDOWN_MS`) |
| מפעילי שאלה | `start`, `kill`, `levelup` |
| `kill` נכון | מרפא 10% מה-HP המרבי |
| `levelup` שגוי | עולה 15% מה-HP המרבי, לפחות HP אחד נשאר |

פתיחת הנעילה במכשיר (למפתחים): `DebugUnlockEdu()`, ראו [Developer-Debug](Developer-Debug). ההגדרות בלשונית "חינוכי" ב-[Settings](Settings).

## קישורים
[Settings](Settings) · [Developer-Debug](Developer-Debug) · [Gameplay-Basics](Gameplay-Basics)

---

# Education mode

The game can require an answer to a question from `data/questions.json` at fixed points. The logic is in `js/education.js` and `js/main.js`.

| Item | Value |
|---|---|
| Remote lock (teacher → student) | opens by itself after 45 minutes (`LOCK_DURATION_MS`) |
| Gap between questions | 10 seconds (`QUIZ_COOLDOWN_MS`) |
| Question triggers | `start`, `kill`, `levelup` |
| Correct `kill` answer | heals 10% of max HP |
| Wrong `levelup` answer | costs 15% of max HP, at least 1 HP is left |

To open the lock on a device (developers): `DebugUnlockEdu()`, see [Developer-Debug](Developer-Debug). Settings are in the "Educational" tab of [Settings](Settings).

## Links
[Settings](Settings) · [Developer-Debug](Developer-Debug) · [Gameplay-Basics](Gameplay-Basics)

---

# الوضع التعليمي

يمكن للعبة أن تطلب إجابة سؤال من `data/questions.json` في نقاط محددة. المنطق في `js/education.js` و`js/main.js`.

| البند | القيمة |
|---|---|
| القفل عن بُعد (معلم ← طالب) | يُفتح تلقائيًا بعد 45 دقيقة (`LOCK_DURATION_MS`) |
| الفاصل بين الأسئلة | 10 ثوانٍ (`QUIZ_COOLDOWN_MS`) |
| محفزات السؤال | `start`, `kill`, `levelup` |
| إجابة صحيحة عند `kill` | تشفي 10% من أقصى صحة |
| إجابة خاطئة عند `levelup` | تكلّف 15% من أقصى صحة، وتبقى صحة واحدة على الأقل |

لفتح القفل على جهاز (للمطورين): `DebugUnlockEdu()`، انظر [Developer-Debug](Developer-Debug). الإعدادات في تبويب "تعليمي" في [Settings](Settings).

## روابط
[Settings](Settings) · [Developer-Debug](Developer-Debug) · [Gameplay-Basics](Gameplay-Basics)

---

# Образовательный режим

Игра может требовать ответ на вопрос из `data/questions.json` в определённые моменты. Логика в `js/education.js` и `js/main.js`.

| Параметр | Значение |
|---|---|
| Удалённая блокировка (учитель → ученик) | снимается сама через 45 минут (`LOCK_DURATION_MS`) |
| Пауза между вопросами | 10 секунд (`QUIZ_COOLDOWN_MS`) |
| Триггеры вопроса | `start`, `kill`, `levelup` |
| Верный ответ при `kill` | лечит 10% макс. HP |
| Неверный ответ при `levelup` | стоит 15% макс. HP, остаётся минимум 1 HP |

Снять блокировку на устройстве (для разработчиков): `DebugUnlockEdu()`, см. [Developer-Debug](Developer-Debug). Настройки на вкладке «Образование» в [Settings](Settings).

## Ссылки
[Settings](Settings) · [Developer-Debug](Developer-Debug) · [Gameplay-Basics](Gameplay-Basics)

---

# Mode éducatif

Le jeu peut exiger la réponse à une question de `data/questions.json` à des moments précis. La logique est dans `js/education.js` et `js/main.js`.

| Élément | Valeur |
|---|---|
| Verrou à distance (enseignant → élève) | s’ouvre seul après 45 minutes (`LOCK_DURATION_MS`) |
| Délai entre questions | 10 secondes (`QUIZ_COOLDOWN_MS`) |
| Déclencheurs | `start`, `kill`, `levelup` |
| Bonne réponse à `kill` | soigne 10 % des PV max |
| Mauvaise réponse à `levelup` | coûte 15 % des PV max, il reste au moins 1 PV |

Pour ouvrir le verrou sur un appareil (développeurs) : `DebugUnlockEdu()`, voir [Developer-Debug](Developer-Debug). Réglages dans l’onglet « Éducatif » de [Settings](Settings).

## Liens
[Settings](Settings) · [Developer-Debug](Developer-Debug) · [Gameplay-Basics](Gameplay-Basics)

---

# Modo educativo

El juego puede exigir la respuesta a una pregunta de `data/questions.json` en momentos fijos. La lógica está en `js/education.js` y `js/main.js`.

| Elemento | Valor |
|---|---|
| Bloqueo remoto (docente → alumno) | se abre solo tras 45 minutos (`LOCK_DURATION_MS`) |
| Pausa entre preguntas | 10 segundos (`QUIZ_COOLDOWN_MS`) |
| Disparadores | `start`, `kill`, `levelup` |
| Acierto en `kill` | cura el 10 % del HP máx. |
| Fallo en `levelup` | cuesta el 15 % del HP máx., queda al menos 1 HP |

Para abrir el bloqueo en un dispositivo (desarrolladores): `DebugUnlockEdu()`, ver [Developer-Debug](Developer-Debug). Ajustes en la pestaña «Educativo» de [Settings](Settings).

## Enlaces
[Settings](Settings) · [Developer-Debug](Developer-Debug) · [Gameplay-Basics](Gameplay-Basics)
