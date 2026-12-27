# Historias de usuario — Allfit Backoffice

**Estado:** baseline V1 — acceso Backoffice recertificado con separación de deberes<br>
**Fecha:** 3 de agosto de 2026<br>
**Producto:** el panel interno de Allfit. No lo usa ninguna persona que entrena ni ningún gimnasio.

Este documento es **autocontenido**: no hay que abrir ningún otro archivo para
entenderlo ni para construir a partir de él.

---

## 1. Cómo se lee una historia

```markdown
### HU-BO-012 — Título escrito desde quien actúa

**Como** <quién>
**quiero** <qué>
**para** <para qué>.

`E-BO-03` · imprescindible

**Criterios**

1. <regla verificable, en lenguaje de negocio>
```

| Elemento | Qué significa |
| --- | --- |
| `HU-BO-###` | Identificador estable. No se reutiliza nunca |
| `E-BO-##` | Épica a la que pertenece |
| Prioridad | `imprescindible` sin esto no se lanza · `importante` debería estar · `después` puede esperar |

Los criterios describen **qué debe ser cierto**, no cómo se ve. No incluyen
nombres de endpoints, tablas ni códigos de error: eso vive en el contrato
técnico.

## 2. Quién usa el Backoffice

`allfit_admin` lets a person on the Allfit One team sign in to the Backoffice and,
since ADR-046, brings all thirteen platform duties for as long as the person holds
it. Every operation still checks, in its own transaction, the duty it names and the
required authentication level. Without the role, a Backoffice session can do
nothing. A duty granted on its own lasts at most 90 days; only temporary duties
granted before ADR-046 are of that kind.

| Modo de actuación | Deberes principales | Límite |
| --- | --- | --- |
| Soporte ordinario (`A10`) | métricas, diagnóstico y metadatos de soporte | No ve contenido personal, entrenamiento, cuerpo, salud, nutrición ni medios |
| Curaduría/verificación (`A11`) | catálogo global o verificación de credenciales | Cada deber es independiente; curar no permite verificar |
| Seguridad/privacidad (`A12`) | administrar accesos, auditar break-glass, gestionar solicitudes legales | Never reviews a window they requested (ADR-046) |

Una persona puede recibir más de un deber, pero la separación se comprueba en
cada caso: nadie se autoasigna; solicitante, aprobadores y revisor son personas
distintas cuando el flujo lo exige; un deber vencido o revocado corta el acceso
de inmediato.

Since ADR-046 an administrator acts in all three modes. Self-approved break-glass,
partial person search with full name and contact, and an optional case reference
are built too (ADR-046 decisions 2, 4 and 5): nobody approves a window any more,
and the requester and the reviewer are still different people. The stories below
say so where their criteria changed.

Dos aclaraciones de nombre:

- **`admin` de una organización** es alguien de un gimnasio: administra su gimnasio y no ve datos de entrenamiento por ese rol.
- **`allfit_api`, `allfit_support`, `allfit_worker_*`** y similares son roles de conexión de la base de datos, no personas ni deberes humanos.

## 3. Lo que el Backoffice puede y lo que no

**Sí puede, con el deber correspondiente:** consultar metadatos mínimos, crear
gimnasios y entregarlos, publicar contenido global, verificar títulos
profesionales, consultar información comercial minimizada y ayudar a iniciar
flujos de identidad sin modificar los datos directamente.

Training content is read only through a standard break-glass window. Body,
health and the nutrition log need a restricted window. Since ADR-046 both open on
request and last 60 minutes, and the other administrator reviews them afterwards.
Fotos, archivos, identidad
y contacto completos, secretos de autenticación, pagos detallados, raw de
sensores y notas privadas no son categorías aprobables por break-glass.

**No puede:**

| No puede | Por qué |
| --- | --- |
| Crear la cuenta de una persona | La persona se registra sola y acepta sus propios términos. Allfit invita, no suplanta |
| Cambiar directamente nombre, correo, teléfono, contraseña o cuenta vinculada | La identidad permanece bajo control de la persona y de sus pruebas de acceso |
| Reescribir el historial de entrenamiento, cuerpo, salud o nutrición | Ese historial es suyo. Se corrige desde su app o mediante propuesta de su coach |
| Operar un gimnasio en nombre de su dueño | Se le entrega y él lo administra desde Allfit Studio |
| Cobrar o mover dinero | Los cobros los reporta la pasarela |
| Leer contenido sensible por tener `allfit_admin` | El rol base permite entrar; el deber y, cuando aplica, break-glass autorizan cada operación |
| Review my own exceptional access | Since ADR-046 an administrator opens their own window, but the reviewer is never the requester or the subject |
| Borrar el registro de accesos, roles o deberes | Nadie puede, para que la evidencia sirva de algo |

Cada lectura permitida o denegada de datos de una persona queda registrada antes
de entregar contenido. La persona afectada puede ver quién accedió, la categoría,
el propósito, el momento y el resultado; nunca se expone el expediente interno
ni el contenido consultado. Si la auditoría falla, la lectura no ocurre.

---

## E-BO-01 · Entrar

### HU-BO-001 — Iniciar sesión

**Como** integrante del equipo de Allfit
**quiero** entrar al Backoffice con mi cuenta
**para** trabajar.

`E-BO-01` · imprescindible

**Criterios**

1. Entro con mi correo, contraseña y un código TOTP de seis dígitos. En el primer acceso enroló un autenticador mediante QR o clave manual antes de obtener una sesión.
2. El correo debe estar verificado y debo ser una persona activa con rol base `allfit_admin` vigente; si falta cualquiera de estas condiciones **no entro**, aunque la cuenta exista.
3. Correo, contraseña, cuenta, persona o rol inválidos producen la misma respuesta. Un código incorrecto no revela más información y el intento termina al quinto fallo.
4. La sesión sólo nace después de que WorkOS confirme el challenge TOTP y PostgreSQL materialice AAL2 para ese `sid`. No se infiere AAL2 de claims, grupos, `auth_time`, rol o Application.
5. La sesión del Backoffice es independiente de la de Allfit Studio: entrar a uno no me mete al otro. It expires after 12 hours at most and after 60 minutes of inactivity (ADR-046).
6. Each screen and action checks, inside its transaction, a duty in force and `required_aal=2`. Since ADR-046 the role brings every duty, so an administrator who signs in holds them all.
7. Esta evidencia V1 combina contraseña y TOTP. No es resistente al phishing y no se presenta como equivalencia integral a una oferta AAL2 moderna con WebAuthn/passkeys.
8. El navegador reanuda un challenge o enrolamiento pendiente después de recargar, pero nunca persiste correo, contraseña, código, QR, clave TOTP ni identidad del proveedor.
9. Mientras se comprueba la sesión o hay una respuesta indeterminada, el contenido autenticado permanece desmontado. Una respuesta perdida tras verificar TOTP se resuelve comprobando la sesión antes de repetir el mismo comando idempotente.

