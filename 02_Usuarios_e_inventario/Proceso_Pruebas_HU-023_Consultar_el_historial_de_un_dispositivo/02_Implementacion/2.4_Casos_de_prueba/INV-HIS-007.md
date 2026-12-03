# INV-HIS-007 · Presentar fechas en español y hora local

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-HIS-007.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-HIS-007 |
| Nombre | Presentar fechas en español y hora local |
| Descripción | Verificar que las fechas del historial se presentan en español y hora local sin cambiar el instante UTC de referencia. |
| Número de orden de ejecución | 7 |
| Requerimiento asociado | RF-023 · HU-023 · Condición de calidad: RNF-007 |
| Escenario | ESC-INV-HIS-007 · Fechas en español y hora local · Calidad |
| Tipo de prueba y técnica | No funcional · Caja negra · recorrido de localización y equivalencia temporal |
| Prioridad | Media |
| Precondición | 1. PC-HIS-01 preparado y servicio disponible.<br>2. Navegador configurado con idioma español y zona America/Bogota como interpretación provisional de PA-07.<br>3. La fuente de los instantes UTC T-HIS-01 y T-HIS-02 está disponible para contraste. |
| Datos de entrada | D-007A y D-007B de [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Las dos fechas se presentan en español. T-HIS-01 corresponde a 2026-11-30 09:00 local y T-HIS-02 a 2026-11-28 21:30 local, comprobando el cambio de día desde 2026-11-29 UTC; cada representación conserva el instante UTC original. No se exige un formato literal mientras PA-07 siga pendiente. |
| Postcondición | Idioma y zona del navegador documentados; registros históricos sin cambios. |
| Evidencia requerida | En una ejecución futura: captura de ambas fechas y registro de idioma, zona e instantes UTC usados para el contraste. |
