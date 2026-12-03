# SCR-INV-EDI-013 · Rechazar la edición sin sesión o con sesión inválida

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-013.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-013 |
| Descripción | Pasos y puntos de verificación para comprobar que sin una sesión vigente no se puede editar un dispositivo y el registro anterior se conserva. |
| Caso asociado | INV-EDI-013 · CA-HU-016-08 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | En Postman, enviar D-013A sin credenciales. | El servicio responde. |
| 2 | Verificación | Revisar la respuesta. | El servicio rechaza la operación. |
| 3 | Paso | Enviar D-013B con la credencial alterada. | El servicio responde. |
| 4 | Verificación | Revisar la respuesta. | El servicio rechaza la operación. |
| 5 | Paso | En el navegador sin sesión, abrir la edición de DEV-07 por su dirección. | La aplicación responde. |
| 6 | Verificación | Revisar la pantalla. | Se solicita iniciar sesión; no se muestra el formulario. |
| 7 | Verificación | Abrir Inventario (consulta pública) y revisar DEV-07. | Nombre «Portátil Acer Aspire 5». |

**Estado final esperado:** DEV-07 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
