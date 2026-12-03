
# Flujo metodológico del proceso de pruebas · HU-023 Consultar el historial de un dispositivo

[Portada](README.md) · [Nomenclatura y codificación](00_Nomenclatura.md)

El proceso se organiza en **cuatro fases**. Cada fase recibe insumos, realiza actividades y entrega artefactos que alimentan la siguiente.

## Cadena de trazabilidad

```text
HU-023 / RF-023
   ↓ 5 criterios de aceptación + 3 condiciones de calidad
Escenarios ESC-INV-HIS-001 … 007
   ↓
Casos INV-HIS-001 … 007 → qué se comprueba
   ↓
Scripts SCR-INV-HIS-001 … 007 → cómo se comprueba
   ↓
Ejecución → resultado real → incidencia → reprueba → informe → mejora
```

## Fases, actividades y artefactos

| Fase | Insumos | Actividades | Artefactos de salida |
|---|---|---|---|
| **1. Preparación** | HU-023, RF-023, sin regla de negocio específica, RNF-003, RNF-005 y RNF-007. Dependencias: RF-014, RF-018, RF-029 y RNF-003. | Analizar la historia; descomponer criterios; aclarar dudas con el PO; elegir tipos y técnicas; generar escenarios. | [1.1](01_Preparacion/1.1_Analisis_de_la_HU.md) · [1.2](01_Preparacion/1.2_Criterios_de_aceptacion.md) · [1.3](01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md) · [1.4](01_Preparacion/1.4_Escenarios_de_prueba.md) |
| **2. Implementación** | Escenarios, técnicas y preguntas al PO. | Redactar el plan; construir la matriz; preparar datos ficticios; redactar casos y scripts; definir el ambiente; revisar por pares. | [2.1](02_Implementacion/2.1_Plan_de_pruebas.md) · [2.2](02_Implementacion/2.2_Matriz_de_trazabilidad.md) · [2.3](02_Implementacion/2.3_Datos_de_prueba.md) · [2.4](02_Implementacion/2.4_Casos_de_prueba/00_Indice_de_casos.md) · [2.5](02_Implementacion/2.5_Scripts_de_prueba/_Plantilla_Script.md) · [2.6](02_Implementacion/2.6_Ambiente_de_pruebas.md) · [2.7](02_Implementacion/2.7_Revision_por_pares.md) · [Auditoría #24](Auditoria_tecnica_issue_24.md) |
| **3. Ejecución** | Banco revisado, ambiente y versión del producto confirmados. | Planificar el orden; verificar el entorno; cargar datos; evaluar criterios de entrada; ejecutar y registrar. | [3.1](03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md) · [3.2](03_Ejecucion/3.2_Registro_de_ejecucion.md) |
| **4. Evaluación** | Resultados reales y evidencias. | Analizar fallos; gestionar incidencias; realizar repruebas; consolidar el informe; proponer mejoras. | [4.1](04_Evaluacion/4.1_Gestion_de_incidencias.md) · [4.2](04_Evaluacion/4.2_Informe_de_resultados.md) · [4.3](04_Evaluacion/4.3_Plan_de_mejora_continua.md) |

## Puntos de control entre fases

| Paso | Pregunta de control | ¿Cumple? | Acción si no cumple |
|---|---|:-:|---|
| Preparación → Implementación | ¿Cada criterio tiene condiciones observables y las dudas están resueltas o registradas? | ☐ | Completar el análisis y registrar las preguntas al PO. |
| Implementación → Ejecución | ¿Cada escenario tiene caso, script y datos, y la revisión por pares está cerrada? | ☑ | Revisión cerrada el 03/12/2026 por Ismael Mira Correa; cinco sugerencias no bloqueantes quedaron aplazadas como mejoras futuras. |
| Ejecución → Evaluación | ¿Todos los casos tienen un estado (Pasó, Falló, Bloqueado, No ejecutado)? | ☐ | Completar el registro de ejecución. |
| Evaluación → Cierre | ¿Las incidencias que impiden cumplir un criterio están verificadas y cerradas? | ☐ | Gestionar las incidencias y realizar las repruebas correspondientes. |

## Ubicación del flujo dentro de Scrum

| Evento o artefacto Scrum | Fase de pruebas | Qué se hace con HU-023 |
|---|---|---|
| Refinamiento del Product Backlog | 1. Preparación | Analizar la consulta del historial, revisar los criterios de aceptación y aclarar las dudas con el PO. |
| Sprint Planning | 2. Implementación (plan) | Estimar el esfuerzo y organizar las tareas de diseño de pruebas. |
| Durante el Sprint (Daily Scrum) | 2. Implementación | Inspeccionar el avance de las pruebas diseñadas, identificar impedimentos y ajustar el plan de trabajo. |
| Definición de Terminado | Criterios de salida | Comprobar que el banco de pruebas esté completo, tenga trazabilidad y cumpla la revisión por pares y la DoD del equipo. |
| Sprint Review | Revisión del trabajo realizado | Presentar el banco de pruebas de la HU-023 y su cobertura de los criterios de aceptación. |
| Sprint Retrospective | Mejora del proceso | Identificar oportunidades de mejora en el diseño, la documentación y la revisión de las pruebas. |

## Estado actual

El banco de pruebas versión **1.1** se encuentra en estado **Revisado** por Ismael Mira Correa el **03/12/2026**. La revisión por pares concluyó **Aprobado con cinco sugerencias no bloqueantes**, aplazadas como mejoras futuras. No se registra aprobación del PO.

La fase de preparación define siete escenarios de prueba, pendientes de aprobación en el refinamiento. La propuesta inicial de nueve se depuró para evitar recorridos redundantes.

La versión **1.1** incorpora los siete ajustes documentados en la [auditoría técnica de la issue #24](Auditoria_tecnica_issue_24.md), conservada como documento independiente. Las fases 3 y 4 quedaron preparadas con información de diseño, pero la ejecución, las evidencias, las incidencias y la evaluación de resultados continúan pendientes.

**Estado de ejecución: No ejecutado.**
