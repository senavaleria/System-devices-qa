# INV-EDI-013 · Rechazar la edición sin sesión o con sesión inválida

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-013.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-013 |
| Nombre | Rechazar la edición sin sesión o con sesión inválida |
| Descripción | Verificar que sin una sesión vigente no se puede editar un dispositivo y el registro anterior se conserva. |
| Número de orden de ejecución | 13 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-08 |
| Escenario | ESC-INV-EDI-013 · Sin sesión vigente · Excepción |
| Origen del análisis | 1.3 · Tabla de decisión R4; RNF-002 / CC-003 |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (sin sesión, R4) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. No hay sesión iniciada en el navegador.<br>3. Existe DEV-07 «Portátil Acer Aspire 5».<br>4. Disponible Postman con la operación de actualización de dispositivos que publique el equipo de desarrollo (ver [2.6](../2.6_Ambiente_de_pruebas.md)). |
| Datos de entrada | D-013A: actualización de DEV-07 con Nombre «Sin sesión» enviada sin credenciales. D-013B: la misma solicitud con una credencial de sesión alterada (último carácter cambiado) (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | En ambos envíos el servicio rechaza la operación. Al abrir la edición de DEV-07 en el navegador sin sesión, la aplicación solicita iniciar sesión. DEV-07 conserva su nombre. |
| Postcondición | DEV-07 sin cambios. |
| Evidencia requerida | Respuestas del servicio de D-013A y D-013B; captura de la pantalla de ingreso; captura de DEV-07. |