### HU-BO-002 — Cerrar sesión

**Como** integrante del equipo
**quiero** cerrar sesión
**para** dejar el equipo libre.

`E-BO-01` · imprescindible

**Criterios**

1. Al cerrar sesión se revoca primero la sesión opaca local, se elimina su cookie host-only y se solicita la revocación del `sid` exacto en WorkOS.
2. Repetir el cierre, cerrar una sesión ya ausente o usar `manual`, `inactivity` o `recovery` produce el mismo resultado seguro y no redirige a Hosted AuthKit.
3. The session expires on its own after 60 minutes of inactivity or 12 hours (ADR-046), and the worker retries any partial external revocation.
4. Retirar el rol base, recuperar el factor o cambiar la contraseña corta también las sesiones Backoffice y los intentos pendientes.
5. El navegador desmonta inmediatamente el contenido autenticado, sincroniza el cierre entre pestañas y revalida al recuperar visibilidad o restaurar el historial. Si no puede confirmar el cierre, muestra una recuperación segura sin datos del operador.

### HU-BO-003 — Recuperar mi contraseña

**Como** integrante del equipo que olvidó su contraseña
**quiero** restablecerla
**para** volver a entrar.

`E-BO-01` · imprescindible

**Criterios**

1. Pido el restablecimiento con mi correo y WorkOS envía un enlace temporal desde su dominio alojado `*.authkit.app`; Backoffice no usa el correo propio de Allfit One (Amazon SES) para este flujo.
2. El mensaje y la respuesta `202` son los mismos exista o no la cuenta y aunque el proveedor tarde o falle.
3. Al cambiar la contraseña se cierran mis sesiones Studio y Backoffice y se invalidan intentos Backoffice pendientes, sin eliminar mi factor TOTP activo.
4. `auth.allfit.one` está diferido. Incorporarlo después cambia configuración y branding de páginas alojadas, no contratos ni sesiones locales.
5. El formulario siempre presenta la misma confirmación y no conserva el correo después de solicitar el restablecimiento.

---

## E-BO-02 · Panel de inicio

### HU-BO-004 — Ver cómo va el negocio

**Como** fundador
**quiero** abrir el Backoffice y ver el estado de Allfit
**para** saber si el lanzamiento está funcionando.

`E-BO-02` · imprescindible

**Criterios**

1. Veo cuántas personas se registraron y cuántas estuvieron activas esta semana.
2. Veo cuántos gimnasios hay y cuántos están operando de verdad, no solo creados.
3. Veo cuántas suscripciones activas hay y cuánto se está facturando.
4. Veo cuántas personas tienen Pro y por cuál vía: pagándole a Allfit o por su gimnasio.
5. Cada número dice de qué periodo es. Un número sin periodo no se muestra.
6. Si algo no se puede calcular aparece vacío, **no en cero**. Cero y "no sé" son cosas distintas.
7. El panel exige el deber `view_platform_metrics`; sólo expone agregados con umbral mínimo y nunca permite navegar desde una cifra hasta el contenido de una persona.

### HU-BO-038 — Ver cuántas señales abriría Spot

**Como** fundador
**quiero** ver cuántas señales abriría Spot cada día y de qué tipo
**para** ajustar los umbrales antes de que le avise a alguien.

`E-BO-02` · importante

*Historia nueva del 23 de diciembre de 2026. Sale de la fase 1 de `ADR-057`.*

**Criterios**

1. Veo los últimos catorce días: cuántas personas tenían Allfit Pro, cuántas estaban activas, para cuántas había alguna señal y cuántas señales nuevas hubo.
2. Veo cada tipo de señal con sus umbrales vigentes, sus señales por persona y semana, y su peor semana.
3. La pantalla dice si se puede avanzar: catorce días medidos, tres señales o menos por persona y semana en promedio, y ningún tipo que en una semana se abra para más de una de cada cuatro personas.
4. Un día cuenta con cinco personas o más y con los umbrales vigentes. Al cambiar un umbral, los días medidos empiezan de cero.
5. Con una a cuatro personas el día no publica cifras. Con ninguna muestra cero.
6. Solo hay sumas: ninguna cifra lleva a una persona. Nadie recibe nada por lo que se cuenta aquí.
7. Exige el deber `view_platform_metrics`. Consultarlo no se registra, como el panel de negocio.

### HU-BO-039 — Leer lo que Spot escribió en sombra

**Como** fundador
**quiero** ver cómo terminaron las ejecuciones de Spot y leer lo que escribió en sombra
**para** decidir si puede empezar a avisarle a la gente.

`E-BO-02` · importante

*Historia nueva del 24 de diciembre de 2026. Sale de la fase 3 de `ADR-057`.*

**Criterios**

1. Veo los últimos catorce días: cuántas ejecuciones terminaron cada día, cuántas dejaron un texto de un modelo, cuántas el aviso de una regla, cuántas terminaron sin nada que decir y cuántas rotas, y lo que costaron.
2. La pantalla dice si se puede avanzar: catorce días sin ejecuciones rotas, menos de uno de cada cinco textos escrito sin modelo, menos del 15 % de los borradores rechazados por la revisión y treinta propuestas en sombra.
3. Veo por qué una ejecución no terminó en un texto de un modelo, lo más frecuente primero.
4. Leo los últimos cincuenta textos en sombra como los leería quien los recibe: el mensaje, lo que el profesional podría enviarle a la persona y los cambios que propone.
5. Ningún texto dice de quién es: donde nombra a la persona dice «tu cliente», y un ejercicio que alguien creó no se nombra. Tampoco lleva a la persona, a su plan ni a su profesional.
6. Leer un texto es leer sobre alguien: cada persona cuyos textos se muestran recibe una línea en su registro de accesos, con quién leyó. Si esa línea no se puede escribir, no se lee nada.
7. Que ninguna propuesta haría daño lo dice quien firma la guía al leerlas. La pantalla no lo marca.
8. Exige el deber `view_platform_metrics`.

### HU-BO-040 — Ver cómo le va a Spot

**Como** fundador
**quiero** ver qué hace la gente con lo que Spot le propone y si sus notas sirven
**para** decidir si Spot se abre a todos.

`E-BO-02` · importante

*Historia nueva del 25 de diciembre de 2026. Sale de la fase 4 de `ADR-057`.*

**Criterios**

