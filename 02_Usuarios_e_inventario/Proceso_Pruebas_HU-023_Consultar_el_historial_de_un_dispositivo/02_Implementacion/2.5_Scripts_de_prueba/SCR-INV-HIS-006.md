# SCR-INV-HIS-006 · Consultar el historial en computador y móvil

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-HIS-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-HIS-006 |
| Descripción | Procedimiento manual comparativo para comprobar datos y controles en computador y móvil. |
| Caso asociado | INV-HIS-006 · RNF-005 |
| Antes de empezar | Confirmar PC-HIS-01, servicio disponible y recursos de pantalla. Usar D-006A/B; las dimensiones son configuraciones de prueba, no requisitos de corte. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Configurar la vista de computador en 1366 × 768. | La ventana queda en la configuración D-006A. |
| 2 | Paso | Abrir el historial de EQ-HIS-01. | Se presenta el historial con dos registros distinguibles. |
| 3 | Verificación | Revisar todos los datos presentados en computador. | Los datos se leen completos y no están cortados. |
| 4 | Verificación | Revisar todos los controles disponibles en computador. | Los controles están visibles y pueden utilizarse. |
| 5 | Paso | Cerrar el historial. | Se vuelve a la pantalla de origen. |
| 6 | Paso | Configurar la vista móvil en 390 × 844. | La pantalla queda en la configuración D-006B. |
| 7 | Paso | Abrir el historial de EQ-HIS-01. | Se presenta el mismo historial en la vista móvil. |
| 8 | Verificación | Revisar todos los datos presentados en móvil. | Los datos se leen completos y no están cortados. |
| 9 | Verificación | Revisar todos los controles disponibles en móvil. | Los controles están visibles y pueden utilizarse. |
| 10 | Verificación | Comparar el contenido mostrado en ambas vistas. | Computador y móvil permiten consultar los mismos registros y acciones disponibles. |

**Estado final esperado:** EQ-HIS-01 y sus asignaciones permanecen sin cambios; quedan documentadas ambas configuraciones.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
