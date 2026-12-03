# SCR-INV-HIS-002 · Consultar solo el historial del equipo elegido

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-HIS-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-HIS-002 |
| Descripción | Procedimiento manual para comprobar la pertenencia exclusiva de las asignaciones al equipo seleccionado. |
| Caso asociado | INV-HIS-002 · CA-HU-023-02 · RNF-003 |
| Antes de empezar | Confirmar PC-HIS-01, servicio disponible y fuente de referencia autorizada según PA-06. Usar D-002. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Consultar la referencia autorizada de D-002. | EQ-HIS-01 se relaciona con ASG-HIS-01/02 y EQ-HIS-02 con ASG-HIS-03. |
| 2 | Paso | Abrir Inventario sin sesión. | Se presenta el inventario público. |
| 3 | Paso | Seleccionar EQ-HIS-01. | El equipo elegido queda identificable. |
| 4 | Paso | Abrir su historial. | Se presenta el historial asociado al equipo elegido. |
| 5 | Verificación | Buscar los registros equivalentes a ASG-HIS-01 y ASG-HIS-02. | Ambos registros de EQ-HIS-01 se distinguen. |
| 6 | Verificación | Revisar si aparece el registro equivalente a ASG-HIS-03. | No aparece la asignación perteneciente a EQ-HIS-02. |
| 7 | Verificación | Contrastar cada registro visible con la referencia autorizada. | Todos los registros visibles pertenecen a EQ-HIS-01. |

**Estado final esperado:** Los registros y la disponibilidad de EQ-HIS-01 y EQ-HIS-02 permanecen sin cambios.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
