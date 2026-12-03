# SCR-INV-HIS-005 · Conservar préstamos, historial y disponibilidad

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-HIS-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-HIS-005 |
| Descripción | Procedimiento manual para comparar el contenido completo de préstamos, historial y disponibilidad antes y después de consultar. |
| Caso asociado | INV-HIS-005 · CA-HU-023-05 · RNF-003 |
| Antes de empezar | Confirmar PC-HIS-01, servicio disponible y fuente de referencia autorizada según PA-06. Reservar una ventana controlada sin modificaciones concurrentes durante las lecturas y la consulta; si no puede garantizarse, registrar Bloqueado. Usar D-005 y SNAP-HIS-01. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar que durante todo el recorrido no habrá procesos o personas autorizadas modificando EQ-HIS-01, sus asignaciones o disponibilidad. | La ventana controlada está vigente; si no puede confirmarse, el caso termina Bloqueado antes de comparar. |
| 2 | Paso | Obtener de la fuente autorizada el snapshot anterior de EQ-HIS-01. | SNAP-HIS-01 queda disponible para comparación. |
| 3 | Verificación | Registrar la disponibilidad anterior de EQ-HIS-01. | El valor anterior es No disponible. |
| 4 | Verificación | Registrar el conjunto completo de asignaciones anterior. | El conjunto contiene exactamente ASG-HIS-01 y ASG-HIS-02, una vez cada uno. |
| 5 | Verificación | Registrar todos los valores anteriores de ASG-HIS-01. | Dispositivo EQ-HIS-01, condición Actual, inicio `2026-11-30T14:00:00Z` y ausencia de fin coinciden con PC-HIS-01. |
| 6 | Verificación | Registrar todos los valores anteriores de ASG-HIS-02. | Dispositivo EQ-HIS-01, condición Anterior, inicio `2026-11-28T22:00:00Z` y fin `2026-11-29T02:30:00Z` coinciden con PC-HIS-01. |
| 7 | Paso | Abrir Inventario sin sesión. | Se presenta el inventario público. |
| 8 | Paso | Abrir el historial de EQ-HIS-01. | Se presenta el historial del equipo. |
| 9 | Verificación | Contrastar los registros visibles con SNAP-HIS-01. | Los registros visibles pertenecen a EQ-HIS-01 y son coherentes con la referencia. |
| 10 | Paso | Cerrar la consulta del historial. | Se abandona la vista sin realizar una operación de modificación. |
| 11 | Paso | Obtener de la misma fuente el snapshot posterior de EQ-HIS-01 dentro de la ventana controlada. | La referencia posterior queda disponible y no hubo modificaciones concurrentes. |
| 12 | Verificación | Comparar la disponibilidad anterior y posterior. | Ambos valores son No disponible. |
| 13 | Verificación | Comparar la pertenencia del conjunto anterior y posterior. | Siguen existiendo exactamente ASG-HIS-01 y ASG-HIS-02, una vez cada uno; no hay registros nuevos, eliminados ni duplicados. |
| 14 | Verificación | Comparar campo por campo ASG-HIS-01 antes y después. | Dispositivo, condición, inicio y fin son idénticos. |
| 15 | Verificación | Comparar campo por campo ASG-HIS-02 antes y después. | Dispositivo, condición, inicio y fin son idénticos. |

**Estado final esperado:** Contenido completo de SNAP-HIS-01 idéntico antes y después en disponibilidad, pertenencia y valores; no hay registros nuevos, eliminados, duplicados o modificados y no se ejecuta devolución ni otra modificación.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
