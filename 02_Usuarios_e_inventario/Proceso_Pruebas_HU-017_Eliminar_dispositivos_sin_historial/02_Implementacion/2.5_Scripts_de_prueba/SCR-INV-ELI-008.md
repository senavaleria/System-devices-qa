# SCR-INV-ELI-008 · Mantener el foco en el diálogo y cancelar con Escape

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-ELI-008.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-ELI-008 |
| Descripción | Pasos y puntos de verificación para comprobar que mientras el diálogo de eliminación está abierto el foco permanece dentro, que Escape cancela sin eliminar y que el foco vuelve al botón Eliminar que lo abrió. |
| Caso asociado | INV-ELI-008 · CA-HU-017-06 · RNF-004 / CC-009 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Con Tab, llevar el foco a Eliminar de DEV-11. | El foco es visible sobre Eliminar. |
| 2 | Paso | Pulsar Enter. | Se abre el diálogo de confirmación. |
| 3 | Verificación | Revisar dónde está el foco y qué anuncia el lector. | El foco está en un control del diálogo y el lector anuncia un diálogo de confirmación. |
| 4 | Paso | Pulsar Tab seis veces. | El foco avanza. |
| 5 | Verificación | Revisar el recorrido del foco. | El foco recorre solo los controles del diálogo; no pasa a la página de fondo. |
| 6 | Paso | Pulsar Shift+Tab seis veces. | El foco retrocede. |
| 7 | Verificación | Revisar el recorrido del foco. | El foco permanece dentro del diálogo. |
| 8 | Paso | Pulsar Escape. | El diálogo se cierra. |
| 9 | Verificación | Revisar dónde está el foco. | El foco está sobre Eliminar de DEV-11. |
| 10 | Verificación | Revisar el inventario. | DEV-11 sigue en el inventario; no se informa eliminación. |

**Estado final esperado:** DEV-11 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
