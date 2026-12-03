# Flujo metodológico del proceso de pruebas · HU-015 Registrar dispositivos

[Portada](README.md) · [Nomenclatura y codificación](00_Nomenclatura.md)

**Versión 0.1 · Borrador · No ejecutado**

## Cadena de trazabilidad

```text
HU-015 / RF-015 · RN-001
   ↓ 6 criterios de aceptación y 4 condiciones de calidad
19 escenarios ESC-INV-REG-001 a ESC-INV-REG-019
   ↓ 1 básico · 5 alternos · 8 de excepción · 5 de calidad
19 casos INV-REG-001 a INV-REG-019 + 19 datos D-001 a D-019
   ↓
19 scripts SCR-INV-REG-001 a SCR-INV-REG-019
   ↓ revisión por pares pendiente
Ejecución futura → resultados y evidencias → incidencias y repruebas si procede → informe y mejora
```

Para seguir un rechazo por serie duplicada, busca `CA-HU-015-04` en la [matriz](02_Implementacion/2.2_Matriz_de_trazabilidad.md). La fila 007 relaciona el escenario con el [caso](02_Implementacion/2.4_Casos_de_prueba/INV-REG-007.md), el [dato D-007](02_Implementacion/2.3_Datos_de_prueba.md) y el [script](02_Implementacion/2.5_Scripts_de_prueba/SCR-INV-REG-007.md). Comparar el inventario con su estado inicial permite comprobar también la conservación del registro original (RNF-003).

## Fases, actividades y artefactos

| Fase | Insumos | Actividades | Artefactos de salida |
|---|---|---|---|
| **1. Preparación** | Ficha HU-015, RF-015 y RN-001. Calidad según RNF-002, RNF-003, RNF-004 y RNF-005. Dependencias según RF-002, RF-014, RF-028, RNF-002 y RNF-003. | Identificar condiciones de alta y rechazo, registrar dudas para el PO y elegir técnicas para derivar los escenarios. | [1.1](01_Preparacion/1.1_Analisis_de_la_HU.md) · [1.2](01_Preparacion/1.2_Criterios_de_aceptacion.md) · [1.3](01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md) · [1.4](01_Preparacion/1.4_Escenarios_de_prueba.md) |
| **2. Implementación** | Escenarios, técnicas, riesgos e interpretaciones provisionales. | Elaborar plan y matriz, definir datos y ambiente, redactar los casos y sus scripts. Incorporar la revisión del Grupo 3 cuando se reciba. | [2.1](02_Implementacion/2.1_Plan_de_pruebas.md) · [2.2](02_Implementacion/2.2_Matriz_de_trazabilidad.md) · [2.3](02_Implementacion/2.3_Datos_de_prueba.md) · [2.4](02_Implementacion/2.4_Casos_de_prueba/00_Indice_de_casos.md) · [2.5](02_Implementacion/2.5_Scripts_de_prueba/) · [2.6](02_Implementacion/2.6_Ambiente_de_pruebas.md) · [2.7](02_Implementacion/2.7_Revision_por_pares.md) |
| **3. Ejecución** | Banco revisado, ambiente habilitado y versión del producto identificada. | Restaurar el estado inicial B0 antes de cada caso, seguir el script y registrar lo observado con evidencia. | [3.1](03_Ejecucion/3.1_Preparacion_de_la_ejecucion.md) · [3.2](03_Ejecucion/3.2_Registro_de_ejecucion.md) |
| **4. Evaluación** | Resultados de la corrida y evidencias. | Analizar fallos, registrar incidencias, repetir los casos afectados tras la corrección y elaborar el informe. | [4.1](04_Evaluacion/4.1_Gestion_de_incidencias.md) · [4.2](04_Evaluacion/4.2_Informe_de_resultados.md) · [4.3](04_Evaluacion/4.3_Plan_de_mejora_continua.md) |

## Puntos de control entre fases

| Paso | Pregunta de control | Estado | Acción si no cumple |
|---|---|---|---|
| Preparación → Implementación | ¿Cada criterio tiene un efecto observable y están registradas las dudas? | Diseño documentado | Actualizar 1.1–1.4 y el [acta](../../Sprint_1/Acta_de_refinamiento.md) con las aclaraciones del PO. |
| Implementación → Ejecución | ¿Cada escenario tiene caso, dato y script? ¿Están cerrados los hallazgos y disponible el ambiente? | Revisión y ambiente pendientes | Resolver los hallazgos en 2.7 y comprobar 2.6 antes de iniciar la corrida. |
| Ejecución → Evaluación | ¿Cada caso tiene estado y cada resultado observado tiene evidencia? | No ejecutado | Completar 3.2 al ejecutar. Registrar los bloqueos con su causa. |
| Evaluación → Cierre | ¿Se comprobaron las correcciones de los fallos que impedían cumplir un criterio? | Sin resultados para evaluar | Vincular cada incidencia con su reprueba y documentar lo pendiente en 4.2. |

## Ubicación del flujo dentro de Scrum

| Evento o artefacto Scrum | Fase | Trabajo de HU-015 |
|---|---|---|
| Refinamiento del Product Backlog | Preparación | Aclarar las preguntas de 1.1 con el PO y registrar sus respuestas. |
| Sprint Planning | Plan de pruebas | Contrastar la [estimación de diseño](../../Sprint_1/Estimacion_QA_HU-015.md) con la capacidad disponible. |
| Daily Scrum | Implementación | Comunicar avances y bloqueos del banco. |
| Definición de Terminado | Criterios de salida | Comprobar la [DoD de diseño](../../00_Organizacion/DoD.md), incluida la revisión externa resuelta y la integración en `main`. |
| Sprint Review | Revisión del diseño | Mostrar la cobertura mediante un alta y un rechazo trazados de extremo a extremo. Identificar los puntos pendientes. |
| Sprint Retrospective | Mejora | Acordar ajustes al diseño y a la coordinación de las revisiones. |
