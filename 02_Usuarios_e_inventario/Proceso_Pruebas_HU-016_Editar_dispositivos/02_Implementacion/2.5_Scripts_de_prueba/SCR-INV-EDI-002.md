# SCR-INV-EDI-002 · Cambiar el tipo y quitar la marca con sesión de administrador

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-002 |
| Descripción | Pasos y puntos de verificación para comprobar que un administrador puede cambiar el tipo por otro admitido y dejar la marca vacía, y que la consulta posterior refleja ambos cambios. |
| Caso asociado | INV-EDI-002 · CA-HU-016-01 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Abrir Inventario. | Se muestra la tarjeta de DEV-03. |
| 2 | Paso | Seleccionar Editar en la tarjeta de DEV-03. | Se abre el formulario con tipo tableta y marca Samsung. |
| 3 | Paso | Seleccionar monitor en el campo Tipo. | El campo Tipo muestra monitor. |
| 4 | Paso | Borrar el contenido del campo Marca. | El campo Marca queda vacío y no muestra error. |
| 5 | Paso | Seleccionar Guardar. | La aplicación informa que se guardaron los cambios, sin errores en el formulario. |
| 6 | Paso | Recargar la página de Inventario. | Se muestra el inventario actualizado. |
| 7 | Verificación | Revisar la tarjeta de DEV-03. | Tipo monitor, sin marca; nombre «Tableta Samsung Galaxy Tab A8» y serie `SMS-TA8-0003` sin cambios. |

**Estado final esperado:** DEV-03 queda con tipo monitor y sin marca.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
