# Proceso de pruebas · HU-014 Consultar el inventario

**Empieza aquí:** [Flujo metodológico](00_Flujo_metodologico.md) · [Nomenclatura](00_Nomenclatura.md)

| Control del banco | Valor |
|---|---|
| Proyecto | Device Systems · repositorio `System-devices-qa` · QA Grupo 4 |
| Historia | HU-014 Consultar el inventario · RF-014 · [Issue #2](https://github.com/senavaleria/System-devices-qa/issues/2) |
| Versión del banco | 1.1 |
| Versión del producto | Por confirmar (no hay versión instalada) |
| Responsable de elaboración | Valeria Usuga |
| Responsable de revisión | Mariana Uribe Muñoz (Grupo 3) · [2.7](02_Implementacion/2.7_Revision_por_pares.md) |
| Última actualización | 03/12/2026 |
| Estado del artefacto | Revisado |
| Estado de ejecución | No ejecutado |

## Resumen del banco

| Elemento | Cantidad |
|---|:-:|
| Criterios de aceptación | 7 (CA-HU-014-01 a 07) |
| Condiciones de calidad | 5 CC de 3 RNF (RNF-004, RNF-005, RNF-008) |
| Escenarios | 15 |
| Casos | 15 |
| Scripts | 15 |
| Preguntas al PO | 8 (PA-01 a PA-08) |

## Organización del directorio

```text
Proceso_Pruebas_HU-014_Consultar_el_inventario/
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
│   ├── 2.4_Casos_de_prueba/      00_Indice_de_casos.md · INV-CON-001 … 015
│   ├── 2.5_Scripts_de_prueba/    SCR-INV-CON-001 … 015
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

| Artefacto | Formato | Ejemplo con tu historia |
|---|---|---|
| Escenario | `ESC-MOD-FUN-NNN` | `ESC-INV-CON-001` |
| Caso | `MOD-FUN-NNN` | `INV-CON-001` |
| Script | `SCR-MOD-FUN-NNN` | `SCR-INV-CON-001` |
| Dato | `D-NNN[A-D]` | `D-003A` |
| Incidencia | `INC-MOD-FUN-NNN` | `INC-INV-CON-001` (si llega a haber una) |

## Estado de los artefactos

Borrador → Revisado (tras 2.7) → Aprobado (aceptado por el PO) → Obsoleto (si la historia cambia).
