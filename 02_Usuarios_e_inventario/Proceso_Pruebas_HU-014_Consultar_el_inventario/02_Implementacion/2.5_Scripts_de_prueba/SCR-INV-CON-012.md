# SCR-INV-CON-012 · Usar la búsqueda y los filtros solo con teclado

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-012.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-012 |
| Descripción | Pasos y puntos de verificación para comprobar que la búsqueda y los tres filtros se alcanzan y se usan solo con teclado, en orden lógico, con foco visible y sin trampas. |
| Caso asociado | [INV-CON-012](../2.4_Casos_de_prueba/INV-CON-012.md) · RNF-004 / CC-007 (sobre CA-HU-014-03) |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** y poner el foco al inicio de la página. | Se muestran las 9 tarjetas. |
| 2 | Paso | Presionar Tab hasta llegar al campo de búsqueda. | El foco llega al campo de búsqueda. |
| 3 | Verificación | Revisar el foco. | El campo muestra un indicador de foco visible. |
| 4 | Paso | Escribir `atlas` en el campo de búsqueda. | El texto aparece en el campo. |
| 5 | Paso | Dejar de escribir y esperar a que termine la carga. | El listado se actualiza. |
| 6 | Paso | Con Tab, llegar al filtro de tipo. | El foco llega al filtro de tipo y es visible. |
| 7 | Paso | Elegir `Portátil` con flechas, Enter o Espacio. | El filtro queda aplicado. |
| 8 | Paso | Con Tab, llegar al filtro de marca. | El foco llega al filtro de marca y es visible. |
| 9 | Paso | Elegir `Lumexa` con flechas, Enter o Espacio. | El filtro queda aplicado. |
| 10 | Paso | Con Tab, llegar al filtro de disponibilidad. | El foco llega al filtro de disponibilidad y es visible. |
| 11 | Paso | Elegir `Disponible` con flechas, Enter o Espacio. | El filtro queda aplicado. |
| 12 | Verificación | Revisar el orden en que se recorrieron los controles. | El orden sigue la lectura de la pantalla. |
| 13 | Verificación | Presionar Tab y Mayús+Tab en cada control. | El foco entra y sale de cada control; no queda atrapado. |
| 14 | Verificación | Revisar el listado. | Solo aparece EQ-01 «Portátil Atlas 14». |

**Estado final esperado:** Inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
