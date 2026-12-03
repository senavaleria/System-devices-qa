# INV-EDI-010 · Advertir al salir de la edición con cambios sin guardar

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-010.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-010 |
| Nombre | Advertir al salir de la edición con cambios sin guardar |
| Descripción | Verificar que al intentar abandonar la edición con cambios sin guardar se presenta una advertencia y esos cambios no quedan guardados. |
| Número de orden de ejecución | 10 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-06 |
| Escenario | ESC-INV-EDI-010 · Salida con cambios sin guardar · Alterno |
| Origen del análisis | 1.3 · Transición de estados del formulario; regla 37; PA-05 |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados (formulario sin cambios → con cambios → advertencia) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. Existe DEV-07 «Portátil Acer Aspire 5», serie `ACR-AS5-0007`. |
| Datos de entrada | D-010: Nombre = «Portátil Acer Aspire 5 cambio sin guardar» (no se guarda) (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Al seleccionar Inventario en el menú se muestra una advertencia de cambios sin guardar. Si se elige permanecer, el formulario conserva el texto escrito. Si se confirma salir, se abre el inventario y DEV-07 conserva el nombre «Portátil Acer Aspire 5». |
| Postcondición | DEV-07 sin cambios. |
| Evidencia requerida | Captura de la advertencia; captura del formulario tras permanecer; captura de DEV-07 tras salir. |
