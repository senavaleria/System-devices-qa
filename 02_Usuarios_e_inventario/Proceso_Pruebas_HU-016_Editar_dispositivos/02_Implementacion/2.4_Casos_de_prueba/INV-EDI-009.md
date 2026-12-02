# INV-EDI-009 · Rechazar un tipo no admitido

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-009.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-009 |
| Nombre | Rechazar un tipo no admitido |
| Descripción | Verificar que el sistema no acepta un tipo diferente de portátil, tableta, proyector, cámara, enrutador o monitor y no reemplaza el tipo guardado. |
| Número de orden de ejecución | 9 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-05 |
| Escenario | ESC-INV-EDI-009 · Tipo fuera de la lista admitida · Excepción |
| Origen del análisis | 1.3 · Partición de tipo: clase inválida «fuera de la lista»; regla 34 |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (clase inválida de tipo) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. Existe DEV-06 «Enrutador TP-Link Archer AX10», tipo enrutador.<br>4. Disponible Postman con la operación de actualización de dispositivos que publique el equipo de desarrollo (ver [2.6](../2.6_Ambiente_de_pruebas.md)). |
| Datos de entrada | D-009A: lista de opciones de Tipo en el formulario. D-009B: en el servicio, Tipo = «impresora» para DEV-06 (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | D-009A: el campo Tipo ofrece únicamente las seis opciones admitidas. D-009B: el servicio rechaza la solicitud e identifica el tipo como dato inválido. DEV-06 conserva el tipo enrutador. |
| Postcondición | DEV-06 sin cambios. |
| Evidencia requerida | Captura de la lista de tipos; respuesta del servicio; captura de DEV-06 tras recargar. |
