# SCR-INV-EDI-007 · Rechazar una actualización sin datos que modificar

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-007 |
| Descripción | Pasos y puntos de verificación para comprobar que una actualización que no contiene datos que modificar se rechaza e informa el problema, sin alterar el dispositivo. |
| Caso asociado | INV-EDI-007 · CA-HU-016-04 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso. Iniciar sesión en Postman con la misma cuenta de soporte. |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Seleccionar Editar en la tarjeta de DEV-05. | Se abre el formulario con los datos de DEV-05. |
| 2 | Paso | Seleccionar Guardar sin modificar ningún campo (D-007A). | El formulario sigue abierto o el botón Guardar no está disponible. |
| 3 | Verificación | Revisar el mensaje de la aplicación. | No se informa un guardado exitoso; si hay aviso, indica que no hay cambios. |
| 4 | Paso | En Postman, enviar la solicitud de actualización de DEV-05 sin campos (D-007B). | El servicio responde. |
| 5 | Verificación | Revisar la respuesta. | El servicio rechaza la solicitud e informa el problema. |
| 6 | Paso | Recargar Inventario en la aplicación. | Se muestra el inventario. |
| 7 | Verificación | Revisar DEV-05. | Nombre «Monitor Samsung S24», serie `SMS-S24-0005`, tipo monitor, marca Samsung. |

**Estado final esperado:** DEV-05 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
