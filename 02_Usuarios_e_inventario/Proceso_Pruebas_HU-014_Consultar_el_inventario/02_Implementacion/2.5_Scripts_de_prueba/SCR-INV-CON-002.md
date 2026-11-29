# SCR-INV-CON-002 · Buscar un equipo por parte de su nombre en minúsculas

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-002 |
| Descripción | Pasos y puntos de verificación para comprobar que al escribir una parte del nombre en minúsculas se muestra el equipo cuyo nombre la contiene. |
| Caso asociado | [INV-CON-002](../2.4_Casos_de_prueba/INV-CON-002.md) · CA-HU-014-02 |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** desde la navegación de la aplicación. | Se muestran las 9 tarjetas. |
| 2 | Paso | Escribir `faro` en el campo de búsqueda. | El texto aparece en el campo. |
| 3 | Paso | Dejar de escribir y esperar a que termine la carga. | El listado se actualiza. |
| 4 | Verificación | Revisar las tarjetas mostradas. | Solo aparece EQ-06 «Proyector Faro 300». |
| 5 | Verificación | Revisar que no aparecen equipos que no contienen `faro`. | No aparece ninguna otra tarjeta. |

**Estado final esperado:** Inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
