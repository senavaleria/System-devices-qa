# SCR-INV-HIS-007 · Presentar fechas en español y hora local

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-HIS-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-HIS-007 |
| Descripción | Procedimiento manual para comprobar idioma español, conversión a hora local y conservación del instante. |
| Caso asociado | INV-HIS-007 · RNF-007 |
| Antes de empezar | Confirmar PC-HIS-01, servicio disponible, idioma es y zona America/Bogota como interpretación provisional de PA-07. Identificar T-HIS-01 como inicio de ASG-HIS-01 y T-HIS-02 como fin de ASG-HIS-02. Usar D-007A/B. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Registrar el idioma y la zona configurados para el recorrido. | Idioma español y zona America/Bogota quedan identificados. |
| 2 | Paso | Abrir el historial de EQ-HIS-01. | Se presentan ASG-HIS-01 y ASG-HIS-02 con sus fechas. |
| 3 | Verificación | Revisar el idioma de las fechas y de su contexto. | Si hay nombres o abreviaturas textuales, están en español. Si la fecha es exclusivamente numérica, sus etiquetas o contexto asociado están en español. Si no existe evidencia lingüística observable, registrar esta comprobación como Bloqueada sin inferir cumplimiento; no se exige un formato literal. |
| 4 | Verificación | Contrastar T-HIS-01, fecha de inicio de ASG-HIS-01, con su representación local. | `2026-11-30T14:00:00Z` corresponde a `2026-11-30 09:00` en America/Bogota. |
| 5 | Verificación | Reconstruir T-HIS-01 desde la hora local y la zona. | El resultado corresponde al mismo instante `2026-11-30T14:00:00Z`. |
| 6 | Verificación | Contrastar T-HIS-02, fecha de fin de ASG-HIS-02, con su representación local. | `2026-11-29T02:30:00Z` corresponde a `2026-11-28 21:30` en America/Bogota y cambia del día 29 UTC al día 28 local. |
| 7 | Verificación | Reconstruir T-HIS-02 desde la hora local y la zona. | El resultado corresponde al mismo instante `2026-11-29T02:30:00Z`. |

**Estado final esperado:** Fechas contrastadas en español cuando exista evidencia lingüística observable y en hora local sin cambios en los instantes ni en los registros. Un formato exclusivamente numérico no se usa por sí solo para afirmar el idioma; PA-07 y America/Bogota siguen pendientes de confirmación.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
