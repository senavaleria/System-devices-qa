# Auditoría técnica del banco · HU-023 · issue #24

[Portada](README.md) · [Flujo metodológico](00_Flujo_metodologico.md) · [Revisión formal por pares](02_Implementacion/2.7_Revision_por_pares.md)

**Tipo:** revisión técnica interna del diseño

**Fecha de ajuste:** 03/12/2026

**Versión propuesta del banco:** 1.1 · Borrador

**Estado de ejecución:** No ejecutado

> Esta auditoría documenta los ajustes solicitados en la issue #24. No reemplaza la revisión formal del Grupo 3 y no registra nombre, fecha, observaciones ni aprobación de un revisor par.

## Observaciones y tratamiento

| ID | Prioridad | Artefacto afectado | Problema identificado | Corrección propuesta | Decisión | Ajuste realmente aplicado | Beneficio |
|---|---|---|---|---|---|---|---|
| OBS-01 | Alta | INV-HIS-001 · SCR-INV-HIS-001 | El recorrido terminaba con USR-01 autenticada y podía condicionar otros casos que requieren VIS-01. | Cerrar la sesión y comprobar la recuperación del visitante. | Aplicar | Se agregaron precondición inicial, cierre de sesión, verificación de VIS-01 y postcondición limpia. | Mejora independencia y repetibilidad. |
| OBS-02 | Alta | INV-HIS-004 · SCR-INV-HIS-004 · 2.6 | La recuperación no cubría de forma expresa el fallo o la interrupción del recorrido. | Exigir restauración en todo desenlace y suspender pruebas si no se recupera el ambiente. | Aplicar sin definir el mecanismo pendiente | Se documentaron recuperación obligatoria, responsable, verificación, bloqueo y suspensión; PA-08 sigue pendiente. | Evita continuar en un ambiente inseguro o contaminado. |
| OBS-03 | Alta | INV-HIS-005 · SCR-INV-HIS-005 · 2.3 | La integridad requería hacer explícita la comparación de pertenencia, duplicados y concurrencia. | Comparar conjunto, todos los valores y disponibilidad dentro de una ventana controlada. | Aplicar | SNAP-HIS-01 detalla ambos registros; se verifican registros nuevos, eliminados, duplicados o modificados y se bloquea si hay cambios concurrentes. | Permite atribuir correctamente cualquier diferencia y comprobar CA-HU-023-05/RNF-003. |
| OBS-04 | Media | INV-HIS-006 · SCR-INV-HIS-006 | El recorrido no detallaba el acceso desde Inventario ni la utilización efectiva de controles. | Identificar EQ-HIS-01 y comprobar datos y controles en ambas pantallas. | Aplicar sin inventar nombres de controles | Se detallaron Inventario, equipo ficticio, registros, lectura completa y accionamiento de controles disponibles en 1366 × 768 y 390 × 844. | Hace reproducible la verificación de RNF-005. |
| OBS-05 | Media | INV-HIS-007 · SCR-INV-HIS-007 · 2.3 | Los instantes necesitaban asociarse de forma expresa con su campo y aclarar el formato numérico. | Identificar inicio/fin, conservar conversiones y definir verificación lingüística. | Aplicar manteniendo PA-07 | T-HIS-01 se vinculó al inicio de ASG-HIS-01 y T-HIS-02 al fin de ASG-HIS-02; se conservan conversiones, cambio de día y tratamiento bloqueado si no hay evidencia lingüística. | Evita aprobar el idioma por inferencia y refuerza RNF-007. |
| OBS-06 | Media | 03_Ejecucion · índice · orden de casos | La fase de ejecución no tenía orden, datos ni criterios de entrada detallados. | Preparar una corrida futura y dejar el fallo controlado al final. | Aplicar sin ejecutar | Se definió el orden 001, 002, 003, 005, 006, 007, 004, duración de 1,75 h, preparación de datos, criterios y enlaces; todos siguen No ejecutados. | Reduce interferencias y facilita una ejecución futura. |
| OBS-07 | Media | 04_Evaluacion | Las plantillas no estaban adaptadas a HU-023. | Preparar gestión de incidencias, informe y mejora desde datos de diseño. | Aplicar sin inventar resultados | Se personalizó INC-INV-HIS, severidades hipotéticas, cobertura planificada e indicadores; cantidades reales, defectos y conclusiones permanecen pendientes. | Separa cobertura de diseño de resultados reales. |

## Recorrido de escritorio · INV-HIS-004

| Eslabón | Referencia comprobada | Resultado del recorrido de diseño |
|---|---|---|
| Criterio | [CA-HU-023-04](01_Preparacion/1.2_Criterios_de_aceptacion.md) | Exige informar el fallo sin inventar préstamos ni afirmar historial vacío. |
| Escenario | [ESC-INV-HIS-004](01_Preparacion/1.4_Escenarios_de_prueba.md) | Mantiene separado el estado de error del estado vacío. |
| Matriz | [Fila INV-HIS-004](02_Implementacion/2.2_Matriz_de_trazabilidad.md) | Traza HU-023/RF-023, CA-04, escenario 004, D-004 y SCR-004; resultado e incidencia están vacíos. |
| Caso | [INV-HIS-004](02_Implementacion/2.4_Casos_de_prueba/INV-HIS-004.md) | Define datos propios y ajenos, procedimiento reversible, bloqueo previo y recuperación obligatoria. |
| Datos | [D-004 y F-HIS-01](02_Implementacion/2.3_Datos_de_prueba.md) | El fallo es controlado, pero su mecanismo no se inventa y continúa pendiente de PA-08. |
| Script | [SCR-INV-HIS-004](02_Implementacion/2.5_Scripts_de_prueba/SCR-INV-HIS-004.md) | Permite comprobar error, ausencia de vacío, ausencia de datos inventados o ajenos y restauración. |
| Resultado esperado | Caso y script | Se informa el error; no aparece historial vacío, ASG-HIS-03 ni información inventada. El ambiente debe quedar restaurado. |

**Conclusión del recorrido:** la cadena de diseño es coherente y ejecutable por otra persona cuando exista un mecanismo autorizado y reversible. Mientras PA-08 siga pendiente o no pueda asegurarse la restauración, INV-HIS-004 debe permanecer **No ejecutado** o registrarse **Bloqueado** solo dentro de una corrida real.

## Pendientes de validación

- Revisión formal del Grupo 3 y cierre de sus observaciones.
- Respuestas del PO a PA-01 a PA-08, en especial PA-06, PA-07 y PA-08.
- Versión del producto, ambiente, fuente de referencia y mecanismo seguro de fallo/restauración.
- Ejecución real, evidencias, incidencias, porcentajes e informe final.
