# SCR-INV-EDI-005 · Guardar un cambio conservando la serie propia del dispositivo

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-005 |
| Descripción | Pasos y puntos de verificación para comprobar que al editar otro dato sin tocar la serie, el sistema no rechaza la serie del propio equipo como si perteneciera a otro. |
| Caso asociado | INV-EDI-005 · CA-HU-016-03 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Seleccionar Editar en la tarjeta de DEV-04. | Se abre el formulario con la serie `SNY-ZVE-0004`. |
| 2 | Paso | Reemplazar el Nombre por el valor de D-005. | El campo muestra «Cámara Sony ZV-E10 kit». |
| 3 | Paso | Seleccionar Guardar. | El formulario se procesa. |
| 4 | Verificación | Revisar el campo Número de serie. | No muestra error de serie duplicada. |
| 5 | Paso | Recargar Inventario. | Se muestra el inventario. |
| 6 | Verificación | Revisar la tarjeta de DEV-04. | Nombre «Cámara Sony ZV-E10 kit» y serie `SNY-ZVE-0004`. |

**Estado final esperado:** DEV-04 queda con el nombre «Cámara Sony ZV-E10 kit».

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
