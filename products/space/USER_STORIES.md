# Historias de usuario — Allfit Space

**Estado:** borrador para revisión conjunta<br>
**Fecha:** 10 de agosto de 2026<br>
**Producto:** la aplicación de la persona. Móvil, iOS y Android.

Este documento es **autocontenido**: no hay que abrir ningún otro archivo para
entenderlo ni para construir a partir de él.

---

## 1. Cómo se lee una historia

```markdown
### HU-SP-046 — Título escrito desde quien actúa

**Como** <quién>
**quiero** <qué>
**para** <para qué>.

`E-SP-07` · imprescindible · HU-SP-032

**Criterios**

1. <regla verificable, en lenguaje de negocio>
```

| Elemento | Qué significa |
| --- | --- |
| `HU-SP-###` | Identificador estable. No se reutiliza nunca |
| `E-SP-##` | Épica a la que pertenece |
| Prioridad | `imprescindible` sin esto no se lanza · `importante` debería estar · `después` puede esperar |
| `HU-SP-###` al final | De qué otra historia depende |

Los criterios describen **qué debe ser cierto**, no cómo se ve.

## 2. La promesa del producto

Allfit Space es la aplicación personal de fitness. La idea que lo sostiene todo
es el **Fitness ID**: la identidad y el historial de entrenamiento pertenecen a
la persona, no al gimnasio ni al entrenador.

De ahí salen tres reglas que atraviesan todas las historias:

1. **Una persona puede usar la aplicación sola.** Sin gimnasio, sin entrenador y sin invitación. Todo lo demás es opcional.
2. **Nadie ve sus datos sin que ella lo autorice.** Dentro de la misma confirmación decide la relación y cada categoría de forma independiente, viendo antes qué comparte; en cualquier momento puede quitar una categoría o esconder una sesión concreta.
3. **Terminar con un gimnasio no le quita nada.** Conserva su historial completo.

**Dónde vive el Fitness ID** (decidido el 1 de enero de 2027). Es privado y se abre dentro de
Space, con mi sesión (`HU-SP-137`). `id.allfit.one` queda reservado para los enlaces que una
persona decida compartir, con un código al azar y nunca con su usuario. Hoy no hay ninguno.

## 3. Vocabulario

Tres palabras que significan cosas distintas y no deben mezclarse:

| Palabra | Qué es |
| --- | --- |
| **Programa** | El entrenamiento que la persona sigue: semanas de sesiones planificadas |
| **Plan** | Lo que le paga a un gimnasio, o lo que le paga a Allfit por Pro |
| **Membresía** | Que alguien *trabaja* en una organización. Nunca se usa para lo que un cliente paga |
| **Scope** | Contrato versionado que define una categoría, su finalidad y los campos que cubre |
| **Grant** | Mi autorización para un scope, versión y nivel de acceso exactos |
| **Nivel de acceso** | Acciones que autorizo sobre un scope, como lectura o contribución |

En fuerza la interfaz puede decir "rutina" y "ejercicio". En el resto del
producto son **plantilla de sesión** y **movimiento**, porque running, yoga y
movilidad no se organizan en series y repeticiones.

## 4. Qué no entra en esta versión

| Ausencia | Motivo |
| --- | --- |
| Buscar o contratar entrenadores y gimnasios | Marketplace diferido |
| Reservar clases o cupos | Diferido |
| Comunidad, amigos, retos, feed | Diferido |
| Mensajería con el entrenador | Diferida |
| Leer datos del reloj: pulso, GPS, sueño | Diferido. Sí se **escriben** los entrenamientos hacia Apple Health y Health Connect |
| Escanear una comida con IA para identificarla | Diferido. La persona sube la foto y escribe qué comió |
| Planificación automática y que el asistente actúe por su cuenta | Diferido. El asistente avisa y propone, y una persona confirma (`E-SP-18`) |
| Menores de 18 años | Fuera de esta versión |

---

## E-SP-00 · Entrar a la aplicación

### HU-SP-001 — Crear mi cuenta

**Como** persona que descarga la aplicación
**quiero** crear una cuenta
**para** empezar a usarla.

`E-SP-00` · imprescindible

**Criterios**

1. Me registro con correo y contraseña.
2. Recibo un código o enlace para verificar que el correo es mío.
3. Si ese correo ya tiene cuenta, el mensaje **no me lo confirma**: me dice que revise su correo, exista o no. Así nadie averigua quién está registrado. *Precisado el 23 de diciembre de 2026 (TECH-430).* Lo mismo cuando el código no sirve: el mensaje es igual para todos y sugiere revisarlo, pedir otro o, si la cuenta ya existía, iniciar sesión o cambiar la contraseña.
4. Crear la cuenta todavía **no me da Fitness ID**: eso ocurre al completar el registro.

### HU-SP-002 — Iniciar sesión

**Como** persona registrada
**quiero** entrar a mi cuenta
**para** usar la aplicación.

`E-SP-00` · imprescindible

**Criterios**

1. Entro con mi correo y contraseña. *Precisado el 23 de diciembre de 2026 (TECH-430).* Puedo ver la contraseña que escribo, y el teclado basta para pasar de un campo al otro y entrar.
2. Un intento fallido no me dice si el error fue el correo o la contraseña.
3. Si dejé el registro a medias, la aplicación me lleva al punto donde lo dejé. *Precisado el 23 de diciembre de 2026 (TECH-430).* Si entro y no hay respuesta para saber dónde quedé, la aplicación me lo dice y me deja reintentar: nunca supone que mi cuenta es nueva.
4. Mi sesión se mantiene entre aperturas: no tengo que entrar cada vez que abro la app.
5. *Añadido el 23 de diciembre de 2026 (TECH-427).* **Al entrar no queda nada debajo.** «Atrás» en Hoy sale de la aplicación; desde otra pestaña vuelve a Hoy. No regresa a la bienvenida ni al formulario con el que entré.

### HU-SP-003 — Cerrar sesión

**Como** persona
**quiero** cerrar sesión
**para** dejar de estar dentro en este teléfono.

`E-SP-00` · imprescindible

**Criterios**

1. Al cerrar sesión no queda nada mío consultable en el teléfono. *Precisado el 23 de diciembre de 2026 (TECH-427).* Tampoco con «atrás»: después de cerrar sesión sale de la aplicación. Vale igual si mi sesión venció y entra otra persona.
2. Si tengo un entrenamiento sin sincronizar, **se me avisa antes** de cerrar, para no perderlo. *Precisado el 23 de diciembre de 2026 (TECH-426).* El aviso sale con señal o sin ella, porque quien sabe qué falta por enviar es el teléfono; dice cuántas series faltan, cubre también el entrenamiento libre y me lleva a esa sesión.

### HU-SP-004 — Recuperar mi contraseña

**Como** persona que olvidó su contraseña
**quiero** restablecerla
**para** volver a entrar.

`E-SP-00` · imprescindible

**Criterios**

1. Pido el restablecimiento con mi correo y recibo un enlace temporal.
2. El mensaje es el mismo exista o no la cuenta.
3. Al cambiar la contraseña se cierran mis sesiones en otros dispositivos.

### HU-SP-005 — Cambiar mi contraseña

**Como** persona
**quiero** cambiar mi contraseña
**para** mantener mi cuenta segura.

`E-SP-00` · importante

**Criterios**

1. Debo escribir la contraseña actual antes de poner la nueva.
2. Al cambiarla se cierran mis sesiones en otros dispositivos y sigo dentro en este.

---

## E-SP-01 · Registro y onboarding

### HU-SP-006 — Empezar mi registro

**Como** persona que acaba de crear su cuenta
**quiero** iniciar el registro en Allfit Space
**para** empezar a construir mi identidad fitness.

`E-SP-01` · imprescindible

**Criterios**

1. Puedo iniciar el registro sin invitación, sin gimnasio y sin entrenador.
2. Si abandono a mitad y vuelvo, retomo el mismo registro en lugar de empezar otro.
3. Iniciar el registro no crea todavía mi Fitness ID ni ningún vínculo con una organización.
4. Si llegué desde una invitación, esa invitación queda asociada a mi registro pero no se acepta por el hecho de registrarme.
5. El registro necesita conexión: no puede completarse en modo local.

### HU-SP-007 — Acreditar que soy mayor de edad

**Como** persona en proceso de registro
**quiero** acreditar mi edad
**para** poder activar mi Fitness ID.

`E-SP-01` · imprescindible

**Criterios**

1. La acreditación ocurre antes de que se me pida cualquier dato de entrenamiento, cuerpo o salud.
2. Si no puedo acreditar los 18 años, el registro no avanza y no se guarda ningún dato fitness mío.
3. Un resultado dudoso o un fallo del sistema nunca me deja pasar como elegible.
4. No se me exige entregar la fecha de nacimiento completa si una declaración de mayoría de edad resuelve el control.
5. La acreditación queda registrada con la política que se me aplicó y el momento en que ocurrió.

### HU-SP-008 — Activar mi Fitness ID

**Como** persona que acreditó su edad y aceptó los términos
**quiero** completar el registro
**para** tener mi identidad fitness activa y empezar a usar la aplicación.

`E-SP-01` · imprescindible

**Criterios**

1. Al completar el registro tengo exactamente un Fitness ID, y es el único que tendré.
2. Si ya tenía cuenta y llegué por una invitación posterior, se reutiliza mi identidad: no se crea otra.
3. Ninguna organización puede completar este paso en mi nombre.
4. Sin la acreditación de edad no se activa nada, aunque exista una invitación vigente dirigida a mí.
5. Si toco dos veces por error, sigo teniendo una sola identidad.
6. Activarme no crea organización, relación profesional, asignación ni permiso de datos.

### HU-SP-009 — Ver mi identidad y mis cuentas

**Como** persona registrada
**quiero** ver mi Fitness ID y qué cuentas de acceso tengo vinculadas
**para** entender con qué me estoy identificando.

`E-SP-01` · imprescindible

**Criterios**

1. Veo mi Fitness ID y las cuentas de acceso vinculadas a él.
2. Esta vista no muestra mis permisos concedidos ni mis relaciones: cada cosa tiene su propio lugar.
3. Puedo consultarla sin conexión sobre lo ya descargado, pero nunca se usa para decidir qué puedo hacer.

### HU-SP-101 — Decir qué disciplina entreno

**Como** persona que acaba de activar su cuenta
**quiero** decir qué disciplina entreno
**para** que todo lo que la aplicación me pregunte después vaya de eso.

`E-SP-01` · imprescindible

**Criterios**

1. Elijo **una** disciplina principal, antes de decir mi objetivo.
2. Veo todas las disciplinas que Allfit va a cubrir, no solo las que ya están listas, y en cada una reconozco lo que practico por lo que la disciplina contiene.
3. **Solo puedo elegir una que esté disponible.** Las demás se ven y se leen, y dicen sin rodeos que todavía no se pueden elegir.
4. Puedo cambiarla cuando quiera desde mi perfil.
5. **Mientras haya una sola disponible, no se me pregunta**: entreno esa, y la aplicación no me pide elegir entre una opción.

**Por qué una y no varias.** `HU-SP-012` preguntaba «una o varias disciplinas» junto
con la experiencia. Con varias no habría **de cuál** puede depender el objetivo, que es
lo que esta pregunta existe para resolver: la principal es la dirección, y «también
practico» es una lista. Se separaron el 8 de septiembre de 2026 y quedaron en dos
historias distintas.

**Alcance del lanzamiento inicial.** Solo **fuerza** está disponible. Las otras cinco
—alta intensidad, resistencia y cardio, deportes de combate, bienestar y control,
ritmos y clases— se muestran porque saber qué viene es parte de la promesa, y el
criterio 3 es lo que impide que eso se convierta en una promesa falsa: no se dejan
elegir, y **no se ofrece ningún aviso**, porque no se registra el interés de nadie. El
catálogo de atributos guarda las seis desde el principio; lo que el contrato ofrece es
una, igual que hace con `improve_performance` en `HU-SP-010`.

**Fuerza por defecto.** Decidido el 9 de noviembre de 2026: con una sola disciplina
disponible, la pantalla preguntaba algo que tenía una única respuesta posible. **El
onboarding deja de mostrarla y todo el mundo entrena fuerza**, y el perfil tampoco la
muestra. Rige el criterio 5; los criterios 1 a 4 vuelven cuando haya una segunda
disciplina disponible, y con ellos la pantalla.

**No se escribe ninguna afirmación en su lugar.** Una disciplina que la aplicación
declarara por su cuenta se leería «declarada por ti» para una respuesta que la persona
nunca dio, y la procedencia es parte de la promesa del Fitness ID. Sin afirmación, la
disciplina efectiva es fuerza; quien ya la declaró conserva su afirmación intacta.

### HU-SP-010 — Decirle a Allfit qué quiero lograr

**Como** persona que acaba de activar su cuenta
**quiero** decir cuál es mi objetivo
**para** que la aplicación se ajuste a lo que busco.

`E-SP-01` · imprescindible

**Criterios**

1. Elijo mi objetivo principal de una lista clara: bajar de peso, ganar músculo, ponerme en forma, mejorar mi rendimiento, correr una carrera, mantenerme.
2. **La lista depende de la disciplina que dije entrenar**: solo veo los objetivos que esa disciplina persigue, para no elegir uno que su entrenamiento no puede darme.
3. Puedo elegir solo uno como principal, para que la aplicación tenga una dirección.
4. Puedo cambiarlo cuando quiera desde mi perfil.

**Alcance del lanzamiento inicial.** Decidido el 23 de agosto de 2026: **mejorar mi
rendimiento no se ofrece en el lanzamiento inicial de V1**. Entra más adelante y por
eso sigue declarado en el catálogo de atributos, pero la lista del criterio 1 arranca
con cinco. La razón es de producto: es el único de los seis cuyo avance no se ve en el
cuerpo, así que la pantalla no puede mostrar lo que promete y ninguna de las otras
cinco tiene ese problema.

**El objetivo depende de la disciplina.** Decidido el 8 de septiembre de 2026, cuando
`HU-SP-101` puso la disciplina delante de esta pregunta. Con **fuerza** —la única
disponible en el lanzamiento inicial— la lista pierde **correr una carrera**: es el
único de los cinco que el entrenamiento de fuerza no persigue, y ofrecerlo sería
prometer un plan que esa disciplina no va a escribir. Quedan cuatro.

Desde el 9 de noviembre de 2026 la disciplina ya no se pregunta (`HU-SP-101`, criterio
5), y el criterio 2 se resuelve con **fuerza**: sin disciplina declarada, la lista es la
de fuerza, nunca la completa. Correr una carrera sigue fuera.

El mapa vive en el cliente y no en PostgreSQL, a propósito. No es un invariante ni una
frontera de seguridad —nada se rompe si conviven fuerza y correr una carrera— y es una
decisión de curaduría que va a cambiar cada vez que entre una disciplina; grabada en la
base rechazaría mañana un valor histórico que fue legítimo cuando se declaró.

### HU-SP-011 — Registrar mis datos físicos

**Como** persona en el onboarding
**quiero** registrar mi peso y mi estatura
**para** que mi progreso y mis cargas tengan referencia.

`E-SP-01` · imprescindible

**Criterios**

1. Registro peso y estatura, y elijo si los quiero en kilos o libras, centímetros o pies.
2. Estos datos son **míos**: quedan como mi primer registro de progreso y puedo actualizarlos cuando quiera.
3. Las dos medidas se responden, en una sola pantalla y con el mismo control. *Precisado el 30 de diciembre de 2026 (TECH-457).* El valor que trae la rueda al abrir no es una respuesta mía hasta que yo lo diga: si dejo una sin mover, al continuar la aplicación me pregunta por ese valor («¿Mides 170 cm?») y con mi sí se guarda. Antes esperaba a que moviera las dos, y quien ya medía 170 tenía que mover la rueda y devolverla.

**Alcance del lanzamiento inicial.** Decidido el 29 de agosto de 2026: **el paso deja de
poder saltarse.** El criterio 3 decía «puedo saltarme este paso; la aplicación funciona sin
ellos, aunque el progreso será menos preciso», y eso ya no es cierto: el peso es la **línea
base de la serie de progreso**, y sin él no hay contra qué medir nada de lo que venga
después. La frase «y sin él la aplicación funciona igual» prometía algo que el producto no
cumple.

**Las dos medidas comparten pantalla, y eso costó dos intentos.** El primero puso una
tarjeta con su regla arriba y otra regla distinta abajo: dos objetos compitiendo, sin
centro. Se separaron entonces en una pantalla cada una, y con una pregunta sola por
pantalla el control ocupaba un tercio y el resto quedaba muerto. Vuelven juntas cuando las
dos mitades pasan a ser **el mismo objeto** —rótulo, unidades, lectura y cinta—: como
objetos distintos competían, como un objeto repetido se leen como pareja.

### HU-SP-012 — Contar qué entreno y desde cuándo

**Como** persona en el onboarding
**quiero** decir qué practico y con cuánta experiencia
**para** que no me traten como principiante si no lo soy, ni al revés.

`E-SP-01` · imprescindible

**Criterios**

1. Además de mi disciplina principal (`HU-SP-101`), digo qué **otras** practico: fuerza, running, movilidad, híbrido y las demás disponibles.
2. Digo cuánta experiencia tengo, en términos simples: empezando, con algo de práctica, con experiencia.
3. Digo cuántos días a la semana puedo entrenar y cuánto tiempo tengo por sesión.

**Alcance del lanzamiento inicial.** Decidido el 24 de agosto de 2026: el criterio 2
declara **un nivel global**, no uno por disciplina. Decía «en cada una», y eso no es
construible hoy: `catalog.disciplines` solo tiene filas sintéticas de prueba en
`seed.sql` —que declara que producción no lo carga y exige curaduría aprobada— y su
única política es `to allfit_owner` sin ningún `grant` para el rol de runtime, así que
Space no puede leer la lista. Sin disciplinas reales que enumerar, el nivel por
disciplina no tiene sobre qué colgarse. El argumento de producto apunta al mismo
sitio: si las cargas se ajustan desde la primera semana, la precisión por disciplina
en el momento de registrarse compra poco. El criterio 1 espera por la misma razón, y
el criterio 3 es otra pregunta y merece su propia pantalla.

**El criterio 1 dejó de ser la disciplina principal.** Corregido el 8 de septiembre de
2026: decía «elijo una o varias disciplinas», y desde que existe `HU-SP-101` esa
pregunta ya está contestada antes del objetivo. Con varias no habría **de cuál** puede
depender el objetivo, así que la principal es una y se pregunta aparte; lo que queda
aquí es «también practico», que es una lista y no una dirección. Sigue esperando por lo
mismo que el resto de este criterio: hoy solo hay una disciplina disponible, y una lista
de una no es una lista.

**Pendiente de confirmar.** Los niveles de volumen que la pantalla anuncia —poco,
medio, alto— y los cortes de tiempo —seis meses, años— vienen de un prototipo y **no
los ha validado nadie que programe entrenamiento**. Ninguna pieza de `planning` los
consume todavía, así que hoy describen una intención y no el comportamiento del plan.
Revisar antes de tratarlos como promesa.

### HU-SP-013 — Contar dónde entreno y con qué

**Como** persona en el onboarding
**quiero** decir dónde entreno y qué equipo tengo
**para** que no me propongan ejercicios que no puedo hacer.

`E-SP-01` · importante

**Criterios**

1. Digo si entreno en gimnasio, en casa, al aire libre o en varios sitios.
2. Marco el equipo con el que cuento, de una lista.
3. Si entreno en casa con poco equipo, eso queda claro y se tiene en cuenta.

### HU-SP-014 — Avisar si tengo alguna limitación

**Como** persona con una lesión o una molestia
**quiero** avisarlo desde el principio
**para** que no me pongan a hacer algo que me haga daño.

`E-SP-01` · importante

**Criterios**

1. Puedo declarar dolores, lesiones o limitaciones, en lenguaje sencillo.
2. **Esto no es una historia clínica**: no se me piden diagnósticos, exámenes ni documentos médicos.
3. Puedo dejarlo en blanco y agregarlo después.
4. Es de las categorías más delicadas y solo la ve un gimnasio si tengo relación con él.

### HU-SP-015 — Saltarme el onboarding y retomarlo después

**Como** persona con prisa
**quiero** empezar a usar la aplicación sin llenar todo
**para** no abandonar en la primera pantalla.

`E-SP-01` · imprescindible

**Criterios**

1. Puedo saltarme cualquier paso que no sea la edad, mi nombre y los términos.
2. La aplicación funciona con lo que haya: si falta algo, se nota dónde y por qué conviene completarlo.
3. Si lo dejo a medias y vuelvo después, retomo donde iba, no desde el principio.
4. Desde mi perfil puedo completar lo que falte en cualquier momento.

### HU-SP-096 — Decir mi sexo biológico

