# INV-CON-013 · Usar la consulta con lector de pantalla

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-013.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-013 |
| Nombre | Usar la consulta con lector de pantalla |
| Descripción | Verificar que con lector de pantalla se identifican la búsqueda y los filtros, y se anuncian la carga, el aviso de «sin coincidencias» y el error. |
| Número de orden de ejecución | 14 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · RNF-004 · HU-014 · Criterio: **RNF-004 / CC-008 (sobre CA-HU-014-05 y CA-HU-014-06)** |
| Escenario | ESC-INV-CON-013 · Uso con lector de pantalla · Calidad |
| Tipo de prueba y técnica | No funcional (accesibilidad) · Caja negra · recorrido con NVDA |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**.<br>4. NVDA activo.<br>5. Procedimiento acordado con desarrollo para provocar el fallo **F1 · servicio caído (sin conexión)** y restablecerlo (ver [2.6](../2.6_Ambiente_de_pruebas.md)). |
| Datos de entrada | `faro` (D-013A) · `zafiro` (D-013B) · `monitor` con el fallo F1, servicio caído (D-013C). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | NVDA anuncia el nombre del campo de búsqueda y de cada filtro al recibir el foco. Anuncia la carga y el resultado con `faro`, el aviso de «sin coincidencias» con `zafiro` y el mensaje de error con el servicio caído. |
| Postcondición | Servicio activo; inventario sin cambios. |
| Evidencia requerida | Transcripción o grabación del audio de NVDA en cada punto. |
