# INV-EDI-001 · Editar el nombre de un dispositivo con sesión de soporte

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-001.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-001 |
| Nombre | Editar el nombre de un dispositivo con sesión de soporte |
| Descripción | Verificar que un integrante de soporte puede modificar el nombre de un dispositivo existente y que la consulta posterior del equipo muestra el dato nuevo sin alterar los demás. |
| Número de orden de ejecución | 2 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-01 |
| Escenario | ESC-INV-EDI-001 · Actualización válida del nombre por soporte · Básico |
| Origen del análisis | 1.3 · Partición: nombre válido no vacío; rol soporte (tabla de decisión R1) |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (clase válida de nombre) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con la cuenta de soporte `soporte.qa@devsys.test`.<br>3. Existe DEV-01 «Portátil Lenovo ThinkPad E14», serie `LNV-E14-0001`, tipo portátil, marca Lenovo. |
| Datos de entrada | D-001: Nombre = «Portátil Lenovo ThinkPad E14 Gen 2»; serie, tipo y marca sin modificar (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El guardado se acepta sin errores. Al consultar de nuevo el inventario, DEV-01 muestra el nombre «Portátil Lenovo ThinkPad E14 Gen 2», la serie `LNV-E14-0001`, el tipo portátil y la marca Lenovo. El total de dispositivos es el mismo que antes de editar. |
| Postcondición | DEV-01 queda con el nombre nuevo; el resto del inventario no cambia. |
| Evidencia requerida | Captura del formulario antes y después de guardar; captura de la tarjeta de DEV-01 tras recargar; total de dispositivos antes y después. |
