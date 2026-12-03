# INV-HIS-002 · Consultar solo el historial del equipo elegido

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-HIS-002.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-HIS-002 |
| Nombre | Consultar solo el historial del equipo elegido |
| Descripción | Verificar que, cuando varios dispositivos tienen asignaciones, el historial muestra únicamente las del dispositivo seleccionado. |
| Número de orden de ejecución | 2 |
| Requerimiento asociado | RF-023 · HU-023 · Criterio: CA-HU-023-02 · Calidad: RNF-003 |
| Escenario | ESC-INV-HIS-002 · Historial limitado al equipo elegido · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · tabla de decisión R2 y partición por pertenencia |
| Prioridad | Alta |
| Precondición | 1. PC-HIS-01 preparado.<br>2. EQ-HIS-01 contiene ASG-HIS-01 y ASG-HIS-02; EQ-HIS-02 contiene ASG-HIS-03.<br>3. Servicio disponible.<br>4. La fuente para contrastar la pertenencia debe estar confirmada antes de ejecutar (PA-06). |
| Datos de entrada | D-002 de [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Al elegir EQ-HIS-01 se distinguen ASG-HIS-01 y ASG-HIS-02, o sus registros equivalentes según los campos confirmados, y no aparece ASG-HIS-03 de EQ-HIS-02. |
| Postcondición | Los tres registros ficticios y la disponibilidad de ambos equipos permanecen sin cambios. |
| Evidencia requerida | En una ejecución futura: captura del equipo elegido y de su historial, más referencia autorizada que demuestre la pertenencia de los registros. |
