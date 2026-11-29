# SCR-INV-CON-015 · Relacionar las respuestas de consulta con su atención en el servicio

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-015.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-015 |
| Descripción | Pasos y puntos de verificación para comprobar que cada respuesta del servicio, de éxito y de error, incluye identificador, versión del servicio y tiempo de atención; que el registro del servicio permite reconocer acción, resultado y duración; y que el aviso de error permite relacionarse con la atención mediante su identificador. |
| Caso asociado | [INV-CON-015](../2.4_Casos_de_prueba/INV-CON-015.md) · RNF-008 / CC-014 · CC-015 (sobre CA-HU-014-06) |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** desde la navegación de la aplicación. | Se muestran las 9 tarjetas. |
| 2 | Paso | Provocar el fallo **F2 · el servicio responde con error** con el procedimiento de [2.6](../2.6_Ambiente_de_pruebas.md). | El servicio responde con error a las consultas. |
| 3 | Paso | Escribir `monitor` en el campo de búsqueda. | El texto aparece en el campo. |
| 4 | Paso | Dejar de escribir. | Aparece la indicación de carga y luego el aviso de error. |
| 5 | Verificación | En la pestaña Red, abrir la respuesta de error de la consulta. | La respuesta incluye un identificador, la versión del servicio y el tiempo de atención. Se anota el identificador. |
| 6 | Verificación | Buscar en el registro del servicio la entrada con ese identificador. | La entrada muestra la acción (consulta de inventario), el resultado (error) y la duración (CC-014). |
| 7 | Verificación | Revisar el aviso de error en pantalla. | El aviso muestra el mismo identificador anotado en el paso 5 (CC-015). |
| 8 | Paso | Restablecer el servicio de consulta. | El servicio queda activo. |
| 9 | Paso | Pulsar **Reintentar**. | Aparece EQ-08 «Monitor Vista 24». |
| 10 | Verificación | En la pestaña Red, abrir la respuesta exitosa. | La respuesta incluye un identificador, la versión del servicio y el tiempo de atención. Se anota el identificador. |
| 11 | Verificación | Buscar en el registro del servicio la entrada con ese identificador. | La entrada muestra la acción (consulta de inventario), el resultado (éxito) y la duración (CC-014). |

**Estado final esperado:** Servicio activo; inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
