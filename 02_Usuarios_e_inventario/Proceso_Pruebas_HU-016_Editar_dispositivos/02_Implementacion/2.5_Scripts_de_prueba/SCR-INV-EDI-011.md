# SCR-INV-EDI-011 · Informar el error al actualizar un dispositivo inexistente

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-EDI-011.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-EDI-011 |
| Descripción | Pasos y puntos de verificación para comprobar que una solicitud para actualizar un dispositivo que no existe se rechaza con un error y no crea ni modifica ningún dispositivo. |
| Caso asociado | INV-EDI-011 · CA-HU-016-07 |
| Antes de empezar | Confirmar las precondiciones y los datos del caso. Iniciar sesión en Postman con la cuenta de soporte. |

Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|--:|---|---|---|
| 1 | Paso | Anotar el total de dispositivos y el mayor identificador del inventario. | Se obtienen ambos valores. |
| 2 | Paso | En Postman, enviar la actualización de D-011 al identificador inexistente. | El servicio responde. |
| 3 | Verificación | Revisar la respuesta. | El servicio informa que el dispositivo no existe. |
| 4 | Paso | Recargar Inventario y buscar `FAN-000-9999`. | La búsqueda termina. |
| 5 | Verificación | Revisar el resultado. | No hay dispositivos con esa serie. |
| 6 | Verificación | Contar los dispositivos. | El total es igual al del paso 1. |

**Estado final esperado:** Inventario sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
