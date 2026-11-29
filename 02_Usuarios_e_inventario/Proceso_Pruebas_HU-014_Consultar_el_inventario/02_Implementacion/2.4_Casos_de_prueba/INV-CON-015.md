# INV-CON-015 · Relacionar las respuestas de consulta con su atención en el servicio

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-015.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-015 |
| Nombre | Relacionar las respuestas de consulta con su atención en el servicio |
| Descripción | Verificar que cada respuesta del servicio, de éxito y de error, incluye identificador, versión del servicio y tiempo de atención; que el registro del servicio permite reconocer acción, resultado y duración; y que el aviso de error permite relacionarse con la atención mediante su identificador. |
| Número de orden de ejecución | 15 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · RNF-008 · HU-014 · Criterio: **RNF-008 / CC-014 · CC-015 (sobre CA-HU-014-06)** |
| Escenario | ESC-INV-CON-015 · Seguimiento de consultas exitosas y fallidas · Calidad |
| Tipo de prueba y técnica | No funcional (trazabilidad operativa) · Caja negra · inspección de respuestas y registros |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**.<br>4. Herramientas de desarrollo del navegador abiertas en la pestaña **Red**.<br>5. Acceso de lectura al **registro del servicio** (ver [2.6](../2.6_Ambiente_de_pruebas.md)).<br>6. Procedimiento acordado con desarrollo para provocar el fallo **F2 · el servicio responde con error** y restablecerlo (ver [2.6](../2.6_Ambiente_de_pruebas.md)). |
| Datos de entrada | `monitor` con el fallo F2, el servicio responde con error (D-015B) · Reintentar con el servicio activo (D-015A). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | La respuesta de error y la de éxito incluyen cada una **identificador, versión del servicio y tiempo de atención** (RNF-008). Con cada identificador, el registro del servicio muestra **acción, resultado y duración** (CC-014). El aviso de error en pantalla muestra el mismo identificador de su respuesta, de modo que se puede relacionar con la atención registrada (CC-015). No se suponen nombres de campos. |
| Postcondición | Servicio activo; inventario sin cambios. |
| Evidencia requerida | Captura de cada respuesta en la pestaña Red, de cada entrada del registro del servicio y del aviso de error. |
