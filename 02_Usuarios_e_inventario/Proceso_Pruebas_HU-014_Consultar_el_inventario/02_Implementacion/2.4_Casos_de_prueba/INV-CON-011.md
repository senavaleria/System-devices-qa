# INV-CON-011 · Recuperar búsqueda y filtros al volver con Atrás

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-011.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-011 |
| Nombre | Recuperar búsqueda y filtros al volver con Atrás |
| Descripción | Verificar que al salir de Inventario y volver con Atrás se recuperan las condiciones y el listado las respeta. |
| Número de orden de ejecución | 10 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · RF-027 (HU-027) · HU-014 · Criterio: **CA-HU-014-07** |
| Escenario | ESC-INV-CON-011 · Recuperación con Atrás · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · integración con HU-027 |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**. |
| Datos de entrada | Texto `port` · Marca `Kervalt` (D-011). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Después de volver con Atrás se ven el texto `port`, el filtro `Kervalt` y la misma tarjeta: EQ-04 «Portátil Atlas Pro». |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Capturas antes de salir y después de volver. |
