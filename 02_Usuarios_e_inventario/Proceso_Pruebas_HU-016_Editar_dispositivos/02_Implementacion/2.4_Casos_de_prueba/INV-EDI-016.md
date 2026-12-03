# INV-EDI-016 · Usar la edición con lector de pantalla

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-016.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-016 |
| Nombre | Usar la edición con lector de pantalla |
| Descripción | Verificar que el lector de pantalla identifica los campos por su etiqueta y anuncia el error, la advertencia de cambios sin guardar y la confirmación del guardado. |
| Número de orden de ejecución | 17 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: RNF-004 / CC-008 |
| Escenario | ESC-INV-EDI-016 · Uso con lector de pantalla · Calidad |
| Origen del análisis | 1.2 · RNF-004 / CC-008 |
| Tipo de prueba y técnica | No funcional (accesibilidad) · Caja negra · Recorrido con lector de pantalla |
| Prioridad | Media |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. Lector de pantalla activo (NVDA en Windows o VoiceOver en macOS).<br>4. Existe DEV-08 «Tableta Apple iPad 9», serie `APL-IPD-0008`. |
| Datos de entrada | D-016A: Número de serie vacío (para provocar el error). D-016B: Marca = «Apple Inc.» (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Al enfocar cada campo el lector anuncia «Nombre», «Número de serie», «Tipo» y «Marca». Al guardar con la serie vacía anuncia el error asociado a Número de serie. Al intentar salir con cambios anuncia la advertencia. Tras restablecer la serie, escribir D-016B y guardar, anuncia el guardado. |
| Postcondición | DEV-08 con marca «Apple Inc.». |
| Evidencia requerida | Registro de los anuncios escuchados por paso; grabación con audio si es posible. |
