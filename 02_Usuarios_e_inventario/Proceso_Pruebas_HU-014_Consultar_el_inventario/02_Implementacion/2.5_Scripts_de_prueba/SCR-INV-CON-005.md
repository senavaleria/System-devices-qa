# SCR-INV-CON-005 · Combinar búsqueda con filtros de tipo, marca y disponibilidad

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-005 |
| Descripción | Pasos y puntos de verificación para comprobar que al combinar un texto con los filtros de tipo, marca y disponibilidad solo aparecen las tarjetas que cumplen todas las condiciones, tanto con «Disponible» como con «No disponible». |
| Caso asociado | [INV-CON-005](../2.4_Casos_de_prueba/INV-CON-005.md) · CA-HU-014-03 |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** desde la navegación de la aplicación. | Se muestran las 9 tarjetas. |
| 2 | Paso | Escribir `atlas` en el campo de búsqueda. | El texto aparece en el campo. |
| 3 | Paso | Dejar de escribir y esperar a que termine la carga. | Aparecen EQ-01, EQ-02, EQ-03 y EQ-04. |
| 4 | Paso | Seleccionar el filtro de tipo `Portátil`. | Aparecen EQ-01, EQ-02 y EQ-04. |
| 5 | Paso | Seleccionar el filtro de marca `Lumexa`. | Aparecen EQ-01 y EQ-02. |
| 6 | Paso | Seleccionar el filtro de disponibilidad `Disponible`. | Aparece solo EQ-01. |
| 7 | Verificación | Revisar la tarjeta mostrada. | Es EQ-01 «Portátil Atlas 14»: tipo Portátil, marca Lumexa, Disponible. No aparecen EQ-05, EQ-03, EQ-04 ni EQ-02. |
| 8 | Paso | Cambiar el filtro de disponibilidad a `No disponible` (D-005B). | El listado se actualiza. |
| 9 | Verificación | Revisar la tarjeta mostrada. | Aparece solo EQ-02 «Portátil Atlas 15», No disponible. |
| 10 | Paso | Abrir de nuevo la pantalla **Inventario** desde la navegación de la aplicación. | Se carga Inventario sin búsqueda ni filtros. |
| 11 | Verificación | Revisar la disponibilidad de las 9 tarjetas contra PC-INV-01 (regla 28: la consulta no altera datos). | Están las 9 tarjetas; EQ-02 y EQ-07 siguen «No disponible» y las otras 7, «Disponible». |

**Estado final esperado:** Inventario sin cambios; sin condiciones aplicadas.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
