# INV-EDI-005 · Guardar un cambio conservando la serie propia del dispositivo

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-005.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-005 |
| Nombre | Guardar un cambio conservando la serie propia del dispositivo |
| Descripción | Verificar que al editar otro dato sin tocar la serie, el sistema no rechaza la serie del propio equipo como si perteneciera a otro. |
| Número de orden de ejecución | 5 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-03 |
| Escenario | ESC-INV-EDI-005 · Serie propia sin cambio no se considera duplicada · Alterno |
| Origen del análisis | 1.3 · Límite de RN-001: serie igual a la del propio equipo; interpretación provisional PA-02 |
| Tipo de prueba y técnica | Funcional · Caja negra · Valores límite de la regla de unicidad (misma serie del propio equipo); PA-02 |
| Prioridad | Media |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. Existe DEV-04 «Cámara Sony ZV-E10», serie `SNY-ZVE-0004`. |
| Datos de entrada | D-005: Nombre = «Cámara Sony ZV-E10 kit»; serie `SNY-ZVE-0004` sin modificar (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El guardado se acepta sin error en el campo de serie. DEV-04 muestra el nombre nuevo y la misma serie. |
| Postcondición | DEV-04 queda con el nombre «Cámara Sony ZV-E10 kit». |
| Evidencia requerida | Captura del formulario tras guardar y de DEV-04 tras recargar. |
