# INV-ELI-008 · Mantener el foco en el diálogo y cancelar con Escape

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-ELI-008.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-ELI-008 |
| Nombre | Mantener el foco en el diálogo y cancelar con Escape |
| Descripción | Verificar que mientras el diálogo de eliminación está abierto el foco permanece dentro, que Escape cancela sin eliminar y que el foco vuelve al botón Eliminar que lo abrió. |
| Número de orden de ejecución | 2 |
| Requerimiento asociado | RF-017 · HU-017 · Criterio: CA-HU-017-06 · RNF-004 / CC-009 |
| Escenario | ESC-INV-ELI-008 · Confirmación accesible con teclado · Calidad |
| Origen del análisis | 1.2 · CA-HU-017-06; RNF-004 / CC-008, CC-009 |
| Tipo de prueba y técnica | No funcional · Caja negra · Recorrido de accesibilidad con teclado y lector; transición de estados del diálogo |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado, con dispositivos y préstamos (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `admin.qa@devsys.test`.<br>3. Lector de pantalla activo (NVDA o VoiceOver).<br>4. Existe DEV-11 «Cámara Canon EOS M50», sin préstamos. |
| Datos de entrada | D-008: DEV-11; teclas Tab (6 veces), Shift+Tab (6 veces) y Escape (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Al abrir el diálogo, el foco pasa a un control del diálogo y el lector lo anuncia como diálogo. Con Tab y Shift+Tab el foco recorre solo Confirmar, Cancelar y los controles del diálogo. Escape cierra el diálogo sin eliminar y el foco vuelve a Eliminar de DEV-11. |
| Postcondición | DEV-11 sin cambios. |
| Evidencia requerida | Grabación de pantalla con el foco visible; registro de teclas y anuncios del lector. |
