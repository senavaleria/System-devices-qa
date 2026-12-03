# INV-CON-008 · Comunicar el error de consulta y permitir reintentar

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-008.md)

**Estado del artefacto:** Revisado (v1.1) · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-008 |
| Nombre | Comunicar el error de consulta y permitir reintentar |
| Descripción | Verificar que cuando falla la consulta del inventario se comunica el error y se ofrece reintentar, sin presentarlo como una consulta exitosa sin equipos, y que al reintentar con el servicio activo se recupera el listado. |
| Número de orden de ejecución | 13 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · RF-029 (HU-029) · regla 31 · HU-014 · Criterio: **CA-HU-014-06** |
| Escenario | ESC-INV-CON-008 · Fallo de la consulta y reintento · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · transición de estados (Cargando → Error → Reintentar → Con resultados) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Procedimiento acordado con desarrollo para provocar el fallo **F1 · servicio caído (sin conexión)** y restablecerlo (ver [2.6](../2.6_Ambiente_de_pruebas.md)).<br>4. Herramientas de desarrollo del navegador abiertas en la pestaña **Red**. |
| Datos de entrada | Texto `monitor` con el fallo F1, servicio caído (D-008A), también para el primer reintento · Reintentar con el servicio activo (D-008B). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Con el servicio caído: aparece la indicación de carga y luego un mensaje de error con la opción de reintentar; **no** aparece el aviso de «sin coincidencias» ni tarjetas simuladas, y ninguna tarjeta se presenta como resultado de `monitor` (PA-08). El aviso no muestra un identificador de atención inventado (HU-029, RNF-008). Al pulsar Reintentar con el servicio aún caído, vuelve a aparecer el error con la opción de reintentar, sin «sin coincidencias». Al pulsar Reintentar con el servicio activo: aparece EQ-08 «Monitor Vista 24». |
| Postcondición | Servicio activo; inventario sin cambios. |
| Evidencia requerida | Captura del mensaje de error, de la pestaña Red con la solicitud fallida y del listado después de Reintentar. |
