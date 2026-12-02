# Proceso de pruebas · HU-016 Editar dispositivos

**Empieza aquí:** [Flujo metodológico](00_Flujo_metodologico.md) · [Nomenclatura](00_Nomenclatura.md)

| Control del banco | Valor |
|---|---|
| Proyecto | Device Systems · repositorio `System-devices-qa` · QA Grupo 4 |
| Historia | HU-016 Editar dispositivos · RF-016 · [Issue #4](https://github.com/senavaleria/System-devices-qa/issues/4) |
| Versión del banco | 1.0 |
| Versión del producto | Por confirmar (no hay versión instalada) |
| Responsable de elaboración | Yhojan Caro |
| Responsable de revisión | Pendiente (Grupo 3) |
| Última actualización | 02/12/2026 |
| Estado del artefacto | Borrador (pasa a Revisado al cerrar 2.7) |
| Estado de ejecución | No ejecutado |

## Organización del directorio

```text
Proceso_Pruebas_HU-016_Editar_dispositivos/
├── README.md
├── 00_Flujo_metodologico.md
├── 00_Nomenclatura.md
├── 01_Preparacion/
│   ├── 1.1_Analisis_de_la_HU.md
│   ├── 1.2_Criterios_de_aceptacion.md
│   ├── 1.3_Tipos_y_tecnicas_de_prueba.md
│   └── 1.4_Escenarios_de_prueba.md
├── 02_Implementacion/
│   ├── 2.1_Plan_de_pruebas.md
│   ├── 2.2_Matriz_de_trazabilidad.md
│   ├── 2.3_Datos_de_prueba.md  (+ .csv)
│   ├── 2.4_Casos_de_prueba/      00_Indice_de_casos.md · _Plantilla_Caso.md · INV-EDI-001.md … INV-EDI-018.md
│   ├── 2.5_Scripts_de_prueba/    _Plantilla_Script.md · SCR-INV-EDI-001.md … SCR-INV-EDI-018.md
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

| Artefacto | Formato | Ejemplo con esta historia |
|---|---|---|
| Escenario | `ESC-MOD-FUN-NNN` | `ESC-INV-EDI-001` |
| Caso | `MOD-FUN-NNN` | `INV-EDI-001` |
| Script | `SCR-MOD-FUN-NNN` | `SCR-INV-EDI-001` |
| Dato | `D-NNN[A-D]` | `D-001`, `D-008A` |
| Incidencia | `INC-MOD-FUN-NNN` | `INC-INV-EDI-001` |

## Resumen del banco

- **8 criterios de aceptación** (CA-HU-016-01 a CA-HU-016-08) y **4 condiciones de calidad** aplicables.
- **18 escenarios → 18 casos → 18 scripts** (relación uno a uno).
- **6 preguntas abiertas** al Product Owner registradas en [1.1](01_Preparacion/1.1_Analisis_de_la_HU.md).

## Estado de los artefactos

Borrador → Revisado (tras 2.7) → Aprobado (aceptado por el PO) → Obsoleto (si la historia cambia).