**Como** persona en el onboarding
**quiero** indicar mi sexo biológico
**para** que las estimaciones y las referencias de carga se calculen sobre un cuerpo parecido al mío.

`E-SP-01` · imprescindible · HU-SP-008

**Criterios**

1. Antes de que se me pregunte, se me dice **para qué se usa el dato**: entra en cálculos, no en cómo la aplicación me nombra ni me presenta.
2. **El sexo biológico y la identidad de género no son el mismo dato.** Aquí se pregunta el primero, porque es el que cambia un cálculo. La aplicación nunca lo trata como mi identidad ni lo muestra como tal.
3. Puedo no responder. La aplicación funciona igual, con estimaciones menos ajustadas, y lo dice en lugar de fingir precisión.
4. Puedo cambiarlo cuando quiera desde mi perfil, y cambiarlo no reescribe lo que ya registré.
5. Solo lo ve un gimnasio si tengo relación con él y le autoricé mi perfil de entrenamiento.

### HU-SP-097 — Señalar en qué parte del cuerpo quiero enfocarme

**Como** persona en el onboarding
**quiero** señalar qué zonas del cuerpo quiero trabajar más
**para** que lo que me propongan tenga en cuenta lo que a mí me importa.

`E-SP-01` · importante · HU-SP-010

**Criterios**

1. Señalo una o varias zonas sobre una figura del cuerpo, y **puedo elegir las mismas zonas de una lista** sin usar la figura.
2. Es un énfasis, no un plan: señalar una zona no excluye el resto del cuerpo ni promete un programa dedicado solo a ella.
3. Puedo decir **«todo el cuerpo»**, y entonces el énfasis lo decide mi objetivo principal. Es una respuesta explícita y no dejar la pregunta en blanco: para continuar tengo que contestar algo.
4. Puedo cambiarlo cuando quiera desde mi perfil.

### HU-SP-098 — Decir cómo me llamo

**Como** persona que acreditó su edad
**quiero** decir mi nombre, mi apellido y con qué usuario me identifico
**para** tener ya mi Fitness ID, aunque todavía no esté activo, y que la aplicación sepa cómo llamarme.

`E-SP-01` · imprescindible · HU-SP-007

**Criterios**

1. Doy nombre y apellido. Sin ellos no hay Fitness ID que crear, así que **este paso no se puede saltar**.
2. Veo con qué correo entro y no lo puedo cambiar aquí. Cambiarlo es otra cosa y exige verificarlo de nuevo.
3. Elijo un nombre de usuario **que no tenga nadie más**. Si el que pido ya está en uso, se me dice y elijo otro.
4. Si mi cuenta ya venía con mi nombre, lo veo escrito y solo lo confirmo o lo corrijo.
5. Al terminar este paso mi Fitness ID **ya existe**, pendiente de activación. Lo que responda de aquí en adelante queda guardado sobre él, así que si cierro la aplicación y vuelvo, sigo donde iba.
6. Puedo cambiar mi nombre y mi usuario después desde mi perfil.

### HU-SP-099 — Cerrar el onboarding y empezar

**Como** persona que ya respondió todo el onboarding
**quiero** ver que mi perfil quedó listo y entrar de una vez
**para** empezar a entrenar sin preguntarme si faltaba algo.

`E-SP-01` · imprescindible · HU-SP-008

**Criterios**

1. Veo que mi perfil está listo, y con mi nombre de usuario: lo que confirma que terminé es mi propia identidad, no un mensaje genérico.
2. **Al entrar, mi Fitness ID queda activo.** Es el mismo paso, no dos: la pantalla no promete algo que ocurra después.
3. Veo la semana que empieza, con hoy señalado. No es un plan todavía y no promete sesiones: dice cuándo empieza lo que sigue.
4. Si vuelvo atrás, sigo pudiendo corregir lo que respondí. Cerrar el onboarding no cierra las respuestas. *Precisado el 23 de diciembre de 2026 (TECH-427).* En cualquier paso, el botón «atrás» del teléfono hace lo mismo que la flecha de la pantalla. En los que no tienen flecha, sale de la aplicación.
5. *Añadido el 23 de diciembre de 2026 (TECH-430).* Si mis respuestas no cargan en esta última pantalla, puedo reintentar ahí mismo.

**Por qué existe esta historia.** La escribimos el 30 de agosto de 2026, después de
detectar que el diseño tenía la pantalla y ninguna historia la describía: se habría
construido contra nada. `HU-SP-008` dice lo que la activación **garantiza** —un solo
Fitness ID, reutilizar la identidad si ya existía, ninguna organización actuando por
ti— y esta dice **dónde y cómo** ocurre.

---

## E-SP-02 · Invitaciones y relaciones

### HU-SP-016 — Ver qué me está proponiendo una organización

**Como** persona que recibió una invitación
**quiero** ver quién me invita y qué me está proponiendo exactamente
**para** decidir con información.

`E-SP-02` · imprescindible

**Criterios**

1. Veo la organización, la parte responsable que se presenta, el propósito y **cada propuesta de cliente por separado**: iniciar una relación profesional, recibir un programa o conceder un scope.
2. Para la relación veo por separado cada scope solicitado, su finalidad, la versión de su contrato y el nivel de acceso solicitado.
3. Puedo abrir la invitación antes de tener cuenta.
4. La invitación no revela si mi contacto ya tiene cuenta en Allfit.
5. Una invitación inválida y una vencida se ven igual: no puedo deducir cuál es cuál.
6. Abrir la invitación no acepta nada.
7. Las invitaciones para integrarse al staff o equipo no se abren ni se deciden en Space; pertenecen exclusivamente a Studio.

> **Alcance de la primera entrega (`TECH-28`).** La invitación me dice quién me invita y que
> Allfit Pro va incluido, y la encuentro también desde la aplicación, por mi correo
> verificado, aunque el enlace del correo se pierda. **Ofrecer un programa dentro de la
> invitación no está construido** y queda para una entrega aparte. Mi coach lo asigna el
> gimnasio después, desde Studio (`HU-STUDIO-023`). Mientras el enlace web no exista, el
> correo abre la aplicación directamente. Con una cuenta todavía sin Fitness ID solo sé que
> una invitación me espera: qué me pide lo leo al terminar el registro (criterio 3).

### HU-SP-017 — Aceptar o rechazar cada propuesta por separado

**Como** persona invitada
**quiero** decidir cada propuesta de forma independiente
**para** aceptar solo lo que quiero.

`E-SP-02` · imprescindible

**Criterios**

1. Puedo aceptar la relación profesional y rechazar el programa propuesto: es un resultado válido y esperado.
2. No existe ningún botón de "aceptar todo".
3. Antes de decidir veo **qué información voy a compartir**, para qué finalidad, bajo qué versión y con qué nivel de acceso.
4. Acepto o rechazo cada scope de forma independiente. **Aceptar la relación no concede automáticamente ningún scope.**
5. La relación y los scopes pueden confirmarse en una sola pantalla y con una sola acción, sin convertirlos en una aceptación global.
6. Puedo aceptar la relación y rechazar todos los scopes. La relación queda vigente, pero el gimnasio no accede a mi Fitness ID y el programa propuesto no se materializa.
7. Aceptar **no** significa aceptar términos futuros, pagos, publicación, investigación ni uso de mis datos para entrenar modelos. Solo lo que decidí explícitamente.
8. Si rechazo la relación, el programa que dependía de ella tampoco se materializa.
9. Aunque acepte el programa, solo se materializa si acepté la relación y concedí `relationship_training` con el nivel requerido.
10. Si ya tenía cuenta, acepto con mi identidad existente y mi historial anterior no se comparte hacia atrás.
11. Reintentar la decisión no crea vínculos ni grants duplicados.
12. Esta historia no crea membresías ni roles de equipo; esas decisiones pertenecen exclusivamente a Studio.

> **Alcance de la primera entrega (`TECH-28`).** Decido la relación y cada permiso. Los
> criterios 1, 8 y 9 esperan a que la invitación pueda ofrecer un programa, que todavía no
> está construido.

### HU-SP-018 — Ver mis relaciones profesionales

**Como** persona
**quiero** ver con qué organizaciones tengo o tuve una relación
**para** saber quién me atiende y quién me atendió.

`E-SP-02` · importante

**Criterios**

1. Veo mis relaciones activas y también las terminadas.
2. Cuando volví a trabajar con la misma organización, veo el enlace a la relación anterior.
3. Ver la continuidad no concede a la relación nueva ningún acceso a lo de la anterior.

> **Alcance de la primera entrega (`TECH-28`).** Cada relación muestra también el nombre de
> mi coach titular.

### HU-SP-019 — Ver la historia de una relación

**Como** persona
**quiero** consultar qué ha pasado en una relación
**para** tener registro de los cambios que me afectaron.

`E-SP-02` · importante

**Criterios**

1. Veo altas, cambios de profesional, suplencias, consentimientos y la terminación, en orden.
2. El registro no se edita ni se borra.
3. Si la organización declaró un motivo de terminación, no lo veo: cada parte solo ve el motivo que declaró.

### HU-SP-095 — Decidir y controlar una suplencia

**Como** persona con una relación profesional vigente
**quiero** aceptar o rechazar a un suplente y poder terminar su cobertura
**para** controlar qué profesionales pueden ejercer temporalmente mis grants.

`E-SP-02` · importante

**Criterios**

1. La propuesta muestra la identidad del profesional, la organización y las fechas de inicio y fin de la cobertura.
2. Mientras la propuesta esté pendiente, el profesional no obtiene acceso. Mi silencio nunca equivale a aceptación.
3. Solo puedo aceptar o rechazar una propuesta pendiente, no vencida y perteneciente a una relación mía que siga vigente.
4. Si acepto, la suplencia entra en vigor en la fecha propuesta o en el instante de aceptación, lo que ocurra después. Nunca produce acceso retroactivo.
5. Si rechazo, la relación y el profesional titular no cambian.
6. Aceptar no crea ni amplía grants. El acceso exige simultáneamente relación y grant vigentes, suplencia aceptada y dentro de fecha, membresía activa, rol compatible y las capacidades o credenciales que requiera cada acción.
7. Puedo terminar una suplencia activa en cualquier momento, sin justificarlo. El acceso se corta de inmediato sin terminar la relación ni afectar al titular.
8. La suplencia caduca automáticamente en su fecha de fin aunque nadie ejecute otra acción.
9. Mi decisión y cualquier terminación quedan en el historial; reintentar no las duplica.

> **Alcance de la primera entrega (`TECH-28`).** Acepto o rechazo una sola vez. La
> aceptación queda en el historial; el rechazo todavía no aparece en él (criterio 9).

### HU-SP-020 — Terminar una relación profesional

**Como** persona
**quiero** terminar mi relación con una organización
**para** dejar de compartir mi entrenamiento con ella.

`E-SP-02` · imprescindible

**Criterios**

1. El efecto es inmediato: no hay preaviso ni período de gracia.
2. La organización deja de ver cualquier dato mío producido desde ese momento.
3. La organización conserva una vista congelada de lo que ya le había compartido, hasta el instante del corte, y para consultarla necesita un caso justificado y acotado.
4. Nada de lo que registre después es visible para ella, nunca.
5. Conservo mi Fitness ID y todo mi historial.
6. Mi programa asignado queda pausado y esperando **mi** decisión, no la de nadie más.
7. Declarar un motivo es opcional.
8. Si algo falla durante la terminación, no queda a medias: o se aplica completa o no se aplica.

> **Alcance de la primera entrega (`TECH-28`).** Terminar es inmediato y no se puede hacer
> dos veces. El criterio 6 todavía no aplica: un gimnasio aún no puede asignarme un
> programa, así que no hay programa que pausar.

---

## E-SP-03 · Perfil fitness, cuerpo y salud

### HU-SP-021 — Declarar mi contexto de entrenamiento

**Como** persona
**quiero** declarar mis objetivos, disciplinas, experiencia, disponibilidad y equipamiento
**para** que mi entrenamiento se ajuste a mi realidad.

`E-SP-03` · imprescindible

**Criterios**

1. Lo que declaro queda marcado como declarado por mí.
2. Mi declaración **no se sobrescribe** con la observación de un profesional ni con un cálculo del sistema: las tres pueden coexistir.
3. Declarar algo no lo convierte en verificado.
4. Puedo declarar sin conexión y se sincroniza después.
5. Solo se me permiten atributos del catálogo de perfil; no es un campo libre.

### HU-SP-022 — Corregir algo que declaré

**Como** persona
**quiero** corregir un dato que declaré
**para** mantener mi perfil al día.

`E-SP-03` · importante

**Criterios**

1. Puedo corregir cualquier cosa que yo haya declarado.
2. El valor anterior no se destruye: queda como historia con el motivo del cambio.
3. No puedo editar la observación de un profesional; para eso existe el flujo de propuesta en sentido contrario.
4. Dos correcciones seguidas producen dos versiones ordenadas; ninguna se pierde.

### HU-SP-023 — Ver mi perfil fitness

**Como** persona
**quiero** ver mi perfil completo
**para** entender qué sabe de mí la plataforma.

`E-SP-03` · imprescindible

**Criterios**

1. Veo **todo lo mío**: lo que declaré, lo que observó un profesional, lo que midió un dispositivo, lo que calculó el sistema y lo que fue verificado.
2. Veo categorías que ninguna organización puede ver.
3. Cuando hay varias versiones de un dato, el perfil me explica cuál está mostrando y por qué.
4. Las alternativas no se ocultan ni se borran.

### HU-SP-024 — Ver todas las versiones de un dato de mi perfil

**Como** persona
**quiero** consultar el historial de un atributo concreto
**para** ver quién dijo qué y cuándo.

`E-SP-03` · importante

**Criterios**

1. Veo las afirmaciones que coexisten sobre ese atributo.
2. De cada una veo su origen, quién la capturó, con qué método y si está verificada, como cosas separadas.
3. Una observación profesional nunca aparece presentada como si la hubiera declarado yo.

### HU-SP-025 — Registrar una medición o foto de progreso corporal

**Como** persona que sigue su evolución física
**quiero** registrar medidas, composición o fotos
**para** ver mi progreso en el tiempo.

`E-SP-03` · importante

**Criterios**

1. Esta información es una categoría aparte: que un profesional vea mis cargas de entrenamiento no significa que vea mi peso.
2. Las fotos se guardan sin metadatos de ubicación ni de dispositivo, y eso lo hace el servidor, no mi teléfono.
3. Si no se pueden quitar esos metadatos, la foto no se guarda.
4. Solo se comparte la foto que yo elijo; mi galería nunca se expone.
5. Puedo registrar sin conexión y la imagen sube al recuperar la red.

### HU-SP-026 — Ver mi progreso corporal

**Como** persona
**quiero** consultar mis mediciones y fotos
**para** comparar mi evolución.

`E-SP-03` · importante

**Criterios**

1. Veo mis registros ordenados por fecha de medición.
2. Los enlaces a mis fotos son temporales y no se pueden adivinar ni compartir por accidente.

### HU-SP-027 — Eliminar un registro de progreso corporal

**Como** persona
**quiero** eliminar una medición o una foto
**para** quitar algo que no quiero conservar.

`E-SP-03` · importante

**Criterios**

1. Eliminar un dato mío no revoca ningún permiso: son cosas distintas.
2. Un profesional que ya lo vio conserva el registro de que lo vio, pero no el dato.
3. Si la imagen no se puede borrar del almacenamiento, no se me reporta como eliminada: el proceso sigue intentándolo.
4. La eliminación no se confirma desde mi teléfono: necesita conexión.

### HU-SP-028 — Declarar dolor, lesión o limitación

**Como** persona con una molestia o restricción
**quiero** declararla
**para** que mi entrenamiento la tenga en cuenta.

`E-SP-03` · importante

**Criterios**

1. Es la categoría más protegida de todas: solo la ve quien tenga ese permiso específico.
2. Si registro dolor dentro de una sesión, ese dolor sigue siendo contexto de salud: permanece oculto aunque la sesión sí sea visible.
3. Esto no es historia clínica: no se me piden diagnósticos, laboratorios ni documentos médicos.
4. Solo puedo declarar tipos del catálogo reducido de V1: dolor, limitación y recuperación.
5. Puedo declarar sin conexión.

### HU-SP-137 — Ver mi Fitness ID

**Como** persona que entrena
**quiero** ver en un solo lugar quién soy entrenando, lo que he hecho y quién lo ve
**para** tener mi historia conmigo, entrene donde entrene.

`E-SP-03` · importante · HU-SP-008, HU-SP-030

**Criterios**

1. En Perfil está mi tarjeta, y al tocarla se abre «Mi Fitness ID», con la misma tarjeta. Dice mi nombre, mi usuario y una línea: mi número de Founding Member; si no lo tengo, desde qué mes entreno; y antes de mi primera sesión, «Empieza hoy». No lleva foto, cifras ni gráficas.
2. Debajo veo mi objetivo, mi ritmo, mis sesiones y cuánto tiempo llevo entrenando. El ritmo es el promedio por semana de las últimas ocho semanas, o de las que han pasado desde mi primera sesión si son menos.
3. Lo que no dije o no tengo no aparece: ni vacío, ni con un guion, ni en cero.
4. Veo mis marcas: de cada ejercicio, mi mejor carga, en cuál empecé y cuánto he subido. Están de la más alta a la más baja; veo tres y puedo abrirlas todas. Un calentamiento no es una marca, y una serie sin peso tampoco.
5. Cuenta todo lo que entrené y terminé, también lo que traje de otras apps, sin importar de cuál. Lo anulado no cuenta, y deshacer una importación quita lo suyo de todas las cifras.
6. **Las cifras y las marcas son de todo mi historial, en Gratis y en Pro.** «Todas tus sesiones» abre el historial, que conserva el límite de mi plan.
7. Veo quién lo ve: cada gimnasio con lo que le comparto, y quién fue la última persona que abrió algo mío. Si no comparto nada con nadie, dice «Solo tú».
8. Si dejé un gimnasio y todavía conserva algo, lo dice y desde ahí se lo puedo quitar (`HU-SP-031`).
9. Antes de mi primera sesión, en vez de cifras en cero tengo dos caminos: registrar mi primera sesión o traer mi historial.
10. Desde ahí puedo cambiar mi nombre, mi usuario y mi perfil fitness.
11. Si una parte no carga, veo las demás y esa parte me deja intentarlo otra vez.
12. Solo yo lo veo. Ninguna parte de «Mi Fitness ID» es un enlace que otra persona pueda abrir.

> **Implemented as (TECH-469, TECH-470).** `OP-EXE-033` adds up the training; who she is comes
> from `OP-IDN-012`, her goal from `OP-IDN-013`, what she shares from `OP-PRV-013` and who opened it
> from `OP-PRV-015`. The card is `IdentityCard`, of the design system (TECH-468).

---

## E-SP-04 · Mis datos y quién los ve

La relación y los grants se deciden dentro de la misma confirmación, pero son
decisiones distintas. **Aceptar la relación no concede por sí solo ninguna
categoría.** Veo antes cada scope, su finalidad, versión y nivel de acceso, y
acepto o rechazo cada uno de forma independiente.

Después, el profesional que me atiende puede **pedirme** algo más (`HU-SP-134`).
Pedirlo no le da nada: decido yo, permiso por permiso, y mientras no responda
todo sigue como estaba.

Lo que conservo es lo importante: puedo **quitar** una categoría cuando quiera y
**esconder** una sesión concreta.

### HU-SP-029 — Ver qué voy a compartir antes de aceptar

**Como** persona a la que un gimnasio invita
**quiero** ver exactamente qué información va a ver de mí
**para** decidir con eso claro.

`E-SP-04` · imprescindible

**Criterios**

1. Antes de aceptar veo, categoría por categoría, qué van a poder ver: mi entrenamiento, mi historial anterior, mis medidas, mi contexto de salud, mi alimentación.
2. De cada categoría veo qué incluye y qué **no** incluye.
3. Lo que se me presentó queda guardado tal como lo vi. Si mañana cambian las definiciones, a mí me sigue aplicando la que acepté.
4. De cada categoría veo la finalidad, la versión del contrato y si se solicita lectura o contribución.
5. Acepto o rechazo cada categoría de forma independiente. **Aceptar la relación no autoriza automáticamente ninguna.**
6. Puedo confirmar todas mis decisiones en una sola acción; que la confirmación sea única no convierte los scopes en una autorización global.

### HU-SP-030 — Ver todo lo que comparto y con quién

**Como** persona con relaciones con gimnasios
**quiero** un panel con todo lo que estoy compartiendo
**para** controlarlo en un solo lugar.

`E-SP-04` · imprescindible

**Criterios**

1. Por cada gimnasio veo qué categorías comparto y desde cuándo.
2. Desde aquí quito lo que quiera, categoría por categoría.
3. Veo también los gimnasios con los que terminé y qué conservan de lo que compartí.
4. A los 12 meses se me recuerda revisar esto. Si no respondo **no se corta nada**: es un recordatorio, no un vencimiento.

