# Índice de casos y scripts · HU-014

[Volver al flujo](../../00_Flujo_metodologico.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Plantilla de caso](_Plantilla_Caso.md) · [Plantilla de script](../2.5_Scripts_de_prueba/_Plantilla_Script.md)

El **caso** define *qué* se comprueba; el **script** define *cómo*. Cada caso tiene un solo script con el mismo consecutivo.

| Orden | Caso | Nombre | Escenario | Prioridad | Script |
|---:|---|---|---|---|---|
| 1 | [INV-CON-001](INV-CON-001.md) | Consultar el inventario sin iniciar sesión | Básico | Alta | [SCR-INV-CON-001](../2.5_Scripts_de_prueba/SCR-INV-CON-001.md) |
| 2 | [INV-CON-002](INV-CON-002.md) | Buscar un equipo por parte de su nombre en minúsculas | Alterno | Alta | [SCR-INV-CON-002](../2.5_Scripts_de_prueba/SCR-INV-CON-002.md) |
| 3 | [INV-CON-003](INV-CON-003.md) | Buscar por parte de la marca con mayúsculas mixtas | Alterno | Alta | [SCR-INV-CON-003](../2.5_Scripts_de_prueba/SCR-INV-CON-003.md) |
| 4 | [INV-CON-004](INV-CON-004.md) | Buscar un equipo por parte de su número de serie en minúsculas | Alterno | Alta | [SCR-INV-CON-004](../2.5_Scripts_de_prueba/SCR-INV-CON-004.md) |
| 5 | [INV-CON-005](INV-CON-005.md) | Combinar búsqueda con filtros de tipo, marca y disponibilidad | Alterno | Alta | [SCR-INV-CON-005](../2.5_Scripts_de_prueba/SCR-INV-CON-005.md) |
| 6 | [INV-CON-006](INV-CON-006.md) | Consultar una sola vez al dejar de escribir | Alterno | Media | [SCR-INV-CON-006](../2.5_Scripts_de_prueba/SCR-INV-CON-006.md) |
| 7 | [INV-CON-007](INV-CON-007.md) | Informar que no hay coincidencias sin mostrar un error | Alterno | Alta | [SCR-INV-CON-007](../2.5_Scripts_de_prueba/SCR-INV-CON-007.md) |
| 13 | [INV-CON-008](INV-CON-008.md) | Comunicar el error de consulta y permitir reintentar | Excepción | Alta | [SCR-INV-CON-008](../2.5_Scripts_de_prueba/SCR-INV-CON-008.md) |
| 8 | [INV-CON-009](INV-CON-009.md) | Recuperar búsqueda y filtros al recargar la página | Alterno | Media | [SCR-INV-CON-009](../2.5_Scripts_de_prueba/SCR-INV-CON-009.md) |
| 9 | [INV-CON-010](INV-CON-010.md) | Recuperar búsqueda y filtros al abrir el enlace de la consulta | Alterno | Media | [SCR-INV-CON-010](../2.5_Scripts_de_prueba/SCR-INV-CON-010.md) |
| 10 | [INV-CON-011](INV-CON-011.md) | Recuperar búsqueda y filtros al volver con Atrás | Alterno | Media | [SCR-INV-CON-011](../2.5_Scripts_de_prueba/SCR-INV-CON-011.md) |
| 11 | [INV-CON-012](INV-CON-012.md) | Usar la búsqueda y los filtros solo con teclado | Calidad | Media | [SCR-INV-CON-012](../2.5_Scripts_de_prueba/SCR-INV-CON-012.md) |
| 14 | [INV-CON-013](INV-CON-013.md) | Usar la consulta con lector de pantalla | Calidad | Media | [SCR-INV-CON-013](../2.5_Scripts_de_prueba/SCR-INV-CON-013.md) |
| 12 | [INV-CON-014](INV-CON-014.md) | Consultar el inventario en computador y en móvil | Calidad | Media | [SCR-INV-CON-014](../2.5_Scripts_de_prueba/SCR-INV-CON-014.md) |
| 15 | [INV-CON-015](INV-CON-015.md) | Relacionar las respuestas de consulta con su atención en el servicio | Calidad | Media | [SCR-INV-CON-015](../2.5_Scripts_de_prueba/SCR-INV-CON-015.md) |

Total: **15 casos** y **15 scripts** · Prioridad alta: 7 · media: 8.

**Orden de ejecución:** primero los casos con el servicio disponible (orden 1 a 12); al final, los que necesitan provocar un fallo del servicio (orden 13 a 15: INV-CON-008 y 013 con F1, INV-CON-015 con F2), para no afectar a los demás.
