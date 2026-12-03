# Estimación del esfuerzo de QA · HU-015 Registrar dispositivos

[Portada de HU-015](../02_Usuarios_e_inventario/Proceso_Pruebas_HU-015_Registrar_dispositivos/README.md) · [Capacidad del Sprint](Capacidad_QA.md)

| Campo | Valor |
|---|---|
| Responsable | Juan David Bastidas |
| Escenarios previstos | 19 (1 básico · 5 alternos · 8 de excepción · 5 de calidad) |
| CA con cobertura de diseño | 6 de 6 (CA-HU-015-01 a CA-HU-015-06) |
| RNF con cobertura de diseño | RNF-002, RNF-003, RNF-004 y RNF-005 |
| Unidad de estimación | Horas. No se han asignado puntos de historia. |

## Desglose de horas

La propuesta sigue el [modelo de HU-014](Estimacion_QA_HU-014.md). Las horas corresponden a esfuerzo previsto.

| Actividad | Base del cálculo | Horas | ¿Se propone para este Sprint? |
|---|---|---:|:---:|
| Análisis, criterios, técnicas y escenarios (1.1–1.4) | 6 CA, 4 RNF y preguntas para el PO | 2 | Sí |
| Plan y matriz de trazabilidad (2.1–2.2) | Priorizar riesgos y vincular cada criterio con sus casos | 2 | Sí |
| Datos de prueba (2.3) | Preparar inventario inicial y variantes por rol, serie y tipo en Markdown y CSV | 1,5 | Sí |
| Casos y scripts (2.4–2.5) | 19 pares de caso y script × 0,5 h | 9,5 | Sí |
| Ambiente (2.6) | Documentar recursos, dependencias y bloqueos | 0,5 | Sí |
| Atención a la revisión por pares (2.7) | Reserva para responder al Grupo 3 y corregir el banco | 1 | Sí |
| **Subtotal de diseño** | 2 + 2 + 1,5 + 9,5 + 0,5 + 1 | **16,5** | **Sí** |
| Ejecución futura | 19 casos × 0,25 h | 4,75 | No |
| Repruebas e incidencias futuras | 1 h por R-02 (permisos) y 0,5 h por cada riesgo medio, R-03 (serie duplicada) y R-07 (persistencia) | 2 | No |
| Informe futuro | Consolidación de resultados y evidencias | 0,75 | No |
| **Total con ejecución futura** | 16,5 + 4,75 + 2 + 0,75 | **24** | |

Los riesgos provienen del [mapa del equipo](../00_Organizacion/Mapa_de_riesgos.md). La ejecución depende de la disponibilidad del ambiente.

## Distribución por tarea de diseño

| Tarea | Horas propuestas |
|---|---:|
| Análisis y escenarios (1.1–1.4) | 2 |
| Plan, matriz, datos, casos, scripts y ambiente (2.1–2.6) | 13,5 |
| Atención a la revisión del Grupo 3 (2.7) | 1 |
| **Total para HU-015** | **16,5** |

Para decidir si HU-015 entra en el Sprint, Juan David debe confirmar sus horas disponibles y la reserva para revisar al Grupo 5 (HU-019 y HU-028, según la [propuesta del equipo](../00_Organizacion/Ficha_equipo_QA.md)). Esa reserva es independiente de la hora prevista para atender la revisión de HU-015.
