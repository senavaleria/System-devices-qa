# SCR-INV-ELI-009 · Conservar la eliminación y los rechazos tras reiniciar el servicio

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-ELI-009.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-ELI-009 |
| Descripción | Pasos y puntos de verificación para comprobar que la eliminación aceptada se mantiene y el rechazo no modifica el equipo ni sus préstamos después de reiniciar el servicio. |
| Caso asociado | INV-ELI-009 · RNF-003 / CC-004 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Seleccionar Eliminar en la tarjeta de DEV-16 (D-009A). | Se abre el diálogo de confirmación. |
| 2 | Paso | Seleccionar Confirmar. | Se informa la eliminación. |
| 3 | Paso | Seleccionar Eliminar en la tarjeta de DEV-14 (D-009B). | Se abre el diálogo de confirmación. |
| 4 | Paso | Seleccionar Confirmar. | El diálogo se cierra y aparece un mensaje de la aplicación. |
| 5 | Verificación | Revisar el mensaje de la aplicación. | Se informa que no se puede eliminar porque el equipo tiene historial de préstamos. |
| 6 | Paso | Pedir al responsable del ambiente que reinicie el servicio y esperar a que vuelva a responder. | El servicio responde de nuevo. |
| 7 | Paso | Recargar Inventario. | Se muestra el inventario. |
| 8 | Verificación | Buscar `LGE-24M-0016`. | No aparece ningún dispositivo. |
| 9 | Verificación | Buscar `HPP-240-0014`. | DEV-14 sigue en el inventario. |
| 10 | Paso | Abrir el historial de DEV-14. | Se muestra el historial del dispositivo. |
| 11 | Verificación | Revisar el préstamo PRE-03. | PRE-03 sigue en el historial con estado devuelto. |

**Estado final esperado:** DEV-16 eliminado; DEV-14 y PRE-03 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
