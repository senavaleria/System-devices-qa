# INV-EDI-007 · Rechazar una actualización sin datos que modificar

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-007.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-007 |
| Nombre | Rechazar una actualización sin datos que modificar |
| Descripción | Verificar que una actualización que no contiene datos que modificar se rechaza e informa el problema, sin alterar el dispositivo. |
| Número de orden de ejecución | 7 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-04 |
| Escenario | ESC-INV-EDI-007 · Actualización vacía · Excepción |
| Origen del análisis | 1.3 · Partición de la solicitud: clase inválida «sin datos»; regla 36; PA-04 |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición de equivalencia (solicitud sin campos); PA-04 |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. Existe DEV-05 «Monitor Samsung S24», serie `SMS-S24-0005`, tipo monitor, marca Samsung.<br>4. Disponible Postman con la operación de actualización de dispositivos que publique el equipo de desarrollo (ver [2.6](../2.6_Ambiente_de_pruebas.md)). |
| Datos de entrada | D-007A: en la web, abrir Editar de DEV-05 y guardar sin cambiar nada. D-007B: en el servicio, solicitud de actualización de DEV-05 sin ningún campo (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | D-007A: la aplicación no presenta el envío como un guardado exitoso (informa que no hay cambios o no permite guardar; ver PA-04). D-007B: el servicio rechaza la solicitud e informa el problema. En ambos casos DEV-05 conserva sus datos. |
| Postcondición | DEV-05 sin cambios. |
| Evidencia requerida | Captura del formulario tras Guardar; respuesta completa del servicio en Postman; captura de DEV-05 tras recargar. |
