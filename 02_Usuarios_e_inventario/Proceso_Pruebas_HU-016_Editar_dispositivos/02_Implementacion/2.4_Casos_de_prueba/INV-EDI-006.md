# INV-EDI-006 · Rechazar la serie que ya usa otro dispositivo

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-006.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-006 |
| Nombre | Rechazar la serie que ya usa otro dispositivo |
| Descripción | Verificar que no se puede guardar en un dispositivo una serie que ya pertenece a otro, que el error aparece junto al campo de serie y que ambos registros se conservan. |
| Número de orden de ejecución | 6 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-03 |
| Escenario | ESC-INV-EDI-006 · Serie de otro dispositivo · Excepción |
| Origen del análisis | 1.3 · Partición de serie: clase inválida «usada por otro equipo»; RN-001 |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (clase inválida: serie usada por otro equipo) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. Existe DEV-05 «Monitor Samsung S24», serie `SMS-S24-0005`.<br>4. DEV-01 usa la serie `LNV-E14-0001`. |
| Datos de entrada | D-006: Número de serie de DEV-05 = `LNV-E14-0001` (serie de DEV-01) (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El guardado se rechaza y aparece un error junto al campo Número de serie que indica que la serie ya está en uso. Tras recargar, DEV-05 conserva `SMS-S24-0005` y DEV-01 conserva `LNV-E14-0001`; solo un equipo tiene esa serie. |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Captura del error junto al campo; capturas de DEV-05 y DEV-01 tras recargar. |
