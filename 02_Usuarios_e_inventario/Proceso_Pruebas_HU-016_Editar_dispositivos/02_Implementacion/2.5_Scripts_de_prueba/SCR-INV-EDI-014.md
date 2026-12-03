# SCR-INV-EDI-014 · Conservar cambios aceptados y rechazados tras reiniciar el servicio

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-014.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-014 |
| Descripción | Pasos y puntos de verificación para comprobar que los cambios aceptados permanecen y los rechazados no aparecen después de reiniciar el servicio. |
| Caso asociado | INV-EDI-014 · RNF-003 / CC-004 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Editar DEV-08 con D-014A y seleccionar Guardar. | Se informa el guardado. |
| 2 | Paso | Editar DEV-09 con D-014B y seleccionar Guardar. | Se muestra error junto al campo de serie. |
| 3 | Paso | Salir del formulario sin guardar (confirmar la salida en la advertencia) y anotar los datos visibles de DEV-08 y DEV-09. | Se registran los valores. |
| 4 | Paso | Pedir al responsable del ambiente que reinicie el servicio y esperar a que vuelva a responder. | El servicio responde de nuevo. |
| 5 | Paso | Recargar Inventario. | Se muestra el inventario. |
| 6 | Verificación | Revisar DEV-08. | Nombre «Tableta Apple iPad 9 64 GB». |
| 7 | Verificación | Revisar DEV-09. | Serie `VSN-PA5-0009`. |

**Estado final esperado:** DEV-08 con nombre nuevo; DEV-09 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
