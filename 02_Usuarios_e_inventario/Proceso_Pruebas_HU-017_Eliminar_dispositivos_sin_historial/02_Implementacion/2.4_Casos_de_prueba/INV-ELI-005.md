# INV-ELI-005 · Impedir eliminar un dispositivo disponible con préstamos devueltos

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-ELI-005.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-ELI-005 |
| Nombre | Impedir eliminar un dispositivo disponible con préstamos devueltos |
| Descripción | Verificar que un equipo disponible que solo tiene préstamos devueltos no se puede eliminar, que se informa el motivo y que se conserva su historial. |
| Número de orden de ejecución | 6 |
| Requerimiento asociado | RF-017 · HU-017 · Criterio: CA-HU-017-04 |
| Escenario | ESC-INV-ELI-005 · Solo historial de préstamos devueltos · Excepción |
| Origen del análisis | 1.3 · Tabla de decisión R4; reglas 26 y 27 («disponible» no equivale a «sin historial») |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición del estado del préstamo (clase «devuelto») y tabla de decisión R4 |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado, con dispositivos y préstamos (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `admin.qa@devsys.test`.<br>3. Existe DEV-14 «Portátil HP 240 G8», serie `HPP-240-0014`, disponible, con el préstamo PRE-03 en estado devuelto y ningún otro préstamo. |
| Datos de entrada | D-005: DEV-14 con PRE-03 (devuelto); acción Confirmar (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Se impide la eliminación y se informa que el equipo tiene historial de préstamos. DEV-14 sigue en el inventario como disponible y PRE-03 sigue en su historial con estado devuelto. |
| Postcondición | DEV-14 y PRE-03 sin cambios. |
| Evidencia requerida | Captura del mensaje; captura de DEV-14 disponible y de su historial tras recargar. |
