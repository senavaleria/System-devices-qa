# SCR-INV-CON-011 · Recuperar búsqueda y filtros al volver con Atrás

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-011 |
| Descripción | Pasos y puntos de verificación para comprobar que al salir de Inventario y volver con Atrás se recuperan las condiciones y el listado las respeta. |
| Caso asociado | [INV-CON-011](../2.4_Casos_de_prueba/INV-CON-011.md) · CA-HU-014-07 |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** desde la navegación de la aplicación. | Se muestran las 9 tarjetas. |
| 2 | Paso | Escribir `port` en el campo de búsqueda. | El texto aparece en el campo. |
| 3 | Paso | Dejar de escribir y esperar a que termine la carga. | El listado se actualiza. |
| 4 | Paso | Seleccionar el filtro de marca `Kervalt`. | Aparece solo EQ-04 «Portátil Atlas Pro». |
| 5 | Paso | Abrir la pantalla pública de **inicio de sesión** (HU-002) desde la navegación de la aplicación. | Se sale de Inventario y se ve la pantalla de inicio de sesión. |
| 6 | Paso | Usar el botón **Atrás** del navegador. | Se vuelve a Inventario. |
| 7 | Verificación | Revisar el campo de búsqueda y los filtros. | El campo tiene `port` y el filtro `Kervalt` está seleccionado. |
| 8 | Verificación | Revisar el listado. | Aparece solo EQ-04 «Portátil Atlas Pro». |

**Estado final esperado:** Inventario sin cambios; sin sesión.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
