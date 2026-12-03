# INV-ELI-007 · Rechazar la eliminación con rol usuario o sin sesión

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-ELI-007.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-ELI-007 |
| Nombre | Rechazar la eliminación con rol usuario o sin sesión |
| Descripción | Verificar que sin una sesión vigente de administrador (rol usuario, sin sesión o sesión alterada) no se puede eliminar un dispositivo. |
| Número de orden de ejecución | 8 |
| Requerimiento asociado | RF-017 · HU-017 · Criterio: CA-HU-017-05 |
| Escenario | ESC-INV-ELI-007 · Rol usuario o sin sesión vigente · Excepción |
| Origen del análisis | 1.3 · Tabla de decisión R6; RNF-002 / CC-003 |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R6: usuario o sin sesión) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado, con dispositivos y préstamos (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Cuenta de rol usuario `usuario.qa@devsys.test` activa.<br>3. Existe DEV-15 «Tableta Lenovo Tab M10», serie `LNV-M10-0015`, sin préstamos.<br>4. Disponible Postman con la operación de eliminación de dispositivos que publique el equipo de desarrollo (ver [2.6](../2.6_Ambiente_de_pruebas.md)). |
| Datos de entrada | D-007A: eliminación de DEV-15 con la sesión de usuario. D-007B: sin credenciales. D-007C: con una credencial alterada (último carácter cambiado) (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | En los tres envíos el servicio rechaza la operación. Con la sesión de usuario la aplicación no ofrece Eliminar. DEV-15 sigue en el inventario. |
| Postcondición | DEV-15 sin cambios. |
| Evidencia requerida | Respuestas del servicio de D-007A, B y C; captura de la tarjeta con la sesión de usuario; captura de DEV-15. |
