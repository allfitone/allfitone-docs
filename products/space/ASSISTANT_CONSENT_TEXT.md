# Text of the AI consent

The words a person reads before the assistant may use her data (`HU-SP-124`, `HU-SP-125`;
ADR-053, decision 4; ADR-057, question 3). One consent covers every capability of the
assistant. It is shown once, the first time a person uses any of them, and stays at hand in
«Privacidad», the group of her profile in Space.

A version is a text, named by its date. `intelligence.consent_versions` keeps which versions
are published, the API says which one is in force, and Space shows the words of that version
and no others. A version is never edited: changing a word a person agrees to is another
version, with a section here, a migration that publishes it and the API's text in force,
together.

| Version | Approved by the owner | Published | In force |
| --- | --- | --- | --- |
| `2026-12-23` | 23 December 2026 | 24 December 2026, allfitone#430 | No, since `2026-12-25` |
| `2026-12-25` | 25 December 2026, the one name that changes | With allfitone#450 | No, since `2026-12-26` |
| `2026-12-26` | 26 December 2026, no vendor and no country | With allfitone#469 | Yes |

## Version `2026-12-26`

The second text without the name of the model, its company, its cloud or its country: on 26
December 2026 the owner had it say what matters to whoever reads it, an external artificial
intelligence that neither stores nor trains on what it is sent. The privacy policy names who
that is and where. Every other word is the same. Whoever accepted an earlier text is shown
this one and asked again.

### Español

**Spot mira tu progreso para ayudarte**

Spot es la inteligencia de Allfit One. Revisa tus registros por su cuenta y te avisa cuando ve algo útil: un récord, un ejercicio que se estancó o un cambio que te conviene.

**Qué usa.** Tus entrenamientos, tus planes, tu nutrición, tus medidas, lo que contaste en tu perfil y las molestias que declaraste. También la foto de una comida, cuando pides reconocerla.

**A dónde va.** Lo necesario para cada tarea se envía a una inteligencia artificial externa. No lo guarda ni lo usa para entrenarse.

**Qué no se envía.** Tu nombre, tu correo, tu teléfono, tu documento, tu dirección y tu foto de perfil.

**Si entrenas con un profesional.** Spot también le avisa sobre lo que tú ya compartes con él, y nada más. Él decide si cambia tu plan. Si no autorizas a Spot, tu profesional lo sabrá.

**Cuánto se guarda.** En Allfit One, los avisos y las notas de Spot duran 12 meses, y los datos con los que los escribió, 90 días. Tus resúmenes semanales se quedan hasta que los borres.

**Tú mandas.** Retiras esta autorización cuando quieras en «Privacidad». Spot deja de mirar tus registros, se borran sus notas y se cancelan sus propuestas pendientes. Lo que ya cambió en tu plan se queda. Sin autorizarlo, el resto de la app funciona igual.

Enlace: «Cómo cuidamos tus datos», que abre la política de privacidad.

Botones: «Autorizar a Spot» y «Ahora no».

### English

**Spot watches your progress to help you**

Spot is the intelligence of Allfit One. It checks your logs on its own and tells you when it sees something useful: a record, an exercise that has stalled or a change that would suit you.

**What it uses.** Your workouts, your plans, your nutrition, your measurements, what you told us in your profile and the discomforts you declared. Also the photo of a meal, when you ask to recognize it.

**Where it goes.** What each task needs is sent to an external artificial intelligence. It doesn't store it or train on it.

**What is never sent.** Your name, email, phone, ID, address or profile photo.

**If you train with a professional.** Spot also tells them about what you already share with them, and nothing else. They decide whether to change your plan. If you don't authorize Spot, your professional will know.

**How long it is kept.** In Allfit One, Spot's alerts and notes last 12 months, and the data it wrote them with, 90 days. Your weekly summaries stay until you delete them.

**You are in charge.** Withdraw this authorization whenever you want in "Privacy". Spot stops looking at your logs, its notes are deleted and its pending proposals are cancelled. What already changed in your plan stays. Without it, the rest of the app works the same.

Link: "How we take care of your data", which opens the privacy policy.

Buttons: "Authorize Spot" and "Not now".

## Version `2026-12-25`

The first text with one name changed. `2026-12-23` sends a person to «Mis datos» to take the
consent back, and her profile calls that group «Privacidad»: on 25 December 2026 the owner kept
the group's name, so the text says it. Every other word is the same. Whoever accepted the first
is shown this one and asked again.

### Español

**Spot mira tu progreso para ayudarte**

Spot es la inteligencia de Allfit One. Revisa tus registros por su cuenta y te avisa cuando ve algo útil: un récord, un ejercicio que se estancó o un cambio que te conviene.

**Qué usa.** Tus entrenamientos, tus planes, tu nutrición, tus medidas, lo que contaste en tu perfil y las molestias que declaraste. También la foto de una comida, cuando pides reconocerla.

