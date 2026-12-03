# SCR-INV-EDI-018 · Identificar la atención en las respuestas de edición

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-018.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-018 |
| Descripción | Pasos y puntos de verificación para comprobar que cada respuesta de edición, aceptada o rechazada, incluye identificador, versión del servicio y tiempo de atención, y que el identificador se encuentra en el registro de operaciones con acción, resultado y duración. |
| Caso asociado | INV-EDI-018 · RNF-008 / CC-014, CC-015 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Editar DEV-04 con D-018A y seleccionar Guardar. | Se informa el guardado. |
| 2 | Verificación | Revisar la respuesta en la pestaña Red. | Contiene identificador, versión y tiempo de atención; anotar el identificador. |
| 3 | Paso | Editar DEV-04 con D-018B y seleccionar Guardar. | Se muestra el error junto al campo de serie. |
| 4 | Verificación | Revisar la respuesta en la pestaña Red. | Contiene identificador, versión y tiempo de atención; anotar el identificador. |
| 5 | Verificación | Comparar el aviso de error con la respuesta. | Si el aviso muestra un identificador, es el mismo de la respuesta rechazada. |
| 6 | Verificación | Buscar ambos identificadores en el registro de operaciones. | Cada uno aparece con acción, resultado y duración. |

**Estado final esperado:** DEV-04 con marca «Sony Corp.».

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
