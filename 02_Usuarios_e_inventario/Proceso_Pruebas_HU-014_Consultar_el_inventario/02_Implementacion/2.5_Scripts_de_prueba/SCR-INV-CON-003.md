# SCR-INV-CON-003 · Buscar por parte de la marca con mayúsculas mixtas

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-003.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-003 |
| Descripción | Pasos y puntos de verificación para comprobar que una parte de la marca escrita con mayúsculas y minúsculas mezcladas muestra los mismos equipos que la misma parte en minúsculas. |
| Caso asociado | [INV-CON-003](../2.4_Casos_de_prueba/INV-CON-003.md) · CA-HU-014-02 |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** desde la navegación de la aplicación. | Se muestran las 9 tarjetas. |
| 2 | Paso | Escribir `tecno` en el campo de búsqueda. | El texto aparece en el campo. |
| 3 | Paso | Dejar de escribir y esperar a que termine la carga. | El listado se actualiza. |
| 4 | Verificación | Anotar las tarjetas mostradas. | Aparecen EQ-07, EQ-08 y EQ-09, todas de marca Tecnora. |
| 5 | Paso | Borrar el texto del campo de búsqueda. | El campo queda vacío. |
| 6 | Paso | Escribir `TeCnO` en el campo de búsqueda. | El texto aparece en el campo. |
| 7 | Paso | Dejar de escribir y esperar a que termine la carga. | El listado se actualiza. |
| 8 | Verificación | Comparar las tarjetas con las del paso 4. | Aparecen exactamente las mismas: EQ-07, EQ-08 y EQ-09. |

**Estado final esperado:** Inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
