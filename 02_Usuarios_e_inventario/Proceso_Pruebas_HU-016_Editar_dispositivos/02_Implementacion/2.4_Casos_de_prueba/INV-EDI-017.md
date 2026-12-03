# INV-EDI-017 · Editar un dispositivo desde un teléfono móvil

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-017.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-017 |
| Nombre | Editar un dispositivo desde un teléfono móvil |
| Descripción | Verificar que el formulario de edición, sus errores y sus acciones se pueden leer y usar en un teléfono móvil. |
| Número de orden de ejecución | 15 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: RNF-005 / CC-010 |
| Escenario | ESC-INV-EDI-017 · Edición en pantalla móvil · Calidad |
| Origen del análisis | 1.2 · RNF-005 / CC-010 |
| Tipo de prueba y técnica | No funcional · Caja negra · Recorrido en computador y móvil |
| Prioridad | Media |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test` en un teléfono o en la vista móvil de 360 × 800 px del navegador.<br>3. Existe DEV-07 «Portátil Acer Aspire 5», serie `ACR-AS5-0007`. |
| Datos de entrada | D-017A: serie = `LNV-E14-0001` (para provocar el error). D-017B: Marca = «Acer Inc.» (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | En la pantalla móvil, los cuatro campos, el error de serie y los botones son visibles y legibles completos, sin desplazamiento horizontal. El guardado con D-017B se acepta y DEV-07 muestra la marca «Acer Inc.». |
| Postcondición | DEV-07 con marca «Acer Inc.». |
| Evidencia requerida | Capturas en móvil del formulario, del error y del resultado. |
