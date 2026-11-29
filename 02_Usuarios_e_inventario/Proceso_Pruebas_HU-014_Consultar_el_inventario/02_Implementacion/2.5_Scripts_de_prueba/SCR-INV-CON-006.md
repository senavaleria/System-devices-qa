# SCR-INV-CON-006 · Consultar una sola vez al dejar de escribir

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-006 |
| Descripción | Pasos y puntos de verificación para comprobar que al escribir varias letras de forma continua y luego dejar de escribir se realiza una sola consulta, no una por cada tecla. |
| Caso asociado | [INV-CON-006](../2.4_Casos_de_prueba/INV-CON-006.md) · CA-HU-014-04 |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** desde la navegación de la aplicación. | Se muestran las 9 tarjetas. |
| 2 | Paso | En la pestaña Red, limpiar la lista de solicitudes. | La lista queda vacía. |
| 3 | Paso | Escribir `proyector` sin pausas entre letras. | El texto aparece completo en el campo. |
| 4 | Paso | Dejar de escribir y esperar a que termine la carga. | El listado se actualiza. |
| 5 | Verificación | Contar en la pestaña Red las solicitudes de consulta de inventario hechas desde el paso 3. | Hay **una** solicitud, con el texto completo `proyector`. |
| 6 | Verificación | Si hay más de una solicitud, revisar si hubo una pausa entre letras durante el paso 3 **antes** de marcar Falló (PA-01). | Se anota si hubo pausa. Solo se marca Falló si hubo varias solicitudes sin pausa. |
| 7 | Verificación | Revisar el listado. | Solo aparece EQ-06 «Proyector Faro 300». |

**Estado final esperado:** Inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
