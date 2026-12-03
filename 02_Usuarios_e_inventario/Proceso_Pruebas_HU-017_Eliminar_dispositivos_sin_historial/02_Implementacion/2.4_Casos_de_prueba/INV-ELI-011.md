# INV-ELI-011 · Identificar la atención en las respuestas de eliminación

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-ELI-011.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-ELI-011 |
| Nombre | Identificar la atención en las respuestas de eliminación |
| Descripción | Verificar que cada respuesta de eliminación, aceptada o rechazada, incluye identificador, versión del servicio y tiempo de atención, y que el identificador se encuentra en el registro de operaciones con acción, resultado y duración. |
| Número de orden de ejecución | 9 |
| Requerimiento asociado | RF-017 · HU-017 · Criterio: RNF-008 / CC-014, CC-015 |
| Escenario | ESC-INV-ELI-011 · Seguimiento de la operación de eliminación · Calidad |
| Origen del análisis | 1.2 · RNF-008 / CC-014 y CC-015 (condición transversal) |
| Tipo de prueba y técnica | No funcional (trazabilidad operativa) · Caja negra · Inspección de respuestas y del registro de operaciones |
| Prioridad | Baja |
| Precondición | 1. Punto de control de datos del ambiente restaurado, con dispositivos y préstamos (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `admin.qa@devsys.test`.<br>3. DevTools abierto en la pestaña Red.<br>4. Acceso de lectura al registro de operaciones del servicio (ver [2.6](../2.6_Ambiente_de_pruebas.md)).<br>5. Existe DEV-18 «Proyector Optoma HD146X», serie `OPT-HD1-0018`, sin préstamos.<br>6. DEV-12 tiene el préstamo activo PRE-01. |
| Datos de entrada | D-011A: eliminar DEV-18 (aceptado). D-011B: intentar eliminar DEV-12 (rechazado por préstamo activo) (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Ambas respuestas contienen identificador, versión del servicio y tiempo de atención. Cada identificador aparece en el registro de operaciones con la acción de eliminación, su resultado (aceptada / rechazada) y su duración. Si el aviso de restricción muestra un identificador, coincide con el de la respuesta rechazada. |
| Postcondición | DEV-18 eliminado; DEV-12 y PRE-01 sin cambios. |
| Evidencia requerida | Captura de las dos respuestas en Red; extracto del registro con ambos identificadores; captura del aviso. |
