# Flujo metodológico del proceso de pruebas · HU-017 Eliminar dispositivos sin historial

[Portada](README.md) · [Nomenclatura y codificación](00_Nomenclatura.md)

El proceso se organiza en **cuatro fases**. Cada fase recibe insumos, realiza actividades y entrega artefactos que alimentan la siguiente.


## Cadena de trazabilidad

```text
HU-017 / RF-017
   ↓  6 criterios de aceptación (Dado–Cuando–Entonces) + 5 condiciones de calidad
Escenarios ESC-INV-ELI-001 … 011  (básico, alternos, excepciones, calidad)
   ↓
Casos INV-ELI-001 … 011  → qué se comprueba
   ↓
Scripts SCR-INV-ELI-001 … 011  → cómo se comprueba
   ↓
Ejecución → resultado real → incidencia → reprueba → informe → mejora
```

## Fases, actividades y artefactos

| Fase | Insumos | Actividades | Artefactos de salida |
|---|---|---|---|
| **1. Preparación** | HU-017, RN-006 (un equipo con historial no se elimina), RNF-002, RNF-003, RNF-004 y RNF-005, dependencias RF-002, RF-014 y RF-023 | Analizar la historia; descomponer criterios; aclarar vacíos con el PO; elegir tipos y técnicas; generar escenarios | [1.1](01_Preparacion/1.1_Analisis_de_la_HU.md) · [1.2](01_Preparacion/1.2_Criterios_de_aceptacion.md) · [1.3](01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md) · [1.4](01_Preparacion/1.4_Escenarios_de_prueba.md) |
| **2. Implementación** | Escenarios, técnicas, preguntas resueltas | Redactar el plan; construir la matriz; preparar datos; redactar casos y scripts; definir el ambiente; revisar por pares | [2.1](02_Implementacion/2.1_Plan_de_pruebas.md) · [2.2](02_Implementacion/2.2_Matriz_de_trazabilidad.md) · [2.3](02_Implementacion/2.3_Datos_de_prueba.md) · [2.4](02_Implementacion/2.4_Casos_de_prueba/00_Indice_de_casos.md) · [2.5](02_Implementacion/2.5_Scripts_de_prueba/SCR-INV-ELI-001.md) · [2.6](02_Implementacion/2.6_Ambiente_de_pruebas.md) · [2.7](02_Implementacion/2.7_Revision_por_pares.md) |
| **3. Ejecución** | Banco revisado, ambiente, versión del producto | Planificar el orden; verificar el entorno; cargar datos; evaluar criterios de entrada; ejecutar y registrar | [3.1](03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md) · [3.2](03_Ejecucion/3.2_Registro_de_ejecucion.md) |
| **4. Evaluación** | Resultados reales, evidencias | Analizar fallos; gestionar incidencias; reprobar; consolidar informe; proponer mejoras | [4.1](04_Evaluacion/4.1_Gestion_de_incidencias.md) · [4.2](04_Evaluacion/4.2_Informe_de_resultados.md) · [4.3](04_Evaluacion/4.3_Plan_de_mejora_continua.md) |

## Puntos de control entre fases

| Paso | Pregunta de control | ¿Cumple? | Acción si no cumple |
|---|---|:-:|---|
| Preparación → Implementación | ¿Cada criterio tiene condiciones observables y las dudas están resueltas o registradas? | ☑ (PA-01 … PA-06 registradas con interpretación provisional) | Llevar las PA al refinamiento y ajustar los casos afectados |
| Implementación → Ejecución | ¿Cada escenario tiene caso, script y datos, y la revisión por pares está cerrada? | ☐ (falta cerrar 2.7) | No ejecutar hasta cerrar la revisión por pares |
| Ejecución → Evaluación | ¿Todos los casos tienen un estado (Pasó, Falló, Bloqueado, No ejecutado)? | ☐ | Completar la corrida o marcar Bloqueado con la causa |
| Evaluación → Cierre | ¿Las incidencias que impiden cumplir un criterio están verificadas y cerradas? | ☐ | Reprobar en una corrida nueva tras la corrección |

## Ubicación del flujo dentro de Scrum

| Evento o artefacto Scrum | Fase de pruebas | Qué se hace con HU-017 |
|---|---|---|
| Refinamiento del Product Backlog | 1. Preparación | Leer la ficha, descomponer los 6 CA y llevar PA-01 a PA-06 al instructor (PO) |
| Sprint Planning | 2. Implementación (plan) | Estimar el diseño de HU-017 y comprometerlo si cabe en la capacidad |
| Durante el Sprint (Daily Scrum) | 2 y 3 | Avanzar en la rama `qa/hu-017`; reportar bloqueos (préstamos de prueba, ambiente) |
| Definición de Terminado | Criterios de salida | 6/6 CA y las condiciones de calidad aplicables con caso y script, revisión del Grupo 3 resuelta, PR integrada |
| Sprint Review | 4. Evaluación (informe) | Mostrar CA-HU-017-04 → ESC-INV-ELI-005 → INV-ELI-005 → SCR-INV-ELI-005 frente al caso habitual INV-ELI-001 |
| Sprint Retrospective | 4. Evaluación (mejora) | Acordar una mejora del diseño (ver 4.3) |

**Orden de elaboración ≠ orden de ejecución.** Las fases indican qué documento se construye primero. El orden de ejecución de los casos está en [3.1](03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md).