1. Veo cinco cifras de los últimos noventa días: propuestas confirmadas sobre las decididas, confirmadas sin ajustar, tiempo hasta la decisión, confirmadas que mejoraron y notas que sirven.
2. La pantalla dice primero si se cumple la única meta: que se confirme la mitad o más de lo que se decide. Las otras cuatro cifras no dicen si van bien o mal.
3. Decidida es confirmada o descartada. Lo que venció sin decisión se cuenta aparte. Lo que espera, lo que está en sombra, lo que el plan dejó atrás y lo cancelado no cuentan.
4. «Sin ajustar» mira las confirmadas que cambiaban valores: cuenta las que entraron al plan tal como se propusieron. Una observación no tiene valores, y una propuesta que la persona pidió olvidar no cuenta.
5. El tiempo es la mediana entre que aparece la propuesta y alguien la confirma o la descarta.
6. «Mejoraron» mira las confirmadas con resultado a las tres semanas. Un resultado que no se pudo medir no cuenta.
7. «Notas que sirven» mira las notas a las que la persona reaccionó.
8. Veo las mismas cinco cifras por destinatario (personas que entrenan solas y profesionales) y por tipo de señal.
9. Con una a cuatro personas detrás, una línea no publica cifras. Tampoco se publica una línea que permitiría calcularla restando: los dos destinatarios se muestran juntos o ninguno, y los tipos de señal de un destinatario solo cuando los grupos pequeños suman cinco personas o más. Con nadie, la cuenta muestra cero.
10. Una cifra sin nada que dividir aparece vacía, **no en cero**.
11. Solo hay sumas: ninguna cifra lleva a una persona. Consultarlo no se registra, como el panel de negocio.
12. Exige el deber `view_platform_metrics`.

### HU-BO-041 — Ver lo que cuesta Spot

**Como** fundador
**quiero** ver cuánto gasta Spot en modelos, por función y por modelo
**para** saber si el gasto es el esperado antes de abrirlo a más gente.

`E-BO-02` · importante

*Historia nueva del 27 de diciembre de 2026. Sale de `ADR-057` y cierra `TECH-353`.*

**Criterios**

1. En «Cifras de Spot» veo el gasto del mes hasta hoy, el de hoy y el del mes anterior completo, en dólares.
2. Veo una línea por función y por modelo, primero la que más gastó este mes, con cuántas peticiones hizo. Cada función y cada modelo se leen por su nombre.
3. Veo cuánto puede gastar cada función en un día y cuánto lleva hoy. La que no tiene tope lo dice.
4. Lo que cuesta menos de un centavo se lee así, nunca como cero.
5. El día y el mes cambian a medianoche UTC, las siete de la noche en Colombia.
6. El gasto incluye la comida reconocida por foto, con su propia línea. Se cuenta desde que `TECH-344` está en producción; lo anterior solo está en la factura de AWS.
7. Si el gasto no se puede leer, las cinco cifras siguen en pantalla y puedo reintentar.
8. Solo hay sumas: ninguna cifra lleva a una persona. Consultarlo no se registra.
9. Exige el deber `view_platform_metrics`.

### HU-BO-005 — Ver qué necesita atención

**Como** integrante del equipo
**quiero** que el panel me muestre lo pendiente o atascado
**para** no tener que salir a buscarlo.

`E-BO-02` · importante

**Criterios**

1. Veo cobros fallidos recientes y suscripciones suspendidas.
2. Veo verificaciones de título pendientes.
3. Veo gimnasios creados que nadie ha reclamado.
4. Veo errores del sistema que se estén repitiendo.
5. Desde cada aviso llego directo a donde se resuelve.
6. Cada destino vuelve a comprobar su deber específico; ver un contador no concede acceso al expediente ni a sus datos.

---

## E-BO-03 · Personas

### HU-BO-006 — Buscar a una persona

**Como** integrante del equipo atendiendo un caso
**quiero** encontrar a alguien por su correo, nombre o identificador
**para** poder ayudarlo.

`E-BO-03` · imprescindible

**Criterios**

1. I search in one field, «Nombre, correo o teléfono», by part of a name, an email or a phone, or by the person's identifier, with at least two characters. A `%` or `_` is searched as itself, so a search never lists everybody (ADR-046).
2. Results show the name, email, phone and account state of up to 25 people in name order; if more match, the screen says there are more (ADR-046).
3. Si no hay resultados se dice claramente; no aparece una lista vacía sin explicación.
4. The search requires `diagnose_support_metadata`, which the admin role brings. A case reference is optional and, when I give one, must be a traceable code. Every search is logged even if it finds nobody, and every person it returns gets an access event she can see (ADR-046).

### HU-BO-007 — Ver el estado operativo de una persona

**Como** integrante del equipo
**quiero** abrir su estado operativo minimizado
**para** entender el caso sin acceder a su contenido personal.

`E-BO-03` · imprescindible

**Criterios**

1. I see the identifier, name, full email and phone, account state, age of the account and verification state; never the identity provider's subject (ADR-046).
2. Veo que existen perfil, relaciones, plan, Pro y permisos, junto con sus estados y fechas; no veo objetivos, contenido, pagos ni destinatarios desde esta ficha.
3. Para resolver un caso de entrenamiento uso `HU-BO-008`; para cuerpo, salud o nutrición uso `HU-BO-009`. Ninguna pantalla amplía silenciosamente la categoría aprobada.
4. The file requires `diagnose_support_metadata` and logs the read. A case reference is optional and, when given, must be a traceable code; to start, resend or cancel an account recovery from the file I still give one (ADR-046).
5. La ficha carga aunque falten datos y representa desconocido como vacío, nunca como cero o falso.

### HU-BO-008 — Ver el entrenamiento de una persona

**Como** integrante del equipo atendiendo un problema de registro
**quiero** ver sus sesiones y su agenda
**para** entender qué pasó.

`E-BO-03` · imprescindible

**Criterios**

1. Veo su historial de sesiones con fecha, tipo de actividad y si quedó completa.
2. Puedo abrir una sesión y ver lo que registró: series, cargas, distancias o duración según la modalidad.
3. Veo su agenda: qué tiene planeado y de qué programa viene.
4. Veo también lo que ella ocultó a algún gimnasio, indicando para cuál está oculto.
5. I can only read through my own standard break-glass window for that person, case, purpose and categories. Asking opens it at once and it lasts 60 minutes; nobody else approves it, and the other administrator reviews it afterwards (ADR-046).
6. Each read revalidates AAL2, duty, window, category and validity, and logs an allowed or denied result before returning content. Since ADR-046 a new window has no quorum to complete.

### HU-BO-009 — Ver cuerpo, salud y nutrición

**Como** integrante del equipo
**quiero** consultar sus mediciones, su contexto de salud y su registro de comidas
**para** resolver casos que involucren esos datos.

