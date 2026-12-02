# Índice de casos y scripts · HU-016

[Volver al flujo](../../00_Flujo_metodologico.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md)

El **caso** define *qué* se comprueba; el **script** define *cómo*. Cada caso tiene un solo script con el mismo consecutivo. El orden de esta tabla es el orden de diseño; el orden de ejecución está en [3.1](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md).

| Orden | Caso | Nombre | Escenario | Prioridad | Script |
|--:|---|---|---|---|---|
| 1 | [INV-EDI-001](INV-EDI-001.md) | Editar el nombre de un dispositivo con sesión de soporte | ESC-INV-EDI-001 | Alta | [SCR-INV-EDI-001](../2.5_Scripts_de_prueba/SCR-INV-EDI-001.md) |
| 2 | [INV-EDI-002](INV-EDI-002.md) | Cambiar el tipo y quitar la marca con sesión de administrador | ESC-INV-EDI-002 | Alta | [SCR-INV-EDI-002](../2.5_Scripts_de_prueba/SCR-INV-EDI-002.md) |
| 3 | [INV-EDI-003](INV-EDI-003.md) | Abrir Editar con el mismo formulario de registro y los datos cargados | ESC-INV-EDI-003 | Media | [SCR-INV-EDI-003](../2.5_Scripts_de_prueba/SCR-INV-EDI-003.md) |
| 4 | [INV-EDI-004](INV-EDI-004.md) | Cambiar la serie por una no registrada | ESC-INV-EDI-004 | Alta | [SCR-INV-EDI-004](../2.5_Scripts_de_prueba/SCR-INV-EDI-004.md) |
| 5 | [INV-EDI-005](INV-EDI-005.md) | Guardar un cambio conservando la serie propia del dispositivo | ESC-INV-EDI-005 | Media | [SCR-INV-EDI-005](../2.5_Scripts_de_prueba/SCR-INV-EDI-005.md) |
| 6 | [INV-EDI-006](INV-EDI-006.md) | Rechazar la serie que ya usa otro dispositivo | ESC-INV-EDI-006 | Alta | [SCR-INV-EDI-006](../2.5_Scripts_de_prueba/SCR-INV-EDI-006.md) |
| 7 | [INV-EDI-007](INV-EDI-007.md) | Rechazar una actualización sin datos que modificar | ESC-INV-EDI-007 | Alta | [SCR-INV-EDI-007](../2.5_Scripts_de_prueba/SCR-INV-EDI-007.md) |
| 8 | [INV-EDI-008](INV-EDI-008.md) | Rechazar el guardado con nombre o serie vacíos | ESC-INV-EDI-008 | Alta | [SCR-INV-EDI-008](../2.5_Scripts_de_prueba/SCR-INV-EDI-008.md) |
| 9 | [INV-EDI-009](INV-EDI-009.md) | Rechazar un tipo no admitido | ESC-INV-EDI-009 | Alta | [SCR-INV-EDI-009](../2.5_Scripts_de_prueba/SCR-INV-EDI-009.md) |
| 10 | [INV-EDI-010](INV-EDI-010.md) | Advertir al salir de la edición con cambios sin guardar | ESC-INV-EDI-010 | Alta | [SCR-INV-EDI-010](../2.5_Scripts_de_prueba/SCR-INV-EDI-010.md) |
| 11 | [INV-EDI-011](INV-EDI-011.md) | Informar el error al actualizar un dispositivo inexistente | ESC-INV-EDI-011 | Alta | [SCR-INV-EDI-011](../2.5_Scripts_de_prueba/SCR-INV-EDI-011.md) |
| 12 | [INV-EDI-012](INV-EDI-012.md) | Rechazar la edición con sesión de rol usuario | ESC-INV-EDI-012 | Alta | [SCR-INV-EDI-012](../2.5_Scripts_de_prueba/SCR-INV-EDI-012.md) |
| 13 | [INV-EDI-013](INV-EDI-013.md) | Rechazar la edición sin sesión o con sesión inválida | ESC-INV-EDI-013 | Alta | [SCR-INV-EDI-013](../2.5_Scripts_de_prueba/SCR-INV-EDI-013.md) |
| 14 | [INV-EDI-014](INV-EDI-014.md) | Conservar cambios aceptados y rechazados tras reiniciar el servicio | ESC-INV-EDI-014 | Alta | [SCR-INV-EDI-014](../2.5_Scripts_de_prueba/SCR-INV-EDI-014.md) |
| 15 | [INV-EDI-015](INV-EDI-015.md) | Completar la edición solo con teclado | ESC-INV-EDI-015 | Media | [SCR-INV-EDI-015](../2.5_Scripts_de_prueba/SCR-INV-EDI-015.md) |
| 16 | [INV-EDI-016](INV-EDI-016.md) | Usar la edición con lector de pantalla | ESC-INV-EDI-016 | Media | [SCR-INV-EDI-016](../2.5_Scripts_de_prueba/SCR-INV-EDI-016.md) |
| 17 | [INV-EDI-017](INV-EDI-017.md) | Editar un dispositivo desde un teléfono móvil | ESC-INV-EDI-017 | Media | [SCR-INV-EDI-017](../2.5_Scripts_de_prueba/SCR-INV-EDI-017.md) |
| 18 | [INV-EDI-018](INV-EDI-018.md) | Identificar la atención en las respuestas de edición | ESC-INV-EDI-018 | Baja | [SCR-INV-EDI-018](../2.5_Scripts_de_prueba/SCR-INV-EDI-018.md) |

Total: **18 casos** y **18 scripts**.
