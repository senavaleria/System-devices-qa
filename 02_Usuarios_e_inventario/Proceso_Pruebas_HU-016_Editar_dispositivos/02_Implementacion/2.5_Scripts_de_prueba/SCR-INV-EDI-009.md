# SCR-INV-EDI-009 · Rechazar un tipo no admitido

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-009.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-009 |
| Descripción | Pasos y puntos de verificación para comprobar que el sistema no acepta un tipo diferente de portátil, tableta, proyector, cámara, enrutador o monitor y no reemplaza el tipo guardado. |
| Caso asociado | INV-EDI-009 · CA-HU-016-05 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso. Iniciar sesión en Postman con la cuenta de soporte. |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Seleccionar Editar en la tarjeta de DEV-06. | Se abre el formulario. |
| 2 | Paso | Desplegar el campo Tipo. | Se muestra la lista de opciones. |
| 3 | Verificación | Revisar las opciones (D-009A). | Solo portátil, tableta, proyector, cámara, enrutador y monitor. |
| 4 | Paso | En Postman, enviar la actualización de DEV-06 con Tipo «impresora» (D-009B). | El servicio responde. |
| 5 | Verificación | Revisar la respuesta. | El servicio rechaza la solicitud e identifica el tipo como inválido. |
| 6 | Paso | Recargar Inventario en la aplicación. | Se muestra el inventario. |
| 7 | Verificación | Revisar DEV-06. | Tipo enrutador. |

**Estado final esperado:** DEV-06 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
