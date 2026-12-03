# INV-EDI-012 · Rechazar la edición con sesión de rol usuario

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-012.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-012 |
| Nombre | Rechazar la edición con sesión de rol usuario |
| Descripción | Verificar que una persona con rol usuario no puede editar dispositivos y que el servicio rechaza la operación y conserva el registro. |
| Número de orden de ejecución | 12 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: CA-HU-016-08 |
| Escenario | ESC-INV-EDI-012 · Rol sin permiso de edición · Excepción |
| Origen del análisis | 1.3 · Tabla de decisión R3; regla 31; RNF-002 / CC-003 |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (rol usuario, R3) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con la cuenta de rol usuario `usuario.qa@devsys.test`.<br>3. Existe DEV-07 «Portátil Acer Aspire 5».<br>4. Disponible Postman con la operación de actualización de dispositivos que publique el equipo de desarrollo (ver [2.6](../2.6_Ambiente_de_pruebas.md)). |
| Datos de entrada | D-012: actualización de DEV-07 con Nombre = «Cambio no autorizado» enviada con la sesión de usuario (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | La aplicación no ofrece Editar en las tarjetas. El servicio rechaza la operación por falta de autorización. DEV-07 conserva el nombre «Portátil Acer Aspire 5». |
| Postcondición | DEV-07 sin cambios. |
| Evidencia requerida | Captura del inventario con la sesión de usuario; respuesta del servicio; captura de DEV-07. |
