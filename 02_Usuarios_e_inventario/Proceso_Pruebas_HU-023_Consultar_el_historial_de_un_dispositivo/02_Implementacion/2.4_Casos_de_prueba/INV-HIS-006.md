# INV-HIS-006 · Consultar el historial en computador y móvil

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-HIS-006.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-HIS-006 |
| Nombre | Consultar el historial en computador y móvil |
| Descripción | Verificar que el historial puede consultarse en computador y móvil sin cortar datos ni ocultar los controles disponibles. |
| Número de orden de ejecución | 6 |
| Requerimiento asociado | RF-023 · HU-023 · Condición de calidad: RNF-005 |
| Escenario | ESC-INV-HIS-006 · Consulta adaptable a computador y móvil · Calidad |
| Tipo de prueba y técnica | No funcional · Caja negra · recorrido comparativo de adaptación |
| Prioridad | Media |
| Precondición | 1. PC-HIS-01 preparado y servicio disponible.<br>2. EQ-HIS-01 contiene dos asignaciones distinguibles.<br>3. Están disponibles una pantalla de computador y una pantalla móvil real o representada, sin imponer marca ni versión. |
| Datos de entrada | D-006A y D-006B de [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | En 1366 × 768 y 390 × 844 se puede abrir el historial de EQ-HIS-01, leer completos los datos presentados y usar todos los controles disponibles sin contenido cortado ni controles ocultos. Los campos exactos siguen pendientes de PA-01. |
| Postcondición | Historial cerrado o abierto sin cambios en EQ-HIS-01, sus asignaciones o disponibilidad. |
| Evidencia requerida | En una ejecución futura: una captura de computador y una de móvil con los datos y controles visibles. |
