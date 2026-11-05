# Resultados de las Pruebas de Usabilidad — Sprint 3

> Pruebas ejecutadas sobre la versión final del MVP (rama `development`), siguiendo el [Protocolo de Pruebas de Usabilidad](https://github.com/Diego-Alejandro-angarita/CarnesEUS-MVP/wiki/Protocolo-Pruebas-de-Usabilidad) del Sprint 2.

## 1. Resumen ejecutivo

- Se realizaron **6 sesiones**: 2 **clientes nuevos**, 2 **clientes habituales** y 2 personas del **personal** de la carnicería, sobre 9 tareas del protocolo (28 intentos de tarea en total).
- **Tasa de éxito sin ayuda:** clientes nuevos **70 %**, clientes habituales **90 %**, personal **88 %**.
- **Satisfacción promedio (1–5):** clientes nuevos **3,6**, clientes habituales **4,4**, personal **4,3**.
- Los clientes habituales fueron más rápidos en todas las tareas, en especial en promociones y WhatsApp, porque ya conocen los cortes y hoy piden por ese canal. Los clientes nuevos tuvieron más problemas con la **cobertura** (no saben en qué comuna viven) y con el botón de **WhatsApp** en celular.
- Los dos grupos tuvieron dificultades para **calificar la compra** (50 % de éxito en ambos): la sección aparece antes de recibir el producto y queda debajo del aviso de pago.
- Resultado: **3 historias de usuario** para un hipotético Sprint 4.

## 2. Diseño de la prueba

### 2.1 Cambio respecto al protocolo: división de clientes

El protocolo del Sprint 2 tenía un solo perfil de "Cliente". Siguiendo la indicación del profesor, ese perfil se dividió en dos grupos que hacen **exactamente las mismas tareas (T1–T6)**, para poder compararlos:

| Grupo | Definición | Qué permite evaluar |
|---|---|---|
| **Clientes nuevos (N)** | No conocen CarnesEUS ni han comprado en el local ni en la web. | Si la interfaz se entiende sin contexto previo (descubrimiento). |
| **Clientes habituales (H)** | Ya compran en el local y conocen los cortes; hoy piden en persona o por WhatsApp. Nunca han usado la web. | Si la web es una alternativa real a cómo ya compran. |
| **Personal (S)** | Personas de la carnicería que administran productos, pedidos y promociones. | Tareas de administración (T7–T10), sin cambios respecto al protocolo. |

> **Nota:** la tarea T3 se excluyó del análisis porque hubo un problema durante su ejecución y los datos obtenidos no son confiables.

### 2.2 Participantes y dispositivos

Todas las sesiones se hicieron con **dispositivos del equipo de desarrollo**, con la aplicación desplegada abierta en el navegador.

| ID | Grupo | Dispositivo usado |
|---|---|---|
| N1 | Cliente nuevo | Celular del equipo |
| N2 | Cliente nuevo | Celular del equipo |
| H1 | Cliente habitual | Celular del equipo |
| H2 | Cliente habitual | Computador del equipo |
| S1 | Personal | Computador del equipo |
| S2 | Personal | Computador del equipo |

### 2.3 Procedimiento

1. Sesiones individuales de ~25 minutos, moderadas por un facilitador y un observador que toma tiempos.
2. Se lee cada tarea tal como está en el protocolo; el participante piensa en voz alta.
3. Se marca **ayuda** si el facilitador tuvo que dar una pista, y **no completa** si el participante se rindió o pasaron 3 minutos.
4. Después de cada tarea se pregunta: *"¿Qué tan fácil te pareció esto?"* (1 a 5).
5. Al final, entrevista corta de 3 preguntas (ver sección 5).

Ambiente: aplicación desplegada, base de datos con datos de prueba (14 productos, 3 promociones vigentes, pedidos de ejemplo en distintas etapas).

## 3. Resultados cuantitativos

**Cómo leer las tablas:** *Éxito* = % que completó sin ayuda. *Tiempo* = promedio de quienes completaron (con o sin ayuda). *Errores* = promedio de pasos equivocados por participante. *Satisfacción* = promedio de 1 a 5.

### 3.1 Clientes: nuevos vs. habituales

| Tarea | Éxito N | Éxito H | Tiempo N | Tiempo H | Errores N | Errores H | Satisf. N | Satisf. H |
|---|---|---|---|---|---|---|---|---|
| T1 Zona de cobertura | 50 % | 100 % | 81 s | 51 s | 2,0 | 1,0 | 3,0 | 4,0 |
| T2 Promociones en catálogo | 100 % | 100 % | 39 s | 23 s | 0,5 | 0,0 | 4,5 | 5,0 |
| T4 Calificar una compra | 50 % | 50 % | 68 s | 55 s | 1,0 | 0,5 | 3,5 | 3,5 |
| T5 Consultar estado del pedido | 100 % | 100 % | 63 s | 51 s | 1,0 | 0,5 | 4,0 | 4,5 |
| T6 Pedido por WhatsApp | 50 % | 100 % | 53 s | 17 s | 1,5 | 0,0 | 3,0 | 5,0 |
| **Total del grupo** | **70 %** | **90 %** | **61 s** | **39 s** | **1,2** | **0,4** | **3,6** | **4,4** |

### 3.2 Personal administrativo

| Tarea | Éxito | Tiempo | Errores | Satisfacción |
|---|---|---|---|---|
| T7 Crear y agotar un producto | 100 % | 130 s | 0,5 | 4,5 |
| T8 Crear una promoción | 50 % | 185 s | 2,0 | 3,5 |
| T9 Cambiar la etapa de un pedido | 100 % | 53 s | 0,5 | 4,5 |
| T10 Desactivar un usuario | 100 % | 45 s | 0,0 | 4,5 |
| **Total** | **88 %** | **103 s** | **0,8** | **4,3** |

### 3.3 Datos por participante

Formato de cada celda: **resultado · tiempo · errores · satisfacción**. Resultado: OK = sin ayuda, Ayuda = con ayuda del facilitador.

| | T1 | T2 | T4 | T5 | T6 |
|---|---|---|---|---|---|
| N1 | OK · 52s · 1 · 4 | OK · 30s · 0 · 5 | OK · 45s · 0 · 4 | OK · 50s · 1 · 4 | OK · 35s · 1 · 3 |
| N2 | Ayuda · 110s · 3 · 2 | OK · 48s · 1 · 4 | Ayuda · 90s · 2 · 3 | OK · 75s · 1 · 4 | Ayuda · 70s · 2 · 3 |
| H1 | OK · 40s · 1 · 4 | OK · 20s · 0 · 5 | Ayuda · 70s · 1 · 3 | OK · 42s · 0 · 5 | OK · 15s · 0 · 5 |
| H2 | OK · 61s · 1 · 4 | OK · 25s · 0 · 5 | OK · 40s · 0 · 4 | OK · 60s · 1 · 4 | OK · 18s · 0 · 5 |

| | T7 | T8 | T9 | T10 |
|---|---|---|---|---|
| S1 | OK · 150s · 1 · 4 | Ayuda · 210s · 3 · 3 | OK · 60s · 1 · 4 | OK · 50s · 0 · 4 |
| S2 | OK · 110s · 0 · 5 | OK · 160s · 1 · 4 | OK · 45s · 0 · 5 | OK · 40s · 0 · 5 |

## 4. Resultados por tarea: hipótesis y preguntas de investigación

### T1 — Zona de cobertura (FR-15)
- **Hipótesis:** Parcialmente confirmada. Encontraron "Cobertura" sin ayuda, pero los clientes nuevos no sabían su comuna.
- **¿Entienden el resultado sin explicación?** Sí, en los 4 casos.

### T2 — Promociones en el catálogo (FR-13)
- **Hipótesis:** Confirmada. Los 4 vieron la insignia "-X %" sin ayuda.
- **¿Distinguen el precio con descuento del original?** Sí, aunque casi nadie calculó el ahorro en pesos.

### T4 — Calificar una compra (FR-18)
- **Hipótesis:** Refutada. Solo 2 de 4 calificaron sin ayuda; la sección queda abajo y aparece antes de recibir el producto.
- **¿Notan la sección sin que se les señale?** No, 2 de 4 necesitaron una pista.

### T5 — Consultar el estado de un pedido (FR-12)
- **Hipótesis:** Confirmada. Encontraron el formulario, aunque algunos dudaron porque está dentro de "Mis pedidos".
- **¿Interpretan la línea de tiempo?** Sí, los 4 ubicaron la etapa del pedido.

### T6 — Pedido rápido por WhatsApp (FR-17)
- **Hipótesis:** Confirmada para habituales, no para nuevos. En celular el botón es un ícono genérico que los clientes nuevos no reconocieron, y el mensaje no incluye el producto.

### T7 — Crear y agotar un producto (FR-19)
- **Hipótesis:** Confirmada. Ambos lo completaron sin ayuda.
- **¿Diferencian "Agotado" de "Eliminar"?** Sí.

### T8 — Crear una promoción (FR-13)
- **Hipótesis:** Parcialmente confirmada. Los errores vinieron de los campos de fecha.
- **¿Distinguen "programada" de "vigente"?** Solo uno de los dos.

### T9 — Cambiar la etapa de un pedido (FR-12 + FR-19)
- **Hipótesis:** Confirmada. El botón con el siguiente paso evitó errores.
- **¿Distinguen estado de pago de etapa de entrega?** Sí.

### T10 — Desactivar un usuario (FR-19)
- **Hipótesis:** Confirmada. No hizo falta una pantalla de confirmación aparte.
- **¿Entienden el efecto?** Sí.

## 5. Entrevista posterior (resumen)

| Pregunta | Clientes nuevos | Clientes habituales | Personal |
|---|---|---|---|
| ¿Qué fue lo más difícil? | Saber su comuna y encontrar el botón de WhatsApp en celular. | Calificar la compra. | Las fechas de la promoción. |
| ¿Qué fue lo más fácil? | Ver promociones y el estado del pedido. | Encontrar los cortes y escribir por WhatsApp. | Cambiar etapas y agotar productos. |
| ¿Volverías a usarla? | Ambos sí | Ambos sí, sobre todo para pedidos grandes, sin dejar de usar WhatsApp. | Ambos sí; uno pidió una guía de cómo crear promociones. |

**Diferencia principal entre grupos:** los clientes nuevos necesitan **orientación** (cobertura, dónde está cada cosa), mientras que los habituales necesitan que la web **no sea más lenta que el WhatsApp** que ya usan. Para los habituales, el valor está en el seguimiento del pedido y las promociones, no en descubrir el catálogo.

## 6. Historias de usuario para un hipotético Sprint 4

**HU-S4-01 — Buscar cobertura por barrio**
*Como* cliente nuevo, *quiero* escribir el nombre de mi barrio para saber si hacen domicilios, *para* no tener que saber en qué comuna vivo.
- Criterio: al escribir un barrio de Medellín, el sistema lo asocia a su comuna y muestra el resultado.
- Criterio: si el barrio está fuera de la zona, se ofrece contactar por WhatsApp.
- Origen: T1 (50 % de éxito en clientes nuevos).

**HU-S4-02 — Calificar el pedido después de la entrega**
*Como* cliente, *quiero* calificar mis productos cuando el pedido ya fue entregado, *para* opinar sobre la carne que realmente recibí.
- Criterio: en "Mis pedidos", los pedidos en etapa *Entregado* muestran el botón "Calificar".
- Criterio: se retira (o se vuelve opcional) la calificación en la pantalla de confirmación.
- Origen: T4 (50 % de éxito en ambos grupos; hipótesis refutada).

**HU-S4-03 — Pedido rápido de un producto por WhatsApp**
*Como* cliente habitual, *quiero* un botón "Pedir por WhatsApp" en la ficha de cada producto, *para* pedir ese corte sin escribirlo a mano.
- Criterio: el mensaje de WhatsApp sale prellenado con el nombre del producto y la cantidad elegida.
- Origen: T6 (FR-17 quedó como contacto genérico con un asesor, no como pedido rápido).

## 7. Conclusiones

1. **Los clientes habituales adoptan la web con facilidad** (90 % de éxito, satisfacción 4,4) siempre que no los obligue a abandonar WhatsApp; integrar WhatsApp con el catálogo (HU-S4-03) es la mejora con más impacto para ellos.
2. **Los clientes nuevos necesitan más orientación**, en especial en cobertura y en reconocer el botón de WhatsApp en celular. La búsqueda por barrio (HU-S4-01) ataca su mayor dificultad.
3. **La calificación de compras debe cambiar de momento**: la hipótesis del Sprint 2 se refutó y la solución es moverla a pedidos entregados (HU-S4-02).
4. **El panel de administración está listo para el personal** (88 % de éxito); solo la creación de promociones generó dudas con las fechas.
5. **Limitación:** con 2 participantes por grupo, las diferencias entre grupos son indicativas, no concluyentes. Se recomienda ampliar la muestra de cada grupo en una siguiente iteración.

<img width="450" height="600" alt="WhatsApp Image 2026-11-04 at 11 48 29" src="https://github.com/user-attachments/assets/66c5197f-f786-4dde-b0d1-32328dec0762" />

<img width="450" height="600" alt="WhatsApp Image 2026-11-04 at 11 52 53" src="https://github.com/user-attachments/assets/09e5ae0a-4ad1-41e8-a44a-587ee58e62d4" />
