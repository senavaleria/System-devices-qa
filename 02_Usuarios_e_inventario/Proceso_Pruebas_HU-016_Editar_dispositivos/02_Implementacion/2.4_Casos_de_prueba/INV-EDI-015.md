# INV-EDI-015 · Completar la edición solo con teclado

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-015.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-015 |
| Nombre | Completar la edición solo con teclado |
| Descripción | Verificar que la edición se completa solo con teclado: todos los controles se alcanzan en orden lógico, el foco es visible, la advertencia de cambios sin guardar se responde con teclado y el guardado se hace sin ratón. |
| Número de orden de ejecución | 16 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: RNF-004 / CC-007 |
| Escenario | ESC-INV-EDI-015 · Operación con teclado · Calidad |
| Origen del análisis | 1.2 · RNF-004 / CC-007; CA-HU-016-06 (advertencia operable) |
| Tipo de prueba y técnica | No funcional (accesibilidad) · Caja negra · Recorrido con teclado: alcance, orden, foco visible, sin trampas |
| Prioridad | Media |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. Ratón desconectado o sin usar.<br>4. Existe DEV-09 «Proyector ViewSonic PA503S», serie `VSN-PA5-0009`. |
| Datos de entrada | D-015A: Nombre vacío (para provocar el error). D-015B: Nombre = «Proyector ViewSonic PA503S sala 2» (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Con Tab se llega a Editar de DEV-09 y Enter abre el formulario. El foco recorre Nombre → Número de serie → Tipo → Marca → Guardar, siempre visible y sin quedar atrapado. El tipo se cambia con las flechas. Con el nombre vacío, Enter en Guardar muestra el error junto a Nombre. Al intentar salir con cambios, la advertencia se responde con Tab y Enter. Tras escribir D-015B y pulsar Enter en Guardar, se informa el guardado y DEV-09 muestra el nombre nuevo. |
| Postcondición | DEV-09 con el nombre de D-015B. |
| Evidencia requerida | Grabación de pantalla con el foco visible; registro de las teclas usadas. |
