# INV-HIS-007 · Presentar fechas en español y hora local

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-HIS-007.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-HIS-007 |
| Nombre | Presentar fechas en español y hora local |
| Descripción | Verificar que las fechas del historial se presentan en español y hora local sin cambiar el instante UTC de referencia. |
| Número de orden de ejecución | 6 |
| Requerimiento asociado | RF-023 · HU-023 · Condición de calidad: RNF-007 |
| Escenario | ESC-INV-HIS-007 · Fechas en español y hora local · Calidad |
| Tipo de prueba y técnica | No funcional · Caja negra · recorrido de localización y equivalencia temporal |
| Prioridad | Media |
| Precondición | 1. PC-HIS-01 preparado y servicio disponible.<br>2. Navegador configurado con idioma español y zona America/Bogota como interpretación provisional de PA-07.<br>3. La fuente de T-HIS-01, inicio de ASG-HIS-01, y T-HIS-02, fin de ASG-HIS-02, está disponible para contraste. |
| Datos de entrada | D-007A y D-007B de [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | T-HIS-01, inicio de ASG-HIS-01, convierte `2026-11-30T14:00:00Z` en `2026-11-30 09:00`; T-HIS-02, fin de ASG-HIS-02, convierte `2026-11-29T02:30:00Z` en `2026-11-28 21:30`, con cambio de día. Cada representación conserva el instante UTC original. Los nombres o abreviaturas textuales se presentan en español. Si el formato es exclusivamente numérico, se revisan las etiquetas o el contexto asociado en español; si no existe evidencia lingüística observable, esa parte queda Bloqueada y no se infiere cumplimiento. PA-07 y el formato definitivo continúan pendientes. |
| Postcondición | Idioma y zona del navegador documentados; registros históricos sin cambios. |
| Evidencia requerida | En una ejecución futura: captura de ambas fechas y registro de idioma, zona e instantes UTC usados para el contraste. |
