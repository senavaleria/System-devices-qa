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
| 1 | Paso | Eliminar DEV-16 confirmando en el diálogo (D-009A). | Se informa la eliminación. |
| 2 | Paso | Intentar eliminar DEV-14 confirmando en el diálogo (D-009B). | Se explica que tiene préstamos asociados. |
| 3 | Paso | Pedir al responsable del ambiente que reinicie el servicio y esperar a que vuelva a responder. | El servicio responde de nuevo. |
| 4 | Paso | Recargar Inventario. | Se muestra el inventario. |
| 5 | Verificación | Buscar `LGE-24M-0016`. | No aparece ningún dispositivo. |
| 6 | Verificación | Buscar `HPP-240-0014` y abrir su historial. | DEV-14 sigue en el inventario y PRE-03 aparece como devuelto. |

**Estado final esperado:** DEV-16 eliminado; DEV-14 y PRE-03 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
