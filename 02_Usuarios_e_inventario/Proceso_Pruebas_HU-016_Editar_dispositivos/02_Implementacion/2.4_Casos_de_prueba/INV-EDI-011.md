# INV-EDI-011 · Informar el error al actualizar un dispositivo inexistente

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-011.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-011 |
| Nombre | Informar el error al actualizar un dispositivo inexistente |
| Descripción | Verificar que una solicitud para actualizar un dispositivo que no existe se rechaza con un error y no crea ni modifica ningún dispositivo. |
| Número de orden de ejecución | 11 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-07 |
| Escenario | ESC-INV-EDI-011 · Dispositivo inexistente · Excepción |
| Origen del análisis | 1.3 · Partición del identificador: clase inválida «no existe»; regla 35 |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (identificador inexistente) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. El identificador de D-011 no corresponde a ningún dispositivo (se comprueba en el inventario).<br>4. Disponible Postman con la operación de actualización de dispositivos que publique el equipo de desarrollo (ver [2.6](../2.6_Ambiente_de_pruebas.md)). |
| Datos de entrada | D-011: identificador inexistente = el mayor identificador del inventario + 1000; cuerpo: Nombre «Equipo fantasma», serie `FAN-000-9999`, tipo portátil (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El servicio informa el error de dispositivo inexistente. El total de dispositivos no cambia, no existe ningún equipo con la serie `FAN-000-9999` y los demás conservan sus datos. |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Respuesta del servicio; total de dispositivos antes y después; búsqueda por `FAN-000-9999`. |