`E-BO-03` · importante

**Criterios**

1. Veo mediciones corporales, dolores y limitaciones declaradas, y las comidas que registró con sus valores.
2. **Ninguna foto ni ningún archivo se abre desde el Backoffice.** Ni fotos de progreso corporal, ni fotos de comida, ni documentos. Se guardan y la persona los ve en su aplicación, pero desde aquí no son accesibles.
3. Donde hay una foto, se indica que existe. Se sabe que está, no se ve.
4. The read requires a restricted break-glass window. Asking opens it at once and it lasts 60 minutes like any other; nobody else approves it, and the other administrator reviews it afterwards (ADR-046).
5. Fotos, archivos y `nutrition_media` se rechazan antes de abrir la ventana; conocer que existe un medio no concede URL, referencia de storage ni bytes.
6. Each read revalidates AAL2, duty, window, category and validity, and logs an allowed or denied result before returning content. Since ADR-046 a new window has no quorum to complete.

### HU-BO-010 — Ayudar a corregir un dato de identidad

**Como** integrante del equipo
**quiero** iniciar el flujo seguro para que una persona corrija su nombre, correo o teléfono
**para** ayudarla sin asumir el control de su identidad.

`E-BO-03` · importante

**Criterios**

1. Desde Backoffice **no puedo escribir directamente** el nombre, correo ni teléfono de una persona.
2. Si todavía puede entrar, la persona cambia su nombre, correo o teléfono desde Allfit Space y confirma nuevamente su identidad. Backoffice solo la orienta y consulta el estado.
3. Si no puede entrar pero controla un correo o teléfono previamente verificado, puedo enviarle el flujo oficial de recuperación, temporal y de un solo uso.
4. Si no controla ningún contacto verificado, V1 **falla cerrado**: no cambio datos, no acepto fotos de documentos, no vinculo otra cuenta a su Fitness ID y cierro o escalo la atención como recuperación no disponible.
5. El equipo ve contactos parcialmente ocultos y estados como iniciado, esperando verificación, confirmado, vencido, cancelado o fallido; nunca ve contraseñas, códigos ni enlaces completos.
6. Un correo o teléfono nuevo debe verificarse antes de sustituir al anterior. Si ya pertenece a otra cuenta, se rechaza sin revelar quién lo usa.
7. El correo de acceso en WorkOS AuthKit y el correo de contacto cambian como una sola decisión. Si una parte falla, ambas conservan el valor anterior.
8. Al confirmar un nuevo correo se cierran las demás sesiones y se notifica al contacto anterior y al nuevo. Un cambio de teléfono también se notifica por los canales verificados disponibles.
9. El nombre declarado lo modifica la persona. Cambiarlo no reescribe una credencial profesional verificada; una incompatibilidad abre una nueva revisión y conserva la evidencia anterior.
10. Puedo reenviar una verificación pendiente o cancelar una intención sospechosa, pero nunca confirmar, marcar como verificado ni elegir el dato por la persona.
11. **No puedo tocar** su entrenamiento, su cuerpo, su salud ni su nutrición. Ese historial es suyo y se corrige desde su app.
12. Quedan registrados quien inició la ayuda, la persona que confirmó, los estados y las fechas; la auditoría nunca conserva contraseñas, códigos ni secretos.

### HU-BO-011 — Reenviar una verificación, recuperación o invitación

**Como** integrante del equipo
**quiero** reenviar una invitación, verificación o recuperación pendiente
**para** desatascar a alguien sin alterar su identidad ni la intención original.

`E-BO-03` · importante

**Criterios**

1. Puedo reenviar estas cosas, y en cada caso veo de cuál se trata:
   - la **verificación o recuperación** de alguien que se está registrando, cambió un contacto o perdió el acceso;
   - la **invitación de un gimnasio a una persona**, para ser su cliente o para unirse a su equipo;
   - la **invitación de Allfit al dueño** de un gimnasio recién creado.
2. Solo se reenvían las que siguen pendientes. Una ya aceptada no se reenvía.
3. Si venció, genero una nueva en lugar de revivir la anterior; la anterior permanece vencida y nunca vuelve a funcionar.
4. Reenviar no permite ver el código o enlace, elegir otro contacto ni marcar la verificación como completada.
5. Reenviar **no cambia nada** de lo que la invitación, verificación o recuperación proponía: ni la identidad, ni el rol, ni el gimnasio, ni el programa.
6. Queda registrado qué tipo de mensaje reenvié y cuándo.

---

## E-BO-04 · Gimnasios

### HU-BO-012 — Buscar y listar gimnasios

**Como** integrante del equipo
**quiero** ver todos los gimnasios y buscar uno
**para** llegar a su ficha.

`E-BO-04` · imprescindible

**Criterios**

1. Veo el listado con nombre, tipo, estado y cuántas personas atiende.
2. Busco por nombre.
3. Distingo los que están operando de los que se crearon y nadie reclamó.

### HU-BO-013 — Ver la ficha de un gimnasio

**Como** integrante del equipo
**quiero** abrir un gimnasio y ver cómo está
**para** entender su situación.

`E-BO-04` · imprescindible

**Criterios**

1. Veo sus datos, su dueño y sus sedes.
2. Veo su equipo: quién es admin, quién coach y quién staff.
3. Veo cuántas personas atiende y en qué estado están esas relaciones.
4. Veo sus planes publicados y sus suscriptores.
5. Veo si tiene su medio de cobro conectado, **sin ver ninguna credencial**.
6. Veo si está habilitado para dar Pro a sus clientes.

### HU-BO-014 — Crear un gimnasio y entregárselo a su dueño

**Como** fundador cerrando una venta
**quiero** montar el gimnasio desde el Backoffice y entregárselo
**para** que empiece a operar sin pelear con un registro.

`E-BO-04` · imprescindible

**Criterios**

1. Creo la organización con nombre, tipo y sede, e invito por correo a quien será el dueño.
2. Mientras nadie la reclama, la organización **existe pero no opera**: no puede invitar clientes, ni publicar planes, ni recibir pagos.
3. Cuando el dueño acepta, **queda como propietario** y la organización empieza a operar.
4. **Allfit no la administra en el intervalo.** Solo puede reenviar la invitación o cancelar la creación.
5. Si nadie la reclama dentro del plazo, aparece en el panel como pendiente de seguimiento.
6. Allfit **no crea las cuentas del equipo**. Una vez entregada, el dueño invita a sus entrenadores desde Allfit Studio.
7. Queda registrado quién la creó y a quién se la entregó.
8. Crear o cancelar organizaciones no reclamadas exige `manage_organization_lifecycle`, AAL2 y actor humano auditado.

