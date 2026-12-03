# SCR-INV-ELI-010 · Confirmar la eliminación desde un teléfono móvil

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-ELI-010.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-ELI-010 |
| Descripción | Pasos y puntos de verificación para comprobar que la solicitud de confirmación y sus acciones se pueden leer y usar en un teléfono móvil. |
| Caso asociado | INV-ELI-010 · RNF-005 / CC-010 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | En la pantalla móvil, abrir Inventario. | Se muestra la tarjeta de DEV-17. |
| 2 | Paso | Tocar Eliminar en DEV-17. | Se abre el diálogo. |
| 3 | Verificación | Revisar el diálogo. | Texto y botones completos, sin cortes ni desplazamiento horizontal. |
| 4 | Paso | Tocar Confirmar. | Se informa la eliminación. |
| 5 | Verificación | Recargar y buscar `GPR-H11-0017`. | No aparece ningún dispositivo. |

**Estado final esperado:** DEV-17 eliminado.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
