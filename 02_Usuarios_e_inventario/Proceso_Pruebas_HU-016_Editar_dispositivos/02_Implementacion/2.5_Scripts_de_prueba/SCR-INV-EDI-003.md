# SCR-INV-EDI-003 · Abrir Editar con el mismo formulario de registro y los datos cargados

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-003.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-003 |
| Descripción | Pasos y puntos de verificación para comprobar que Editar usa el mismo formulario de registro (mismos campos y opciones de tipo) y presenta los datos registrados del dispositivo. |
| Caso asociado | INV-EDI-003 · CA-HU-016-02 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Abrir el formulario de registro de dispositivo desde Inventario. | Se muestra el formulario de registro vacío. |
| 2 | Verificación | Anotar los campos, sus etiquetas y las opciones del campo Tipo. | Campos Nombre, Número de serie, Tipo y Marca; Tipo ofrece portátil, tableta, proyector, cámara, enrutador y monitor. |
| 3 | Paso | Salir del formulario de registro sin guardar. | Se vuelve al inventario sin crear un equipo. |
| 4 | Paso | Seleccionar Editar en la tarjeta de DEV-04. | Se abre el formulario de edición. |
| 5 | Verificación | Comparar campos, etiquetas y opciones de Tipo con lo anotado en el paso 2. | Son los mismos campos, etiquetas y opciones. |
| 6 | Verificación | Revisar el contenido de cada campo. | Nombre «Cámara Sony ZV-E10», serie `SNY-ZVE-0004`, tipo cámara, marca Sony. |
| 7 | Paso | Salir del formulario de edición sin modificar datos. | Se vuelve al inventario. |
| 8 | Verificación | Contar los dispositivos y revisar DEV-04. | El total no cambió y DEV-04 conserva sus datos. |

**Estado final esperado:** Inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