> **Alcance de la primera entrega (`TECH-29`).** «Lo que compartes», desde mi perfil, me
> muestra por cada gimnasio qué categorías comparto, cuáles rechacé y cuáles quité, y desde
> cuándo. Los gimnasios con los que terminé aparecen con lo que conservan, y eso también lo
> puedo quitar. El recordatorio a los 12 meses (criterio 4) todavía no está construido:
> espera a los avisos.

### HU-SP-031 — Dejar de compartir una categoría

**Como** persona que compartió información
**quiero** revocar ese permiso cuando quiera
**para** cortar el acceso sin perder mi propio historial.

`E-SP-04` · imprescindible

**Criterios**

1. Revoco cada permiso por separado; revocar uno no afecta a los demás.
2. La organización deja de ver esa categoría **de inmediato**, sin ninguna demora tolerada.
3. Revocar no borra nada mío: los datos siguen en mi Fitness ID.
4. Los registros de quién accedió antes se conservan como evidencia; lo que desaparece es el acceso.
5. Un permiso revocado nunca se reactiva: volver a compartir exige un consentimiento nuevo.
6. Si la organización tenía abierta una consulta del historial de una relación terminada, queda cerrada.
7. Si el sistema no puede garantizar que todo lo derivado dejó de ser legible, la revocación no se reporta como hecha: se reintenta.

> **Alcance de la primera entrega (`TECH-29`).** Quito una categoría a la vez, después de
> confirmarlo, y el corte es inmediato: nada guarda una copia de mis permisos que tarde en
> enterarse. El historial de la relación dice cuándo dejé de compartirla. El criterio 6
> todavía no aplica: las consultas del historial de una relación terminada aún no existen,
> así que no hay ninguna que cerrar. Al gimnasio no se le avisa.

### HU-SP-134 — Decidir lo que un gimnasio me pide después

**Como** persona que ya tiene una relación con un gimnasio
**quiero** decidir yo cuando me piden compartir algo más
**para** que nadie amplíe lo que ve de mí sin que yo lo acepte.

`E-SP-04` · imprescindible

**Criterios**

1. Veo quién me lo pide, qué categoría y en qué nivel, con la misma claridad que en la invitación: qué incluye, para qué y si es lectura o también cambios a mi plan.
2. Si ya comparto esa categoría en lectura, veo que lo que me piden es **subir el nivel**, no empezar a compartirla.
3. Respondo cada permiso por separado, con un «Sí» o un «No» que elijo yo: **ninguno viene marcado**, y no puedo confirmar hasta haber respondido todos. Confirmo todas mis respuestas en una sola acción.
4. **Mientras no responda, no cambia nada.** No responder nunca cuenta como aceptar.
5. Si digo que no, lo que ya compartía sigue igual: rechazar un nivel más alto no me quita la lectura.
6. Si digo que sí a un nivel más alto, el permiso que ya tenía sube. Si digo que sí a una categoría nueva, empieza a compartirse desde ese momento.
7. Una solicitud que no respondo en siete días vence sola.
8. Si rechazo algo, no me lo vuelven a pedir durante treinta días.
9. Lo que acepté aquí lo puedo quitar después como cualquier otro permiso (`HU-SP-031`).
10. Mi respuesta queda guardada con el texto exacto que se me presentó.
11. Si dije que no, **puedo cambiarlo por un sí** mientras la solicitud siga viva (siete días desde que me la pidieron) y la relación siga activa. Vale lo mismo que haberlo aceptado la primera vez, y quedan guardadas mis dos respuestas. Un sí no lo cambio aquí: lo quito como cualquier otro permiso (`HU-SP-031`).

