# INV-EDI-008 · Rechazar el guardado con nombre o serie vacíos

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-008.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-008 |
| Nombre | Rechazar el guardado con nombre o serie vacíos |
| Descripción | Verificar que al dejar vacío un dato obligatorio, el formulario muestra el error junto a ese campo y conserva los datos guardados. |
| Número de orden de ejecución | 8 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-05 |
| Escenario | ESC-INV-EDI-008 · Datos obligatorios vacíos · Excepción |
| Origen del análisis | 1.3 · Particiones de nombre y serie: clases inválidas «vacío» y «solo espacios»; regla 33 |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (un campo inválido por envío) y valor límite vacío / solo espacios |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. Existe DEV-06 «Enrutador TP-Link Archer AX10», serie `TPL-AX1-0006`, tipo enrutador. |
| Datos de entrada | D-008A: Nombre vacío. D-008B: Nombre = tres espacios. D-008C: Número de serie vacío. Un envío por dato; los demás campos sin modificar (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | En cada envío el formulario muestra un error junto al campo modificado (Nombre en D-008A y D-008B; Número de serie en D-008C) y no informa guardado. Tras recargar, DEV-06 conserva nombre y serie originales. |
| Postcondición | DEV-06 sin cambios. |
| Evidencia requerida | Una captura por envío con el error junto al campo; captura de DEV-06 tras recargar. |