### HU-BO-015 — Cancelar un gimnasio que nadie reclamó

**Como** integrante del equipo
**quiero** eliminar una organización creada por error o nunca reclamada
**para** que no quede basura en el sistema.

`E-BO-04` · importante

**Criterios**

1. Solo puedo cancelar organizaciones que **nunca fueron reclamadas**.
2. Una organización con dueño no se cancela desde aquí: la cierra su propietario.
3. Queda registro de la cancelación.
4. La acción exige `manage_organization_lifecycle`, AAL2 y no se deriva del rol base `allfit_admin`.

### HU-BO-016 — Suspender un gimnasio

**Como** fundador
**quiero** suspender a un gimnasio que incumplió
**para** cortarle el servicio sin destruir nada.

`E-BO-04` · importante

**Criterios**

1. Puedo suspenderlo **por decisión de Allfit**, sin que él lo pida. El caso típico es que no le esté pagando a Allfit lo pactado.
2. Un gimnasio suspendido **deja de operar**: no invita, no asigna programas, no publica planes ni cobra suscripciones nuevas.
3. **Sus clientes conservan todo lo suyo**: su historial completo, su entrenamiento por su cuenta y su registro de comidas. Los programas que el gimnasio les asignó quedan pausados.
4. **Los permisos no se tocan** y las relaciones no se terminan. Suspender no es cancelar.
5. Si estaba habilitado para dar Pro a sus clientes, esos clientes bajan al plan gratuito mientras dure la suspensión, sin perder ningún dato.
6. Levantar la suspensión **solo cierra el bloqueo de esa organización** y vuelve a calcular la operación con el estado vigente; no restaura una copia anterior de permisos, relaciones, membresías, asignaciones, suscripciones ni sesiones.
7. Nadie repite una autorización que siga vigente, pero lo revocado, terminado, cambiado, cancelado, iniciado o vencido durante la suspensión **no revive**. Cualquier otro bloqueo vigente sigue aplicando.
8. Queda registrado quién lo suspendió o reactivó, cuándo y con qué motivo.
9. Suspender o reactivar exige `manage_organization_lifecycle`, AAL2 y motivo cerrado; el actor se conserva como persona y asignación de deber vigentes.

### HU-BO-017 — Cancelar la relación con un gimnasio

**Como** fundador
**quiero** terminar definitivamente con un gimnasio
**para** sacarlo de la plataforma cuando la suspensión no bastó o él lo pidió.

`E-BO-04` · después

**Criterios**

1. Puedo cancelarlo **por decisión de Allfit** o a petición del dueño. Allfit se reserva el derecho de terminar la relación con un gimnasio.
2. Cancelar termina todas sus relaciones con personas, con el efecto completo: el gimnasio pierde el acceso a los datos de sus clientes y esas personas quedan libres para decidir qué hacer con sus programas.
3. **No elimina el historial de ninguna persona.** Lo que cada quien entrenó es suyo y se queda con él.
4. El gimnasio conserva solo lo que ya tenía derecho a conservar.
5. Es irreversible: volver exige empezar de cero, con relaciones y permisos nuevos.
6. Antes de confirmar veo a cuántas personas afecta.
7. Queda registrado quién lo canceló, cuándo y con qué motivo.

---

## E-BO-05 · Suscripciones y pagos

### HU-BO-018 — Ver los pagos de una persona

**Como** integrante del equipo atendiendo un reclamo de cobro
**quiero** ver su suscripción y su historial de pagos
**para** entender qué pasó.

`E-BO-05` · imprescindible

**Criterios**

1. Veo su plan de Allfit, cuánto paga, por qué medio (Apple o Google Play) y cuándo es el próximo cobro. Si su Pro viene de un gimnasio, veo cuál.
2. Veo cada cobro con su resultado, incluidos los fallidos y el motivo.
3. Veo si está suspendida y desde cuándo.
4. **Nunca veo datos de tarjeta**, porque Allfit no los guarda.
5. The read requires `view_billing_metadata` and a closed projection; a case reference is optional and, when given, a traceable code (ADR-046). Payments are not a break-glass category.

### HU-BO-019 — Ver las suscripciones de un gimnasio

**Como** integrante del equipo
**quiero** ver todas las suscripciones de un gimnasio
**para** entender cómo le va y ayudarlo si algo falla.

`E-BO-05` · después

*Diferida de V1 (1 de octubre de 2026): los gimnasios no le cobran a sus clientes a través de Allfit.*

**Criterios**

1. Veo cuántas activas, cuántas suspendidas y cuántas terminadas.
2. Veo cuánto factura al mes.
3. Si su medio de cobro no está conectado se ve claramente, porque explica que no tenga suscripciones.
4. La consulta exige `view_billing_metadata` y sólo devuelve estados, periodos y agregados comerciales minimizados.

### HU-BO-020 — Ver los ingresos de Allfit Pro

**Como** fundador
**quiero** ver quién le paga Pro a Allfit y cuánto entra
**para** seguir nuestro propio ingreso.

`E-BO-05` · importante

**Criterios**

1. Veo las suscripciones a Allfit, activas y suspendidas, y lo que suman.
2. Distingo quién paga directo de quién tiene Pro por su gimnasio.
3. Veo los cobros fallidos para poder hacer seguimiento.
4. The read requires `view_platform_metrics`; naming individual payers also requires `view_billing_metadata`, and the list of charges to follow up opens without a case reference, which is optional and, when given, a traceable code (ADR-046).

---

## E-BO-06 · Contenido global y verificación

### HU-BO-021 — Verificar el título de un profesional

**Como** integrante del equipo
**quiero** comprobar que un título profesional es real y dejarlo verificado
**para** que quien lo tenga pueda ejercer lo que ese título habilita.

`E-BO-06` · imprescindible

**Por qué lo hace Allfit y no el gimnasio.** Un gimnasio certificando a sus
propios entrenadores no certifica nada: sería juez y parte. La verificación
vale precisamente porque la hace alguien que no tiene interés en el resultado.
Y hay un caso donde deja de ser un adorno: **un nutricionista solo puede
ponerle metas de alimentación a un cliente si su título está verificado.** Si
nadie verifica, esa función no se puede usar.

**Criterios**

1. Veo las verificaciones pendientes: quién la pidió, qué título dice tener y qué registro debo consultar.
2. Verifico contra el registro oficial de la profesión o confirmando con quien lo emitió. **No se guardan copias de documentos.**
3. Verificar un título **no marca ningún otro dato** de esa persona como verificado. No existe un estado de "perfil verificado".
4. Toda verificación vence, máximo a los 12 meses, y hay que rehacerla.
5. Si la evidencia no alcanza, el resultado es "no verificable". **Nunca "verificado" por defecto.**
6. La persona ve si su título quedó verificado, y hasta cuándo.
7. Cambiar el nombre declarado no modifica esta verificación. Si deja de ser compatible con la credencial, se abre una revisión nueva y el evento anterior permanece intacto.
8. Decidir exige `verify_professional_credentials`, AAL2, asignación vigente y ausencia de conflicto; `curate_global_catalog` no concede esta capacidad.

