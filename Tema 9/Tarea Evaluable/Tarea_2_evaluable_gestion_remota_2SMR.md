# Tarea evaluable · GLPI en acción: una mañana en el servicio de soporte

**Servicios en Red · 2.º de SMR · Por parejas · 70–85 minutos de trabajo estimado**

**Inicio:** viernes 11 de diciembre de 2026. **Exposición de gestión remota:** martes 15 de diciembre. **Entrega de GLPI:** viernes 18 de diciembre.

## Vuestro turno de soporte

Son las 08:55. En la sede secundaria de la academia, una docente avisa de que el ordenador del aula ha perdido el acceso directo al material de clase. Su clase empieza en cinco minutos. Al mismo tiempo, coordinación pide dejar preparado un equipo Linux para el piloto de asistencia remota de la próxima semana.

Trabajaréis sobre vuestra **instancia de GLPI ya operativa en Docker**. Durante el primer aviso, una persona hace de técnico y la otra de solicitante. En el segundo, intercambiad papeles. Usad datos ficticios y distinguibles mediante el prefijo `SMR-E##`, sustituyendo `##` por vuestro número de equipo.

## Ronda 1 · Preparad el inventario (15 min)

1. Cread dos ubicaciones, **Sede principal** y **Sede secundaria**, con el prefijo de equipo si la instancia es compartida.
2. Registrad tres ordenadores en **Activos → Ordenadores**. Usad exactamente vuestro prefijo y una numeración que permita buscarlos.

| Equipo | Ubicación | Sistema | Uso |
| --- | --- | --- | --- |
| `SMR-E##-WIN01` | Principal | Windows 11 | Puesto del técnico |
| `SMR-E##-WIN02` | Secundaria | Windows 11 | Aula afectada |
| `SMR-E##-LIN01` | Secundaria | Linux Mint XFCE | Equipo del piloto |

Indicad el sistema en su campo si está disponible o en el comentario del activo. Filtrad el listado por vuestro prefijo y guardad la primera captura.

## Ronda 2 · La clase está a punto de empezar (25–30 min)

3. Cread un **incidente** con el prefijo en el título. Describid el síntoma, asignad solicitante y técnico y vinculad `WIN02`. Valorad la urgencia según el tiempo disponible y el impacto según a cuántas personas o aulas afecta. Anotad la prioridad que muestra GLPI y justificad vuestra valoración en una frase.
4. Añadid un **seguimiento visible al solicitante** indicando cuándo puede recibir asistencia y qué debe autorizar. Registrad una **tarea técnica** con la comprobación, la intervención y el tiempo empleado.
5. Reproducid la incidencia en un equipo o VM de pruebas. Por ejemplo, retirad un acceso directo a una carpeta de prueba y volved a crearlo durante una sesión autorizada. Pedid al usuario que compruebe el acceso y termine la sesión. Registrad la acción y su resultado en **Solución**. Si podéis validar con el perfil solicitante, hacedlo. Si el perfil carece de ese permiso, dejad el ticket **Resuelto**, documentad la comprobación del usuario y explicad la limitación en la entrega.

## Ronda 3 · Cambia el turno (15–20 min)

6. Intercambiad papeles. Registrad la petición de coordinación como una **solicitud** distinta, asignad un responsable y vinculad `LIN01`.
7. Añadid una tarea con fecha prevista y tres comprobaciones para el piloto. Indicad qué probaréis, con quién y qué resultado consideraréis aceptable. Dejad la solicitud abierta y asignada o planificada. Explicad por qué esta petición sigue abierta y el incidente ya está resuelto.

## Ronda 4 · Mostrad qué habéis hecho (15–20 min)

Entregad **un PDF por pareja** con nombres, prefijo de equipo, IDs de los dos tickets y un pie breve por captura. Podéis incluir más de una imagen por evidencia si la interfaz reparte los datos entre pantallas.

| Evidencia | Qué debe verse en vuestra instancia |
| --- | --- |
| E1 · Inventario | Tres activos y sus ubicaciones. Añadid detalle si el listado oculta algún dato requerido. |
| E2 · Clasificación | Incidente con ID, tipo, solicitante, técnico, activo y prioridad. Incluid la justificación de urgencia e impacto en el pie. |
| E3 · Intervención | Historial del incidente con seguimiento, tarea, solución y estado final. |
| E4 · Piloto | Solicitud con ID, activo Linux, responsable, fecha prevista, comprobaciones y estado abierto. |

Ocultad contraseñas, códigos de sesión y datos personales. Cerrad el PDF con **una frase por integrante** sobre la acción que realizó en GLPI.

### Cómo aprovecharlo el martes

Si ya tenéis E2 o E3, podéis incorporar **una captura** a la presentación de gestión remota y dedicarle unos 30 segundos dentro de la demostración. Mostrad el paso del aviso a la intervención y explicad cómo queda constancia del trabajo. También podéis aprovechar E1 si vuestra propuesta incluye inventario. La práctica completa de GLPI se entrega el **viernes 18 de diciembre**.

## Criterios de evaluación

| Criterio | Puntos |
| --- | ---: |
| Inventario y ubicaciones | 2 |
| Registro y clasificación del incidente | 2 |
| Seguimiento, intervención y solución | 3 |
| Solicitud y planificación del piloto | 2 |
| Capturas propias y aportación de ambos integrantes | 1 |
| **Total** | **10** |

## Material de consulta

- [Ordenadores e inventario en GLPI](https://help.glpi-project.org/documentation/modules/assets/computers)
- [Gestión de tickets en GLPI](https://help.glpi-project.org/documentation/modules/assistance/tickets/ticketmanagement)
- [Ciclo de vida del ticket](https://help.glpi-project.org/documentation/modules/assistance/tickets/ticketlifecycle)

