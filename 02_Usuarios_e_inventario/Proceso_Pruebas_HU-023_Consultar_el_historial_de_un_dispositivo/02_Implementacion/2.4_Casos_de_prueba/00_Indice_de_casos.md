# Índice de casos y scripts · HU-023

[Volver al flujo](../../00_Flujo_metodologico.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Plantilla de caso](_Plantilla_Caso.md) · [Plantilla de script](../2.5_Scripts_de_prueba/_Plantilla_Script.md)

El **caso** define *qué* se comprueba; el **script** define *cómo*. Cada caso tiene un solo script con el mismo consecutivo.

> La plantilla se conserva para mantenimiento. Los siete casos siguientes corresponden a los siete escenarios definitivos.

| Orden | Caso | Nombre | Escenario | Prioridad | Script |
|---:|---|---|---|---|---|
| 1 | [INV-HIS-001](INV-HIS-001.md) | Consultar el historial público con y sin sesión | ESC-INV-HIS-001 | Alta | [SCR-INV-HIS-001](../2.5_Scripts_de_prueba/SCR-INV-HIS-001.md) |
| 2 | [INV-HIS-002](INV-HIS-002.md) | Consultar solo el historial del equipo elegido | ESC-INV-HIS-002 | Alta | [SCR-INV-HIS-002](../2.5_Scripts_de_prueba/SCR-INV-HIS-002.md) |
| 3 | [INV-HIS-003](INV-HIS-003.md) | Consultar un equipo sin préstamos | ESC-INV-HIS-003 | Alta | [SCR-INV-HIS-003](../2.5_Scripts_de_prueba/SCR-INV-HIS-003.md) |
| 4 | [INV-HIS-005](INV-HIS-005.md) | Conservar préstamos, historial y disponibilidad | ESC-INV-HIS-005 | Alta | [SCR-INV-HIS-005](../2.5_Scripts_de_prueba/SCR-INV-HIS-005.md) |
| 5 | [INV-HIS-006](INV-HIS-006.md) | Consultar el historial en computador y móvil | ESC-INV-HIS-006 | Media | [SCR-INV-HIS-006](../2.5_Scripts_de_prueba/SCR-INV-HIS-006.md) |
| 6 | [INV-HIS-007](INV-HIS-007.md) | Presentar fechas en español y hora local | ESC-INV-HIS-007 | Media | [SCR-INV-HIS-007](../2.5_Scripts_de_prueba/SCR-INV-HIS-007.md) |
| 7 | [INV-HIS-004](INV-HIS-004.md) | Informar un fallo de consulta | ESC-INV-HIS-004 | Alta | [SCR-INV-HIS-004](../2.5_Scripts_de_prueba/SCR-INV-HIS-004.md) |

Total: **7 casos** y **7 scripts**. Estado de ejecución: **No ejecutado**.

**Criterio del orden:** primero se realizan los recorridos con el servicio disponible y se recupera el estado de visitante cuando corresponde. INV-HIS-004 queda al final porque modifica temporalmente el ambiente y solo puede ejecutarse con un procedimiento autorizado de fallo y restauración.
