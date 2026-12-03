# SCR-INV-EDI-006 · Rechazar la serie que ya usa otro dispositivo

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-006 |
| Descripción | Pasos y puntos de verificación para comprobar que no se puede guardar en un dispositivo una serie que ya pertenece a otro, que el error aparece junto al campo de serie y que ambos registros se conservan. |
| Caso asociado | INV-EDI-006 · CA-HU-016-03 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Seleccionar Editar en la tarjeta de DEV-05. | Se abre el formulario con la serie `SMS-S24-0005`. |
| 2 | Paso | Reemplazar el Número de serie por el valor de D-006. | El campo muestra `LNV-E14-0001`. |
| 3 | Paso | Seleccionar Guardar. | El formulario sigue abierto. |
| 4 | Verificación | Revisar el formulario. | Se muestra un error junto al campo Número de serie que identifica la serie como ya utilizada; no se informa guardado. |
| 5 | Paso | Seleccionar Inventario en el menú. | Se abre el inventario o aparece la advertencia de cambios sin guardar. |
| 6 | Paso | Si apareció la advertencia, confirmar la salida. | Se abre el inventario. |
| 7 | Paso | Recargar Inventario. | Se muestra el inventario. |
| 8 | Verificación | Revisar DEV-05 y DEV-01. | DEV-05 con serie `SMS-S24-0005`; DEV-01 con serie `LNV-E14-0001`. |
| 9 | Verificación | Buscar `LNV-E14-0001`. | Aparece un solo dispositivo (DEV-01). |

**Estado final esperado:** Inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
