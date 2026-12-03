# INV-ELI-002 · Cancelar la eliminación desde el diálogo de confirmación

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-ELI-002.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-ELI-002 |
| Nombre | Cancelar la eliminación desde el diálogo de confirmación |
| Descripción | Verificar que cancelar en el diálogo de confirmación conserva el dispositivo sin cambios. |
| Número de orden de ejecución | 1 |
| Requerimiento asociado | RF-017 · HU-017 · Criterio: CA-HU-017-02 |
| Escenario | ESC-INV-ELI-002 · Cancelación · Alterno |
| Origen del análisis | 1.3 · Transición de estados del diálogo; regla 28 |
| Tipo de prueba y técnica | Funcional · Caja negra · Transición de estados (diálogo abierto → Cancelar) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado, con dispositivos y préstamos (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `admin.qa@devsys.test`.<br>3. Existe DEV-11 «Cámara Canon EOS M50», serie `CNN-M50-0011`, sin préstamos. |
| Datos de entrada | D-002: DEV-11; acción Cancelar (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El diálogo se cierra sin aviso de eliminación. En DevTools › Red no aparece una solicitud de eliminación. Tras recargar, DEV-11 sigue con sus datos y el total de dispositivos no cambia. |
| Postcondición | DEV-11 sin cambios. |
| Evidencia requerida | Captura del diálogo; captura de la pestaña Red; captura de DEV-11 tras recargar. |
