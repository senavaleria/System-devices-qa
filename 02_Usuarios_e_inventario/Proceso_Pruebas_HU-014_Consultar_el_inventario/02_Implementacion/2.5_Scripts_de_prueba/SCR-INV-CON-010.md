# SCR-INV-CON-010 · Recuperar búsqueda y filtros al abrir el enlace de la consulta

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-010.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-010 |
| Descripción | Pasos y puntos de verificación para comprobar que al abrir en otra pestaña la dirección de una consulta se recuperan sus condiciones y el listado las respeta. |
| Caso asociado | [INV-CON-010](../2.4_Casos_de_prueba/INV-CON-010.md) · CA-HU-014-07 |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** desde la navegación de la aplicación. | Se muestran las 9 tarjetas. |
| 2 | Paso | Escribir `tecno` en el campo de búsqueda. | El texto aparece en el campo. |
| 3 | Paso | Dejar de escribir y esperar a que termine la carga. | El listado se actualiza. |
| 4 | Paso | Seleccionar el filtro de disponibilidad `Disponible`. | Aparecen EQ-08 y EQ-09. |
| 5 | Paso | Copiar la dirección completa de la barra del navegador. | La dirección queda copiada. |
| 6 | Paso | Abrir una pestaña nueva. | Se abre una pestaña vacía. |
| 7 | Paso | Pegar la dirección y abrirla. | Se carga Inventario en la pestaña nueva. |
| 8 | Verificación | Revisar el campo de búsqueda y los filtros en la pestaña nueva. | El campo tiene `tecno` y el filtro `Disponible` está seleccionado. |
| 9 | Verificación | Revisar el listado de la pestaña nueva. | Aparecen EQ-08 y EQ-09, igual que en la pestaña original. |

**Estado final esperado:** Inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
