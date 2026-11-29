# INV-CON-010 · Recuperar búsqueda y filtros al abrir el enlace de la consulta

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-010.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-010 |
| Nombre | Recuperar búsqueda y filtros al abrir el enlace de la consulta |
| Descripción | Verificar que al abrir en otra pestaña la dirección de una consulta se recuperan sus condiciones y el listado las respeta. |
| Número de orden de ejecución | 9 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · RF-027 (HU-027) · HU-014 · Criterio: **CA-HU-014-07** |
| Escenario | ESC-INV-CON-010 · Recuperación al abrir el enlace · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · integración con HU-027 |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**. |
| Datos de entrada | Texto `tecno` · Disponibilidad `Disponible` (D-010). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | En la pestaña nueva se ven el texto `tecno`, el filtro `Disponible` y las mismas tarjetas de la pestaña original: EQ-08 y EQ-09. |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Capturas de las dos pestañas con su barra de dirección. |
