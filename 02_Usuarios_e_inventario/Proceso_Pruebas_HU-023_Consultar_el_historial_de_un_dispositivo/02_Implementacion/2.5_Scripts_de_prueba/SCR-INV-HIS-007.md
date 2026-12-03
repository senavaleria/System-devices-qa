# SCR-INV-HIS-007 · Presentar fechas en español y hora local

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-HIS-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-HIS-007 |
| Descripción | Procedimiento manual para comprobar idioma español, conversión a hora local y conservación del instante. |
| Caso asociado | INV-HIS-007 · RNF-007 |
| Antes de empezar | Confirmar PC-HIS-01, servicio disponible, idioma es y zona America/Bogota como interpretación provisional de PA-07. Usar D-007A/B. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Registrar el idioma y la zona configurados para el recorrido. | Idioma español y zona America/Bogota quedan identificados. |
| 2 | Paso | Abrir el historial de EQ-HIS-01. | Se presentan ASG-HIS-01 y ASG-HIS-02 con sus fechas. |
| 3 | Verificación | Revisar el idioma de las fechas presentadas. | Los elementos lingüísticos de las fechas están en español; no se exige un formato literal. |
| 4 | Verificación | Contrastar T-HIS-01 con la fecha local de ASG-HIS-01. | 2026-11-30T14:00:00Z corresponde a 2026-11-30 09:00 en America/Bogota. |
| 5 | Verificación | Reconstruir el instante de ASG-HIS-01 desde la hora local y la zona. | El resultado corresponde al mismo instante 2026-11-30T14:00:00Z. |
| 6 | Verificación | Contrastar T-HIS-02 con la fecha local de ASG-HIS-02. | 2026-11-29T02:30:00Z corresponde a 2026-11-28 21:30 en America/Bogota y cambia del día 29 UTC al día 28 local. |
| 7 | Verificación | Reconstruir el instante de ASG-HIS-02 desde la hora local y la zona. | El resultado corresponde al mismo instante 2026-11-29T02:30:00Z. |

**Estado final esperado:** Fechas verificadas en español y hora local sin cambios en los instantes ni en los registros; la interpretación sigue pendiente de confirmación por PA-07.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
