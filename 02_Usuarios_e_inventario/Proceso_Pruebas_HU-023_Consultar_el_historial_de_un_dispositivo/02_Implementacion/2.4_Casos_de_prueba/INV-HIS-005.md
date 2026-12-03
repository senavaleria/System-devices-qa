# INV-HIS-005 · Conservar préstamos, historial y disponibilidad

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-HIS-005.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-HIS-005 |
| Nombre | Conservar préstamos, historial y disponibilidad |
| Descripción | Verificar que consultar el historial no modifica el contenido de las asignaciones ni la disponibilidad del dispositivo y que los registros siguen siendo coherentes. |
| Número de orden de ejecución | 4 |
| Requerimiento asociado | RF-023 · HU-023 · Criterio: CA-HU-023-05 · Calidad: RNF-003 |
| Escenario | ESC-INV-HIS-005 · Consulta sin modificaciones y con datos coherentes · Calidad |
| Tipo de prueba y técnica | Funcional y no funcional · Caja negra · comparación completa antes/después |
| Prioridad | Alta |
| Precondición | 1. PC-HIS-01 preparado.<br>2. Una fuente autorizada permite leer SNAP-HIS-01 antes y después; pendiente de PA-06.<br>3. EQ-HIS-01 está No disponible y contiene exactamente ASG-HIS-01 y ASG-HIS-02 con todos los valores definidos.<br>4. Servicio disponible.<br>5. La lectura anterior, la consulta y la lectura posterior se realizan en una ventana controlada sin modificaciones concurrentes de asignaciones o disponibilidad. Si no puede garantizarse, el caso se registra como Bloqueado. |
| Datos de entrada | D-005 y SNAP-HIS-01 de [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Después de consultar, EQ-HIS-01 conserva disponibilidad No disponible. El conjunto sigue compuesto exactamente por ASG-HIS-01 y ASG-HIS-02: no existen registros nuevos, eliminados ni duplicados. En cada asignación, dispositivo, condición de control, inicio y fin son exactamente iguales al snapshot anterior. No basta con comparar la cantidad. |
| Postcondición | SNAP-HIS-01 anterior y posterior son idénticos en pertenencia y valores; no se registra devolución ni otra modificación. Finaliza la ventana controlada sin cambios concurrentes. |
| Evidencia requerida | En una ejecución futura: referencias autorizadas antes/después y captura del historial consultado, protegiendo cualquier dato ajeno al conjunto ficticio. |
