# INV-CON-012 · Usar la búsqueda y los filtros solo con teclado

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-012.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-012 |
| Nombre | Usar la búsqueda y los filtros solo con teclado |
| Descripción | Verificar que la búsqueda y los tres filtros se alcanzan y se usan solo con teclado, en orden lógico, con foco visible y sin trampas. |
| Número de orden de ejecución | 11 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · RNF-004 · HU-014 · Criterio: **RNF-004 / CC-007 (sobre CA-HU-014-03)** |
| Escenario | ESC-INV-CON-012 · Operación con teclado · Calidad |
| Tipo de prueba y técnica | No funcional (accesibilidad) · Caja negra · recorrido solo con teclado |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**.<br>4. No se usa el ratón ni la pantalla táctil durante el caso. |
| Datos de entrada | Texto `atlas` · Tipo `Portátil` · Marca `Lumexa` · Disponibilidad `Disponible` (D-012). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Con Tab se llega a la búsqueda y a los tres filtros en un orden lógico; el foco siempre es visible; los filtros se eligen con flechas, Enter o Espacio; se puede salir de cada control con Tab o Mayús+Tab. Al final solo se muestra EQ-01. |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Video corto o capturas del foco en cada control. |
