# SCR-INV-CON-013 · Usar la consulta con lector de pantalla

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-013.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-013 |
| Descripción | Pasos y puntos de verificación para comprobar que con lector de pantalla se identifican la búsqueda y los filtros, y se anuncian la carga, el aviso de «sin coincidencias» y el error. |
| Caso asociado | [INV-CON-013](../2.4_Casos_de_prueba/INV-CON-013.md) · RNF-004 / CC-008 (sobre CA-HU-014-05 y CA-HU-014-06) |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir la pantalla **Inventario** con NVDA activo. | NVDA lee la página. |
| 2 | Verificación | Llevar el foco al campo de búsqueda y a cada filtro. | NVDA anuncia un nombre que identifica cada control (búsqueda, tipo, marca, disponibilidad). |
| 3 | Paso | Escribir `faro` en el campo de búsqueda. | El texto aparece en el campo. |
| 4 | Paso | Dejar de escribir y esperar a que termine la carga. | El listado se actualiza. |
| 5 | Verificación | Escuchar lo que anuncia NVDA. | Se anuncian la carga y el resultado de la búsqueda. |
| 6 | Paso | Borrar el texto del campo de búsqueda. | El campo queda vacío. |
| 7 | Paso | Escribir `zafiro` en el campo de búsqueda. | El texto aparece en el campo. |
| 8 | Paso | Dejar de escribir y esperar a que termine la carga. | El listado se actualiza. |
| 9 | Verificación | Escuchar lo que anuncia NVDA. | Se anuncia el aviso de que no hay coincidencias. |
| 10 | Paso | Provocar el fallo **F1 · servicio caído**. | El servicio queda detenido. |
| 11 | Paso | Borrar el texto del campo de búsqueda. | El campo queda vacío. |
| 12 | Paso | Escribir `monitor` en el campo de búsqueda. | El texto aparece en el campo. |
| 13 | Paso | Dejar de escribir y esperar a que termine la carga. | Aparece el mensaje de error. |
| 14 | Verificación | Escuchar lo que anuncia NVDA. | Se anuncia el mensaje de error. |
| 15 | Paso | Restablecer el servicio de consulta. | El servicio queda activo. |

**Estado final esperado:** Servicio activo; inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