### HU-BO-022 — Publicar el catálogo global

**Como** integrante del equipo
**quiero** publicar disciplinas, tipos de actividad, movimientos y equipamiento
**para** que gimnasios y personas tengan de dónde escoger.

`E-BO-06` · imprescindible

**Criterios**

1. El catálogo global lo publica **solo Allfit**. Un gimnasio crea movimientos privados suyos, pero no puede subirlos al global.
2. Un código publicado es estable y no se reutiliza para otra cosa.
3. Archivar algo lo retira de las búsquedas pero **no rompe** las sesiones ni las plantillas que ya lo usaban.
4. Publicar o archivar exige `curate_global_catalog`, AAL2 y una asignación vigente.

### HU-BO-023 — Publicar las reglas de validación de una actividad

**Como** integrante del equipo
**quiero** publicar qué datos mínimos exige cada tipo de actividad
**para** que los resultados sean comparables.

`E-BO-06` · importante

**Criterios**

1. Defino qué se exige para que una sesión cuente como completa en cada modalidad.
2. Una versión publicada **no se edita**: corregir exige publicar otra.
3. Publicar una versión nueva **no reinterpreta** las sesiones ya registradas.
4. Publicar exige `curate_global_catalog`, AAL2 y una asignación vigente.

### HU-BO-024 — Publicar las definiciones de permiso

**Como** integrante del equipo
**quiero** publicar qué abarca exactamente cada permiso que una persona concede
**para** que sepa qué está entregando.

`E-BO-06` · importante

**Criterios**

1. Cada permiso enumera qué recursos y campos incluye y cuáles excluye.
2. Una versión publicada es inmutable.
3. Publicar una versión más amplia **no amplía** lo ya concedido: quien aceptó la anterior conserva la anterior.
4. Publicar exige `curate_global_catalog`, AAL2 y una asignación vigente.

---

## E-BO-07 · Planes de Allfit y Pro

### HU-BO-025 — Publicar un plan de Allfit

**Como** fundador
**quiero** publicar los planes que Allfit le vende a las personas
**para** poder cobrar Pro.

`E-BO-07` · imprescindible

**Criterios**

1. Defino nombre, precio, moneda y si el cobro es mensual o anual.
2. **El plan gratuito también se publica aquí**, con precio cero, y sus límites se definen igual que los de pago.
3. Cambiar qué incluye un plan se hace publicando otra versión. **A quien ya está suscrito no le cambia nada.**
4. Ninguna función de privacidad puede limitarse: ni ver quién accedió a sus datos, ni pedir su eliminación, ni administrar permisos.
5. Publicar un plan exige `manage_platform_commercial`, AAL2 y revisión por otra persona cuando cambia precio o funciones.

### HU-BO-026 — Definir qué incluye cada plan

**Como** fundador
**quiero** decidir qué funciones y con qué límite tiene cada plan
**para** ajustar la oferta sin depender de un despliegue.

`E-BO-07` · imprescindible

**Criterios**

1. Por cada función decido si está incluida y con qué límite; sin límite significa ilimitada.
2. Puedo dejar una función fuera del plan gratuito por completo.
3. **El cambio se aplica publicando una versión nueva, sin tocar código ni desplegar nada.**
4. Veo qué cambia respecto de la versión anterior antes de publicar.
5. Publicar exige `manage_platform_commercial`, AAL2 y conserva actor, asignación de deber y versión anterior.

### HU-BO-027 — Dar Pro a los invitados de un gimnasio activo

**Como** fundador que cerró un acuerdo con un gimnasio
**quiero** que sus invitados tengan Pro mientras el gimnasio esté activo
**para** cumplir lo pactado sin habilitar a nadie a mano.

`E-BO-07` · importante

*Modificada el 1 de octubre de 2026: Allfit crea cada gimnasio y un gimnasio activo es uno que le paga a Allfit, así que **todo** gimnasio activo da Pro a sus invitados. Ya no se habilita gimnasio por gimnasio.*

**Criterios**

1. Toda persona con relación vigente con un gimnasio activo tiene Pro. No se marca persona por persona ni gimnasio por gimnasio.
2. Al activar el gimnasio anoto la referencia del acuerdo comercial. Lo que Allfit le cobra al gimnasio se factura **por fuera** de la plataforma.
3. Si suspendo o cancelo el gimnasio (`HU-BO-016`, `HU-BO-017`), sus invitados pasan al plan gratuito **sin perder ningún dato**.
4. Cuántas personas puede tener el gimnasio lo fija `HU-BO-034`.
5. La acción exige `manage_platform_commercial`, AAL2, referencia de acuerdo y auditoría del actor humano.

### HU-BO-034 — Fijar el cupo de invitados de un gimnasio

**Como** fundador que cerró una venta
**quiero** fijar cuántas personas puede tener un gimnasio
**para** que lo que usa corresponda a lo que paga.

`E-BO-07` · imprescindible

*Historia nueva del 1 de octubre de 2026. La consume `HU-STUDIO-087`.*

*Built (`OP-ORG-023`). The founder sets the quota from the gym's file, and `HU-STUDIO-087`
refuses the invitation that would exceed it. Since allfitone#175 every decision also names
the commercial agreement it was sold under (`HU-BO-027` c2 and c5). Without a quota a gym
has no limit: every gym that existed before was sold without one.*

**Criterios**

1. Al crear el gimnasio, o después, defino su cupo: cuántas personas pueden tener relación vigente o invitación sin responder a la vez.
2. Cambiar el cupo **no termina ninguna relación**. Si queda por debajo de lo ocupado, solo se bloquean invitaciones nuevas.
3. Queda registrado quién lo cambió, cuándo y el valor anterior.
4. Exige `manage_platform_commercial`, AAL2 y actor humano auditado.

---

## E-BO-08 · Equipo de Allfit

### HU-BO-028 — Dar o quitar acceso a alguien del equipo

**Como** fundador
**quiero** dar o quitar el rol base y deberes de plataforma
**para** controlar por separado quién entra y qué puede hacer.

`E-BO-08` · imprescindible

**Criterios**

