# SCR-INV-EDI-008 · Rechazar el guardado con nombre o serie vacíos

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-008.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-008 |
| Descripción | Pasos y puntos de verificación para comprobar que al dejar vacío un dato obligatorio, el formulario muestra el error junto a ese campo y conserva los datos guardados. |
| Caso asociado | INV-EDI-008 · CA-HU-016-05 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Seleccionar Editar en la tarjeta de DEV-06. | Se abre el formulario de DEV-06. |
| 2 | Paso | Borrar el contenido del campo Nombre (D-008A) y seleccionar Guardar. | El formulario sigue abierto. |
| 3 | Verificación | Revisar el campo Nombre. | Error junto al campo Nombre; no se informa guardado. |
| 4 | Paso | Escribir tres espacios en Nombre (D-008B) y seleccionar Guardar. | El formulario sigue abierto. |
| 5 | Verificación | Revisar el campo Nombre. | Error junto al campo Nombre; no se informa guardado. |
| 6 | Paso | Restablecer Nombre a «Enrutador TP-Link Archer AX10», borrar Número de serie (D-008C) y seleccionar Guardar. | El formulario sigue abierto. |
| 7 | Verificación | Revisar el campo Número de serie. | Error junto al campo Número de serie; no se informa guardado. |
| 8 | Paso | Salir sin guardar, confirmando la salida si aparece la advertencia de cambios sin guardar, y recargar Inventario. | Se muestra el inventario. |
| 9 | Verificación | Revisar DEV-06. | Nombre «Enrutador TP-Link Archer AX10» y serie `TPL-AX1-0006`. |

**Estado final esperado:** DEV-06 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
