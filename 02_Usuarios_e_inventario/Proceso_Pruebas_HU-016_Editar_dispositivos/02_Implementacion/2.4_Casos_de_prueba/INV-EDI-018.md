# INV-EDI-018 · Identificar la atención en las respuestas de edición

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-018.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-018 |
| Nombre | Identificar la atención en las respuestas de edición |
| Descripción | Verificar que cada respuesta de edición, aceptada o rechazada, incluye identificador, versión del servicio y tiempo de atención, y que el identificador se encuentra en el registro de operaciones con acción, resultado y duración. |
| Número de orden de ejecución | 14 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: RNF-008 / CC-014, CC-015 |
| Escenario | ESC-INV-EDI-018 · Seguimiento de la operación de edición · Calidad |
| Origen del análisis | 1.2 · RNF-008 / CC-014 y CC-015 (condición transversal) |
| Tipo de prueba y técnica | No funcional (trazabilidad operativa) · Caja negra · Inspección de respuestas y del registro de operaciones |
| Prioridad | Baja |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. DevTools abierto en la pestaña Red.<br>4. Acceso de lectura al registro de operaciones del servicio (ver [2.6](../2.6_Ambiente_de_pruebas.md)).<br>5. Existe DEV-04 «Cámara Sony ZV-E10», marca Sony. |
| Datos de entrada | D-018A: Marca de DEV-04 = «Sony Corp.» (aceptado). D-018B: serie de DEV-04 = `LNV-E14-0001` (rechazado) (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Ambas respuestas contienen identificador, versión del servicio y tiempo de atención. Cada identificador aparece en el registro de operaciones con la acción de edición, su resultado (aceptada / rechazada) y su duración. Si el aviso de error muestra un identificador, coincide con el de la respuesta rechazada. |
| Postcondición | DEV-04 con marca «Sony Corp.». |
| Evidencia requerida | Captura de las dos respuestas en Red; extracto del registro con ambos identificadores; captura del aviso de error. |
