# Proceso de pruebas · HU-023 Consultar el historial de un dispositivo

**Empieza aquí:** [Flujo metodológico](00_Flujo_metodologico.md) · [Nomenclatura](00_Nomenclatura.md)

| Control del banco | Valor |
|---|---|
| Proyecto | Device Systems |
| Historia | HU-023 Consultar el historial de un dispositivo · RF-023 |
| Versión del banco | 1.1 |
| Versión del producto | Pendiente de confirmar |
| Responsable de elaboración | Mariana Suárez |
| Responsable de revisión | Ismael Mira Correa (Grupo 3) · [2.7](02_Implementacion/2.7_Revision_por_pares.md) |
| Última actualización | 03/12/2026 |
| Estado del artefacto | Revisado |
| Estado de ejecución | No ejecutado |

## Organización del directorio

```text
Proceso_Pruebas_HU-023_Consultar_el_historial_de_un_dispositivo/
├── README.md
├── 00_Flujo_metodologico.md
├── 00_Nomenclatura.md
├── Auditoria_tecnica_issue_24.md
├── 01_Preparacion/
│   ├── 1.1_Analisis_de_la_HU.md
│   ├── 1.2_Criterios_de_aceptacion.md
│   ├── 1.3_Tipos_y_tecnicas_de_prueba.md
│   └── 1.4_Escenarios_de_prueba.md
├── 02_Implementacion/
│   ├── 2.1_Plan_de_pruebas.md
│   ├── 2.2_Matriz_de_trazabilidad.md
│   ├── 2.3_Datos_de_prueba.md
│   ├── 2.3_Datos_de_prueba.csv
│   ├── 2.4_Casos_de_prueba/
│   ├── 2.5_Scripts_de_prueba/
│   ├── 2.6_Ambiente_de_pruebas.md
│   └── 2.7_Revision_por_pares.md
├── 03_Ejecucion/
│   ├── 3.1_Preparacion_de_la_ejecucion.md
│   └── 3.2_Registro_de_ejecucion.md
└── 04_Evaluacion/
    ├── 4.1_Gestion_de_incidencias.md
    ├── 4.2_Informe_de_resultados.md
    └── 4.3_Plan_de_mejora_continua.md
```

## Convención de identificadores

| Artefacto | Formato | Ejemplo con la HU-023 |
|---|---|---|
| Escenario | ESC-MOD-FUN-NNN | ESC-INV-HIS-001 |
| Caso | MOD-FUN-NNN | INV-HIS-001 |
| Script | SCR-MOD-FUN-NNN | SCR-INV-HIS-001 |
| Dato | D-NNN[A-D] | D-001 |
| Incidencia | INC-MOD-FUN-NNN | INC-INV-HIS-001 |

## Estado de los artefactos

Borrador → Revisado (tras 2.7) → Aprobado (aceptado por el PO) → Obsoleto (si la historia cambia).

## Revisión 1.1

La [revisión por pares](02_Implementacion/2.7_Revision_por_pares.md) realizada por Ismael Mira Correa el 03/12/2026 concluyó **Aprobado con cinco sugerencias no bloqueantes**, registradas como mejoras futuras aplazadas. El banco queda **Revisado** y **No ejecutado**; este estado no implica aprobación del PO.

La [auditoría técnica de la issue #24](Auditoria_tecnica_issue_24.md) se conserva como documento independiente y registra los ajustes técnicos anteriores.
