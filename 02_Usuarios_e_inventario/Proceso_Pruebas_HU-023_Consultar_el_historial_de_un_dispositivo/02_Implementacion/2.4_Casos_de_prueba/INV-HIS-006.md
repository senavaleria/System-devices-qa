# INV-HIS-006 · Consultar el historial en computador y móvil

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-HIS-006.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-HIS-006 |
| Nombre | Consultar el historial en computador y móvil |
| Descripción | Verificar desde el Inventario que el historial de EQ-HIS-01 puede consultarse en computador y móvil, con datos completos y controles visibles y utilizables. |
| Número de orden de ejecución | 5 |
| Requerimiento asociado | RF-023 · HU-023 · Condición de calidad: RNF-005 |
| Escenario | ESC-INV-HIS-006 · Consulta adaptable a computador y móvil · Calidad |
| Tipo de prueba y técnica | No funcional · Caja negra · recorrido comparativo de adaptación |
| Prioridad | Media |
| Precondición | 1. PC-HIS-01 preparado, servicio disponible y acceso público al Inventario como VIS-01.<br>2. EQ-HIS-01 se identifica por Portátil Horizonte 14 y la serie ficticia FIC-HIS-0001; contiene ASG-HIS-01 y ASG-HIS-02.<br>3. Están disponibles una pantalla de computador y una pantalla móvil real o representada, sin imponer marca ni versión.<br>4. Las dimensiones 1366 × 768 y 390 × 844 son configuraciones del recorrido, no puntos de quiebre aprobados. |
| Datos de entrada | D-006A y D-006B de [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Desde el Inventario, en 1366 × 768 y 390 × 844 se identifica EQ-HIS-01, se abre su historial y se distinguen ASG-HIS-01 y ASG-HIS-02. Todos los datos presentados se leen completos. Cada control disponible para la consulta puede accionarse y produce la respuesta comunicada por la interfaz, sin quedar oculto, superpuesto o cortado. Los campos exactos siguen pendientes de PA-01 y no se exige un nombre de control. |
| Postcondición | Historial cerrado o abierto sin cambios en EQ-HIS-01, sus asignaciones o disponibilidad. |
| Evidencia requerida | En una ejecución futura: capturas de computador y móvil con el equipo, los datos y los controles visibles, más el registro de la acción realizada con cada control de consulta. |