1. The `allfit_admin` role lets a person sign in and brings all thirteen duties for as long as it lasts (ADR-046). Withdrawing it revokes them.
2. **No puedo asignarme ni el rol ni un deber a mí mismo.** Administrar acceso exige `manage_platform_access` y AAL2.
3. **Nunca puede quedar el Backoffice sin ningún administrador base activo.**
4. Every duty belongs to a closed catalogue and requires AAL2. A duty held through the role has no end of its own and is never suspended, revoked or recertified on its own; it follows the role. A temporary duty granted before ADR-046 keeps its 90-day end and its recertification until it lapses.
5. Quitar el rol revoca la sesión; suspender, revocar o vencer un deber corta inmediatamente sus operaciones y cierra ventanas break-glass del solicitante afectado.
6. El historial de roles y deberes se conserva; retirar no borra ni reescribe.

### HU-BO-029 — Ver quién del equipo tiene acceso

**Como** fundador
**quiero** ver quién puede entrar al Backoffice
**para** saber siempre quién alcanza los datos.

`E-BO-08` · imprescindible

**Criterios**

1. Veo quién tiene rol base hoy y quién lo tuvo antes.
2. Veo sus deberes vigentes, suspendidos, vencidos o revocados, con vigencia, AAL, otorgante y última recertificación. A duty held through the role reads as permanent and follows the role (ADR-046).
3. La consulta exige `manage_platform_access` o `audit_platform_access`; ninguna organización ni persona externa puede verla.

### HU-BO-030 — Ver el registro de accesos

**Como** responsable independiente de seguridad o privacidad
**quiero** consultar quién del equipo miró los datos de quién
**para** poder responder si alguien pregunta.

`E-BO-08` · importante

**Criterios**

1. Veo quién accedió, a qué tipo de dato, sobre quién y cuándo.
2. Puedo filtrar por integrante del equipo, por persona afectada o por fecha.
3. Veo el registro del acceso, no el contenido consultado.
4. **El registro no se puede editar ni borrar.**
5. La consulta exige `audit_platform_access`, AAL2 y no permite revisar como auditor independiente un caso break-glass que solicité o aprobé.

### HU-BO-031 — Diagnosticar un problema técnico

**Como** integrante del equipo
**quiero** ver el estado técnico de una operación que falló
**para** entender qué pasó sin abrir los datos de nadie.

`E-BO-08` · importante

**Criterios**

1. Veo identificadores, estados, marcas de tiempo, errores y reintentos.
2. Veo si un aviso quedó atascado, si un cobro no llegó, si algo falló al sincronizar.
3. Resuelve la mayoría de los casos sin necesidad de abrir el dato de nadie.
4. Exige `diagnose_support_metadata`; la proyección no devuelve nombres, contactos completos ni contenido personal.

---

## E-BO-09 · Obligaciones legales

### HU-BO-032 — Seguir las solicitudes de eliminación de datos

**Como** integrante del equipo
**quiero** ver y hacer seguimiento a las solicitudes de eliminación
**para** cumplir en el plazo legal.

`E-BO-09` · importante

**Criterios**

1. Veo las solicitudes abiertas, desde cuándo y qué falta para cerrarlas.
2. Veo la resolución por categoría: qué se eliminó, qué se anonimizó, qué se conserva y hasta cuándo.
3. El plazo objetivo son 30 días y el panel avisa cuando alguna se acerca al límite.
4. La consulta exige `manage_privacy_requests`, AAL2 y sólo muestra los datos necesarios para la disposición.

### HU-BO-033 — Suspender una eliminación por una obligación legal

**Como** responsable ante un requerimiento
**quiero** suspender la eliminación de datos concretos
**para** cumplir sin perder la evidencia.

`E-BO-09` · después

**Criterios**

1. Declaro alcance, motivo, vigencia y responsable. No existen suspensiones indefinidas.
2. Suspender **no da acceso** a nada que no se tuviera ya.
3. La persona ve que ese dato está suspendido, con el motivo y el plazo.
4. Al liberar, la eliminación sigue su curso.
5. Aplicar o liberar el hold exige `manage_privacy_requests`, AAL2, motivo cerrado y separación respecto de quien solicitó el acceso excepcional al mismo dato.

---

## E-BO-10 · Lista de espera y lanzamiento

Lo que el equipo hace con la lista de espera de Allfit Space (`E-SP-17`, `ADR-050`): revisarla,
cargar los códigos de los premios y marcar el día en que Allfit Space abre. La lista es interna:
nunca se publica como ranking.

### HU-BO-035 — Revisar la lista de espera

**Como** fundador
**quiero** ver la lista de espera
**para** saber cuánta gente hay, quiénes son Founding Members y detectar fraude.

`E-BO-10` · imprescindible

**Criterios**

1. Veo cada inscripción con su nombre, su correo, su fecha, si confirmó, su número de Founding Member, si ya creó su cuenta de Allfit Space y cuántos referidos válidos lleva.
2. Busco por nombre, correo o código.
3. Puedo marcar una inscripción como fraude, con un motivo. Deja de sumar a quien la invitó y, si era Founding Member y su plazo no había vencido, su número pasa a la siguiente persona (`HU-SP-118`). Si ya tenía cuenta de Allfit Space, pierde el número y nadie lo hereda; si después quito la marca, lo recupera.
4. Veo los totales: inscritas, confirmadas, con cuenta y por canal de origen. El canal sale del link con el que llegó la persona, o es «referido» o «directo».
5. Nunca veo las huellas de dispositivo ni de conexión: solo si una inscripción se descartó y por qué.
6. Exige `manage_platform_commercial`, AAL2 y actor humano auditado. Marcar fraude y quitar la marca quedan registrados con su motivo y con quien lo hizo. Ese registro se borra con la inscripción. Consultar la lista no se registra.
7. Puedo quitar una marca de fraude, con un motivo. La inscripción vuelve a como estaba antes de la marca y vuelve a sumar a quien la invitó. Si había confirmado su correo, recibe el siguiente número de Founding Member que quede libre, no el que tenía.
8. Una conexión compartida entre varios referidos se me muestra como señal para revisar. Nunca descarta una inscripción por sí sola.

Una inscripción tiene cuenta cuando su persona termina el onboarding de Allfit Space con el mismo correo (`HU-SP-119`, `TECH-299`).

### HU-BO-036 — Cargar los códigos de oferta de las tiendas

**Como** fundador
**quiero** subir los códigos de oferta que generan App Store y Google Play
**para** que los premios por referidos se entreguen solos.

`E-BO-10` · imprescindible

**Criterios**

1. Los subo por archivo, separados por tienda y por premio: 1, 2, 3 o 12 meses.
2. Veo cuántos quedan de cada tipo, cuántos se entregaron y a quién.
3. Me avisa cuando quedan pocos de un tipo, y muestra los premios pendientes por falta de códigos.
4. Un código repetido o ya entregado no se carga dos veces.
5. Los códigos nunca se muestran completos, porque cada uno vale un premio.
6. Exige `manage_platform_commercial`, AAL2 y actor humano auditado.

