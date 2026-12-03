# INV-HIS-003 · Consultar un equipo sin préstamos

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-HIS-003.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-HIS-003 |
| Nombre | Consultar un equipo sin préstamos |
| Descripción | Verificar que una consulta exitosa de un dispositivo sin préstamos informa un historial vacío y no un error. |
| Número de orden de ejecución | 3 |
| Requerimiento asociado | RF-023 · HU-023 · Criterio: CA-HU-023-03 |
| Escenario | ESC-INV-HIS-003 · Equipo sin préstamos · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · tabla de decisión R3 y transición al estado vacío |
| Prioridad | Alta |
| Precondición | 1. PC-HIS-01 preparado.<br>2. EQ-HIS-03 existe y no tiene asignaciones.<br>3. Servicio disponible; la solicitud debe completarse correctamente. |
| Datos de entrada | D-003 de [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Se presenta un estado comprensible de historial vacío para EQ-HIS-03. No se presenta como error y no aparecen asignaciones inventadas. No se exige el texto literal pendiente de PA-04. |
| Postcondición | EQ-HIS-03 continúa Disponible y sin asignaciones. |
| Evidencia requerida | En una ejecución futura: captura del estado vacío que permita distinguirlo del estado de error. |
