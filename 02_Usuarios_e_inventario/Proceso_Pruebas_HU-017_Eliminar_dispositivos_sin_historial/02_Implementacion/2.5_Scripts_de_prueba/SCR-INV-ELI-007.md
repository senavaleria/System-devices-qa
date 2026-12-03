# SCR-INV-ELI-007 · Rechazar la eliminación con rol usuario o sin sesión

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-ELI-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-ELI-007 |
| Descripción | Pasos y puntos de verificación para comprobar que sin una sesión vigente de administrador (rol usuario, sin sesión o sesión alterada) no se puede eliminar un dispositivo. |
| Caso asociado | INV-ELI-007 · CA-HU-017-05 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Iniciar sesión en la aplicación con la cuenta de usuario y abrir Inventario. | Se muestra DEV-15. |
| 2 | Verificación | Revisar la tarjeta de DEV-15. | No se ofrece Eliminar. |
| 3 | Paso | En Postman, enviar D-007A con la sesión de usuario. | El servicio responde. |
| 4 | Verificación | Revisar la respuesta. | El servicio rechaza la operación por falta de autorización. |
| 5 | Paso | Enviar D-007B sin credenciales. | El servicio responde. |
| 6 | Verificación | Revisar la respuesta. | El servicio rechaza la operación. |
| 7 | Paso | Enviar D-007C con la credencial alterada. | El servicio responde. |
| 8 | Verificación | Revisar la respuesta. | El servicio rechaza la operación. |
| 9 | Paso | Recargar Inventario. | Se muestra el inventario. |
| 10 | Verificación | Buscar `LNV-M10-0015`. | DEV-15 sigue en el inventario. |

**Estado final esperado:** DEV-15 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
