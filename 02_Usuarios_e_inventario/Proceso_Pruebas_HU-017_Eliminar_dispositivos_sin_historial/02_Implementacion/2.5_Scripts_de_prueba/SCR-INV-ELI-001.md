# SCR-INV-ELI-001 · Eliminar con confirmación un dispositivo sin préstamos

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-ELI-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-ELI-001 |
| Descripción | Pasos y puntos de verificación para comprobar que un administrador puede eliminar, después de confirmar, un dispositivo que nunca tuvo préstamos, y que este deja de aparecer en el inventario. |
| Caso asociado | INV-ELI-001 · CA-HU-017-01 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Abrir Inventario y anotar el total de dispositivos. | Se muestra DEV-10 en el inventario. |
| 2 | Paso | Seleccionar Eliminar en la tarjeta de DEV-10. | Se abre el diálogo de confirmación. |
| 3 | Verificación | Revisar el diálogo. | Muestra el nombre «Monitor Dell P2422H» y ofrece Confirmar y Cancelar. |
| 4 | Paso | Seleccionar Confirmar. | La aplicación informa que el dispositivo se eliminó. |
| 5 | Paso | Recargar Inventario. | Se muestra el inventario actualizado. |
| 6 | Verificación | Buscar la serie `DLL-P24-0010`. | No aparece ningún dispositivo. |
| 7 | Verificación | Contar los dispositivos. | El total es el del paso 1 menos uno. |

**Estado final esperado:** DEV-10 eliminado; los demás equipos y préstamos sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