### HU-BO-037 — Marcar el lanzamiento de Allfit Space

**Como** fundador
**quiero** marcar el día en que Allfit Space queda publicado en las dos tiendas
**para** que la lista de espera sepa que ya abrió.

`E-BO-10` · imprescindible

*Historia nueva del 10 de noviembre de 2026. Sale de `TECH-321`, que necesitaba una fecha de
lanzamiento registrada.*

**Criterios**

1. Lo marco cuando Allfit Space ya está publicado en App Store y Google Play. Se marca una sola vez y pide confirmación explícita, porque no se deshace.
2. Marcarlo envía el correo de apertura a cada inscripción confirmada (`HU-SP-122`) y empieza a contar los 7 días de los Founding Members y los 90 días del borrado de la lista.
3. Desde ese momento la lista ya no acepta inscripciones: `space.allfit.one` lleva a las tiendas.
4. Exige `manage_platform_commercial`, AAL2 y actor humano auditado.

---

## 4. Procesos automáticos

No son historias porque nadie los pide: se disparan solos. El Backoffice es
donde se ven sus efectos y sus fallos, en `HU-BO-005` y `HU-BO-031`.

| Proceso | Cuándo corre | Qué garantiza |
| --- | --- | --- |
| Entrega de eventos internos | Continuo | Un evento se publica solo después de confirmarse la operación que lo produjo, nunca antes |
| Envío de notificaciones | Por evento | Solo a contactos verificados. Un aviso **nunca** contiene resultados, medidas, salud ni comidas: avisa el hecho y enlaza a la app. Correo, SMS y push van aislados: uno caído no arrastra a los otros |
| Vencimiento de invitaciones | Programado | Vencer conserva la evidencia. Una invitación ya aceptada nunca se revierte |
| Vencimiento de cambios y recuperaciones de identidad | Según la vigencia presentada a la persona | Una intención vencida no confirma nada ni vuelve a funcionar; reintentar crea una nueva y conserva la evidencia anterior |
| Vencimiento de propuestas de corrección | Programado, 30 días | El silencio de la persona **nunca** cuenta como aceptación |
| Vencimiento de suplencias | Programado | Limpia estado; la autorización ya rechaza a un suplente vencido aunque el proceso no haya corrido |
| Recordatorio anual de permisos | Programado, 12 meses | Le recuerda a la persona revisar qué comparte. **No corta el acceso** si no responde |
| Eliminación al vencer la retención | Programado | Elimina o anonimiza de forma irreversible, salvo suspensión vigente. Los respaldos no resucitan datos eliminados |
| Resolución de solicitudes de eliminación | Por solicitud y programado | Cada categoría se resuelve por su política, no por una regla global |
| Reaplicación tras restaurar un respaldo | Manual | Una restauración **no revive** datos eliminados. El sistema no acepta tráfico hasta reaplicarlas |
| Recálculo de indicadores | Por corrección o cambio | Un indicador desactualizado **no se muestra** hasta recalcularse |
| Registro de cobros de gimnasios | Webhook de la pasarela | Un cobro fallido suspende de forma indefinida. **Nunca termina nada** ni toca permisos |
| Registro de cobros de Allfit | Webhook | Un cobro fallido baja a plan gratuito. **Bajar a gratis nunca elimina datos** |
| Números de Founding Member | Al confirmar, al vencer cada plazo y dos días antes | Nunca hay más de 100 números con dueño. Un número sin cuenta a tiempo pasa a la siguiente persona confirmada; uno ya enlazado a una cuenta no se mueve nunca |
| Premios por referidos | Al enlazar una cuenta y al cargar códigos | Cada nivel se entrega una vez por persona y cada código una vez. Sin códigos, el premio queda pendiente y el Backoffice lo muestra |
| Borrado de la lista de espera | Una vez, 90 días después del lanzamiento | Borra las inscripciones que nunca crearon cuenta y deja de las demás solo lo que necesitan la insignia y los premios. Quedan totales diarios sin datos personales |

---

## 5. Lo que no entra

| Ausencia | Motivo |
| --- | --- |
| Crear la cuenta de una persona | Se registra sola y acepta sus propios términos |
| Reescribir historial de entrenamiento, cuerpo, salud o nutrición | Es de la persona |
| Operar un gimnasio en nombre de su dueño | Se le entrega y él lo administra |
| Cobrar, girar o conciliar dinero | Los cobros los reporta la pasarela |
| Facturarle a los gimnasios dentro de la plataforma | Se factura por fuera |
| Analítica avanzada: cohortes, retención, embudos | Después. Al lanzar bastan los números básicos |
| Roles acotados por nivel | Cuando llegue el equipo de soporte |
| Mensajería con personas o gimnasios | Diferida |

## 6. Resumen

| Épica | Historias | Imprescindibles |
| --- | --- | ---: |
| `E-BO-01` Entrar | `HU-BO-001` – `HU-BO-003` | 3 de 3 |
| `E-BO-02` Panel de inicio | `HU-BO-004` – `HU-BO-005`, `HU-BO-038` – `HU-BO-041` | 1 de 6 |
| `E-BO-03` Personas | `HU-BO-006` – `HU-BO-011` | 3 de 6 |
| `E-BO-04` Gimnasios | `HU-BO-012` – `HU-BO-017` | 3 de 6 |
| `E-BO-05` Suscripciones y pagos | `HU-BO-018` – `HU-BO-020` | 1 de 3 |
| `E-BO-06` Contenido y verificación | `HU-BO-021` – `HU-BO-024` | 2 de 4 |
| `E-BO-07` Planes y Pro | `HU-BO-025` – `HU-BO-027`, `HU-BO-034` | 3 de 4 |
| `E-BO-08` Equipo de Allfit | `HU-BO-028` – `HU-BO-031` | 2 de 4 |
| `E-BO-09` Obligaciones legales | `HU-BO-032` – `HU-BO-033` | 0 de 2 |
| `E-BO-10` Lista de espera y lanzamiento | `HU-BO-035` – `HU-BO-037` | 3 de 3 |
| **Total** | **41 historias** | **21 imprescindibles** |

Las 21 imprescindibles son el Backoffice mínimo para lanzar: entrar, ver cómo va
el negocio, encontrar a una persona y abrir su ficha y su entrenamiento, montar
y entregar un gimnasio con su cupo, ver los pagos a Allfit, verificar títulos, publicar el catálogo y
los planes, controlar quién del equipo tiene acceso, y llevar la lista de espera de Allfit Space
hasta su lanzamiento.
