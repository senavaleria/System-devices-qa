# INV-ELI-010 · Confirmar la eliminación desde un teléfono móvil

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-ELI-010.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-ELI-010 |
| Nombre | Confirmar la eliminación desde un teléfono móvil |
| Descripción | Verificar que la solicitud de confirmación y sus acciones se pueden leer y usar en un teléfono móvil. |
| Número de orden de ejecución | 10 |
| Requerimiento asociado | RF-017 · HU-017 · Criterio: RNF-005 / CC-010 |
| Escenario | ESC-INV-ELI-010 · Confirmación en pantalla móvil · Calidad |
| Origen del análisis | 1.2 · RNF-005 / CC-010 |
| Tipo de prueba y técnica | No funcional · Caja negra · Recorrido en computador y móvil |
| Prioridad | Media |
| Precondición | 1. Punto de control de datos del ambiente restaurado, con dispositivos y préstamos (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `admin.qa@devsys.test` en un teléfono o en la vista móvil de 360 × 800 px.<br>3. Existe DEV-17 «Cámara GoPro Hero 11», serie `GPR-H11-0017`, sin préstamos. |
| Datos de entrada | D-010: DEV-17; acción Confirmar (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El diálogo, el nombre del equipo y los botones Confirmar y Cancelar se ven completos, sin texto cortado ni desplazamiento horizontal. Tras Confirmar, `GPR-H11-0017` no aparece en el inventario. |
| Postcondición | DEV-17 eliminado. |
| Evidencia requerida | Capturas en móvil del diálogo y del inventario después. |
