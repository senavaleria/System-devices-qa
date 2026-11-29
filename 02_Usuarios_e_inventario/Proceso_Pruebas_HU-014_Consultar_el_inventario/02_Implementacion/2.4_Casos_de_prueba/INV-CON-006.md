# INV-CON-006 · Consultar una sola vez al dejar de escribir

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-006.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-006 |
| Nombre | Consultar una sola vez al dejar de escribir |
| Descripción | Verificar que al escribir varias letras de forma continua y luego dejar de escribir se realiza una sola consulta, no una por cada tecla. |
| Número de orden de ejecución | 6 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · HU-014 · Criterio: **CA-HU-014-04** |
| Escenario | ESC-INV-CON-006 · Una consulta al dejar de escribir · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · observación de las solicitudes de consulta (interpretación provisional PA-01) |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**.<br>4. Herramientas de desarrollo del navegador abiertas en la pestaña **Red**. |
| Datos de entrada | Texto `proyector`, escrito de forma continua (D-006). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Después de la escritura continua se registra **una** consulta de inventario con el texto completo `proyector`, no 9 consultas (una por letra). El listado muestra solo EQ-06. |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Captura de la pestaña Red con las solicitudes de consulta y del listado. |
