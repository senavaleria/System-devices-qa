# Estimación del esfuerzo de QA · HU-016 Editar dispositivos

| Campo | Valor |
|---|---|
| Responsable | Yhojan Caro |
| Escenarios previstos | 18 (1 básico · 5 alternos · 7 excepción · 5 de calidad) |
| CA cubiertos | 8 de 8 (CA-HU-016-01 a CA-HU-016-08) |
| RNF cubiertos | RNF-002, RNF-003, RNF-004, RNF-005, RNF-008 |
| Puntos de historia | ___ (se acuerdan en equipo con Planning Poker) |

## Desglose de horas

| Actividad | Base del cálculo | Horas | ¿En este Sprint? |
|---|---|:-:|:-:|
| Análisis, criterios, técnicas y escenarios (1.1–1.4) | Fijo | 2 | Sí |
| Plan y matriz de trazabilidad (2.1–2.2) | Fijo | 2 | Sí |
| Datos de prueba (2.3) | Inventario ficticio DEV-01 a DEV-09 + cuentas por rol + estado inicial | 1,5 | Sí |
| Casos y scripts (2.4–2.5) | 18 casos × 0,5 h | 9 | Sí |
| Ambiente (2.6) | Fijo | 0,5 | Sí |
| Atender revisión por pares (2.7) | Fijo | 1 | Sí |
| **Subtotal diseño** | | **16** | |
| Ejecución | 18 casos × 0,25 h | 4,5 | No (sin ambiente) |
| Reprueba e incidencias (reserva) | Riesgos de HU-016 (R-02 Alta, R-03, R-07 Media, R-08 Baja) | 2 | No |
| Informe | Fijo | 0,75 | No |
| **Total con ejecución futura** | | **23,25** | |

> Para el Sprint 1 se compromete solo el **subtotal de diseño: 16 h**. Este valor se lleva a `Capacidad_QA.md`.
