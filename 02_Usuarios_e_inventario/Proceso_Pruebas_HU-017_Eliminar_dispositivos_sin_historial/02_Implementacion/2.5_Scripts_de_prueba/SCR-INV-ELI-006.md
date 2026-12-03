# SCR-INV-ELI-006 · Rechazar la eliminación con sesión de soporte

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-ELI-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-ELI-006 |
| Descripción | Pasos y puntos de verificación para comprobar que una persona de soporte no puede eliminar dispositivos y que el servicio rechaza la operación por falta de autorización. |
| Caso asociado | INV-ELI-006 · CA-HU-017-05 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso. Iniciar sesión en Postman con la cuenta de soporte. |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Abrir Inventario con la sesión de soporte. | Se muestra DEV-15. |
| 2 | Verificación | Revisar la tarjeta de DEV-15. | No se ofrece Eliminar (se registra lo observado; PA-02). |
| 3 | Paso | En Postman, enviar la eliminación de DEV-15 (D-006). | El servicio responde. |
| 4 | Verificación | Revisar la respuesta. | El servicio rechaza la operación por falta de autorización. |
| 5 | Paso | Recargar Inventario. | Se muestra el inventario. |
| 6 | Verificación | Buscar la serie `LNV-M10-0015`. | DEV-15 sigue en el inventario. |

**Estado final esperado:** DEV-15 sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
