# Flujo metodológico del proceso de pruebas · HU-014 Consultar el inventario

[Portada](README.md) · [Nomenclatura y codificación](00_Nomenclatura.md)

El proceso se organiza en **cuatro fases**. Cada fase recibe insumos, realiza actividades y entrega artefactos que alimentan la siguiente.

## Cadena de trazabilidad

```text
HU-014 / RF-014
   ↓  7 criterios de aceptación (Dado–Cuando–Entonces) + 5 condiciones de calidad de 3 RNF (RNF-004, 005, 008)
Escenarios ESC-INV-CON-001 … 015  (básico, alternos, excepciones, calidad)
   ↓
Casos INV-CON-001 … 015  → qué se comprueba
   ↓
Scripts SCR-INV-CON-001 … 015  → cómo se comprueba
   ↓
Ejecución → resultado real → incidencia → reprueba → informe → mejora
```

## Fases, actividades y artefactos

| Fase | Insumos (completar) | Actividades | Artefactos de salida |
|---|---|---|---|
| **1. Preparación** | HU-014 (sin RN específica; reglas 28–32 de la ficha), RNF-004, RNF-005, RNF-008, dependencias RF-027 (HU-027) y RF-029 (HU-029) | Analizar la historia; descomponer criterios; aclarar vacíos con el PO; elegir tipos y técnicas; generar escenarios | [1.1](01_Preparacion/1.1_Analisis_de_la_HU.md) · [1.2](01_Preparacion/1.2_Criterios_de_aceptacion.md) · [1.3](01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md) · [1.4](01_Preparacion/1.4_Escenarios_de_prueba.md) |
| **2. Implementación** | Escenarios, técnicas, preguntas resueltas | Redactar el plan; construir la matriz; preparar datos; redactar casos y scripts; definir el ambiente; revisar por pares | [2.1](02_Implementacion/2.1_Plan_de_pruebas.md) · [2.2](02_Implementacion/2.2_Matriz_de_trazabilidad.md) · [2.3](02_Implementacion/2.3_Datos_de_prueba.md) · [2.4](02_Implementacion/2.4_Casos_de_prueba/00_Indice_de_casos.md) · [2.5](02_Implementacion/2.5_Scripts_de_prueba/SCR-INV-CON-001.md) · [2.6](02_Implementacion/2.6_Ambiente_de_pruebas.md) · [2.7](02_Implementacion/2.7_Revision_por_pares.md) |
| **3. Ejecución** | Banco revisado, ambiente, versión del producto | Planificar el orden; verificar el entorno; cargar datos; evaluar criterios de entrada; ejecutar y registrar | [3.1](03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md) · [3.2](03_Ejecucion/3.2_Registro_de_ejecucion.md) |
| **4. Evaluación** | Resultados reales, evidencias | Analizar fallos; gestionar incidencias; reprobar; consolidar informe; proponer mejoras | [4.1](04_Evaluacion/4.1_Gestion_de_incidencias.md) · [4.2](04_Evaluacion/4.2_Informe_de_resultados.md) · [4.3](04_Evaluacion/4.3_Plan_de_mejora_continua.md) |

## Puntos de control entre fases

| Paso | Pregunta de control | ¿Cumple? | Acción si no cumple |
|---|---|:-:|---|
| Preparación → Implementación | ¿Cada criterio tiene condiciones observables y las dudas están resueltas o registradas? | ☑ | Las 8 PA están registradas con interpretación provisional |
| Implementación → Ejecución | ¿Cada escenario tiene caso, script y datos, y la revisión por pares está cerrada? | ☑ | Caso, script y datos: sí (15/15). Revisión del Grupo 3 cerrada en 2.7 (issue #20) |
| Ejecución → Evaluación | ¿Todos los casos tienen un estado (Pasó, Falló, Bloqueado, No ejecutado)? | ☐ | Todos en «No ejecutado»: no hay versión instalada |
| Evaluación → Cierre | ¿Las incidencias que impiden cumplir un criterio están verificadas y cerradas? | ☐ | No aplica hasta que haya ejecución |

## Ubicación del flujo dentro de Scrum

| Evento o artefacto Scrum | Fase de pruebas | Qué se hace con HU-014 |
|---|---|---|
| Refinamiento del Product Backlog | 1. Preparación | Analizar la ficha, registrar PA-01 a PA-08 en el acta y acordar los 15 escenarios |
| Sprint Planning | 2. Implementación (plan) | Estimar (14 h de diseño) e incluir las tareas #7, #8 y #9 en el tablero |
| Durante el Sprint (Daily Scrum) | 2 y 3 | Redactar plan, matriz, datos, casos y scripts; atender la revisión del Grupo 3 |
| Definición de Terminado | Criterios de salida | Diseño terminado cuando cumple la DoD del equipo (cobertura trazable, revisión resuelta, PR fusionada) |
| Sprint Review | 4. Evaluación (informe) | Mostrar el banco de pruebas y la matriz; resultados solo si hubo ejecución |
| Sprint Retrospective | 4. Evaluación (mejora) | Revisar qué se pudo mejorar del diseño y de la revisión por pares |
