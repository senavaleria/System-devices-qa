# INV-CON-003 · Buscar por parte de la marca con mayúsculas mixtas

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-003.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-003 |
| Nombre | Buscar por parte de la marca con mayúsculas mixtas |
| Descripción | Verificar que una parte de la marca escrita con mayúsculas y minúsculas mezcladas muestra los mismos equipos que la misma parte en minúsculas. |
| Número de orden de ejecución | 3 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · HU-014 · Criterio: **CA-HU-014-02** |
| Escenario | ESC-INV-CON-003 · Búsqueda parcial por marca con mayúsculas mixtas · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · partición de equivalencia (coincidencia en la marca; minúsculas vs. mayúsculas mixtas) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**. |
| Datos de entrada | Primera búsqueda `tecno` (D-003A) · segunda búsqueda `TeCnO` (D-003B). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Ambas búsquedas muestran las mismas 3 tarjetas: EQ-07, EQ-08 y EQ-09 (marca Tecnora). |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Captura del listado con `tecno` y con `TeCnO`. |
