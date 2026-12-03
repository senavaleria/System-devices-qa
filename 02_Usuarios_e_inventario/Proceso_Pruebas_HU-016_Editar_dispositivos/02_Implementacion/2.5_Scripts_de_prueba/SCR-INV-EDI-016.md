# SCR-INV-EDI-016 · Usar la edición con lector de pantalla

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-016.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-016 |
| Descripción | Pasos y puntos de verificación para comprobar que el lector de pantalla identifica los campos por su etiqueta y anuncia el error, la advertencia de cambios sin guardar y la confirmación del guardado. |
| Caso asociado | INV-EDI-016 · RNF-004 / CC-008 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Abrir Editar de DEV-08. | Se abre el formulario. |
| 2 | Verificación | Enfocar cada campo con Tab y escuchar el lector. | Anuncia «Nombre», «Número de serie», «Tipo» y «Marca». |
| 3 | Paso | Borrar el Número de serie (D-016A) y activar Guardar. | El formulario sigue abierto. |
| 4 | Verificación | Escuchar el lector. | Anuncia el error del campo Número de serie. |
| 5 | Paso | Intentar ir a Inventario desde el menú. | Aparece la advertencia. |
| 6 | Verificación | Escuchar el lector. | Anuncia la advertencia de cambios sin guardar y sus opciones. |
| 7 | Paso | Elegir permanecer, escribir `APL-IPD-0008` en serie, D-016B en Marca y activar Guardar. | Se procesa el guardado. |
| 8 | Verificación | Escuchar el lector. | Anuncia que los cambios se guardaron. |

**Estado final esperado:** DEV-08 con marca «Apple Inc.».

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
