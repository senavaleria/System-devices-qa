# SCR-INV-EDI-012 · Rechazar la edición con sesión de rol usuario

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-012.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-012 |
| Descripción | Pasos y puntos de verificación para comprobar que una persona con rol usuario no puede editar dispositivos y que el servicio rechaza la operación y conserva el registro. |
| Caso asociado | INV-EDI-012 · CA-HU-016-08 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso. Iniciar sesión en Postman con la cuenta de rol usuario. |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Abrir Inventario con la sesión de usuario. | Se muestra el inventario. |
| 2 | Verificación | Revisar la tarjeta de DEV-07. | No se ofrece la acción Editar. |
| 3 | Paso | En Postman, enviar la actualización D-012. | El servicio responde. |
| 4 | Verificación | Revisar la respuesta. | El servicio rechaza la operación por falta de autorización. |
| 5 | Paso | Recargar Inventario. | Se muestra el inventario. |
| 6 | Verificación | Revisar DEV-07. | Nombre «Portátil Acer Aspire 5». |

**Estado final esperado:** DEV-07 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
