# SCR-INV-EDI-017 · Editar un dispositivo desde un teléfono móvil

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-017.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-017 |
| Descripción | Pasos y puntos de verificación para comprobar que el formulario de edición, sus errores y sus acciones se pueden leer y usar en un teléfono móvil. |
| Caso asociado | INV-EDI-017 · RNF-005 / CC-010 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | En la pantalla móvil, abrir Inventario y seleccionar Editar en DEV-07. | Se abre el formulario. |
| 2 | Verificación | Revisar el formulario. | Los cuatro campos y los botones se ven completos, sin texto cortado ni desplazamiento horizontal. |
| 3 | Paso | Escribir D-017A en Número de serie y seleccionar Guardar. | El formulario sigue abierto. |
| 4 | Verificación | Revisar el error. | El error se ve completo junto al campo de serie. |
| 5 | Paso | Restablecer la serie `ACR-AS5-0007`, escribir D-017B en Marca y seleccionar Guardar. | Se informa el guardado. |
| 6 | Verificación | Revisar DEV-07 en Inventario. | Marca «Acer Inc.» y serie `ACR-AS5-0007`. |

**Estado final esperado:** DEV-07 con marca «Acer Inc.».

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
