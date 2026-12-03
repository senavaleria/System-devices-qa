# SCR-INV-CON-008 · Comunicar el error de consulta y permitir reintentar

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-008.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Revisado (v1.1)

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-008 |
| Descripción | Pasos y puntos de verificación para comprobar que cuando falla la consulta del inventario se comunica el error y se ofrece reintentar, sin presentarlo como una consulta exitosa sin equipos, y que al reintentar con el servicio activo se recupera el listado. |
| Caso asociado | [INV-CON-008](../2.4_Casos_de_prueba/INV-CON-008.md) · CA-HU-014-06 |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** desde la navegación de la aplicación. | Se muestran las 9 tarjetas. |
| 2 | Paso | Provocar el fallo **F1 · servicio caído** con el procedimiento de [2.6](../2.6_Ambiente_de_pruebas.md). | Quien opera el ambiente confirma que el servicio quedó detenido. Se comprueba en el paso 5. |
| 3 | Paso | Escribir `monitor` en el campo de búsqueda. | El texto aparece en el campo. |
| 4 | Paso | Dejar de escribir. | Aparece la indicación de carga y luego un mensaje de error. |
| 5 | Verificación | En la pestaña Red, revisar la solicitud de consulta con `monitor`. | La solicitud aparece fallida, sin respuesta del servicio: confirma que el servicio está caído. |
| 6 | Verificación | Revisar que el error no se presenta como consulta sin equipos. | No aparece el aviso de «sin coincidencias» ni tarjetas simuladas. |
| 7 | Verificación | Revisar las tarjetas que haya en pantalla (PA-08: aún no se define qué pasa con las anteriores). | Ninguna tarjeta se presenta como resultado de la búsqueda `monitor`. |
| 8 | Verificación | Buscar la opción de reintentar. | Hay una opción para reintentar. |
| 9 | Verificación | Revisar el aviso de error. | No muestra un identificador de atención, porque la solicitud no tuvo respuesta del servicio (HU-029, RNF-008: no se inventa). |
| 10 | Paso | Pulsar **Reintentar** con el servicio **aún caído**. | El sistema vuelve a consultar. |
| 11 | Verificación | Revisar el resultado del reintento. | Vuelve a aparecer el mensaje de error con la opción de reintentar; no aparece el aviso de «sin coincidencias» ni tarjetas como resultado de `monitor` (CA-HU-014-06, HU-029 CA-05). |
| 12 | Paso | Restablecer el servicio de consulta. | El servicio queda activo. |
| 13 | Paso | Pulsar **Reintentar**. | El sistema vuelve a consultar. |
| 14 | Verificación | Revisar el listado. | Aparece EQ-08 «Monitor Vista 24»; el mensaje de error desaparece. |

**Estado final esperado:** Servicio activo; inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
