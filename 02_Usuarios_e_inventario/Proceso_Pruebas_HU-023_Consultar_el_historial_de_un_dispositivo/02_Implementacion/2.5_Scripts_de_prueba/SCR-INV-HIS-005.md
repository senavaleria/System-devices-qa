# SCR-INV-HIS-005 · Conservar préstamos, historial y disponibilidad

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-HIS-005.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-HIS-005 |
| Descripción | Procedimiento manual para comparar el contenido completo de préstamos, historial y disponibilidad antes y después de consultar. |
| Caso asociado | INV-HIS-005 · CA-HU-023-05 · RNF-003 |
| Antes de empezar | Confirmar PC-HIS-01, servicio disponible y fuente de referencia autorizada según PA-06. Usar D-005 y SNAP-HIS-01. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Obtener de la fuente autorizada el snapshot anterior de EQ-HIS-01. | SNAP-HIS-01 queda disponible para comparación. |
| 2 | Verificación | Registrar la disponibilidad anterior de EQ-HIS-01. | El valor anterior es No disponible. |
| 3 | Verificación | Registrar todos los valores anteriores de ASG-HIS-01. | Dispositivo, condición actual, inicio y ausencia de fin coinciden con PC-HIS-01. |
| 4 | Verificación | Registrar todos los valores anteriores de ASG-HIS-02. | Dispositivo, condición anterior, inicio y fin coinciden con PC-HIS-01. |
| 5 | Paso | Abrir Inventario sin sesión. | Se presenta el inventario público. |
| 6 | Paso | Abrir el historial de EQ-HIS-01. | Se presenta el historial del equipo. |
| 7 | Verificación | Contrastar los registros visibles con SNAP-HIS-01. | Los registros visibles pertenecen a EQ-HIS-01 y son coherentes con la referencia. |
| 8 | Paso | Cerrar la consulta del historial. | Se abandona la vista sin realizar una operación de modificación. |
| 9 | Paso | Obtener de la misma fuente el snapshot posterior de EQ-HIS-01. | La referencia posterior queda disponible para comparación. |
| 10 | Verificación | Comparar la disponibilidad anterior y posterior. | Ambos valores son No disponible. |
| 11 | Verificación | Comparar campo por campo ASG-HIS-01 antes y después. | Dispositivo, condición, inicio y fin son idénticos. |
| 12 | Verificación | Comparar campo por campo ASG-HIS-02 antes y después. | Dispositivo, condición, inicio y fin son idénticos. |

**Estado final esperado:** Contenido completo de SNAP-HIS-01 idéntico antes y después; no se ejecuta devolución ni modificación.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
