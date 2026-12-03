# SCR-INV-EDI-004 · Cambiar la serie por una no registrada

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-004 |
| Descripción | Pasos y puntos de verificación para comprobar que se puede cambiar el número de serie por uno que no está registrado y la consulta posterior muestra la serie nueva. |
| Caso asociado | INV-EDI-004 · CA-HU-016-01 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Seleccionar Editar en la tarjeta de DEV-02. | Se abre el formulario con la serie `EPS-X41-0002`. |
| 2 | Paso | Reemplazar el Número de serie por el valor de D-004. | El campo muestra `EPS-X41-0099`. |
| 3 | Paso | Seleccionar Guardar. | La aplicación informa que se guardaron los cambios, sin errores. |
| 4 | Paso | Recargar Inventario y buscar `EPS-X41-0099`. | Aparece solo DEV-02. |
| 5 | Paso | Buscar `EPS-X41-0002`. | La búsqueda termina. |
| 6 | Verificación | Revisar el resultado de la búsqueda del paso 5. | No aparece ningún dispositivo con la serie anterior. |
| 7 | Verificación | Contar los dispositivos. | El total es igual al del punto de control. |

**Estado final esperado:** DEV-02 queda con la serie `EPS-X41-0099`.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
