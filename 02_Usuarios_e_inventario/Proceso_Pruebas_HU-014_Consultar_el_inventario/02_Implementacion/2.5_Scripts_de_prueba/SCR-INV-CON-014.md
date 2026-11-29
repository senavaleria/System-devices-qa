# SCR-INV-CON-014 · Consultar el inventario en computador y en móvil

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-014.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-014 |
| Descripción | Pasos y puntos de verificación para comprobar que en un computador y en un teléfono móvil se leen las tarjetas y los mensajes y se usan la búsqueda, los filtros y las acciones, sin texto cortado ni acciones ocultas. |
| Caso asociado | [INV-CON-014](../2.4_Casos_de_prueba/INV-CON-014.md) · RNF-005 / CC-010 (sobre CA-HU-014-01 y CA-HU-014-03) |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | En el computador (1366 × 768), abrir la pantalla **Inventario**. | Se muestran las 9 tarjetas. |
| 2 | Verificación | Revisar tarjetas y controles. | Las tarjetas se leen completas y la búsqueda y los filtros se pueden usar. |
| 3 | Paso | Aplicar el texto y los tres filtros de D-014A, uno por uno. | El listado se actualiza. |
| 4 | Verificación | Revisar el listado. | Solo aparece EQ-01, sin texto cortado. |
| 5 | Paso | En el móvil (390 × 844), abrir la pantalla **Inventario**. | Se muestran las tarjetas. |
| 6 | Verificación | Revisar tarjetas, mensajes y controles. | No hay texto cortado ni acciones ocultas; la búsqueda y los filtros están visibles o se pueden abrir. *Observación (no es causa de falla): anotar si aparece desplazamiento horizontal.* |
| 7 | Paso | Aplicar el texto y los tres filtros de D-014B, uno por uno. | El listado se actualiza. |
| 8 | Verificación | Revisar el listado. | Solo aparece EQ-01, sin texto cortado ni acciones ocultas. |

**Estado final esperado:** Inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
