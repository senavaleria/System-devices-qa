# INV-EDI-004 · Cambiar la serie por una no registrada

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-004.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-004 |
| Nombre | Cambiar la serie por una no registrada |
| Descripción | Verificar que se puede cambiar el número de serie por uno que no está registrado y la consulta posterior muestra la serie nueva. |
| Número de orden de ejecución | 4 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-01 |
| Escenario | ESC-INV-EDI-004 · Actualización válida de la serie a un valor libre · Alterno |
| Origen del análisis | 1.3 · Partición de serie: clase válida «no usada por otro equipo»; RN-001 |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (serie no registrada) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. Existe DEV-02 «Proyector Epson PowerLite X41», serie `EPS-X41-0002`.<br>4. Ningún dispositivo usa la serie `EPS-X41-0099`. |
| Datos de entrada | D-004: Número de serie = `EPS-X41-0099` (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El guardado se acepta. DEV-02 muestra la serie `EPS-X41-0099`; buscar `EPS-X41-0002` en el inventario no devuelve equipos; el total de dispositivos no cambia. |
| Postcondición | DEV-02 queda con la serie `EPS-X41-0099`. |
| Evidencia requerida | Capturas de DEV-02 antes y después; captura de la búsqueda por la serie anterior. |
