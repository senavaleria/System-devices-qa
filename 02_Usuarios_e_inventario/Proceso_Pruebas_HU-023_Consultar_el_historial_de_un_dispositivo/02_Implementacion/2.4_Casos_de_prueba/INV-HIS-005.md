# INV-HIS-005 · Conservar préstamos, historial y disponibilidad

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-HIS-005.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-HIS-005 |
| Nombre | Conservar préstamos, historial y disponibilidad |
| Descripción | Verificar que consultar el historial no modifica el contenido de las asignaciones ni la disponibilidad del dispositivo y que los registros siguen siendo coherentes. |
| Número de orden de ejecución | 5 |
| Requerimiento asociado | RF-023 · HU-023 · Criterio: CA-HU-023-05 · Calidad: RNF-003 |
| Escenario | ESC-INV-HIS-005 · Consulta sin modificaciones y con datos coherentes · Calidad |
| Tipo de prueba y técnica | Funcional y no funcional · Caja negra · comparación completa antes/después |
| Prioridad | Alta |
| Precondición | 1. PC-HIS-01 preparado.<br>2. Una fuente autorizada permite leer SNAP-HIS-01 antes y después; pendiente de PA-06.<br>3. EQ-HIS-01 está No disponible y contiene ASG-HIS-01 y ASG-HIS-02 con los valores definidos.<br>4. Servicio disponible. |
| Datos de entrada | D-005 y SNAP-HIS-01 de [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Después de consultar, EQ-HIS-01 conserva disponibilidad No disponible. ASG-HIS-01 y ASG-HIS-02 conservan dispositivo, condición de control, inicio y fin exactamente iguales al snapshot anterior. No basta con comparar la cantidad de registros. |
| Postcondición | SNAP-HIS-01 anterior y posterior son idénticos; no se registra devolución ni otra modificación. |
| Evidencia requerida | En una ejecución futura: referencias autorizadas antes/después y captura del historial consultado, protegiendo cualquier dato ajeno al conjunto ficticio. |
