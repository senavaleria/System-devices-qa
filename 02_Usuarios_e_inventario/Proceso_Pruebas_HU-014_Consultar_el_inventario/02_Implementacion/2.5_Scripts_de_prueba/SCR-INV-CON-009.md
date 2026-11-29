# SCR-INV-CON-009 · Recuperar búsqueda y filtros al recargar la página

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-009.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-009 |
| Descripción | Pasos y puntos de verificación para comprobar que al recargar la página se recuperan desde la dirección la búsqueda y los filtros de tipo y disponibilidad, y el listado los respeta. |
| Caso asociado | [INV-CON-009](../2.4_Casos_de_prueba/INV-CON-009.md) · CA-HU-014-07 |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** desde la navegación de la aplicación. | Se muestran las 9 tarjetas. |
| 2 | Paso | Escribir `atlas` en el campo de búsqueda. | El texto aparece en el campo. |
| 3 | Paso | Dejar de escribir y esperar a que termine la carga. | El listado se actualiza. |
| 4 | Paso | Seleccionar el filtro de tipo `Portátil`. | El listado se actualiza. |
| 5 | Paso | Seleccionar el filtro de disponibilidad `Disponible`. | Aparecen EQ-01 y EQ-04. |
| 6 | Verificación | Revisar la barra de dirección. | La dirección cambió después de aplicar las condiciones. |
| 7 | Paso | Recargar la página (F5). | La página vuelve a cargar. |
| 8 | Verificación | Revisar el campo de búsqueda y los filtros. | El campo tiene `atlas` y siguen seleccionados `Portátil` y `Disponible`. |
| 9 | Verificación | Revisar el listado. | Aparecen las mismas tarjetas: EQ-01 y EQ-04. |

**Estado final esperado:** Inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
