# Estimación del esfuerzo de QA · HU-017 Eliminar dispositivos sin historial

| Campo | Valor |
|---|---|
| Responsable | Yhojan Caro |
| Escenarios previstos | 11 (1 básico · 1 alterno · 5 excepción · 4 de calidad) |
| CA cubiertos | 6 de 6 (CA-HU-017-01 a CA-HU-017-06) |
| RNF cubiertos | RNF-002, RNF-003, RNF-004, RNF-005, RNF-008 |
| Puntos de historia | ___ (se acuerdan en equipo con Planning Poker) |

## Desglose de horas

| Actividad | Base del cálculo | Horas | ¿En este Sprint? |
|---|---|:-:|:-:|
| Análisis, criterios, técnicas y escenarios (1.1–1.4) | Fijo | 2 | Sí |
| Plan y matriz de trazabilidad (2.1–2.2) | Fijo | 2 | Sí |
| Datos de prueba (2.3) | Equipos ficticios sin historial, con préstamo activo, vencido y devuelto + cuentas por rol | 1 | Sí |
| Casos y scripts (2.4–2.5) | 11 casos × 0,5 h | 5,5 | Sí |
| Ambiente (2.6) | Fijo | 0,5 | Sí |
| Atender revisión por pares (2.7) | Fijo | 1 | Sí |
| **Subtotal diseño** | | **12** | |
| Ejecución | 11 casos × 0,25 h | 2,75 | No (sin ambiente) |
| Reprueba e incidencias (reserva) | Riesgos de HU-017 (R-01 y R-02 Alta, R-07 Media) | 2 | No |
| Informe | Fijo | 0,75 | No |
| **Total con ejecución futura** | | **16,5** | |

> Para el Sprint 1 se compromete solo el **subtotal de diseño: 12 h**. Este valor se lleva a `Capacidad_QA.md`.