**A dónde va.** Lo necesario para cada tarea se envía a Claude, un modelo de Anthropic que funciona en Amazon Web Services, en Estados Unidos. No se guarda allá ni se usa para entrenar modelos.

**Qué no se envía.** Tu nombre, tu correo, tu teléfono, tu documento, tu dirección y tu foto de perfil.

**Si entrenas con un profesional.** Spot también le avisa sobre lo que tú ya compartes con él, y nada más. Él decide si cambia tu plan. Si no autorizas a Spot, tu profesional lo sabrá.

**Cuánto se guarda.** En Allfit One, los avisos y las notas de Spot duran 12 meses, y los datos con los que los escribió, 90 días. Tus resúmenes semanales se quedan hasta que los borres.

**Tú mandas.** Retiras esta autorización cuando quieras en «Privacidad». Spot deja de mirar tus registros, se borran sus notas y se cancelan sus propuestas pendientes. Lo que ya cambió en tu plan se queda. Sin autorizarlo, el resto de la app funciona igual.

Botones: «Autorizar a Spot» y «Ahora no».

### English

**Spot watches your progress to help you**

Spot is the intelligence of Allfit One. It checks your logs on its own and tells you when it sees something useful: a record, an exercise that has stalled or a change that would suit you.

**What it uses.** Your workouts, your plans, your nutrition, your measurements, what you told us in your profile and the discomforts you declared. Also the photo of a meal, when you ask to recognize it.

**Where it goes.** What each task needs is sent to Claude, an Anthropic model running on Amazon Web Services in the United States. It isn't stored there or used to train models.

**What is never sent.** Your name, email, phone, ID, address or profile photo.

**If you train with a professional.** Spot also tells them about what you already share with them, and nothing else. They decide whether to change your plan. If you don't authorize Spot, your professional will know.

**How long it is kept.** In Allfit One, Spot's alerts and notes last 12 months, and the data it wrote them with, 90 days. Your weekly summaries stay until you delete them.

**You are in charge.** Withdraw this authorization whenever you want in "Privacy". Spot stops looking at your logs, its notes are deleted and its pending proposals are cancelled. What already changed in your plan stays. Without it, the rest of the app works the same.

Buttons: "Authorize Spot" and "Not now".

## Version `2026-12-23`

### Español

**Spot mira tu progreso para ayudarte**

Spot es la inteligencia de Allfit One. Revisa tus registros por su cuenta y te avisa cuando ve algo útil: un récord, un ejercicio que se estancó o un cambio que te conviene.

**Qué usa.** Tus entrenamientos, tus planes, tu nutrición, tus medidas, lo que contaste en tu perfil y las molestias que declaraste. También la foto de una comida, cuando pides reconocerla.

**A dónde va.** Lo necesario para cada tarea se envía a Claude, un modelo de Anthropic que funciona en Amazon Web Services, en Estados Unidos. No se guarda allá ni se usa para entrenar modelos.

**Qué no se envía.** Tu nombre, tu correo, tu teléfono, tu documento, tu dirección y tu foto de perfil.

**Si entrenas con un profesional.** Spot también le avisa sobre lo que tú ya compartes con él, y nada más. Él decide si cambia tu plan. Si no autorizas a Spot, tu profesional lo sabrá.

**Cuánto se guarda.** En Allfit One, los avisos y las notas de Spot duran 12 meses, y los datos con los que los escribió, 90 días. Tus resúmenes semanales se quedan hasta que los borres.

**Tú mandas.** Retiras esta autorización cuando quieras en «Mis datos». Spot deja de mirar tus registros, se borran sus notas y se cancelan sus propuestas pendientes. Lo que ya cambió en tu plan se queda. Sin autorizarlo, el resto de la app funciona igual.

Botones: «Autorizar a Spot» y «Ahora no».

### English

**Spot watches your progress to help you**

Spot is the intelligence of Allfit One. It checks your logs on its own and tells you when it sees something useful: a record, an exercise that has stalled or a change that would suit you.

**What it uses.** Your workouts, your plans, your nutrition, your measurements, what you told us in your profile and the discomforts you declared. Also the photo of a meal, when you ask to recognize it.

**Where it goes.** What each task needs is sent to Claude, an Anthropic model running on Amazon Web Services in the United States. It isn't stored there or used to train models.

**What is never sent.** Your name, email, phone, ID, address or profile photo.

**If you train with a professional.** Spot also tells them about what you already share with them, and nothing else. They decide whether to change your plan. If you don't authorize Spot, your professional will know.

**How long it is kept.** In Allfit One, Spot's alerts and notes last 12 months, and the data it wrote them with, 90 days. Your weekly summaries stay until you delete them.

**You are in charge.** Withdraw this authorization whenever you want in "My data". Spot stops looking at your logs, its notes are deleted and its pending proposals are cancelled. What already changed in your plan stays. Without it, the rest of the app works the same.

Buttons: "Authorize Spot" and "Not now".
