# INV-CON-005 · Combinar búsqueda con filtros de tipo, marca y disponibilidad

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-005.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-005 |
| Nombre | Combinar búsqueda con filtros de tipo, marca y disponibilidad |
| Descripción | Verificar que al combinar un texto con los filtros de tipo, marca y disponibilidad solo aparecen las tarjetas que cumplen todas las condiciones, tanto con «Disponible» como con «No disponible». |
| Número de orden de ejecución | 5 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · reglas 28 y 30 · HU-014 · Criterio: **CA-HU-014-03** |
| Escenario | ESC-INV-CON-005 · Combinación de texto, tipo, marca y disponibilidad · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · tabla de decisión (R1 a R5 de [1.3](../../01_Preparacion/1.3_Tipos_y_tecnicas_de_prueba.md)) y partición del filtro de disponibilidad |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**. |
| Datos de entrada | Texto `atlas` · Tipo `Portátil` · Marca `Lumexa` · Disponibilidad `Disponible` (D-005A); luego Disponibilidad `No disponible` (D-005B). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Con D-005A solo se muestra EQ-01 «Portátil Atlas 14»; no aparecen EQ-05 (R2), EQ-03 (R3), EQ-04 (R4) ni EQ-02 (R5). Con D-005B solo se muestra EQ-02 «Portátil Atlas 15». Al volver a Inventario sin condiciones, las 9 tarjetas conservan su disponibilidad original (regla 28). |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Captura del listado después de cada filtro y del listado final sin condiciones. |
