# SCR-INV-EDI-001 · Editar el nombre de un dispositivo con sesión de soporte

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-001 |
| Descripción | Pasos y puntos de verificación para comprobar que un integrante de soporte puede modificar el nombre de un dispositivo existente y que la consulta posterior del equipo muestra el dato nuevo sin alterar los demás. |
| Caso asociado | INV-EDI-001 · CA-HU-016-01 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Abrir Inventario y anotar el total de dispositivos que se muestran. | Se muestra el inventario con la tarjeta de DEV-01. |
| 2 | Paso | Seleccionar Editar en la tarjeta de DEV-01. | Se abre el formulario con los datos de DEV-01. |
| 3 | Paso | Borrar el contenido del campo Nombre y escribir el valor de D-001. | El campo Nombre muestra «Portátil Lenovo ThinkPad E14 Gen 2». |
| 4 | Paso | Seleccionar Guardar. | El formulario no muestra errores y la aplicación informa que se guardaron los cambios. |
| 5 | Paso | Recargar la página de Inventario. | Se muestra el inventario actualizado. |
| 6 | Verificación | Revisar la tarjeta de DEV-01. | Nombre «Portátil Lenovo ThinkPad E14 Gen 2», serie `LNV-E14-0001`, tipo portátil, marca Lenovo. |
| 7 | Verificación | Contar los dispositivos del inventario. | El total es igual al anotado en el paso 1. |

**Estado final esperado:** DEV-01 queda con el nombre nuevo; el resto del inventario no cambia.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
