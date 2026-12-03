# SCR-INV-EDI-010 · Advertir al salir de la edición con cambios sin guardar

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-010.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-010 |
| Descripción | Pasos y puntos de verificación para comprobar que al intentar abandonar la edición con cambios sin guardar se presenta una advertencia y esos cambios no quedan guardados. |
| Caso asociado | INV-EDI-010 · CA-HU-016-06 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Seleccionar Editar en la tarjeta de DEV-07. | Se abre el formulario de DEV-07. |
| 2 | Paso | Reemplazar el Nombre por el valor de D-010. | El campo muestra el texto nuevo. |
| 3 | Paso | Seleccionar Inventario en el menú de navegación. | La aplicación responde al intento de salir. |
| 4 | Verificación | Revisar la pantalla. | Se muestra una advertencia de cambios sin guardar con opción de permanecer o salir. |
| 5 | Paso | Elegir permanecer en la edición. | Se cierra la advertencia. |
| 6 | Verificación | Revisar el campo Nombre. | Conserva «Portátil Acer Aspire 5 cambio sin guardar». |
| 7 | Paso | Seleccionar de nuevo Inventario y confirmar la salida. | Se abre el inventario. |
| 8 | Verificación | Revisar DEV-07. | Nombre «Portátil Acer Aspire 5»; no se informa ningún guardado. |

**Estado final esperado:** DEV-07 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
