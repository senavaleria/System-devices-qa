# SCR-INV-ELI-004 · Impedir eliminar un dispositivo con préstamo vencido

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-ELI-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-ELI-004 |
| Descripción | Pasos y puntos de verificación para comprobar que un dispositivo con un préstamo vencido no se puede eliminar y que el equipo y el préstamo se conservan. |
| Caso asociado | INV-ELI-004 · CA-HU-017-03 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Abrir Inventario y anotar el total de dispositivos. | Se muestra DEV-13 como no disponible (prestado). |
| 2 | Paso | Seleccionar Eliminar en la tarjeta de DEV-13. | Se abre el diálogo de confirmación. |
| 3 | Paso | Seleccionar Confirmar. | El diálogo se cierra y aparece un mensaje de la aplicación. |
| 4 | Verificación | Revisar el mensaje de la aplicación. | Se informa que no se puede eliminar porque el equipo tiene préstamos asociados; no se informa una eliminación. |
| 5 | Paso | Recargar Inventario. | Se muestra el inventario. |
| 6 | Verificación | Buscar la serie `BNQ-MS5-0013` y contar los dispositivos. | DEV-13 sigue en el inventario y el total es igual al del paso 1. |
| 7 | Paso | Abrir el historial de DEV-13. | Se muestra el historial del dispositivo. |
| 8 | Verificación | Revisar el préstamo PRE-02. | PRE-02 sigue en el historial con estado vencido. |

**Estado final esperado:** DEV-13 y PRE-02 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
