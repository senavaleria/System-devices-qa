# SCR-INV-EDI-015 · Completar la edición solo con teclado

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-015.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-015 |
| Descripción | Pasos y puntos de verificación para comprobar que la edición se completa solo con teclado: todos los controles se alcanzan en orden lógico, el foco es visible, la advertencia de cambios sin guardar se responde con teclado y el guardado se hace sin ratón. |
| Caso asociado | INV-EDI-015 · RNF-004 / CC-007 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Con Tab, llevar el foco hasta Editar de DEV-09. | El foco es visible sobre Editar. |
| 2 | Paso | Pulsar Enter. | Se abre el formulario de edición. |
| 3 | Verificación | Recorrer el formulario con Tab. | Orden Nombre → Número de serie → Tipo → Marca → Guardar; foco visible en cada control. |
| 4 | Paso | Con el foco en Tipo, pulsar flecha abajo y luego flecha arriba. | Cambia la opción y vuelve a proyector. |
| 5 | Paso | Llevar el foco a Nombre y borrar su contenido (D-015A). | El campo queda vacío. |
| 6 | Paso | Llevar el foco a Guardar y pulsar Enter. | El formulario sigue abierto. |
| 7 | Verificación | Revisar el formulario. | Se muestra el error junto al campo Nombre. |
| 8 | Paso | Pulsar Tab hasta el menú y Enter sobre Inventario. | Aparece la advertencia de cambios sin guardar. |
| 9 | Verificación | Recorrer la advertencia con Tab. | Las opciones de la advertencia se alcanzan con Tab y el foco es visible. |
| 10 | Paso | Con el foco en la opción de permanecer, pulsar Enter. | Se vuelve al formulario con el texto escrito. |
| 11 | Paso | Escribir D-015B en Nombre. | El campo Nombre muestra «Proyector ViewSonic PA503S sala 2». |
| 12 | Paso | Llevar el foco a Guardar y pulsar Enter. | Se informa el guardado. |
| 13 | Verificación | Revisar DEV-09 en Inventario. | Nombre «Proyector ViewSonic PA503S sala 2». |

**Estado final esperado:** DEV-09 con el nombre de D-015B.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
