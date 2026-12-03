# SCR-INV-ELI-011 · Identificar la atención en las respuestas de eliminación

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-ELI-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-ELI-011 |
| Descripción | Pasos y puntos de verificación para comprobar que cada respuesta de eliminación, aceptada o rechazada, incluye identificador, versión del servicio y tiempo de atención, y que el identificador se encuentra en el registro de operaciones con acción, resultado y duración. |
| Caso asociado | INV-ELI-011 · RNF-008 / CC-014, CC-015 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Eliminar DEV-18 confirmando en el diálogo (D-011A). | Se informa la eliminación. |
| 2 | Verificación | Revisar la respuesta en la pestaña Red. | Contiene identificador, versión y tiempo de atención; anotar el identificador. |
| 3 | Paso | Intentar eliminar DEV-12 confirmando en el diálogo (D-011B). | Se explica que tiene préstamos asociados. |
| 4 | Verificación | Revisar la respuesta en la pestaña Red. | Contiene identificador, versión y tiempo de atención; anotar el identificador. |
| 5 | Verificación | Comparar el aviso con la respuesta. | Si el aviso muestra un identificador, es el mismo de la respuesta rechazada. |
| 6 | Verificación | Buscar ambos identificadores en el registro de operaciones. | Cada uno aparece con acción, resultado y duración. |

**Estado final esperado:** DEV-18 eliminado; DEV-12 y PRE-01 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
