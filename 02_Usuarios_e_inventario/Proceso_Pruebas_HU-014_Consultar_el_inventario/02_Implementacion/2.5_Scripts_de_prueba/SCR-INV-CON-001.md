# SCR-INV-CON-001 · Consultar el inventario sin iniciar sesión

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-CON-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador para revisión por pares

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-CON-001 |
| Descripción | Pasos y puntos de verificación para comprobar que la pantalla Inventario muestra las tarjetas de los equipos con su disponibilidad a una persona sin sesión, sin pedirle autenticarse. |
| Caso asociado | [INV-CON-001](../2.4_Casos_de_prueba/INV-CON-001.md) · CA-HU-014-01 |
| Antes de empezar | Confirmar las precondiciones del caso. Restaurar el inventario a PC-INV-01. Usar solo los datos ficticios de [2.3 Datos](../2.3_Datos_de_prueba.md). |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar que no hay sesión iniciada en la aplicación. | No aparece un nombre de usuario ni la opción de cerrar sesión. |
| 2 | Paso | Abrir la pantalla **Inventario** desde la navegación de la aplicación. | La pantalla carga. |
| 3 | Verificación | Revisar si aparece una solicitud de inicio de sesión o una redirección a ella. | No se pide autenticación; se permanece en Inventario. |
| 4 | Verificación | Contar las tarjetas mostradas. | Hay 9 tarjetas: EQ-01 a EQ-09. |
| 5 | Verificación | Revisar la disponibilidad de cada tarjeta contra la tabla de PC-INV-01. | EQ-02 y EQ-07 dicen «No disponible»; las otras 7, «Disponible». |

**Estado final esperado:** Inventario sin cambios; sin sesión.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
