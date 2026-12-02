# INV-ELI-003 · Impedir eliminar un dispositivo con préstamo activo

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-ELI-003.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-ELI-003 |
| Nombre | Impedir eliminar un dispositivo con préstamo activo |
| Descripción | Verificar que no se puede eliminar un dispositivo con un préstamo activo, que se explica la restricción y que el equipo y el préstamo se conservan. |
| Número de orden de ejecución | 4 |
| Requerimiento asociado | RF-017 · HU-017 · Criterio: CA-HU-017-03 |
| Escenario | ESC-INV-ELI-003 · Préstamo activo · Excepción |
| Origen del análisis | 1.3 · Partición del historial: clase «activo»; tabla de decisión R3; regla 26 |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R3: préstamo activo) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado, con dispositivos y préstamos (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `admin.qa@devsys.test`.<br>3. Existe DEV-12 «Enrutador TP-Link Archer C6», serie `TPL-AC6-0012`, con el préstamo PRE-01 en estado activo. |
| Datos de entrada | D-003: DEV-12 con PRE-01 (activo); acción Confirmar (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Se impide la eliminación y se explica que el equipo tiene préstamos asociados. DEV-12 sigue en el inventario como no disponible y PRE-01 sigue activo en su historial. |
| Postcondición | DEV-12 y PRE-01 sin cambios. |
| Evidencia requerida | Captura del mensaje de restricción; captura de DEV-12 y de su historial tras recargar. |
