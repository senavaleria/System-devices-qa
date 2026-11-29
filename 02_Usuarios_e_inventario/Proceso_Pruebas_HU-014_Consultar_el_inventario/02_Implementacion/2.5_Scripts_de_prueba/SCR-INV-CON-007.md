# SCR-INV-CON-007 · Informar que no hay coincidencias sin mostrar un error

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-007 |
| Descripción | Pasos y puntos de verificación para comprobar que cuando la consulta funciona pero ningún equipo cumple el texto, se informa que no hay coincidencias, sin datos simulados y sin confundirlo con un fallo. |
| Caso asociado | [INV-CON-007](../2.4_Casos_de_prueba/INV-CON-007.md) · CA-HU-014-05 |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** desde la navegación de la aplicación. | Se muestran las 9 tarjetas. |
| 2 | Paso | Escribir `zafiro` en el campo de búsqueda. | El texto aparece en el campo. |
| 3 | Paso | Dejar de escribir y esperar a que termine la carga. | El listado se actualiza. |
| 4 | Verificación | Revisar el listado. | No hay tarjetas; no aparecen equipos de ejemplo ni simulados. |
| 5 | Verificación | Revisar el aviso mostrado. | Hay un aviso de que no hay coincidencias. |
| 6 | Verificación | Revisar si aparece un mensaje de error o un botón de reintentar. | No aparece ninguno de los dos. |

**Estado final esperado:** Inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
