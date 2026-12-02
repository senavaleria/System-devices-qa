# INV-EDI-003 · Abrir Editar con el mismo formulario de registro y los datos cargados

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-003.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-003 |
| Nombre | Abrir Editar con el mismo formulario de registro y los datos cargados |
| Descripción | Verificar que Editar usa el mismo formulario de registro (mismos campos y opciones de tipo) y presenta los datos registrados del dispositivo. |
| Número de orden de ejecución | 1 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-02 |
| Escenario | ESC-INV-EDI-003 · Formulario compartido con datos precargados · Alterno |
| Origen del análisis | 1.2 · CA-HU-016-02; regla 35 (crear y editar usan el mismo formulario) |
| Tipo de prueba y técnica | Funcional · Caja negra · Comparación contra el criterio (recorrido de interfaz) |
| Prioridad | Media |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. Existe DEV-04 «Cámara Sony ZV-E10», serie `SNY-ZVE-0004`, tipo cámara, marca Sony. |
| Datos de entrada | D-003: valores esperados de DEV-04 (nombre «Cámara Sony ZV-E10», serie `SNY-ZVE-0004`, tipo cámara, marca Sony) (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Ambos formularios muestran los campos Nombre, Número de serie, Tipo y Marca con las mismas etiquetas y las seis opciones de tipo. En Editar los campos contienen exactamente los valores de D-003. Abrir y cerrar el formulario no crea ni modifica dispositivos. |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Captura del formulario de registro vacío y del formulario de edición de DEV-04. |
