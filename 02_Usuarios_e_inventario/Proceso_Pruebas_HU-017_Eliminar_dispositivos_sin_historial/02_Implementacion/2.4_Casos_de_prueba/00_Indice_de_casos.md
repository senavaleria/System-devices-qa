# Índice de casos y scripts · HU-017

[Volver al flujo](../../00_Flujo_metodologico.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md)

El **caso** define *qué* se comprueba; el **script** define *cómo*. Cada caso tiene un solo script con el mismo consecutivo. El orden de esta tabla es el orden de diseño; el orden de ejecución está en [3.1](../../03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md).

| Orden | Caso | Nombre | Escenario | Prioridad | Script |
|--:|---|---|---|---|---|
| 1 | [INV-ELI-001](INV-ELI-001.md) | Eliminar con confirmación un dispositivo sin préstamos | ESC-INV-ELI-001 | Alta | [SCR-INV-ELI-001](../2.5_Scripts_de_prueba/SCR-INV-ELI-001.md) |
| 2 | [INV-ELI-002](INV-ELI-002.md) | Cancelar la eliminación desde el diálogo de confirmación | ESC-INV-ELI-002 | Alta | [SCR-INV-ELI-002](../2.5_Scripts_de_prueba/SCR-INV-ELI-002.md) |
| 3 | [INV-ELI-003](INV-ELI-003.md) | Impedir eliminar un dispositivo con préstamo activo | ESC-INV-ELI-003 | Alta | [SCR-INV-ELI-003](../2.5_Scripts_de_prueba/SCR-INV-ELI-003.md) |
| 4 | [INV-ELI-004](INV-ELI-004.md) | Impedir eliminar un dispositivo con préstamo vencido | ESC-INV-ELI-004 | Alta | [SCR-INV-ELI-004](../2.5_Scripts_de_prueba/SCR-INV-ELI-004.md) |
| 5 | [INV-ELI-005](INV-ELI-005.md) | Impedir eliminar un dispositivo disponible con préstamos devueltos | ESC-INV-ELI-005 | Alta | [SCR-INV-ELI-005](../2.5_Scripts_de_prueba/SCR-INV-ELI-005.md) |
| 6 | [INV-ELI-006](INV-ELI-006.md) | Rechazar la eliminación con sesión de soporte | ESC-INV-ELI-006 | Alta | [SCR-INV-ELI-006](../2.5_Scripts_de_prueba/SCR-INV-ELI-006.md) |
| 7 | [INV-ELI-007](INV-ELI-007.md) | Rechazar la eliminación con rol usuario o sin sesión | ESC-INV-ELI-007 | Alta | [SCR-INV-ELI-007](../2.5_Scripts_de_prueba/SCR-INV-ELI-007.md) |
| 8 | [INV-ELI-008](INV-ELI-008.md) | Mantener el foco en el diálogo y cancelar con Escape | ESC-INV-ELI-008 | Alta | [SCR-INV-ELI-008](../2.5_Scripts_de_prueba/SCR-INV-ELI-008.md) |
| 9 | [INV-ELI-009](INV-ELI-009.md) | Conservar la eliminación y los rechazos tras reiniciar el servicio | ESC-INV-ELI-009 | Alta | [SCR-INV-ELI-009](../2.5_Scripts_de_prueba/SCR-INV-ELI-009.md) |
| 10 | [INV-ELI-010](INV-ELI-010.md) | Confirmar la eliminación desde un teléfono móvil | ESC-INV-ELI-010 | Media | [SCR-INV-ELI-010](../2.5_Scripts_de_prueba/SCR-INV-ELI-010.md) |
| 11 | [INV-ELI-011](INV-ELI-011.md) | Identificar la atención en las respuestas de eliminación | ESC-INV-ELI-011 | Baja | [SCR-INV-ELI-011](../2.5_Scripts_de_prueba/SCR-INV-ELI-011.md) |

Total: **11 casos** y **11 scripts**.
