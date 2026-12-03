# SCR-INV-ELI-002 · Cancelar la eliminación desde el diálogo de confirmación

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-ELI-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-ELI-002 |
| Descripción | Pasos y puntos de verificación para comprobar que cancelar en el diálogo de confirmación conserva el dispositivo sin cambios. |
| Caso asociado | INV-ELI-002 · CA-HU-017-02 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso.  |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Abrir DevTools en la pestaña Red y Inventario; anotar el total de dispositivos. | Se muestra DEV-11. |
| 2 | Paso | Seleccionar Eliminar en la tarjeta de DEV-11. | Se abre el diálogo de confirmación. |
| 3 | Paso | Seleccionar Cancelar. | El diálogo se cierra. |
| 4 | Verificación | Revisar la pantalla. | No se informa una eliminación; DEV-11 sigue visible. |
| 5 | Verificación | Revisar la pestaña Red. | No se envió una solicitud de eliminación. |
| 6 | Paso | Recargar Inventario. | Se muestra el inventario. |
| 7 | Verificación | Revisar DEV-11 y el total. | DEV-11 con serie `CNN-M50-0011`; total igual al del paso 1. |

**Estado final esperado:** DEV-11 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
