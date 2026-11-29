# INV-CON-009 · Recuperar búsqueda y filtros al recargar la página

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-009.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-009 |
| Nombre | Recuperar búsqueda y filtros al recargar la página |
| Descripción | Verificar que al recargar la página se recuperan desde la dirección la búsqueda y los filtros de tipo y disponibilidad, y el listado los respeta. |
| Número de orden de ejecución | 8 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · RF-027 (HU-027) · HU-014 · Criterio: **CA-HU-014-07** |
| Escenario | ESC-INV-CON-009 · Recuperación al recargar · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · integración con HU-027 |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**. |
| Datos de entrada | Texto `atlas` · Tipo `Portátil` · Disponibilidad `Disponible` (D-009). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Antes y después de recargar se ven el texto `atlas`, los filtros `Portátil` y `Disponible`, y las mismas tarjetas: EQ-01 y EQ-04. |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Capturas antes y después de recargar, incluida la barra de dirección. |
