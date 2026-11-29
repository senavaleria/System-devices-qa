# SCR-INV-CON-004 · Buscar un equipo por parte de su número de serie en minúsculas

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-004 |
| Descripción | Pasos y puntos de verificación para comprobar que al escribir en minúsculas una parte del número de serie se muestra el equipo cuya serie la contiene. |
| Caso asociado | [INV-CON-004](../2.4_Casos_de_prueba/INV-CON-004.md) · CA-HU-014-02 |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** desde la navegación de la aplicación. | Se muestran las 9 tarjetas. |
| 2 | Paso | Escribir `vs24` en el campo de búsqueda. | El texto aparece en el campo. |
| 3 | Paso | Dejar de escribir y esperar a que termine la carga. | El listado se actualiza. |
| 4 | Verificación | Revisar las tarjetas mostradas. | Solo aparece EQ-08 «Monitor Vista 24». |
| 5 | Verificación | Comprobar de dónde viene la coincidencia. | `vs24` no está en el nombre ni en la marca de EQ-08; solo en la serie TCN-VS24-0008, que está en mayúsculas. |

**Estado final esperado:** Inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
