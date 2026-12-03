# INV-ELI-006 · Rechazar la eliminación con sesión de soporte

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-ELI-006.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-ELI-006 |
| Nombre | Rechazar la eliminación con sesión de soporte |
| Descripción | Verificar que una persona de soporte no puede eliminar dispositivos y que el servicio rechaza la operación por falta de autorización. |
| Número de orden de ejecución | 7 |
| Requerimiento asociado | RF-017 · HU-017 · Criterio: CA-HU-017-05 |
| Escenario | ESC-INV-ELI-006 · Rol soporte sin permiso de eliminación · Excepción |
| Origen del análisis | 1.3 · Tabla de decisión R5; regla 25; RNF-002 / CC-003 |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R5: rol soporte) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado, con dispositivos y préstamos (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con la cuenta de soporte `soporte.qa@devsys.test`.<br>3. Existe DEV-15 «Tableta Lenovo Tab M10», serie `LNV-M10-0015`, sin préstamos.<br>4. Disponible Postman con la operación de eliminación de dispositivos que publique el equipo de desarrollo (ver [2.6](../2.6_Ambiente_de_pruebas.md)). |
| Datos de entrada | D-006: eliminación de DEV-15 enviada con la sesión de soporte (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | La aplicación no ofrece Eliminar a soporte (o, si lo ofrece, la operación se rechaza; ver PA-02). El servicio rechaza la solicitud por falta de autorización. DEV-15 sigue en el inventario. |
| Postcondición | DEV-15 sin cambios. |
| Evidencia requerida | Captura de la tarjeta con la sesión de soporte; respuesta del servicio; captura de DEV-15. |