> **Implemented (TECH-452).** `GET /space/v1/scope-requests` (`OP-PRV-028`) and `POST
> /space/v1/scope-requests/{scopeRequestId}/decision` (`OP-PRV-029`). In Space a request
> that waits is a row on «Hoy» and on «Tus gimnasios», and its screen takes an answer per
> category and one confirmation. No notice reaches her phone: the request waits until she
> opens Space. Seven and thirty days are defaults of the build, not yet a product decision.
>
> **Amended by TECH-454 (owner's order, 2026-12-26).** Criterion 3 said «lo que no acepto
> queda rechazado», and the screen arrived with «No» chosen: the first request made in
> production was declined eighteen seconds after it was asked, by confirming without
> choosing, and nothing could undo it. Now no category arrives answered, the button stays
> off until each has an answer, and the database refuses a first answer that leaves one out.
> Criterion 11 is new: a request she answered with a no stays on «Tus gimnasios» until it
> lapses and opens on those noes. Migration
> `20270119090000_her_no_may_become_a_yes_while_the_request_lives.sql`; no new operation.

### HU-SP-032 — Ocultar una sesión propia para una organización

**Como** persona con más de una relación
**quiero** ocultar una sesión concreta para una organización
**para** compartir mi historial sin exponer todo lo que entreno por mi cuenta.

`E-SP-04` · imprescindible

**Criterios**

1. Puedo ocultar una sesión para una organización y dejarla visible para otra.
2. La ocultación aplica a **toda la organización**, no solo al coach actual, y sobrevive a un cambio de profesional.
3. La sesión oculta no aparece en el detalle, ni en los conteos, ni en las gráficas, ni como un hueco en una lista: no se puede deducir que existe.
4. Ocultar no borra la sesión de mi historial.
5. Ocultar no deshace lo que alguien ya vio legítimamente.
6. **No** puedo ocultar una sesión que se produjo dentro de esa misma relación. La protección es de **base de datos**: un guardián rechaza la fila si la sesión pertenece a esa relación, así que la regla no depende de que la aplicación la recuerde.

### HU-SP-033 — Volver a compartir una sesión oculta

**Como** persona
**quiero** revertir una ocultación
**para** volver a mostrar una sesión que había escondido.

`E-SP-04` · imprescindible

**Criterios**

1. En una relación activa puedo volver a compartirla hacia adelante.
2. Revertir no genera accesos al pasado.
3. Si la relación ya terminó, volver a compartir **no amplía** lo que la organización puede ver: la ventana congelada solo puede reducirse.
4. Una relación nueva no hereda mis preferencias: exige su propia decisión.

### HU-SP-034 — Ver qué sesiones tengo ocultas

**Como** persona
**quiero** consultar mis ocultaciones
**para** recordar qué escondí y a quién.

`E-SP-04` · imprescindible

**Criterios**

1. Solo yo veo mis ocultaciones.
2. Ninguna organización puede consultarlas ni deducirlas comparando conteos.

### HU-SP-035 — Pedir que se eliminen mis datos

**Como** persona
**quiero** solicitar la eliminación de categorías concretas o de mi cuenta completa
**para** ejercer mi derecho sobre mi información.

`E-SP-04` · después

**Criterios**

1. Declaro el alcance: categorías específicas o toda la cuenta.
2. Cada categoría se resuelve por su propia política: eliminar, anonimizar de forma irreversible, o conservar de forma restringida con una finalidad y un plazo.
3. Nada se resuelve marcando un dato como borrado y dejándolo ahí.
4. Anonimizar significa que no se puede volver atrás; cifrar o cambiar el identificador no cuenta.
5. Si un dato está retenido por una obligación, se me informa como suspendido, con el motivo y hasta cuándo.
6. El plazo objetivo de resolución es de 30 días.

> **Alcance de la primera entrega (`TECH-398`).** Solo la cuenta completa, y de inmediato tras confirmar dos veces. Se eliminan salud, cuerpo, nutrición y entrenamiento; se anonimiza mi identidad; se conservan de forma restringida, sin mi identidad y por 10 años, los pagos y lo que los sostiene y la prueba de lo que autoricé. No puedo borrarla mientras sea dueña de una organización. Si pago Pro en App Store o Google Play, antes de confirmar se me avisa que la tienda sigue cobrando hasta que lo cancele allí; el aviso no impide borrarla. Las categorías sueltas quedan para una entrega siguiente.
>
> **Desde `TECH-410`**, mi cuenta borrada no vuelve a abrirse con mi usuario mientras el proveedor de identidad lo borra: la API responde `403 account-closed`, y una sesión que siguiera abierta en otro teléfono se cierra con el aviso de cuenta borrada.

### HU-SP-036 — Seguir el estado de mi solicitud de eliminación

**Como** persona que pidió la eliminación de sus datos
**quiero** ver cómo se resolvió cada parte
**para** saber qué se eliminó, qué se anonimizó y qué se conservó.

`E-SP-04` · después

**Criterios**

1. Veo la resolución **por categoría**, no un estado global.
2. De lo que se conserva veo con qué finalidad y hasta cuándo.
3. Lo suspendido por una obligación aparece como suspendido, con motivo y vigencia.

### HU-SP-138 — Ver quién ha abierto mis datos

**Como** persona que comparte sus datos
**quiero** ver quién abrió algo mío, qué fue y cuándo
**para** saber que se usa como yo lo autoricé.

`E-SP-04` · importante · HU-SP-030

**Criterios**

1. Veo cada lectura de mis datos hecha por otra persona o por el asistente en los últimos 24 meses, lo más reciente primero y agrupada por día. Mis propias lecturas no están.
2. Cada línea dice quién, qué abrió y a qué hora, en la hora de mi teléfono.
3. Cada categoría tiene el mismo nombre que en «Lo que compartes», nunca un código.
4. Lo que una misma persona abrió en el mismo minuto es una sola línea que nombra todo lo que abrió.
5. Un intento rechazado se distingue de una lectura: «Intentó abrir tu historial previo».
6. El asistente aparece con su nombre, para qué leyó, qué leyó y, si fue para un profesional, de qué gimnasio (`HU-SP-128`).
7. Si entró alguien del equipo de Allfit One, dice que es del equipo y cómo se llama.
8. Al final veo quién puede abrirlo, con cada gimnasio y desde cuándo, y desde ahí llego a «Lo que compartes».
9. Si nadie ha abierto nada, lo dice.
10. Es gratis siempre: no tiene candado ni ofrece Pro.

> **Implemented as (TECH-471).** It reads `OP-PRV-015`, which existed since STUDIO-76 with no
> screen in Space.

### HU-SP-139 — Descargar mi historial de entrenamiento

**Como** persona que entrena
**quiero** llevarme un archivo con todo lo que he entrenado
**para** que sea mío también fuera de Allfit.

`E-SP-04` · importante · HU-SP-137

**Criterios**

1. Desde «Mi Fitness ID» descargo un archivo CSV con todas mis series, también las que traje de otras apps.
2. **Trae todo mi historial, en Gratis y en Pro.** No hay una parte que solo salga pagando.
3. Antes de descargar veo cuántas sesiones y cuántas series trae.
4. El archivo es mío y solo yo lo puedo pedir. Ningún gimnasio lo descarga.
5. Si no he entrenado, no se me ofrece.

> **Not built.** TECH-472 and TECH-473, with `OP-EXE-034`.

---

## E-SP-05 · Agenda y asignaciones

### HU-SP-037 — Ver qué tengo que entrenar

**Como** persona con entrenamiento asignado o propio
**quiero** ver mis sesiones planificadas de los próximos días
**para** saber qué me toca hoy sin buscarlo en varias pantallas.

`E-SP-05` · imprescindible

**Criterios**

1. Veo mis sesiones planificadas dentro del rango de fechas que consulte.
2. Todo se muestra en **mi** zona horaria, no en la de la organización que me asignó el programa.
3. Distingo si una sesión la administra un profesional, si viene de un programa que me asigné yo, o si quedó pausada.
4. Las sesiones de una asignación que quedó sin profesional aparecen como **pausadas**, nunca como incumplidas.
5. Puedo consultar la agenda ya descargada aunque esté sin conexión.

### HU-SP-038 — Ver el detalle de un programa asignado

**Como** persona con un programa asignado
**quiero** ver de dónde viene y en qué estado está
**para** entender quién lo administra.

`E-SP-05` · imprescindible

**Criterios**

1. Veo la versión exacta que me asignaron, los ajustes personales que se le hicieron, qué organización lo creó y si sigue administrado.
2. Puedo ver esto **incluso después** de terminar la relación: es el registro de lo que se me prescribió.

### HU-SP-039 — Leer el contenido exacto que me asignaron

**Como** persona con un programa asignado
**quiero** leer completo el contenido que voy a ejecutar
**para** saber qué tengo que hacer.

`E-SP-05` · imprescindible

**Criterios**

1. Leo íntegra la versión que me asignaron, aunque pertenezca a una organización.
2. Eso no me da acceso al resto del catálogo de esa organización.
3. El contenido no cambia por debajo: si la organización publica una versión nueva, la mía sigue siendo la que me asignaron.

### HU-SP-040 — Asignarme un programa por mi cuenta

**Como** persona que entrena sola
**quiero** asignarme un programa
**para** tener una estructura sin depender de un profesional.

`E-SP-05` · imprescindible

**Criterios**

1. Puedo asignarme un programa propio o uno global publicado.
2. **Al tomar un programa de Allfit me queda una copia mía.** Lo que Allfit publique después no me toca, y lo que yo cambie no le toca a nadie más. El programa aparece entre los míos porque lo es, no porque se lo esté tomando prestado.
3. **Mi agenda existe desde el momento en que me asigno el programa, no cuando un proceso corra más tarde.** Si el programa termina, queda creada entera ahí mismo. Si no termina no hay un «entera» que crear, así que queda creada la semana en la que lo tomo, y cada semana siguiente aparece completa cuando abro la agenda para verla: nunca la estoy esperando, y nunca depende de que algo haya corrido por su cuenta.
4. **Mi agenda se organiza por semanas de calendario**, de lunes a domingo. La semana 1 del programa es la semana en la que lo tomo, así que empezar un viernes deja esa semana corta: lo que no alcance no se arrastra.
5. Nadie administra esta asignación: no tiene profesional a cargo.
6. Ninguna organización la ve, salvo que yo comparta explícitamente esa categoría.
7. Si se solapa con otro programa activo, se me advierte pero no se me bloquea.
8. *Añadido el 1 de enero de 2027 (TECH-428).* **Si tomo un programa mientras sigo otro mío, se me pregunta «¿Lo cambias?»** antes de hacer nada: veo cuál sale y cuál entra, y lo cambio en un solo paso. Cambiar uno por otro no depende de mi plan y no me lleva a Pro. Si mi plan me deja seguir varios, también puedo «Llevar los dos». El programa de un gimnasio nunca es el que sale: no es mío para terminarlo.
9. *Añadido el 1 de enero de 2027 (TECH-428).* **Cambiar de programa no borra lo que entrené**: se queda en mi historial. Salen de mi agenda las sesiones que no hice. Si el que sale era una copia de Allfit que nunca toqué, se va con sus rutinas, igual que al eliminarlo (`HU-SP-106`); si lo escribí yo, o le cambié algo a él o a una de sus rutinas, sólo dejo de seguirlo y sus rutinas siguen entre las mías.
10. *Añadido el 1 de enero de 2027 (TECH-428).* **Un programa termina** cuando tiene fecha de fin y ni esta semana ni las que siguen me guardan una sesión por hacer. Un programa terminado no ocupa lugar en mi plan. **Lo puedo repetir**: empieza otra vez desde su primera semana sobre la misma copia, sin que aparezca dos veces en mi lista, y lo que hice la primera vez sigue en mi historial.
11. *Añadido el 1 de enero de 2027 (TECH-429).* **Un programa mío que no estoy siguiendo no se pierde**: está en Entrenamiento, en «Programas guardados», y lo retomo desde ahí. Ahí quedan el que dejé al cambiar por otro, el que mi plan no me dejó empezar y el que tengo en borrador, que se abre para seguir escribiéndolo. También lo puedo duplicar o eliminar; al eliminarlo desde ahí sus rutinas se quedan. La copia de un programa de Allfit que dejé sin tocar no está ahí: la vuelvo a tomar del catálogo.

### HU-SP-041 — Decidir qué pasa con mi plan cuando termina la relación

**Como** persona cuya relación terminó
**quiero** decidir si continúo con el programa por mi cuenta o lo termino
**para** no perder mi entrenamiento por un cambio de profesional.

`E-SP-05` · imprescindible

**Criterios**

1. La decisión es **solo mía**: ninguna organización puede tomarla.
2. Si continúo, sigo con el mismo programa y los mismos ajustes: no se copia ni cambia de versión.
3. Si lo termino, solo se cancelan las sesiones futuras que no empecé; lo que ya ejecuté permanece.
4. Mientras no decida, el programa no me genera sesiones, ni recordatorios, ni incumplimiento.
5. Ninguna organización nueva hereda la administración de este programa.

---

## E-SP-06 · Contenido de entrenamiento personal

### HU-SP-042 — Crear una plantilla de sesión propia

**Como** persona que arma su propio entrenamiento
**quiero** crear una plantilla de sesión
**para** reutilizarla sin volver a escribirla.

`E-SP-06` · importante

**Criterios**

1. La plantilla es mía; ninguna organización es dueña de ella.
2. La plantilla existe como identidad estable antes de que yo publique nada.
3. En fuerza la interfaz puede llamarla "rutina"; el concepto sigue siendo plantilla de sesión.

### HU-SP-043 — Editar el borrador de mi plantilla

**Como** persona
**quiero** editar mi plantilla mientras la construyo
**para** ajustarla hasta que quede bien.

`E-SP-06` · importante

**Criterios**

1. Solo el borrador es editable.
2. Un borrador no puede usarse en un programa ni asignarse: primero hay que publicarlo.
3. Los objetivos de cada paso deben corresponder al tipo de actividad; si no, no se acepta.
4. Este trabajo requiere conexión: no hay modo local para editar contenido.
5. *Enmendado el 29 de septiembre de 2026 (`ADR-033`).* **Al planificar no se pide esfuerzo.** El esfuerzo es lo que se siente al hacer la serie, así que se registra mientras entreno (`HU-SP-055` criterio 8), no cuando armo la rutina.
6. *Añadido el 30 de diciembre de 2026 (TECH-459).* Al buscar qué ejercicio añadir, mantener uno presionado me lo muestra en movimiento, con lo que trabaja y lo que necesita, mientras no suelte. Soltar no lo elige.

### HU-SP-102 — Retomar el borrador que dejé a medias

**Como** persona
**quiero** volver a la rutina que estaba armando
**para** no empezar de cero cada vez que salgo de la pantalla.

`E-SP-06` · imprescindible

**Criterios**

1. Al volver a crear una rutina, si tengo un borrador sin publicar, se abre ese.
2. Lo que veo es lo que guardé: el nombre, los ejercicios y sus series.
3. **La pantalla no escribe nada hasta haber cargado.** Un editor que se abre vacío sobre un borrador existente y guarda solo reemplaza mi trabajo con nada.
4. Si el borrador no se puede cargar, se me dice, y no se guarda encima.

### HU-SP-103 — Descartar una rutina que no quiero

**Como** persona
**quiero** decidir al salir si guardo o descarto lo que llevaba
**para** no acumular borradores que nunca voy a terminar.

`E-SP-06` · imprescindible

**Criterios**

1. Al salir de una rutina con nombre pero sin publicar, elijo entre guardarla como borrador o descartarla.
2. Descartar la retira de mi contenido; no aparece más en mis rutinas.
3. Una rutina ya publicada **también se descarta**, y los programas míos que la usaban se republican sin ella; lo que ya entrené con ella no cambia, y un programa sin fecha de fin sigue sin tenerla.
4. Descartar dos veces la misma rutina no es un error.

### HU-SP-107 — Retomar el programa que dejé a medias

**Como** persona
**quiero** que al volver a «programa nuevo» aparezca lo que llevaba
**para** no empezar de cero cada vez que salgo de la pantalla.

`E-SP-06` · imprescindible

**Criterios**

1. Si dejé un programa sin publicar, al entrar a crear uno aparece ese con lo que llevaba.
2. Si no dejé ninguno, empiezo en blanco.
3. Un programa descartado no se retoma.
4. Nunca se retoma el de otra persona.

### HU-SP-106 — Descartar un programa que no quiero

**Como** persona
**quiero** decidir al salir si guardo o descarto el programa que llevaba
**para** no acumular programas a medias que nunca voy a usar.

`E-SP-06` · imprescindible

**Criterios**

1. Al salir de un programa con nombre pero sin publicar, elijo entre guardarlo como borrador o descartarlo.
2. Descartar lo retira de mi contenido y deja de ofrecerse para retomar.
3. Un programa ya publicado no se descarta por esta vía: hay asignaciones que dependen de él. Eliminarlo es otro acto, y lo dicen los criterios siguientes.
4. Descartar dos veces el mismo programa no es un error.
5. Un programa publicado **sí lo puedo eliminar**, desde su menú, y antes se me confirma diciéndome qué se lleva.
6. Eliminarlo lo saca de mi biblioteca y de mi agenda: deja de aparecer entre mis programas y desaparecen las sesiones que no llegué a entrenar.
7. Si lo pido, **se eliminan también sus rutinas**, salvo las que esté usando otro programa mío: esas se quedan, y la confirmación me dice cuáles y por qué.
8. **Lo que ya entrené se conserva**, entero y en mi historial. Eliminar un programa no borra ni un entrenamiento.

### HU-SP-110 — Duplicar un programa que ya tengo

**Como** persona
**quiero** partir de un programa que ya tengo para armar el siguiente
**para** no volver a escribir la semana entera por cambiarle dos cosas.

`E-SP-06` · importante

**Criterios**

1. Duplicar un programa me deja un **borrador** con la misma semana y la misma duración que el original: empiezo donde el otro terminó.
2. La copia se llama «<Nombre> - Copia», para distinguirla del original sin abrirla.
3. Hasta que la publico **no existe para nadie más**: no se me asigna, no aparece en mi agenda y no hay ninguna sesión planificada contra ella.
4. Si salgo sin terminarla, elijo entre guardarla como borrador o descartarla, igual que con un programa nuevo (`HU-SP-106`).
5. Un programa que tomé de Allfit también se duplica, y **esa copia sí la puedo editar**.
6. Mis rutinas no se duplican con él: la copia usa las mismas, y mi biblioteca no crece por copiar un programa.

### HU-SP-104 — Definir mis series una por una

**Como** persona
**quiero** decir qué hace cada serie de un ejercicio
**para** que la rutina describa lo que realmente voy a entrenar.

`E-SP-06` · imprescindible

**Criterios**

1. Cada ejercicio se abre y puedo poner cuántas series, con cuántas repeticiones y con qué carga.
2. Cada serie tiene un tipo: normal, calentamiento, al fallo o descendente. Al entrenar la sesión me propone ese tipo y puedo cambiarlo (`HU-SP-055` criterio 9).
3. Una serie al fallo no lleva número de repeticiones, porque el número es el que salga.
4. Puedo elegir el descanso entre series del ejercicio.
5. Puedo poner el peso de cada serie, y elegir si lo digo en kilos o en libras para ese ejercicio.
6. Una serie sin peso dicho se queda sin peso: cero es una carga que alguien quiso poner, no una ausencia.

### HU-SP-105 — Encadenar dos ejercicios en superserie

**Como** persona
**quiero** encadenar un ejercicio con el siguiente
**para** hacerlos seguidos sin descanso entre medias.

`E-SP-06` · importante

**Criterios**

1. Puedo encadenar con cualquier ejercicio de la rutina; el que elijo queda al lado de este.
2. Una cadena puede tener más de dos: encadenar con uno que ya está en una cadena entra en esa cadena.
3. La rutina muestra qué ejercicios están encadenados y en cuál, con la misma marca y el mismo color.
4. El descanso de una cadena se aplica al terminarla, no entre sus ejercicios.
5. Puedo salir de una cadena sin perder mis series, y los que quedan siguen encadenados si todavía son dos.
6. Reordenar la rutina nunca deshace una cadena: se mueve entera y nada puede caer dentro de ella.

### HU-SP-108 — Ponerle portada a mi programa — retirada

Pedía elegir cómo se ven las rutinas de un programa: la figura de los músculos, uno de
treinta y dos iconos, o fotografía. Se construyó entera y se retiró el 22 de septiembre
de 2026, por la misma razón que retiró a `HU-SP-109` y una más.

**La fotografía ganó sola.** Cuando las tres opciones se pusieron una al lado de otra en
pantallas de verdad —el carrusel de Hoy, el catálogo, el detalle del programa—, ninguna
de las otras dos se eligió nunca: una fotografía dice de qué va la rutina antes de que
nadie lea el nombre, y un icono dice de qué va el programa, que es algo que el nombre del
programa ya dice.

**Y una opción que nadie cambia no es una opción, es una pregunta.** El estilo quedaba en
medio del editor de programa pidiendo una decisión cuyo resultado era siempre el mismo.
Ahora no se elige: toda rutina lleva su fotografía y su reverso, y una rutina que todavía
no dice qué trabaja se reconoce por su letra, como se reconocía antes de que esto
existiera.

Lo que se conserva es lo único que la historia probó que valía: que la imagen la decide
**el contenido y no la persona**, y que la elige el programa y no cada rutina, para que la
semana se lea como una semana. Eso no era una opción; era la regla de debajo.

### HU-SP-109 — Poner una foto mía de portada — retirada

Pedía elegir una foto de la galería y usarla como portada. Se construyó entera y se
retiró el 19 de septiembre de 2026: **nadie iba a hacerlo**. Una portada sirve para
reconocer una rutina entre seis, y para eso la figura de los músculos y el icono ya
responden sin pedir nada. La razón entera está en la segunda revisión de `ADR-031`.
`HU-SP-108` conservó entonces la fotografía como tercera opción —elegida por el contenido
y no por la persona— y se retiró a su vez tres días después, cuando quedó claro que era la
única que alguien elegía.

### HU-SP-044 — Publicar una versión de mi plantilla

**Como** persona
**quiero** publicar mi plantilla
**para** poder usarla en un programa.

`E-SP-06` · importante

**Criterios**

1. Al publicar, la versión queda fija y no se edita nunca más; para corregir se publica otra.
2. Publicar una versión nueva **no** cambia por sí sola los programas que ya usaban la anterior.
3. Si el borrador está incompleto, se me dice exactamente qué falta.
4. Publicar dos veces el mismo contenido no crea dos versiones.
5. **Si la plantilla está en un programa que sigo, se me pregunta si quiero usar los cambios también ahí.** Si acepto, el programa publica su propia versión nueva; si no, sigue como estaba.

### HU-SP-045 — Partir de una versión anterior

**Como** persona
**quiero** crear un borrador a partir de una versión publicada
**para** hacer una variante sin empezar de cero.

`E-SP-06` · después

**Criterios**

1. El borrador nuevo conserva de dónde viene.
2. No puedo partir del contenido de una organización: en V1 no hay contenido compartido entre organizaciones.

### HU-SP-046 — Retirar una versión de mi plantilla

**Como** persona
**quiero** marcar una versión como retirada
**para** no volver a usarla en contenido nuevo.

`E-SP-06` · después

**Criterios**

1. Retirar impide **componer contenido nuevo** con esa versión.
2. No altera programas ya publicados, ni asignaciones activas, ni sesiones ya planificadas: el historial no se toca.

### HU-SP-047 — Crear y editar un programa propio

**Como** persona
**quiero** armar un programa combinando mis plantillas
**para** organizar varias semanas de entrenamiento.

`E-SP-06` · importante

**Criterios**

1. Cada posición del programa apunta a una **versión exacta** de plantilla, nunca a "la última".
2. No puedo componer con un borrador de plantilla.
3. Si uso versiones retiradas puedo seguir editando, pero al publicar se me advierte.
4. **No tengo que decir cuándo se acaba.** Un programa que armo yo no tiene fecha de fin mientras no le ponga una: lo que compongo se repite hasta que lo cambie. Es así de entrada, sin que yo active nada.
5. **Puedo ponerle un final si lo quiero**, y entonces el programa dura las semanas que compuse y se acaba cuando se acaban. Poner o quitar ese final cambia lo que voy a entrenar, así que es parte de lo que publico y no un ajuste de presentación.
6. Donde un programa con final me dice «8 semanas · 3 días por semana · 24 sesiones», uno sin final me dice **«Sin fecha de fin · 3 días por semana»**: no me inventa un total de sesiones que no existe.

### HU-SP-048 — Publicar una versión de mi programa

**Como** persona
**quiero** publicar mi programa
**para** poder asignármelo.

`E-SP-06` · importante

**Criterios**

1. Cada posición debe apuntar a una versión de plantilla publicada.
2. La versión publicada queda fija; adoptar una plantilla nueva exige publicar otra versión del programa.
3. Publicar necesita al menos una posición.
4. **Publicar un cambio no toca lo que ya entrené ni borra lo que me falta.** Cada sesión hecha o abierta se queda como está, en el orden en que las haya hecho, y las demás siguen pendientes con lo que diga la versión nueva.
5. *Añadido el 1 de enero de 2027 (TECH-429).* **Publicar un programa nuevo y empezarlo ocurren juntos**: o se guardan los dos, o ninguno. Publicar un cambio de uno que no sigo no lo empieza.
6. *Añadido el 1 de enero de 2027 (TECH-429).* **Si mi plan no me deja seguir otro programa, me lo dice antes de armarlo**, con el nombre del que saldría. Al guardar se me pregunta «¿Lo cambias?», igual que al tomar uno (`HU-SP-040` criterio 8). Vale también para el que dupliqué.
7. *Añadido el 1 de enero de 2027 (TECH-429).* **Si digo que no, o si mi plan lo rechaza, lo que armé queda como borrador** y se me dice la causa: nunca que falló la conexión.

### HU-SP-049 — Retirar una versión de mi programa

**Como** persona
**quiero** retirar una versión de mi programa
**para** no volver a asignármela.

`E-SP-06` · después

**Criterios**

1. Retirar impide asignaciones nuevas.
2. No cancela ni altera las asignaciones vigentes ni sus sesiones.

### HU-SP-050 — Ver mi contenido propio

**Como** persona que crea contenido
**quiero** ver mis plantillas y programas
**para** encontrar lo que ya construí.

`E-SP-06` · importante

**Criterios**

1. Veo mi contenido separando claramente borradores de versiones publicadas.
2. Solo veo lo mío: nunca contenido de una organización a la que no pertenezco.

---

## E-SP-07 · Registro de ejecución

### HU-SP-051 — Empezar una sesión planificada

**Como** persona con una sesión en la agenda
**quiero** empezarla
**para** registrar lo que voy haciendo.

`E-SP-07` · imprescindible

**Criterios**

1. Solo puedo empezar sesiones de un programa **mío**.
2. Si el programa quedó pausado por una relación terminada, no puedo empezar hasta decidir qué hacer con él.
3. Puedo empezar sin conexión y sincronizar después.
4. Si toco dos veces o se corta la red, sigo teniendo **un solo** intento, no dos.
5. **Puedo repetir una sesión que ya cerré.** Queda como otro intento en mi historial y no reemplaza al primero, que es el que cuenta para la semana.
6. Al empezar queda fijado con qué reglas se va a validar mi sesión, y esas reglas no cambian después.

### HU-SP-052 — Entrenar algo que no estaba planificado

**Como** persona que entrena por su cuenta
**quiero** registrar una sesión que no estaba en mi agenda
**para** que mi historial refleje todo lo que realmente hago.

`E-SP-07` · imprescindible

**Criterios**

1. Puedo registrar una sesión sin programa, sin relación y sin organización.
2. Por defecto es actividad autónoma: **ninguna organización la ve** salvo que yo comparta esa categoría.
3. Es el caso más frecuente de uso sin conexión y debe funcionar completamente offline.

### HU-SP-053 — Retomar una sesión que quedó a medias

**Como** persona a la que se le interrumpió el entrenamiento
**quiero** retomar donde estaba
**para** no perder lo registrado ni ensuciar mi historial.

`E-SP-07` · imprescindible

**Criterios**

1. Retomar **no crea otro intento**: continúo el mismo.
2. Se conservan las horas originales de inicio.
3. Una desconexión a mitad de sesión no puede multiplicar mis sesiones.
4. *Añadido el 23 de diciembre de 2026 (TECH-421).* **Una sesión abierta nunca queda fuera de mi alcance.** La retomo desde Hoy aunque sea de otra semana, de otro programa o una repetición de un entrenamiento viejo. Si intento repetir un entrenamiento con otro abierto, el aviso me lleva al que está abierto.

### HU-SP-054 — Abandonar una sesión

**Como** persona que no va a terminar su entrenamiento
**quiero** abandonarlo
**para** cerrarlo sin que cuente como cumplido.

`E-SP-07` · imprescindible

**Criterios**

1. Se conserva lo que alcancé a registrar.
2. Un intento abandonado nunca cuenta para adherencia.
3. Queda en mi historial: no desaparece.

### HU-SP-055 — Guardar resultados mientras entreno

**Como** persona con una sesión iniciada
**quiero** guardar mis series a medida que entreno
**para** no perder lo registrado si se corta la conexión.

`E-SP-07` · imprescindible

**Criterios**

1. Puedo registrar series, carga, repeticiones y esfuerzo percibido mientras entreno.
2. Sin conexión sigo registrando con normalidad y lo pendiente se sincroniza al recuperar la red.
3. Lo que aún no se ha sincronizado se muestra como no confirmado, nunca como guardado.
4. Si registro algo que no corresponde al tipo de actividad de la sesión, se me indica y no se acepta.
5. Un dato que no capturé queda vacío; nunca se convierte en cero.
6. Si registro dolor durante la sesión, se trata como contexto de salud y no lo ve nadie sin ese permiso, aunque la sesión sí sea visible.
7. Una sesión híbrida exige al menos dos bloques de familias distintas, con la transición explícita. La protección es de **base de datos**: al cerrar la sesión un guardián verifica que existan al menos dos familias, porque es una condición entre varios bloques y no se puede comprobar bloque por bloque.
8. **De cada serie puedo marcar cuánto me costó**, del 1 al 10, y no tengo que saberme la escala: al abrirla me explica qué significa cada número — un 8 es que quedaban dos repeticiones. Es opcional: una serie sin esfuerzo marcado no declara ninguno, que no es lo mismo que el mínimo.
9. **Cada serie dice de qué tipo fue**: normal, calentamiento, al fallo o descendente. La sesión abre cada serie con el tipo que pidió la rutina y yo lo cambio si hice otra cosa. Un calentamiento se registra pero no cuenta como trabajo: no suma a mis kilos levantados, a «La última vez» ni a las series de la semana.
10. **La sesión es mía una vez empezada**: puedo añadir un ejercicio, quitar uno, moverlo de lugar y encadenarlo en superserie con otro, aunque la rutina dijera otra cosa. Empieza con los ejercicios y las superseries de la rutina, y lo que cambio se queda aunque cierre la aplicación.
11. Una superserie son ejercicios seguidos: encadenar uno lo pone al lado del otro, y mover una superserie la mueve entera.
12. **Al marcar una serie empieza el descanso** que la rutina puso a ese ejercicio, con su cuenta atrás a la vista; si la rutina no dijo nada, cuenta 1 min 30 s, y sólo «Ninguno» no cuenta. Puedo sumarle o quitarle 15 segundos, o saltarlo, y marcar otra serie lo empieza de nuevo.
13. En una superserie también corre el descanso de cada ejercicio, y mientras corre me dice cuál sigue de la cadena.
14. **Puedo cambiar el descanso de un ejercicio desde la sesión**, y el cambio es de hoy: la rutina sigue con el suyo.
15. Si salgo de la aplicación o bloqueo el teléfono, me avisa cuando el descanso termina. Si no di permiso para avisos, la cuenta atrás sigue igual dentro de la sesión.
16. *Añadido el 18 de diciembre de 2026 (TECH-400).* **Lo que marco no se pierde aunque se corte la red o se cierre la aplicación.** Cada cambio queda primero en el teléfono y se envía solo, uno tras otro, reintentando cada vez más espaciado hasta que llega, sin pedirme nada. Si el servidor tiene una versión de la sesión que el teléfono no conocía, gana la del teléfono, que es lo último que marqué; solo deja de intentarlo si la sesión ya se cerró en otro lado. Lo pendiente se borra del teléfono al terminar o descartar la sesión, y al cerrar sesión, después del aviso de `HU-SP-003`.

### HU-SP-056 — Cerrar la sesión

**Como** persona que terminó de entrenar
**quiero** cerrar la sesión
**para** que quede registrada y cuente en mi progreso.

`E-SP-07` · imprescindible

**Criterios**

1. Al cerrar se valida lo que registré contra las reglas fijadas al empezar, y se me dice qué nivel de detalle alcancé.
2. Si falta un mínimo —por ejemplo, la cantidad lograda de una serie— **se me dice exactamente qué falta y la sesión queda abierta** para que la complete.
3. Puedo cerrar sin conexión y sincronizar después.
4. Cerrar dos veces no duplica la sesión ni el cumplimiento.
5. Como máximo una sesión cuenta como el cumplimiento de lo planificado; no se reparte entre varias.
6. Una sesión con datos incompletos no alimenta mi progreso como si estuviera completa.
7. Al guardar, la sesión me lleva a compartirla (`HU-SP-111`).

### HU-SP-111 — Compartir mi entreno

**Como** persona que acaba de entrenar
**quiero** ver lo que logré y poder compartirlo
**para** celebrarlo y que lo vean los míos.

`E-SP-07` · importante

**Criterios**

1. Al guardar un entreno veo «Compártelo» con tarjetas de lo que hice: el resumen de la sesión, los músculos que trabajé, qué número de entreno es y mi nombre con mi usuario.
2. **Si batí un récord, aparece su tarjeta**: qué movimiento, cuánto y cuánto era antes. Si no lo batí, esa tarjeta no sale. Un calentamiento nunca cuenta como récord, y la primera vez que hago un ejercicio tampoco.
3. Si llevo dos semanas o más entrenando sin saltarme ninguna, aparece mi racha. La semana en curso no la rompe hasta que termine.
4. Las tarjetas con foto usan la de mi rutina. Puedo cambiarla por una de mi galería, y **esa foto no sale de mi teléfono**.
5. Puedo guardar la imagen en mis fotos, copiarla, llevarla a mis historias de Instagram o mandarla a la aplicación que quiera.
6. «Terminar» me lleva a Hoy, y el entreno ya quedó guardado aunque no comparta nada.

---

## E-SP-08 · Historial, correcciones y progreso

### HU-SP-057 — Ver mi historial de sesiones

**Como** persona
**quiero** consultar todo lo que he entrenado
**para** tener mi historial completo en un solo lugar.

`E-SP-08` · imprescindible

**Criterios**

1. Veo **todo lo mío**: intentos abandonados, sesiones anuladas, sesiones que oculté a terceros, observaciones que me dejó un profesional y el historial de correcciones.
2. Puedo consultar mi historial descargado sin conexión.
3. En Hoy veo mis últimos entrenos agrupados por semana, y desde ahí abro el historial completo.
4. Cada entreno dice cuánto duró, cuántas series y cuántos kilos hice, y cuántos récords logré.
5. Puedo buscar por rutina o por ejercicio, y filtrar por mes, disciplina, entrenos con récord y entrenos libres.
6. Veo el resumen del mes y, por semana, cuántos entrenos hice de los que tenía planificados.

> **Alcance de la primera entrega (`ADR-037`).** Se muestran los entrenos terminados. Los abandonados, los anulados, las correcciones, lo oculto y las observaciones (criterio 1) y el uso sin conexión (criterio 2) quedan para una entrega siguiente.

### HU-SP-112 — Ver el detalle de un entreno terminado

**Como** persona que revisa lo que entrenó
**quiero** abrir un entreno de mi historial
**para** ver serie por serie qué hice y qué logré.

`E-SP-08` · importante

**Criterios**

1. Al tocar un entreno del historial veo su rutina, cuándo fue, cuánto duró, las series, los kilos y los récords.
2. Cada ejercicio muestra sus series, su mejor serie y si batió un récord; la serie que batió todo lo anterior lo dice.
3. Veo cómo me fue frente a la última vez que hice esa rutina.
4. Desde ahí puedo editarlo (`HU-SP-058`), repetirlo (`HU-SP-051`), compartirlo (`HU-SP-111`) o eliminarlo (`HU-SP-060`).

### HU-SP-058 — Corregir una sesión ya cerrada

**Como** persona
**quiero** corregir un dato de una sesión pasada
**para** que mi historial refleje la verdad.

`E-SP-08` · importante

**Criterios**

1. Puedo corregir cuando quiera: no hay una ventana de tiempo que se cierre.
2. El valor original nunca se destruye; queda con el motivo del cambio.
3. Lo que se calculó a partir de ese dato se recalcula o se invalida, no se queda desactualizado.
4. Si mi corrección deja la sesión por debajo de un mínimo, baja de nivel de detalle en lugar de quedar en un estado inválido silencioso. *Diferido en V1* (`ADR-038`).
5. Corrijo pesos, repeticiones, tipo de serie, ejercicios y horario, y antes de guardar veo cuántos cambios hice y si mis récords se mantienen.

### HU-SP-059 — Elegir qué intento cuenta

**Como** persona que intentó una sesión más de una vez
**quiero** elegir cuál cuenta como la buena
**para** que mi adherencia refleje lo que decidí.

`E-SP-08` · importante

**Criterios**

1. La decisión es **solo mía**: ningún profesional puede cambiarla.
2. Solo puede contar un intento completado y válido.
3. Nunca ocurre de forma automática ni silenciosa.
4. Cambiarlo recalcula mi adherencia y mi progreso.

### HU-SP-060 — Anular una sesión que no refleja lo que pasó

**Como** persona
**quiero** anular una sesión
**para** que no distorsione mi progreso.

`E-SP-08` · importante

**Criterios**

1. Anular no borra la sesión: queda con su motivo. **Darlo es opcional**: en la app se llama «Eliminar» y, si no digo por qué, se registra «La persona lo eliminó» (`ADR-038`).
5. Antes de confirmar veo qué cambia: los récords que se van y cómo queda mi racha.
2. **Anulada por mí y no válida por el sistema son dos cosas distintas y se distinguen.** Que una sesión no haya alcanzado los mínimos de su contrato es una decisión del sistema; anularla es una decisión mía. La base de datos guarda **un estado propio** para la anulación en lugar de reutilizar el de invalidez, para que ambos hechos no queden indistinguibles.
3. Si anulo la que contaba, **no se promueve otra en silencio**: la sesión queda sin una válida hasta que yo elija.
4. Mi progreso y mi adherencia se recalculan.

### HU-SP-061 — Ver mi progreso

**Como** persona que entrena con constancia
**quiero** ver mi evolución
**para** saber si estoy mejorando.

`E-SP-08` · importante

**Criterios**

1. Cada indicador me dice con qué se calculó y desde cuándo es válido.
2. Un progreso calculado con mi peso corporal **es** información corporal y se protege como tal.
3. Un indicador que no se puede calcular no se muestra aproximado: no se muestra.
4. *Añadido el 26 de diciembre de 2026.* **Progreso es una pestaña y reúne tres cosas en un orden**: el periodo —semana o mes, frente al anterior: sesiones, minutos, series, volumen y las cargas que subieron—, mi cuerpo —mi peso y cómo cambió, mis medidas y mis fotos— y mi historial —el mes en curso y mis últimas sesiones—. Cada bloque abre la pantalla que lo tiene entero: el análisis completo, Cuerpo, Historial.
5. *Añadido el 26 de diciembre de 2026.* **Sin Pro la pestaña sigue siendo mía.** En el lugar del análisis por periodo veo mi semana y una sola tarjeta que dice qué abre Pro; mi peso y mi historial siguen ahí, y lo que queda detrás de un plan lo dice en su propia fila.
6. *Añadido el 26 de diciembre de 2026.* **El asistente me habla aquí de mi entrenamiento**: su última nota sobre mi progreso, mientras sea noticia y no la haya respondido.

### HU-SP-062 — Ver correcciones que me proponen

**Como** persona con un profesional asignado
**quiero** ver qué correcciones me está proponiendo
**para** decidir sobre mis propios datos.

`E-SP-08` · importante

**Criterios**

1. Veo cada propuesta con su estado y su fecha de vencimiento.
2. Una propuesta cancelada porque terminó la relación aparece como cancelada; no desaparece.

### HU-SP-063 — Aceptar o rechazar una corrección

**Como** persona
**quiero** decidir si acepto la corrección que me propone un profesional
**para** conservar el control sobre mis datos.

`E-SP-08` · importante

**Criterios**

1. **Nada cambia hasta que yo acepto.** Un profesional no puede sobrescribir un dato mío.
2. Si acepto, el valor original se conserva junto con quién lo propuso y por qué.
3. Aceptar no convierte al profesional en autor del dato: sigue siendo mío, y él queda como quien lo propuso.
4. Mi silencio nunca es aceptación: la propuesta vence a los 30 días.
5. Una propuesta vencida o cancelada no se puede aceptar.

---

## E-SP-09 · Catálogo y funcionamiento sin conexión

### HU-SP-064 — Poder entrenar sin conexión

**Como** persona que entrena en un gimnasio con mala señal
**quiero** que la aplicación tenga lo necesario descargado
**para** registrar mi sesión sin depender de la red.

`E-SP-09` · imprescindible

**Criterios**

1. Antes de entrenar tengo descargadas las disciplinas, los tipos de actividad y las reglas de validación.
2. Con eso, la aplicación puede avisarme de un error de registro sin conexión, aunque la validación definitiva sea del servidor.
3. **Solo** el registro de entrenamiento y la edición de mi perfil funcionan sin conexión. Permisos, consentimientos y terminaciones **siempre** exigen conexión y nunca se dan por hechos.
4. Nada pendiente de sincronizar se me muestra como confirmado.

### HU-SP-065 — Buscar un movimiento

**Como** persona armando o registrando su entrenamiento
**quiero** buscar un movimiento por nombre
**para** encontrarlo rápido.

`E-SP-09` · imprescindible

**Criterios**

1. La búsqueda encuentra por nombre y por nombres alternativos.
2. Veo variantes y con qué equipamiento es compatible.
3. Solo veo el catálogo global: el contenido privado de una organización no aparece aquí.
4. El catálogo global está en español; la estructura admite traducciones más adelante.
5. Una sesión válida puede no referenciar ningún movimiento: no es obligatorio.

### HU-SP-066 — Saber con qué equipamiento cuento

**Como** persona
**quiero** consultar el equipamiento del catálogo
**para** declarar lo que tengo y elegir movimientos compatibles.

`E-SP-09` · imprescindible

**Criterios**

1. El equipamiento describe compatibilidad, no inventario ni disponibilidad de un gimnasio.
2. No implica reservar nada.

---

## E-SP-10 · Nutrición

La regla que gobierna toda esta épica: **la persona escribe su registro; el
profesional verificado solo lee o propone.** Nada de lo que un profesional
proponga cambia algo sin que la persona lo acepte.

Las tres categorías de nutrición son independientes entre sí y de las otras
cuatro: autorizar el registro de comidas **no** autoriza sus fotos, y autorizar
comidas no autoriza objetivos.

**Registrar una comida tiene tres caminos** (`ADR-041`): escribirla a mano,
buscar sus alimentos en el catálogo de Allfit, o tomarle una foto para que Allfit
reconozca los alimentos y sus porciones. En los tres, las calorías y los macros
salen del catálogo, y la persona revisa todo antes de guardar. Los códigos de
barras, los menús y las recetas de la persona siguen diferidos.

*Precisado el 23 de diciembre de 2026 (TECH-425).* La aplicación ofrece hoy dos de
los tres: buscar y tomar la foto, tanto al registrar como al corregir. Escribir a
mano un alimento nuevo no está disponible. Los que ya se guardaron así se conservan
y se pueden corregir.

### HU-SP-067 — Registrar una comida

**Como** persona que quiere seguir su alimentación
**quiero** registrar lo que comí, con sus ítems y nutrientes
**para** tener mi historial nutricional junto a mi entrenamiento.

`E-SP-10` · importante

**Criterios**

1. Una comida necesita al menos un ítem; no puedo registrar una comida vacía.
2. Solo puedo usar nutrientes del catálogo de V1, con unidades compatibles y valores no negativos.
3. El momento en que comí, mi zona horaria y el día al que corresponde quedan fijados al registrar y no cambian después.
4. Puedo registrar sin conexión y sincronizar luego; **la foto no forma parte de ese registro offline**, se adjunta aparte.
5. Si algo del registro es inválido, no se guarda nada a medias: o entra completo o no entra. *Precisado el 23 de diciembre de 2026 (TECH-425).* Si guardo y no hay respuesta, puedo cambiar la comida y volver a guardar: queda una sola, con lo que veo en pantalla.
6. Mis resúmenes diarios se actualizan como parte del mismo registro, no más tarde.

> **Sin conexión, diferido en V1** (`ADR-040`): por ahora la comida se guarda con señal.

### HU-SP-068 — Ver lo que he comido

**Como** persona que registra su alimentación
**quiero** consultar mis comidas
**para** revisar mi historial.

`E-SP-10` · importante

**Criterios**

1. Veo mis comidas ordenadas de la más reciente a la más antigua.
2. Si una comida tiene foto, la recibo lista para mostrar; si no la tiene, simplemente no aparece.
3. La aplicación puede combinar lo que tengo descargado con mis borradores locales sin enviarlos al servidor.
4. Nunca veo la comida de otra persona: no aparece en la lista ni se puede abrir por su identificador.

### HU-SP-069 — Corregir una comida o cambiar su foto

**Como** persona que registró mal una comida
**quiero** corregirla o adjuntar y reemplazar su foto
**para** que mi historial sea exacto.

`E-SP-10` · importante

**Criterios**

1. Solo puedo corregir mis propias comidas.
2. La corrección reemplaza la estructura, la foto, o ambas, de una sola vez: nunca queda a medio aplicar.
3. Las fotos se guardan **sin metadatos de ubicación ni de dispositivo**, y eso lo hace el servidor antes de reemplazar la anterior.
4. Si el saneamiento o el guardado de la imagen falla, ni la comida ni la foto cambian.
5. Si mi versión quedó atrás porque corregí desde otro dispositivo, se me avisa y no se sobrescribe lo confirmado. *Precisado el 23 de diciembre de 2026 (TECH-425).* Ni la foto que esta misma aplicación terminó de subir ni un guardado mío que quedó sin respuesta cuentan como otro dispositivo.
6. La foto anterior se elimina después de confirmar el cambio, no antes.
7. Puedo sincronizar la corrección desde un borrador y adjuntar la foto al recuperar la conexión.
8. *Añadido el 23 de diciembre de 2026 (TECH-425).* **Corrijo con lo mismo con lo que registro:** las mismas porciones y el mismo buscador. Si cambio la cantidad, cambian todos los nutrientes, también los que no están a la vista.
9. *Añadido el 23 de diciembre de 2026 (TECH-425).* **Lo que no toco queda como estaba.** Añadir, quitar o cambiar un alimento nunca cambia otro, y si solo cambio la nota, los alimentos no se vuelven a guardar.
10. *Añadido el 23 de diciembre de 2026 (TECH-425).* Si empiezo a cambiar un alimento y vuelvo atrás, no pasa nada: regreso a la comida tal como la llevaba.

> **Sin conexión, diferido en V1** (`ADR-040`): por ahora la comida se guarda con señal.

### HU-SP-070 — Eliminar una comida

**Como** persona
**quiero** eliminar una comida de mi registro
**para** quitar algo que no quiero conservar.

`E-SP-10` · importante

**Criterios**

1. Se elimina la comida, sus ítems, sus nutrientes y su foto.
2. **No queda una copia navegable** de lo eliminado en ninguna parte.
3. Mis resúmenes diarios se recalculan sin esa comida.
4. Si existe una obligación legal que suspenda la eliminación, se informa como suspendida en lugar de reportarse como hecha.
5. Puedo dejar la intención encolada sin conexión, pero es el servidor quien decide contra el estado real.
6. La eliminación no se reporta como completada hasta que se confirma en todos los sistemas.

> **Sin conexión, diferido en V1** (`ADR-040`): por ahora la comida se guarda con señal.

### HU-SP-071 — Ver mis resúmenes diarios

**Como** persona que registra sus comidas
**quiero** ver el consolidado por día
**para** entender cómo estoy comiendo sin sumar a mano.

`E-SP-10` · importante

**Criterios**

1. Consulto por rango de fechas, con un máximo de 31 días por consulta.
2. El resumen suma **únicamente los nutrientes que registré**. Lo que no capturé queda vacío y nunca se convierte en cero.
3. Un rango inválido se rechaza; el sistema no aproxima ni completa valores.
4. Mis borradores locales no se presentan como si fueran resumen confirmado.

### HU-SP-072 — Ver mis metas nutricionales y lo que me proponen

**Como** persona con objetivos nutricionales
**quiero** ver mi meta vigente y las propuestas pendientes
**para** decidir con qué me quedo.

`E-SP-10` · importante

**Criterios**

1. Veo mi meta activa, las propuestas pendientes y las decisiones que ya tomé.
2. De cada versión sé si la publiqué yo o la propuso un profesional, y quién fue.
3. **No veo el contexto interno del profesional** ni sus notas: solo la autoría mínima.
4. Solo yo veo mis versiones, tanto las mías como las que me propusieron.

### HU-SP-073 — Fijar mi propia meta nutricional

**Como** persona que entrena por su cuenta
**quiero** publicar mi meta nutricional
**para** tener un objetivo sin depender de un profesional.

`E-SP-10` · importante

**Criterios**

1. Tengo **una sola meta activa** a la vez: publicar una nueva reemplaza la anterior.
2. La versión anterior no se borra; queda como historia.
3. Publicar mi propia meta **no cancela ni altera** las propuestas que un profesional tenga pendientes.
4. Los objetivos deben ser válidos y usar el catálogo vigente; si no, no se publica nada.
5. Si dos publicaciones ocurren a la vez, el resultado es una sola meta activa, nunca dos.

### HU-SP-074 — Aceptar o rechazar una meta que me proponen

**Como** persona a la que un profesional le propone objetivos nutricionales
**quiero** decidir si los adopto
**para** conservar el control sobre mi alimentación.

`E-SP-10` · importante

**Criterios**

1. **Ningún profesional ni administrador decide por mí.**
2. Si acepto, esa versión pasa a ser mi meta activa y reemplaza la anterior.
3. Si rechazo, mi meta activa no cambia en absoluto.
4. Cada propuesta se decide una sola vez: una decisión ya tomada no se reabre.
5. Esta decisión exige conexión; no se confirma desde el teléfono sin red.
6. No puedo decidir sobre una propuesta ajena, cancelada o ya decidida.

### HU-SP-113 — Registrar una comida con una foto

**Como** persona que registra lo que come
**quiero** tomarle una foto a mi plato y que Allfit reconozca los alimentos
**para** no tener que escribir cada uno con sus calorías.

`E-SP-10` · importante

**Criterios**

1. Antes de la primera foto que se reconoce, acepto un aviso corto que dice que una inteligencia artificial externa la analiza, que no la guarda y que no se entrena con ella, y que abre la política de privacidad. Quien ya autorizó al asistente no lo ve (`HU-SP-124`). Sin aceptarlo, puedo seguir registrando con la búsqueda.
2. Veo cada alimento reconocido con su porción y sus calorías, y sobre la foto, dónde está.
3. Lo que Allfit no tiene claro me lo marca para que lo revise.
4. Puedo cambiar el alimento, la cantidad o cualquier valor; si cambio la cantidad se recalcula todo, salvo lo que edité yo.
5. Nada se guarda sin que yo lo confirme, y la foto queda con la comida, sin su ubicación.
6. Si el reconocimiento no responde, puedo buscar los alimentos sin perder la foto.
7. Al guardar puedo deshacerlo durante unos segundos.

> **Dónde vive la foto** (`ADR-042`): en un almacén privado de Cloudflare R2 que guarda
> los datos solo en Estados Unidos. Nadie la ve por una dirección pública; la app la muestra
> con un enlace que vale cinco minutos. Antes de guardarla se le quitan la ubicación, la
> cámara y la hora. Cloudflare la guarda por cuenta de Allfit, con un contrato de
> transmisión de datos como lo pide la Ley 1581. Si un cliente o una auditoría pidiera una
> llave de cifrado propia, las fotos pueden pasar a AWS S3 sin que cambie nada para la
> persona.

### HU-SP-114 — Registrar una comida buscando sus alimentos

**Como** persona que registra lo que come
**quiero** buscar un alimento y elegir cuánto comí
**para** registrar rápido sin saberme sus calorías.

`E-SP-10` · importante

**Criterios**

1. Encuentro un alimento por su nombre o por como le digo yo, con o sin tildes.
2. Veo primero lo que más registro, con la última cantidad que usé.
3. Elijo la porción entre las habituales o escribo los gramos, y veo sus calorías y macros antes de añadirlo.
4. Veo el total de la comida mientras la armo.
5. Al guardar puedo deshacerlo durante unos segundos.

---

## E-SP-11 · Sincronización con apps de salud

Esta épica es **de salida y solo de salida**. Allfit Space publica hacia Apple
Health y Health Connect lo que la persona entrenó dentro de Allfit.

**Leer del reloj sigue diferido y no entra a V1.** Frecuencia cardiaca, GPS,
rutas, sueño y cualquier dato de wearable permanecen fuera: no hay conectores de
entrada, no hay credenciales de terceros y no existe ninguna categoría nueva que
proteger. Por eso esta épica no añade scopes, no cambia lo que un profesional
puede ver y no toca la fórmula de acceso.

### HU-SP-075 — Publicar mis entrenamientos en Apple Health o Health Connect

**Como** persona que usa Apple Health o Health Connect
**quiero** que mis sesiones de Allfit aparezcan allí
**para** tener toda mi actividad junta sin registrarla dos veces.

`E-SP-11` · después · sin operación de servidor · HU-SP-084

**Criterios**

1. Doy permiso explícito en el sistema operativo antes de que se publique nada. Si lo revoco desde el teléfono, Allfit deja de publicar.
2. Se publica una sesión cuando la cierro, con su tipo de actividad, inicio, fin y duración.
3. Puedo activar o desactivar esta sincronización cuando quiera, y es una preferencia mía que se conserva.
4. Una misma sesión no se publica dos veces en el mismo dispositivo.
5. **No entra nada desde Apple Health ni Health Connect.** Es un camino de una sola dirección.
6. Esto no cambia lo que ve ningún profesional: publicar en mi teléfono no comparte nada con ninguna organización.
7. Si la publicación falla, mi sesión en Allfit no se ve afectada: sigue registrada y válida.

**Reparto de responsabilidad**

| Parte | Dónde vive |
| --- | --- |
| Permiso del sistema operativo, escritura en HealthKit/Health Connect, registro de qué se publicó | **App Expo.** El almacén de salud es local al dispositivo |
| Preferencia de "sincronizar automáticamente" | **Base de datos**, junto a las demás preferencias de la persona (bloque 4) |
| Ledger de exportación | **No se necesita en el servidor.** Cada dispositivo tiene su propio almacén de salud: publicar en un teléfono nuevo no es un duplicado, es lo correcto |

Consecuencia: esta épica **no crea ninguna tabla nueva** y no cambia el
inventario físico. Su único requisito de servidor es la preferencia, que el
bloque 4 ya introduce.

---

## E-SP-12 · Datos de contacto y notificaciones

### HU-SP-076 — Cambiar mi correo o mi teléfono

**Como** persona registrada
**quiero** cambiar mi correo o mi teléfono de contacto
**para** mantener actualizada la forma en que Allfit me llega.

`E-SP-12` · importante

**Criterios**

1. **Mi correo de contacto y mi correo de ingreso son el mismo.** Cambiarlo cambia con qué correo entro a la aplicación.
2. El cambio no es efectivo hasta que verifico el contacto nuevo: mientras tanto sigue funcionando el anterior.
3. Si el correo o el teléfono ya los usa otra persona, el mensaje que recibo es indistinguible del de un formato inválido. Allfit **no me confirma** que ese contacto ya tiene cuenta.
4. Nunca quedo con un correo distinto en la aplicación y en el inicio de sesión: o cambian los dos o no cambia ninguno.
5. Mis datos de contacto son míos y viven en mi perfil, no en el sistema de autenticación.

### HU-SP-077 — Verificar mi correo o mi teléfono

**Como** persona que cambió su contacto
**quiero** verificarlo
**para** que Allfit pueda escribirme ahí.

`E-SP-12` · importante

**Criterios**

1. Hasta que verifico, **no recibo notificaciones** en ese contacto.
2. Al verificar, el contacto nuevo reemplaza al anterior.
3. Si el desafío venció, el contacto anterior sigue siendo el vigente y no pierdo nada.
4. Verificar mi contacto no me da ningún permiso ni cambia lo que comparto.

### HU-SP-078 — Elegir cómo quiero que me avisen

**Como** persona
**quiero** decidir por qué canal recibo cada tipo de aviso
**para** no recibir lo que no me interesa.

`E-SP-12` · importante

**Criterios**

1. Elijo canal por tipo de aviso: relación, asignación, consentimiento, corrección, nutrición y seguridad.
2. **Los avisos de seguridad no se pueden desactivar.**
3. Ninguna organización ve ni cambia mis preferencias.
4. Un canal desactivado no cancela lo que ocurrió: la operación de negocio sigue su curso y puedo verla en la aplicación.
5. Si no tengo un contacto verificado para un canal, ese canal no puede activarse.

---

## E-SP-13 · Mi plan con el gimnasio

> **Reabierta para V1** el 9 de noviembre de 2026 (`ADR-048`), junto con `E-SP-14`. Un plan
> presencial se paga aquí, en la página de Mercado Pago. Uno remoto se paga por fuera de la
> aplicación, con el link que manda el gimnasio, y la aplicación lo muestra cuando está activo.
> Pro sigue llegando por un gimnasio activo (`E-SP-15`).

Lo que la persona le paga a un gimnasio es un **plan comercial**, nunca una
"membresía": esa palabra significa trabajar en la organización.

La regla que gobierna la épica: **pagar y compartir datos son decisiones
separadas.** Suscribirse no concede ningún permiso, y cancelar no revoca
ninguno.

### HU-SP-079 — Ver qué planes ofrece mi gimnasio

**Como** persona con relación con un gimnasio
**quiero** ver los planes que ofrece y su precio
**para** elegir cuál me sirve.

`E-SP-13` · imprescindible

**Criterios**

1. Solo veo planes de gimnasios con los que **ya tengo relación**. Esto no es un buscador de gimnasios: descubrir gimnasios no existe todavía.
2. Veo el precio, la moneda y si el cobro es mensual o anual.
3. No veo planes retirados ni borradores.
4. Solo veo planes **presenciales**. Un plan remoto no se ofrece en la aplicación.

> **Criterion 4 implemented (TECH-130, backend).** Migration `20261120100000_space_offers_only_in_person_plans.sql` filters
> `GET /space/v1/organizations/{organizationId}/plans` and `POST /space/v1/subscriptions` to
> `delivery_mode = 'in_person'`. A remote version is refused like one not on offer.

### HU-SP-080 — Suscribirme a un plan

**Como** persona que quiere entrenar en un gimnasio
**quiero** suscribirme a uno de sus planes
**para** empezar a usar su servicio.

`E-SP-13` · imprescindible

**Criterios**

1. El precio que veo al suscribirme **queda congelado**. Si el gimnasio sube el precio después, a mí no me sube: eso exige un plan nuevo.
2. Pago en la página de Mercado Pago, que se abre desde la aplicación. Mis datos de tarjeta van **directo a la cuenta del gimnasio**, y Allfit One nunca los ve ni los guarda.
3. **Suscribirme no comparte ninguno de mis datos.** El permiso sigue siendo una decisión aparte.
4. Suscribirme tampoco crea la relación con el gimnasio: eso ya existía antes.
5. Solo puedo tener un plan vivo a la vez con el mismo gimnasio.
6. Si el gimnasio no tiene su medio de cobro configurado, se me dice claramente en lugar de dejarme a medias.
7. Mercado Pago me pide el correo de mi cuenta de Allfit One, y la aplicación me dice cuál es antes de abrirlo.
8. Mi plan queda **pendiente** hasta que Mercado Pago confirme el pago. Si vuelvo a intentarlo, retomo el mismo pago en lugar de crear otro.
9. Un plan remoto no se compra en la aplicación. Lo pago con el link que me manda mi gimnasio, que abre una página de Allfit One en el navegador.

### HU-SP-081 — Ver mi plan y mis pagos

**Como** persona suscrita
**quiero** ver en qué estado está mi plan y qué he pagado
**para** saber si estoy al día.

`E-SP-13` · imprescindible

**Criterios**

1. Veo si estoy activa o suspendida, qué plan tengo, cuánto pago y cuándo es el próximo cobro.
2. Veo cada cobro con su resultado, incluidos los que fallaron.
3. Nunca veo un dato de tarjeta, porque Allfit no lo tiene.
4. Un plan remoto lo veo igual, pero sin botón de pago ni link.

### HU-SP-082 — Cancelar mi plan

**Como** persona suscrita
**quiero** cancelar mi plan cuando quiera
**para** dejar de pagar.

`E-SP-13` · imprescindible

**Criterios**

1. Cancelar el pago **no termina mi relación** con el gimnasio ni revoca ningún permiso. Si además quiero cortar el acceso a mis datos, eso lo decido por separado.
2. Mi Fitness ID y todo mi historial quedan intactos.
3. Nadie del gimnasio puede cancelar por mí ni yo por nadie.
4. Cancelar desde la aplicación también cancela el cobro en Mercado Pago. Si Mercado Pago no lo confirma, no se cancela nada y se me dice.
5. Si cancelo desde mi cuenta de Mercado Pago, la aplicación lo muestra como cancelado en Mercado Pago, con los efectos de un plan suspendido, y puedo terminarlo desde aquí.

---

## E-SP-14 · Qué pasa si no pago

> **Reabierta para V1** junto con `E-SP-13` (`ADR-048`). Un cobro fallido suspende el plan solo
> cuando Mercado Pago deja de reintentarlo.

### HU-SP-083 — Entender qué pierdo si mi pago falla

**Como** persona a la que se le venció la tarjeta
**quiero** saber exactamente qué se me suspende y qué conservo
**para** no asustarme y poder arreglarlo.

`E-SP-14` · importante

**Criterios**

1. Si un cobro falla, Mercado Pago lo reintenta durante unos días y mi plan sigue activo. Si todos los reintentos fallan, queda **suspendido**, y se me avisa con claridad.
2. **Nada se termina solo, nunca.** Mi relación con el gimnasio sigue viva y mis permisos siguen intactos.
3. **Conservo todo lo mío:** mi historial completo, mi entrenamiento por mi cuenta y mi registro de comidas siguen funcionando igual.
4. Lo único que se pausa son las **sesiones futuras** del programa que me asignó ese gimnasio. Lo que ya entrené no se toca.
5. Mi entrenador puede seguir viendo lo que le compartí, pero **no puede asignarme nada nuevo** ni escribir sobre mis datos.
6. La suspensión dura **el tiempo que sea**: no hay un plazo tras el cual me cierren nada.
7. Al pagar se quita **solo el bloqueo de esa suscripción** y se vuelve a calcular qué puedo usar con el estado actual; no se restaura una copia anterior.
8. No tengo que volver a dar un permiso que siga vigente, pero un permiso revocado, una relación terminada, una asignación cambiada o una sesión cancelada, iniciada o pasada **no revive** por pagar.
9. Si queda otro bloqueo activo, lo afectado sigue pausado. Solo vuelven las sesiones futuras, no iniciadas y no canceladas que todavía correspondan a una relación y asignación vigentes.
10. Para un plan presencial puedo cambiar mi tarjeta desde la aplicación. Para uno remoto, mi gimnasio me manda el link otra vez.

---

## E-SP-15 · Allfit Pro

La regla que gobierna la épica: **nunca se cobra por controlar los propios
datos.** Privacidad, permisos, registro de accesos, portabilidad y supresión son
gratuitos siempre. Pro cobra por profundidad y volumen, no por control.

Y un límite **nunca borra nada**: quien baja a gratis conserva todo su historial.

**Qué ve de él en cada plan** (decidido el 1 de enero de 2027, `TECH-476`). El resumen y las
marcas de mi Fitness ID (`HU-SP-137`) y el archivo con mi historial (`HU-SP-139`) son completos
en Gratis y en Pro. Abrir en la aplicación una sesión de hace más de un mes es de Pro.

Ana lleva 17 meses entrenando y está en Gratis: ve sus 206 sesiones sumadas y sus 24 marcas, y
descarga las 206. En el historial abre las del último mes; las demás vuelven a abrirse con Pro.

**Dos planes y dos vías.** En V1 existen solo los planes de Allfit: el **gratuito** y
**Pro**. A Pro se llega de dos formas:

- **Pagándoselo a Allfit**, con la compra integrada de Apple en iPhone o de Google Play
  en Android.
- **Entrando invitado por un gimnasio activo.** Allfit crea los gimnasios, y uno activo
  es uno que le está pagando a Allfit. Toda persona que acepta su invitación tiene
  Pro mientras la relación siga vigente y el gimnasio siga activo.

Dentro de la aplicación solo se ofrece la compra integrada de cada tienda: la App Store
lo exige para suscripciones digitales (guía 3.1.1) y Google Play hace lo propio. El cobro
web a los gimnasios pertenece a Backoffice y no pasa por Space (`ADR-043`).

> **Qué incluye cada plan todavía no está decidido.** Es deliberado: la frontera
> vive como configuración, así que puede cambiarse publicando otra versión de
> plan, sin tocar código. Estas historias describen **cómo se comporta** el
> sistema ante cualquier frontera, no cuál es.

### HU-SP-084 — Ver qué me da Pro

**Como** persona que usa Allfit
**quiero** ver qué incluye cada plan y cuánto cuesta
**para** decidir si me sirve.

`E-SP-15` · imprescindible

**Criterios**

1. Veo el precio, si el cobro es mensual o anual, y **exactamente qué incluye cada plan con su límite**.
2. Veo también qué incluye el **plan gratuito**, con sus límites, para poder comparar.
3. Ninguna función de privacidad aparece como algo que deba pagar, porque ninguna puede limitarse.
4. Si Allfit cambia qué incluye cada plan, lo veo reflejado sin tener que actualizar la aplicación.

### HU-SP-085 — Suscribirme a Pro

**Como** persona que entrena por su cuenta
**quiero** pagarle a Allfit para tener la aplicación completa
**para** no depender de estar en un gimnasio.

`E-SP-15` · imprescindible

**Criterios**

1. El precio que acepto **queda congelado**: si Allfit sube el precio, a mí no me sube.
2. Solo puedo tener una suscripción a Allfit a la vez.
3. Pagarle a Allfit **no comparte ninguno de mis datos con nadie** ni cambia mis permisos.
4. Mis datos de tarjeta no los guarda Allfit.
5. Pago con la compra integrada de Apple en iPhone o de Google Play en Android. Allfit verifica la compra con la tienda antes de darme Pro.
6. Si mi Pro ya viene de un gimnasio, se me dice dónde está el precio y **no se me ofrece pagar**: ya tengo Pro, y cobrarme otra vez no me daría nada. Si esa relación termina, puedo suscribirme (`HU-SP-088`).

### HU-SP-086 — Saber si tengo Pro y por qué

**Como** persona
**quiero** ver si tengo Pro y de dónde me viene
**para** entender de qué depende.

`E-SP-15` · imprescindible

**Criterios**

1. Veo si tengo Pro y **por cuál vía**: porque le pago a Allfit, o porque entré invitada por un gimnasio activo.
2. Si viene de un gimnasio, veo **cuál**, para saber que lo pierdo si esa relación termina.
3. Veo el límite vigente de cada función, incluido cuando estoy en el plan gratuito.
4. Ante cualquier duda el sistema me trata como plan gratuito, nunca al revés.
5. Si Allfit endurece el plan gratuito, **a mí no me quita nada si ya estaba suscrita**: conservo la versión que acepté.

### HU-SP-087 — Cancelar mi Pro

**Como** persona suscrita a Allfit
**quiero** cancelar cuando quiera
**para** dejar de pagar.

`E-SP-15` · imprescindible

**Criterios**

1. *Enmendado el 1 de enero de 2027 (TECH-476).* **No se borra ni un solo dato mío.** Conservo mi historial completo: lo veo sumado en mi Fitness ID y lo puedo descargar entero. Lo que cambia son los límites: en la aplicación abro las sesiones del último mes.
2. Si además tengo una relación vigente con un gimnasio activo, **lo conservo por esa vía**.
3. Cancelar no afecta mi relación con ningún gimnasio ni ninguno de mis permisos.
4. Cancelo desde la gestión de suscripciones de la tienda donde pagué, que la aplicación me abre; la tienda no permite hacerlo de otra forma.
5. Conservo Pro hasta el final del periodo que ya pagué.

### HU-SP-088 — Entender qué pasa con mi Pro si termina mi relación con el gimnasio

**Como** persona cuyo Pro viene de su gimnasio
**quiero** saber qué pierdo si esa relación termina
**para** no llevarme una sorpresa.

`E-SP-15` · imprescindible

*Reescrita el 1 de octubre de 2026: en V1 el Pro del gimnasio no depende de un cobro a la persona sino de la relación y de que el gimnasio esté activo.*

**Criterios**

1. Si el gimnasio termina la relación conmigo desde Studio, o la termino yo, el Pro que venía de él **baja a gratis de inmediato**.
2. Lo mismo pasa si el gimnasio deja de estar activo para Allfit: sus invitados pasan a gratis.
3. *Enmendado el 1 de enero de 2027 (TECH-476).* **Conservo todos mis datos**, y el resumen, las marcas y la descarga siguen completos. Se limitan algunas funciones, entre ellas abrir en la aplicación las sesiones de hace más de un mes.
4. Si vuelvo a tener una relación vigente con un gimnasio activo, Pro vuelve **solo**, sin que yo haga nada.
5. Puedo recuperarlo antes pagándole directamente a Allfit, y entonces deja de depender del gimnasio.
6. *Enmendado el 1 de enero de 2027 (TECH-476).* Mi privacidad y mis permisos **nunca** se ven afectados por esto, y de mi historial no se borra nada.

---

## E-SP-16 · Hoy y navegación

### HU-SP-089 — Ver qué debo hacer hoy

**Como** persona que abre la aplicación
**quiero** ver de una lo que me toca hoy
**para** no tener que buscarlo.

`E-SP-16` · imprescindible

**Criterios**

1. *Enmendado el 30 de diciembre de 2026 (TECH-455).* Al abrir la aplicación veo **la sesión de hoy** en una línea y puedo empezarla desde ahí, sin pasar por otras pantallas.
2. **El día es una sugerencia, no una obligación.** Puedo hacer cualquier sesión de la semana el día que quiera; la semana es la unidad y el orden orienta.
3. **Si ya cumplí la semana se me dice**, y se me ofrece entrenar libre en vez de adelantar la semana siguiente.
4. *Enmendado el 30 de diciembre de 2026 (TECH-455).* Si no tengo nada planeado, Inicio me ofrece elegir un programa y me lleva a Entrenamiento, donde están los programas (`HU-SP-100`) y el entrenamiento libre. **Nunca veo una pantalla vacía sin salida.**
5. Veo lo que quedó pendiente: una sesión sin cerrar, una propuesta de mi coach esperando respuesta, un permiso que me pidieron.
6. Si mi plan con el gimnasio está suspendido, lo veo aquí con claridad y sé qué hacer.
7. Todo se muestra en mi zona horaria.
8. *Enmendado el 30 de diciembre de 2026 (TECH-455).* En Entrenamiento veo **las rutinas de mi semana en un carrusel**, una tarjeta por sesión, con la de hoy delante, y cada una con **la fotografía que le corresponde por lo que trabaja**: la reconozco por su imagen antes de leer su nombre. No la elijo yo ni la elige nadie — la decide el contenido.
9. Cada tarjeta me dice **cuántos ejercicios y cuántas series** tiene, y me ofrece las dos cosas que puedo querer ahí mismo: verla entera antes de decidir, o empezarla.
10. *Enmendado el 30 de diciembre de 2026 (TECH-455).* **En Entrenamiento, la marcha de la semana se ve como los días cumplidos**: cuántas sesiones llevo de las que me tocan, día por día, y no un porcentaje que no me dice qué me falta. Junto a ella veo lo que llevo hecho esta semana: minutos entrenando, series registradas y **kilos levantados**. Los kilos son los que moví, no los que peso: mi peso corporal es una medida mía y vive en mi progreso, no en el resumen de lo que hice.
11. **No se me inventa nada que no haya pasado.** No veo una hora a la que nadie me citó ni una sede donde nadie me espera: nadie las ha respondido nunca y ponerlas sería escribirlas yo. Prefiero una tarjeta que diga menos a una que diga algo que no ocurrió.
12. **Las fotografías del carrusel muestran a alguien como yo cuando lo dije**, y una mezcla de las dos cuando preferí no decirlo. La mezcla es siempre la misma: no cambia de cara cada vez que abro la aplicación. **No se me pregunta otra vez ni se guarda nada nuevo por esto**: se usa lo que ya conté, y nada más.
13. **Puedo girar la tarjeta** y ver el detalle sin salir de la pantalla ni elegir otra vista: qué músculos trabaja la rutina y cuántas series se lleva cada uno, y cómo me fue la última vez que la hice. Vuelvo a girarla y tengo otra vez la portada. Girar una tarjeta no gira las demás.
14. **El reverso cuenta la última vez sólo si la hubo**: cuándo fue, cuánto duró, cuántas series registré y cuánto peso moví. Una rutina que nunca entrené me enseña los músculos y **calla** lo demás, en vez de decirme cero. Una rutina que no es de fuerza no me inventa un tonelaje. Y no cuenta como «la última vez» ni una sesión que anulé ni la que tengo abierta ahora mismo: la última vez es una que terminó.
15. *Enmendado el 30 de diciembre de 2026 (TECH-455).* **La pantalla se llama Inicio y responde por el día entero, en un solo orden**: lo que sólo yo puedo contestar (una invitación, un permiso que me pidieron), mi día en una tarjeta con una línea de entrenamiento y otra de comida, mi semana y lo que el asistente me anotó. El detalle vive en su pestaña: el entrenamiento en Entrenamiento, la comida en Comida y mi historial en Progreso (`HU-SP-061`).
16. *Enmendado el 30 de diciembre de 2026 (TECH-455).* **Un programa que todavía no empieza me dice cuándo empieza**: Inicio dice el día, y Entrenamiento dice además de quién es, cuánto dura y con qué sesión abre. No se me presenta como una semana libre, que es lo que leía quien aceptaba un jueves un programa que empieza el lunes.
17. *Enmendado el 30 de diciembre de 2026 (TECH-455).* **La sesión que ya hice hoy me lo dice**: en Inicio, su línea dice que está hecha y cuánto duró, y me lleva a su resumen; en Entrenamiento lo dice su misma tarjeta, con cuántas series registré, cuánto moví y los récords si los hubo, y debajo veo cuál sigue y qué día. No se me vuelve a ofrecer como si faltara. Si después entrené otra cosa, la tarjeta sigue contando la suya; y una sesión de hoy que no cierra ninguna de la semana —una libre en mi día de descanso— se cuenta aparte.
18. *Enmendado el 30 de diciembre de 2026 (TECH-455).* **Un día de descanso se me dice con palabras**, y nombra la sesión que sigue y su día. En Entrenamiento, las tarjetas de la semana siguen ahí ese día: puedo adelantar una sesión o recuperar la que dejé atrás, y entrenar libre. Inicio no me la reclama en mi día de descanso.
19. *Enmendado el 30 de diciembre de 2026 (TECH-455).* **Mi comida de hoy cabe en una línea**: la misma cifra con la que abre Comida —lo que me falta o cómo voy frente a mi meta— y un botón para registrar una comida. Sin meta veo lo que llevo y la invitación a fijarla. Si esa lectura no responde, la línea no aparece: no se me enseña un cero.
20. *Añadido el 26 de diciembre de 2026.* **Lo último que el asistente me anotó aparece en Inicio** mientras sea noticia —una semana— y yo no lo haya respondido, y me lleva a donde se leen todas sus notas. Si no hay nada, no hay nada: Inicio nunca espera por él.
21. *Añadido el 26 de diciembre de 2026.* **La sesión de hoy es la que la semana puso hoy**, no el día que escribió el programa. La primera semana espera en el día en que empieza el programa y mi entrenador puede mover una sesión dentro de su semana, así que quien toma un lunes, miércoles y viernes un martes ve ese martes la sesión que le espera, y no un día de descanso. Y el día es el de ahora: si la aplicación sigue abierta al pasar la medianoche, Inicio pasa al día nuevo.
22. *Añadido el 26 de diciembre de 2026.* **«Ver el programa» abre el programa que tengo, sea de quien sea**: el que tomé de Allfit One, el que escribí yo o el que me asignó mi gimnasio. Veo su reparto completo antes de que empiece, el encabezado me dice de quién es y no se me ofrece tomarlo otra vez: me lleva a Entrenamiento. Lo leo **como me lo ajustó mi entrenador**: las series, las repeticiones y las cargas son las mías, las mismas que me pide mi semana.
23. *Añadido el 26 de diciembre de 2026.* **Mi programa en curso está siempre en Entrenamiento**, también cuando esta semana no me pide nada. Si todavía no empieza me dice qué día empieza; si esta semana no toca, me lo dice con palabras; y en los dos casos puedo ver su contenido. Si me lo dio un gimnasio, lleva el nombre del gimnasio y no se me ofrece duplicarlo ni eliminarlo: no es mío.
24. *Añadido el 30 de diciembre de 2026 (TECH-455).* **Mi semana, en Inicio, son los mismos siete días dos veces**: los que entrené y los que registré comida, con cuántas sesiones llevo de las que me tocan. Una semana sin comida registrada no se me presenta como una falta.
25. *Añadido el 30 de diciembre de 2026 (TECH-455).* **Una sesión que empiezo en una pestaña está empezada en la otra**: Inicio y Entrenamiento leen el mismo día y no se contradicen.
26. *Añadido el 1 de enero de 2027 (TECH-428).* **Cuando termino mi programa se me celebra, y se me dice cómo seguir**: Inicio dice «Terminaste» con su nombre, y Entrenamiento abre con él, con cuántas sesiones hice, y me ofrece «Repetir» o «Elegir otro» (`HU-SP-040` criterio 10). Antes leía «Semana libre» para siempre. Una semana sin sesiones en mitad de un programa sigue siendo una semana libre, y el día en que hago la última sesión Inicio cuenta primero esa sesión. Si sigo otro programa que no ha terminado, mi semana es la suya, y el terminado queda entre mis otros programas con «Terminado».

### HU-SP-100 — Elegir mi primer programa

**Como** persona que acaba de activar su Fitness ID y no tiene nada planeado
**quiero** que me propongan programas que encajen conmigo
**para** empezar hoy sin tener que armar un plan desde cero.

`E-SP-16` · imprescindible

**Criterios**

1. Veo programas que corresponden a lo que conté en el onboarding: mi objetivo y cuánto he entrenado. No es un catálogo genérico.
2. **Elijo cuántos días por semana puedo comprometer.** Se me ofrecen tres, cuatro y cinco días para mi objetivo y mi nivel, y ninguna de esas opciones es contenido pensado para otro nivel.
3. Uno viene marcado como sugerido, y puedo elegir otro sin fricción. La sugerencia orienta, no decide.
4. De cada programa veo antes de elegir cuántos días son, cuántas semanas dura, para qué nivel es y qué zonas trabaja. Si el programa **no tiene fecha de fin**, donde iría la duración leo «Sin fin» en la tarjeta y «Sin fecha de fin» en el detalle: sé que se repite hasta que yo lo cambie, en vez de ver un número en blanco o uno inventado.
5. **Antes de comprometerme veo el contenido completo**: el reparto entero, y de cada día sus ejercicios con sus series. Los días están todos a la vista y abro el que quiera; que se lean de uno en uno no es verlos a medias, es no tener que desplazar ocho semanas para saber qué hay en el cuarto. Ocho semanas no se deciden con un resumen.
6. *Enmendado el 30 de diciembre de 2026 (TECH-455).* La elección vive en Entrenamiento, y puedo ver el catálogo completo **sin salir de esa pantalla**: «Ver todos» extiende la lista donde está, con los que mejor encajan primero, y puedo volver a plegarla. Al tomar uno, Entrenamiento abre en mi semana.
7. **Al elegir uno, tengo sesiones en mi agenda desde hoy**, en mi zona horaria. Elegir no es una intención: es un plan.
8. Nunca estoy obligada a elegir: entrenar libre y crear mi propio programa siguen disponibles desde aquí.
9. El programa que elijo es mío. Ninguna organización lo administra ni lo ve.
10. **Las fotografías del catálogo muestran a alguien como yo cuando lo dije**, y una mezcla de las dos cuando preferí no decirlo, igual de estable: el mismo programa me recibe con la misma imagen cada vez que vuelvo. **No se me pregunta otra vez ni se guarda nada nuevo por esto**, y ver el catálogo no le dice a nadie qué contesté.
11. **Cada programa se me presenta con la misma tarjeta con la que veré mis rutinas** cuando lo tome: la fotografía ocupa la tarjeta entera, y encima leo su nombre, las zonas que trabaja y sus cifras. El primer día y el día ciento uno son la misma pantalla con distinto contenido, no dos productos que se parecen.
12. **Elegir no es comprometerse.** La tarjeta me lleva al programa entero, que es donde lo tomo; desde la lista no se me asigna nada, porque ocho semanas no se aceptan con un toque sobre una fotografía.
13. **El programa se ve antes de leerse.** Su fotografía encabeza el detalle, cada día del reparto lleva la suya —la misma que esa rutina tendrá en Entrenamiento cuando lo tome— y cada ejercicio su demostración. Decido mirando lo que voy a hacer, no una lista de nombres; y donde todavía no hay imagen curada no se inventa ninguna: se lee igual, sólo que sin foto.
14. **Cada programa de Allfit trae su meta de nutrición, ajustada a mí.** Veo la energía del día y las tres macros, calculadas con mi último peso para el objetivo del programa —el mío, si el programa lo sirve—. Al tomarlo puedo adoptarla como mi meta, y mi meta anterior queda en el historial; si no la quiero, no cambia nada. Sin peso registrado no se me muestra ninguna: no se inventan cifras.

**Por qué existe esta historia.** La escribimos el 31 de agosto de 2026, después de
detectar —como con `HU-SP-099`— que el diseño tenía la pantalla y ninguna historia la
describía. `HU-SP-089` criterio 2 solo ofrecía entrenamiento libre cuando no había
nada planeado, que es una salida pero no un plan; se enmendó en el mismo cambio.

**De dónde sale el catálogo.** Los programas son contenido **global**, propiedad de
Allfit: no pertenecen a ninguna organización ni a ninguna persona. `OP-PLN-011` ya
preveía esto al exigir «versión de programa publicada y accesible para la persona:
propia o global». En V1 el catálogo es curado y precargado; **no hay IA generando
programas**, y la correspondencia con la persona se resuelve con lo que declaró.

**Qué hace el sexo declarado.** Ordena y fotografía; no filtra. Todos ven el mismo
catálogo, con los mismos programas y en la misma cantidad, y quien declinó no
recibe una lista distinta ni necesita una regla aparte: lo que cambia es la
fotografía de la portada, y para quien declinó es una mezcla de las dos, no una
por defecto. Son dos juegos de fotografías y no tres, porque «mixto» es lo que se
ve cuando el carrusel alterna entre ellos, no una tercera manera de fotografiar a
alguien.

**Por qué la pantalla se rehízo el 21 de septiembre de 2026.** El primer día enseñaba
tres fichas de texto con un filete y una cifra al costado, y el día siguiente —ya con
programa— enseñaba fotografías a toda tarjeta. Eran dos productos pegados: la pantalla
que convence a alguien de empezar era la más pobre de las dos. Ahora el catálogo se
presenta con la tarjeta de Hoy, que es además lo que va a ver cada mañana si acepta, y
«Ver todos» deja de ser una puerta a otra pantalla para ser lo que dice: más lista.

### HU-SP-090 — Moverme por la aplicación

**Como** persona
**quiero** llegar rápido a lo que uso
**para** no perderme.

`E-SP-16` · imprescindible

**Criterios**

1. Desde cualquier pantalla llego a lo principal: hoy, entrenar, mi historial, mi perfil.
2. *Enmendado el 30 de diciembre de 2026 (TECH-455).* Si estoy entrenando, la sesión en curso está a un toque en Inicio —su línea dice cuánto lleva abierta— y en Entrenamiento, con una barra desde la que también puedo descartarla.
3. Lo que no tengo contratado o no aplica a mi caso **no aparece como una pantalla vacía**: simplemente no está.
4. *Añadido el 26 de diciembre de 2026.* **La barra tiene cinco destinos, en este orden: Entrenamiento, Comida, Inicio, Progreso y Perfil.** Inicio va en el centro, lleva la marca de Allfit One y es donde abre la aplicación; «Atrás» desde cualquier otra pestaña vuelve a él.
5. *Añadido el 26 de diciembre de 2026.* **La barra no lleva palabras.** Cada pantalla dice su nombre arriba, y ese nombre sigue llegando a quien usa un lector de pantalla.
6. *Añadido el 26 de diciembre de 2026.* **El asistente no tiene un destino en la barra.** Habla dentro de las pantallas donde ya estoy —Inicio y Progreso enseñan su última nota— y sus notas completas se abren desde ahí.

### HU-SP-091 — Ver mis avisos

**Como** persona
**quiero** ver lo que me han notificado
**para** no perderme algo que requiere mi respuesta.

`E-SP-16` · importante

**Criterios**

1. Veo mis avisos: invitaciones, propuestas de suplencia, correcciones que me proponen, cambios de entrenador y cobros fallidos.
2. Distingo lo que espera una decisión mía de lo que es solo informativo.
3. Desde cada aviso llego a donde se resuelve.
4. **Un aviso nunca contiene mis datos**: dice qué pasó y me lleva a la aplicación.

### HU-SP-092 — Saber cuándo estoy sin conexión

**Como** persona entrenando en un gimnasio con mala señal
**quiero** saber qué está guardado y qué no
**para** confiar en lo que registré.

`E-SP-16` · imprescindible

**Criterios**

1. Cuando no hay conexión, la aplicación me lo dice sin que tenga que adivinarlo.
2. Lo que registré y aún no se ha subido se ve claramente como **pendiente**, nunca como guardado.
3. Al volver la conexión se sincroniza solo y me entero.
4. Si algo no se pudo sincronizar, se me dice cuál y por qué, y no se pierde.
5. Las cosas que necesitan conexión —dar un permiso, pagar, terminar una relación— se muestran deshabilitadas con su motivo, no fallan al intentarlas.

### HU-SP-093 — Buscar en mi historial

**Como** persona con meses de entrenamiento
**quiero** buscar una sesión o un movimiento
**para** encontrar algo concreto sin desplazarme sin fin.

`E-SP-16` · después

**Criterios**

1. Busco por fecha, tipo de actividad o movimiento.
2. Puedo filtrar por periodo.
3. Si no hay resultados se dice claramente.

### HU-SP-094 — Ajustar mis preferencias

**Como** persona
**quiero** configurar unidades e idioma
**para** que la aplicación hable como yo.

`E-SP-16` · importante

**Criterios**

1. Elijo kilos o libras, y kilómetros o millas.
2. Cambiar las unidades **no altera lo que ya registré**: se convierte al mostrarlo y el original se conserva.
3. Desde aquí llego a mis datos de contacto, mis permisos y la eliminación de mi cuenta.

---

## E-SP-17 · Lista de espera y lanzamiento

Antes de que Allfit Space esté en las tiendas, la persona se une a una lista de espera en
`space.allfit.one`, desde la web y sin cuenta. Es la única épica que ocurre fuera de la
aplicación. La fuente es el documento interno «Estrategia de lanzamiento de Allfit Space»
v1.0, y las decisiones de diseño están en `ADR-050`.

*El 24 de diciembre de 2026 el dueño retiró los referidos de la lista de espera
(allfitone#446). Quedan la lista, la confirmación del correo y los Founding Members, con su
número, el acceso anticipado y el precio de fundador. `HU-SP-117` cambió y `HU-SP-121` quedó
retirada.*

Tres reglas gobiernan la épica:

1. **Sin autorización no se guarda nada** (Ley 1581 de 2012).
2. **Las primeras 100 personas que confirman su correo son Founding Members**, numeradas del #001
   al #100 en el orden en que confirman.
3. **Nada se sortea.** Los lugares van por orden: un sorteo exige autorización de Coljuegos.

**El lanzamiento** es la fecha que alguien del equipo marca en el Backoffice cuando Allfit Space
ya está publicado en App Store y Google Play (`HU-BO-037`). Desde ella corren los 7 días de los
Founding Members y los 90 días tras los cuales se borran los datos de quien nunca creó su cuenta.

Los embajadores se escribirán como historias cuando se cierren sus reglas (`TECH-305`).

### HU-SP-115 — Unirme a la lista de espera

**Como** persona interesada en Allfit Space
**quiero** unirme a la lista de espera desde `space.allfit.one`
**para** enterarme cuando abra.

`E-SP-17` · imprescindible

**Criterios**

1. Doy mi nombre, mi correo y mi autorización de datos. El idioma es el de la página en que me uní.
2. Sin autorización no se guarda nada. Se registran la fecha y la versión de la política que acepté.
3. Al unirme la página me dice que me falta confirmar, y me llega el correo para hacerlo (`HU-SP-116`).
4. Un correo no se inscribe dos veces, y para esto `ana.ruiz+x@gmail.com` y `anaruiz@gmail.com` son el mismo. Si vuelvo a escribir un correo que ya está, la página dice que ya estaba en la lista y me llega un correo con mi enlace privado (`HU-SP-117`). Así nadie ve los datos de otra persona escribiendo su correo. A cambio, esa respuesta distinta revela que el correo ya estaba en la lista, y solo eso.
5. Con un correo desechable no me puedo inscribir.
6. Hay un límite de intentos por conexión.

### HU-SP-116 — Confirmar mi correo

**Como** persona que se unió a la lista
**quiero** confirmar mi correo
**para** que mi lugar cuente.

`E-SP-17` · imprescindible · HU-SP-115

**Criterios**

1. Al unirme recibo un correo con un enlace de confirmación de un solo uso, que vence a los 7 días.
2. El enlace abre una página donde confirmo con un botón. Abrir el enlace no confirma nada: los filtros de correo abren los enlaces solos.
3. La fecha en que confirmo queda registrada, y define el orden de los Founding Members.
4. Hasta que confirmo, no puedo ser Founding Member.
5. El correo va en el idioma en que me uní y trae el enlace para salir de la lista (`HU-SP-123`).
6. Si el enlace venció o perdí el correo, puedo pedir otro, con límite de intentos. El nuevo deja sin efecto el anterior.
7. Confirmar otra vez no cambia nada: la página me dice que ya confirmé.

### HU-SP-117 — Ver mi lugar en la lista

*Hasta el 24 de diciembre de 2026 esta historia era «Ver cuántas personas se han unido con mi
link»: el contador de referidos, con registrados y activos, y sus niveles. El dueño retiró los
referidos y de ella queda la página privada.*

**Como** persona en la lista
**quiero** ver si mi correo quedó confirmado y qué número tengo
**para** saber cómo va mi lugar.

`E-SP-17` · imprescindible · HU-SP-116

**Criterios**

1. Lo consulto en una página a la que solo llego con el enlace privado «Ver mi lugar en la lista» de los correos que lo traen. No pide contraseña.
2. La página dice si confirmé mi correo y, si soy Founding Member, mi número.
3. Ese enlace es largo, aleatorio y solo mío. Sirve para ver mi lugar y para salir de la lista (`HU-SP-123`); para nada más.
4. Un enlace inválido responde igual que uno que no existe, y me ofrece pedir el correo de nuevo.
5. Los correos enviados antes del cambio traen la dirección anterior de la página, que lleva a la nueva.

### HU-SP-118 — Ser Founding Member

**Como** una de las primeras 100 personas en confirmar su correo
**quiero** saber que soy Founding Member y qué número tengo
**para** crear mi cuenta a tiempo y no perder mi lugar.

`E-SP-17` · imprescindible · HU-SP-116

**Criterios**

1. Las primeras 100 inscripciones confirmadas reciben un número del #001 al #100, en el orden en que confirmaron.
2. Me llega un correo que dice «Eres Founding Member #037» cuando recibo el número.
3. Cuando Allfit Space abre, tengo 7 días para crear mi cuenta con el mismo correo. Dos días antes de que venzan me llega un aviso.
4. Si no la creo a tiempo, pierdo el número. Lo recibe la siguiente inscripción confirmada que no tiene número, con el mismo número y 7 días desde ese momento.
5. Antes de que venza mi plazo, el número también pasa a la siguiente persona si salgo de la lista o si el equipo marca mi inscripción como fraude (`HU-BO-035`).
6. Una vez creo mi cuenta, el número es mío y no se transfiere. Solo lo pierdo si borro mi cuenta o por fraude comprobado, y entonces nadie lo hereda.

### HU-SP-119 — Ver mi insignia de Founding Member en mi perfil

**Como** Founding Member
**quiero** ver «Founding Member #037» en mi perfil de Allfit Space
**para** que mi lugar quede reconocido.

`E-SP-17` · imprescindible · HU-SP-118

**Criterios**

1. Al crear mi cuenta de Allfit Space con el mismo correo, ya verificado, mi inscripción queda enlazada a mi cuenta.
2. Si tengo número, mi perfil muestra la insignia con el número de forma permanente, pague Pro o no.
3. El número queda en mi cuenta: no se pierde cuando se borran los datos de la lista (`ADR-050`).
4. Si borro mi cuenta, pierdo la insignia y el número.

### HU-SP-120 — Pagar Allfit Pro al precio de fundador

**Como** Founding Member
**quiero** pagar Allfit Pro a COP 19.900 al mes
**para** mantener ese precio mientras siga suscrito.

`E-SP-17` · imprescindible · HU-SP-119, HU-SP-085

**Criterios**

1. La pantalla de Pro me ofrece la suscripción de fundador solo si tengo número de Founding Member. Los demás ven el precio normal.
2. El precio se mantiene mientras la suscripción siga activa, aunque Allfit suba el precio de Pro.
3. Si la cancelo y vuelvo, ya no tengo el precio de fundador.
4. La suscripción de fundador da Allfit Pro igual que la normal (`HU-SP-086`).

### HU-SP-121 — Recibir mis premios por referidos — retirada

Pedía entregar meses de Allfit Pro por niveles de referidos activos: 5, 15, 30 y 100, con
códigos de oferta de las tiendas. El dueño retiró los referidos de la lista de espera el 24 de
diciembre de 2026 (allfitone#446), antes de que la entrega de premios se construyera. No hay
niveles, premios ni códigos de oferta.

### HU-SP-122 — Enterarme de que Allfit Space abrió

**Como** persona en la lista de espera
**quiero** recibir un correo cuando Allfit Space abra
**para** descargar la app y crear mi cuenta a tiempo.

`E-SP-17` · imprescindible · HU-SP-116

**Criterios**

1. Cuando el equipo marca el lanzamiento (`HU-BO-037`), me llega un correo una sola vez, aunque la acción se repita.
2. Solo lo reciben las inscripciones confirmadas, porque las demás nunca probaron su correo.
3. Dice que Allfit Space ya está disponible, enlaza a las dos tiendas y pide crear la cuenta con el mismo correo de la inscripción, para que mi número quede en ella.
4. Si soy Founding Member, dice mi número y la fecha exacta en que vence mi plazo de 7 días.
5. Dice que, si no creo mi cuenta, mis datos de la lista se borran 90 días después del lanzamiento.
6. Va en mi idioma e incluye el enlace «Ver mi lugar en la lista».

### HU-SP-123 — Salir de la lista de espera

**Como** persona en la lista
**quiero** salir de la lista cuando quiera
**para** que Allfit One deje de tener mis datos.

`E-SP-17` · imprescindible · HU-SP-115

*Historia nueva del 10 de noviembre de 2026. La pide la Ley 1581: quien autoriza puede revocar
la autorización.*

**Criterios**

1. Cada correo de la lista trae un enlace para salir, y la página de mi lugar en la lista también lo ofrece (`HU-SP-117`).
2. Salgo con un botón en la página. Abrir el enlace no borra nada, por la misma razón que en `HU-SP-116`.
3. Al salir se borran mi nombre, mi correo y la huella de mi conexión (y la de mi dispositivo, si me uní antes del 28 de diciembre de 2026), y dejo de recibir correos de la lista.
4. Si era Founding Member y mi plazo no había vencido, mi número pasa a la siguiente persona (`HU-SP-118`).
5. Si ya creé mi cuenta de Allfit Space, salir de la lista no la toca. Mi número se queda en la cuenta.
6. Si nunca creo mi cuenta, mis datos se borran solos 90 días después del lanzamiento.

---

## E-SP-18 · Asistente

El asistente mira lo que la persona registra, detecta lo que vale la pena decir y se lo dice. Si
ella entrena sola, además le deja un cambio listo para confirmar. Si tiene un profesional, el
cambio se le propone a él (`E-STUDIO-15`). La persona lo ve con el nombre «Spot»; aquí se llama
«el asistente». Las decisiones de diseño están en `ADR-053` y `ADR-057`.

Siete reglas gobiernan la épica:

1. **Sin mi autorización, ningún dato mío llega a un modelo.** Una sola autorización cubre todo
   lo que hace el asistente.
2. **Al modelo nunca va quién soy:** ni nombre, ni correo, ni documento, ni teléfono, ni foto,
   ni dirección. Tampoco lo que escribí con mis palabras.
3. **El asistente no cambia nada por su cuenta.** Avisa y propone; el cambio lo aplica una persona
   cuando lo confirma.
4. **Si tengo un profesional, no me propone cambios a mí.** Me informa, y me explica un cambio solo
   después de que mi profesional lo confirma.
5. **Autorizar y retirar es gratis siempre.** Usar el asistente viene con Pro.
6. **Lo generado se dice generado,** y no diagnostica, no infiere condiciones médicas ni receta.
7. **No hay chat en esta versión.** Respondo con un toque: aplicar, descartar, «me sirve» o «no me
   avises de esto».

El asistente habla por seis señales: sesiones perdidas, estancamiento, caída, progreso, nutrición y
plan por terminar. Detectarlas es una regla con números, no la opinión de un modelo.

> **Pendiente.** Un abogado revisa la autorización antes de escribir su texto. La autorización y el
> resumen semanal están construidos en la base y en la API, cerrados en producción y sin pantallas.
> Lo demás no está construido. La épica no forma parte del camino mínimo para lanzar.

### HU-SP-124 — Autorizar que el asistente use mis datos

**Como** persona que usa Allfit Space
**quiero** decidir si el asistente puede usar mis datos
**para** saber qué sale de Allfit One antes de que salga.

`E-SP-18` · después

**Criterios**

1. La primera vez que uso cualquier función del asistente veo un solo texto de autorización. Sin aceptarlo no se envía nada, y el resto de la aplicación funciona igual.
2. El texto dice qué datos cubre: mi entrenamiento, mi nutrición, mis medidas corporales y mi contexto de salud. Dice que lo necesario se envía a una inteligencia artificial externa, que no lo guarda y que no se entrena con ello. Cuál es y en qué país está lo dice la política de privacidad, que se abre desde el texto.
3. El texto dice que nunca se envía mi nombre, correo, documento, teléfono, foto ni dirección.
4. El texto dice que el asistente mira mis registros por su cuenta, sin que yo se lo pida cada vez, y cuánto tiempo guarda Allfit One lo que escribió.
5. El texto dice que los profesionales que me atienden sabrán si no he autorizado (`HU-STUDIO-090`).
6. Se registran la fecha y la versión del texto que acepté.
7. Una sola autorización sirve para todas las funciones del asistente: las mías en Space y las de un profesional que me atiende, sobre lo que yo le comparto. No se me pregunta de nuevo por función.
8. Si cambia el proveedor o lo que cubre, es un texto nuevo y se me pregunta otra vez. Mientras no lo acepte, no se envía nada.
9. Puedo autorizar desde «Privacidad», en mi perfil, sin tener Pro.
10. Esta autorización no le da a ningún gimnasio ni profesional acceso a algo que yo no le comparta ya.
11. Quien tiene esta autorización no ve otra ventana al reconocer una comida con foto (`HU-SP-113`).

> **Por definir con la entrega:** cómo pasa a esta autorización quien solo había aceptado el
> texto de la foto de comida.
>
> **Decidido por el dueño el 26 de diciembre de 2026:** ni este texto ni el de la foto nombran
> el modelo, la empresa ni el país; eso queda en la política de privacidad.
>
> **Texto vigente:** versión `2026-12-25` (allfitone#450). Es la primera, `2026-12-23`, con un solo
> nombre cambiado: dice «Privacidad», como se llama el grupo en mi perfil. Sus palabras están en
> [ASSISTANT_CONSENT_TEXT.md](ASSISTANT_CONSENT_TEXT.md). La pantalla que lo muestra está
> construida (allfitone#449) y aún no se ha visto en un teléfono.

### HU-SP-125 — Retirar mi autorización al asistente

**Como** persona que autorizó al asistente
**quiero** retirar mi autorización
**para** que mis datos dejen de enviarse cuando yo lo decida.

`E-SP-18` · después · HU-SP-124

**Criterios**

1. En «Privacidad», en mi perfil, veo si tengo la autorización, desde cuándo y con qué versión del texto.
2. La retiro cuando quiera, sin dar motivo y sin importar mi plan.
3. Desde ese momento ninguna función del asistente mira ni envía datos míos, ni en Space ni para un profesional.
4. Las propuestas pendientes sobre mí se cancelan, y se borran las notas del asistente y lo que guardaba para escribirlas.
5. Mis resúmenes semanales siguen siendo míos hasta que yo los borre (`HU-SP-127`), y un cambio que ya se aplicó a mi plan se queda.
6. Queda registrado cuándo la retiré.
7. Puedo volver a autorizar después; acepto el texto vigente en ese momento.

### HU-SP-126 — Ver el resumen de mi semana

**Como** persona con Pro
**quiero** un resumen de mi semana
**para** entender cómo voy sin revisar cada sesión.

`E-SP-18` · después · HU-SP-124, HU-SP-086

**Criterios**

1. Lo pido yo; no se genera solo.
2. La semana va de lunes a domingo, en mi zona horaria. Puedo pedir el de la semana que acaba de terminar o el de la que va corriendo.
3. Dice qué entrené, cómo comí y qué cambió frente a la semana anterior. Solo habla de lo que registré: si no registré comidas, no dice nada de nutrición.
4. Si esa semana no registré nada, se me dice y no se envía nada a ningún modelo.
5. Dice que fue generado, y a partir de cuáles de mis datos.
6. No diagnostica, no infiere condiciones médicas ni receta.
7. Se guarda uno por semana. Si lo pido de nuevo, reemplaza al anterior.
8. Si el asistente no responde, veo mi semana como siempre, sin resumen y sin un texto inventado. Puedo intentarlo después.
9. Sin Pro veo qué es y que viene con Pro (`HU-SP-084`); no se envía nada.
10. Hay un límite de usos por plan. Al alcanzarlo se me dice cuándo vuelvo a tener, y no se envía nada.

Nota del 25 de diciembre de 2026: mientras el asistente solo esté abierto al equipo de Allfit One, antes de invitar al primer gimnasio, no se pide plan para el resumen. Basta la autorización vigente (`HU-SP-124`) y el límite es uno por semana. Los criterios 9 y 10 vuelven a aplicar desde ese momento.

### HU-SP-127 — Ver y borrar mis resúmenes

**Como** persona que ha pedido resúmenes
**quiero** ver los anteriores y borrar los que no quiera
**para** conservar solo lo que me sirve.

`E-SP-18` · después · HU-SP-126

**Criterios**

1. Veo mis resúmenes del más reciente al más antiguo, cada uno con su semana y la fecha en que se generó.
2. Borro cualquiera. Borrar un resumen no borra ningún entrenamiento ni comida.
3. Los sigo viendo si bajo a gratis o si retiro mi autorización.
4. Ningún gimnasio ni profesional los ve: son míos y no pertenecen a ninguna categoría que comparto.

### HU-SP-128 — Ver qué leyó el asistente de mis datos

**Como** persona que autorizó al asistente
**quiero** ver en mi registro de accesos cada vez que leyó mis datos
**para** saber qué usó y para quién.

`E-SP-18` · después · HU-SP-124

**Criterios**

1. Cada lectura del asistente deja una línea en mi registro de accesos, con la fecha, la categoría que leyó y para qué.
2. La línea dice que fue el asistente y no una persona. Si leyó para un profesional, dice de qué organización.
3. La línea existe aunque el asistente después no haya dicho nada.
4. Para un profesional, el asistente solo lee lo que yo le comparto a él. Una sesión que oculté no se lee.
5. Sin mi autorización no hay lectura, y por eso no hay línea.

### HU-SP-129 — Recibir una nota sobre lo que registré

**Como** persona con Pro que autorizó al asistente
**quiero** que me diga lo que vio en mis registros
**para** darme cuenta de algo que yo no había notado.

`E-SP-18` · después · HU-SP-124, HU-SP-086

**Criterios**

1. Recibo como máximo una nota al día. La de después de terminar una sesión tiene prioridad.
2. Cada nota sale de una de las seis señales y dice los datos en que se apoya: «Llevas cuatro semanas cumpliendo tu plan».
3. Las sesiones perdidas y las caídas me avisan también en el teléfono y por correo, si no apagué esos canales para el asistente. Las demás notas se quedan en la aplicación.
4. El aviso del teléfono y el correo no dicen cifras ni ejercicios: dicen que hay algo y me llevan a la aplicación.
5. Si tengo un profesional y la señal pide un cambio, no se me dice nada hasta que esa persona decida (`HU-SP-131`).
6. A cada nota le respondo «me sirve» o «no me sirve». Tres «no me sirve» seguidos del mismo tipo apagan ese tipo; puedo volver a encenderlo.
7. Está en el idioma que elegí, y las cargas en mi unidad.
8. Si el modelo no responde recibo igual el aviso, escrito por una regla. Nunca un dato inventado.

### HU-SP-130 — Aplicar un cambio que el asistente propone para mi rutina

**Como** persona que entrena sin un profesional
**quiero** que el asistente me deje listo un ajuste de mi rutina
**para** decidirlo con un toque en vez de editarla a mano.

`E-SP-18` · después · HU-SP-129, HU-SP-044, HU-SP-048

**Criterios**

1. Veo qué cambia, desde qué valor y hacia cuál, por qué, y las sesiones en que se apoya.
2. Aplico, ajusto los valores antes de aplicar, o digo «ahora no». Mientras no decida, nada cambia.
3. Al aplicar, mi rutina y mi programa ganan una versión, y las sesiones que me faltan ya salen con el cambio. Lo que ya entrené queda como estaba.
4. Si cambié la rutina después de que se escribió la propuesta, no se aplica y se me dice. No pisa lo que hice.
5. Aplicar dos veces hace el cambio una sola vez.
6. La propuesta vence a los 14 días.
7. Si declaré una molestia vigente, no se me propone subir carga ni volumen en esa zona.
8. Si me asignan un profesional, dejo de recibir propuestas y las que tenía pendientes se cancelan.
9. Tres semanas después se me dice cómo me fue con el cambio.
10. Lo que ya decidí cuenta. Si digo «ahora no», pasan 14 días antes de que se me proponga otro cambio en ese ejercicio. Si digo que no estoy de acuerdo, ese tipo de cambio no vuelve en ocho semanas.
11. La siguiente propuesta tiene en cuenta cómo me fue con la anterior: si bajar la carga no ayudó, se me propone otra cosa cuando la hay. Nunca se me reclama lo que decidí.

### HU-SP-131 — Entender un cambio que hizo mi profesional

**Como** persona con un profesional
**quiero** saber por qué cambió mi plan
**para** entrenar entendiendo la decisión.

`E-SP-18` · después · HU-SP-124, HU-SP-037

**Criterios**

1. Cuando mi profesional confirma un cambio que el asistente le propuso, veo el cambio en mi plan con una explicación corta.
2. Nunca veo una propuesta que mi profesional no haya confirmado, ni que la descartó.
3. Tres semanas después veo cómo me fue con ese cambio.
4. Si mi profesional confirmó una observación, la leo en Space.
5. Un cambio que mi profesional hizo a mano se ve como siempre, sin explicación del asistente.

### HU-SP-132 — Elegir cuánto me dice el asistente

**Como** persona que autorizó al asistente
**quiero** elegir cuánto me dice y por dónde
**para** que me sirva sin molestarme.

`E-SP-18` · después · HU-SP-129, HU-SP-078

**Criterios**

1. Elijo entre tres niveles: apagado, que avise, o que avise y proponga.
2. Apagarlo no retira mi autorización ni borra nada.
3. Desde una nota puedo decir «no me avises de esto» y ese tipo se calla. Veo lo que callé y lo vuelvo a encender.
4. El asistente tiene su propia categoría en mis preferencias de avisos: apago su teléfono o su correo sin tocar los demás.
5. Mi profesional no ve mi nivel, ni lo que callé, ni lo que marqué como «no me sirve».

### HU-SP-133 — Ver y corregir lo que el asistente sabe de mí

**Como** persona que autorizó al asistente
**quiero** ver todo lo que recuerda de mí
**para** corregirlo o borrarlo.

`E-SP-18` · después · HU-SP-129

**Criterios**

1. Veo en un solo lugar lo que declaré, mis molestias, lo que callé, las notas que me escribió y las propuestas con su resultado, cada cosa con su fecha.
2. Corrijo o borro cada una. Lo que borro no vuelve a usarse.
3. Olvidar una propuesta que ya se aplicó borra su contenido, y no deshace el cambio en mi plan.
4. Si dejo un gimnasio o cambio de profesional, esto sigue conmigo.
5. Al borrar mi cuenta se borra todo.

### HU-SP-135 — Pedir una comida para llegar a mi meta del día

**Como** persona que autorizó al asistente
**quiero** que me arme una comida con lo que suelo comer
**para** llegar a mi meta de hoy sin tener que pensarla.

`E-SP-18` · después · HU-SP-124, HU-SP-068, HU-SP-071

**Criterios**

1. En Comida, en el día de hoy, veo una línea del asistente con lo primero que le falta a mi meta y la oferta de armarme la comida de esta hora. Mira toda mi meta, en este orden: proteína (desde 10 g), calorías (desde 100 kcal), carbohidratos (desde 15 g) y grasa (desde 5 g). Si mi meta solo pone un máximo de calorías, cuenta lo que queda hasta ese máximo. Aparece solo si autoricé al asistente, no lo tengo apagado y a mi día le caben al menos 100 kcal.
2. La pido yo, al tocar la línea. No se arma sola ni para todos cada día.
3. Se arma solo con alimentos del catálogo que yo ya registré. La plataforma no guarda alergias ni lo que no como, así que nunca me sugiere algo que no haya elegido antes.
4. Un modelo elige cuáles de mis alimentos van juntos y cómo se llama la comida. No escribe ninguna cifra: las cantidades salen de lo que suelo comer de cada alimento, y todo lo que aporta la comida lo calcula la plataforma con el catálogo.
5. Apunta a eso primero que me falta, hasta lo que cabe en una sola comida: 60 g de proteína, 800 kcal, 100 g de carbohidratos o 30 g de grasa. Nunca supera las calorías que le quedan a mi día ni ningún otro máximo de mi meta. Tiene entre uno y cuatro alimentos. Para llegar crece lo que aporta lo que me falta y lo demás se queda en la cantidad que suelo comer; si lo que faltan son calorías, crece todo el plato, hasta una vez y media.
6. Veo el nombre de la comida, a qué comida del día corresponde, qué aporta de lo que me falta y cuántas calorías, y cada alimento con sus gramos.
7. «Agregar» la registra como una comida mía de hoy, igual a cualquier otra: la corrijo, la borro o la deshago al instante. Una sugerencia se agrega una sola vez, y solo el día para el que se armó.
8. «Dame otra opción» pide otra. No me repite una combinación que ya me ofreció hoy.
9. No cambia mi meta, ni la mía ni la que me propuso un profesional.
10. Si ya llegué a mi meta o no me quedan calorías, se me dice y no se envía nada a ningún modelo. Lo mismo si no he registrado alimentos del catálogo.
11. Si el asistente no responde, o su respuesta no se puede mostrar, se me dice que no pudo armarla. No se inventa una comida y el intento no cuenta para mi límite. Si con lo que he registrado ya no sale otra comida que se ajuste a mi meta, se me dice eso y se me ofrece registrar otros alimentos, no volver a intentarlo.
12. Hay un límite de comidas sugeridas al día: ocho, o el que declare mi plan. Al alcanzarlo se me dice y no se envía nada.
13. Sin mi autorización vigente no se lee ni se envía nada (`HU-SP-124`). Si la retiro, las sugerencias guardadas se borran; las comidas que ya agregué son mías y se quedan.
14. Una sugerencia se guarda 30 días. Al borrar mi cuenta se borran todas.
15. Al modelo no se le envía mi nombre, ninguna fecha ni ningún identificador: solo qué comida del día es, cuánto me falta y cuánto me cabe de cada parte de mi meta y, de cada alimento, su nombre, cuánto suelo comer y qué aporta.

Nota del 26 de diciembre de 2026: mientras el asistente solo esté abierto al equipo de Allfit One no se pide plan para las comidas sugeridas, igual que con el resumen semanal (`HU-SP-126`). Las sugerencias no aparecen en «Lo que Spot sabe de ti» (`HU-SP-133`).

### HU-SP-136 — Recibir un consejo entre serie y serie

**Como** persona que autorizó al asistente
**quiero** que me diga qué hacer en la siguiente serie
**para** entrenar con la carga que me toca sin tener que calcularla.

`E-SP-18` · después · HU-SP-124, HU-SP-100, HU-SP-132

**Criterios**

1. Mientras entreno, al marcar una serie de trabajo aparece sobre el descanso, como mucho, un consejo. Si la serie salió como se pedía, el asistente no dice nada.
2. Si me sobran 2 repeticiones o más y no la marqué como muy dura (RPE 9 o 10), me sugiere subir un salto: 2,5 kg o 5 lb. Si ese salto pasa del 5 % de la carga, no lo sugiere.
3. Si cumplo lo pedido con mucho esfuerzo (RPE 9 o 10), me dice que me quede en esa carga. Lo dice una vez por ejercicio.
4. Si me faltan 2 repeticiones o más, me sugiere bajar entre 5 y 10 %, a un múltiplo de 2,5 kg o 5 lb. Si me faltan 4 o más, baja hasta donde puede. Si no hay un múltiplo en ese margen, no sugiere nada.
5. Si me faltan repeticiones y descansé menos de dos tercios de lo que pide la rutina, me dice que descanse completo y repita con la misma carga. Lo dice una vez por ejercicio.
6. Si quedo a una repetición de mi mejor serie con esa carga, o la igualo, me dice cuántas repeticiones la superan. Lo dice una vez por ejercicio.
7. Al abrir un ejercicio, si la última vez, hace 14 días o menos, cumplí todas las series con la misma carga, me sugiere empezar con un salto más.
8. Cuando sugiere otra carga, yo decido con dos botones: usarla o seguir con la que traía. Si la uso, se pone en las series que me faltan de ese ejercicio, menos en las que tienen otra carga. Si sigo igual, no me la vuelve a sugerir en esa sesión.
9. No opina sobre calentamientos, series descendentes ni al fallo, ni sobre una serie que pide otras repeticiones u otra carga: ese es mi plan.
10. Si declaré una molestia vigente, nunca me sugiere subir en los ejercicios de esa zona, ni en ninguno si no dije dónde.
11. Si un profesional gestiona mi plan, nunca me sugiere pasar de la carga que puso en la rutina. Mi plan no cambia por usar un consejo.
12. Funciona sin señal: el consejo se calcula en el teléfono y ningún modelo interviene.
13. Aparece solo si autoricé al asistente y no lo tengo apagado. En una sesión de un plan gestionado tampoco aparece si el gimnasio o mi profesional lo apagó.
14. Lo que me aconsejó y lo que decidí se guarda con la sesión y lo ve quien puede ver esa sesión (`HU-STUDIO-096`). Se borra con la sesión, al retirar mi autorización, al borrar mi cuenta y a los 12 meses.

---

## Resumen

| Épica | Historias | Imprescindibles |
| --- | --- | ---: |
| `E-SP-00` Entrar a la aplicación | `HU-SP-001` – `HU-SP-005` | 4 de 5 |
| `E-SP-01` Registro y onboarding | `HU-SP-006` – `HU-SP-015`, `HU-SP-096` – `HU-SP-099`, `HU-SP-101` | 12 de 15 |
| `E-SP-02` Invitaciones y relaciones | `HU-SP-016` – `HU-SP-020`, `HU-SP-095` | 3 de 6 |
| `E-SP-03` Perfil, cuerpo y salud | `HU-SP-021` – `HU-SP-028`, `HU-SP-137` | 2 de 9 |
| `E-SP-04` Mis datos y quién los ve | `HU-SP-029` – `HU-SP-036`, `HU-SP-134`, `HU-SP-138` – `HU-SP-139` | 7 de 11 |
| `E-SP-05` Agenda y asignaciones | `HU-SP-037` – `HU-SP-041` | 5 de 5 |
| `E-SP-06` Contenido de entrenamiento propio | `HU-SP-042` – `HU-SP-050`, `HU-SP-102` – `HU-SP-107`, `HU-SP-110` | 5 de 16 |
| `E-SP-07` Registro de ejecución | `HU-SP-051` – `HU-SP-056`, `HU-SP-111` | 6 de 7 |
| `E-SP-08` Historial y progreso | `HU-SP-057` – `HU-SP-063`, `HU-SP-112` | 1 de 8 |
| `E-SP-09` Catálogo y sin conexión | `HU-SP-064` – `HU-SP-066` | 3 de 3 |
| `E-SP-10` Nutrición | `HU-SP-067` – `HU-SP-074`, `HU-SP-113` – `HU-SP-114` | 0 de 10 |
| `E-SP-11` Sincronización con apps de salud | `HU-SP-075` | 0 de 1 |
| `E-SP-12` Contacto y notificaciones | `HU-SP-076` – `HU-SP-078` | 0 de 3 |
| `E-SP-13` Mi plan con el gimnasio | `HU-SP-079` – `HU-SP-082` | 4 de 4 |
| `E-SP-14` Qué pasa si no pago | `HU-SP-083` | 0 de 1 |
| `E-SP-15` Allfit Pro | `HU-SP-084` – `HU-SP-088` | 5 de 5 |
| `E-SP-16` Hoy y navegación | `HU-SP-089` – `HU-SP-094`, `HU-SP-100` | 4 de 7 |
| `E-SP-17` Lista de espera y lanzamiento | `HU-SP-115` – `HU-SP-123` | 9 de 9 |
| `E-SP-18` Asistente | `HU-SP-124` – `HU-SP-133`, `HU-SP-135` – `HU-SP-136` | 0 de 12 |
| **Total** | **137 historias** | **70 imprescindibles** |

El camino mínimo para lanzar es: crear cuenta y entrar, activar el Fitness ID,
ver qué toca hoy, entrenar y registrarlo aunque no haya señal, ver el historial,
aceptar la invitación de un gimnasio, decidir qué se comparte y poder cortarlo,
y tener Pro, por el gimnasio o pagándoselo a Allfit. Los planes presenciales
de un gimnasio se pagan dentro de la aplicación, con Mercado Pago (`ADR-048`).

**Nutrición no está entre lo imprescindible** aunque ya tenga todo el modelo
listo: es la rebanada más independiente y puede entrar justo después del
lanzamiento sin tocar nada de lo demás. Lo mismo con el contenido propio: quien
llega por un gimnasio recibe su programa asignado y no necesita crear el suyo.
