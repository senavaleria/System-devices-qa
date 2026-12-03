# INV-EDI-002 · Cambiar el tipo y quitar la marca con sesión de administrador

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-002.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-002 |
| Nombre | Cambiar el tipo y quitar la marca con sesión de administrador |
| Descripción | Verificar que un administrador puede cambiar el tipo por otro admitido y dejar la marca vacía, y que la consulta posterior refleja ambos cambios. |
| Número de orden de ejecución | 3 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-01 |
| Escenario | ESC-INV-EDI-002 · Actualización válida de tipo y marca opcional por administrador · Alterno |
| Origen del análisis | 1.3 · Partición: tipo dentro de la lista; marca opcional vacía (regla 33); rol administrador (R2) |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (tipo admitido; marca vacía como clase válida) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con la cuenta de administrador `admin.qa@devsys.test`.<br>3. Existe DEV-03 «Tableta Samsung Galaxy Tab A8», serie `SMS-TA8-0003`, tipo tableta, marca Samsung. |
| Datos de entrada | D-002: Tipo = monitor; Marca = (vacío); nombre y serie sin modificar (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El guardado se acepta sin errores. La consulta posterior de DEV-03 muestra tipo monitor y sin marca; nombre y serie `SMS-TA8-0003` iguales. |
| Postcondición | DEV-03 queda con tipo monitor y sin marca. |
| Evidencia requerida | Captura del formulario con la marca vacía; captura de DEV-03 tras recargar. |
