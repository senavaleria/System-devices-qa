# INV-ELI-004 · Impedir eliminar un dispositivo con préstamo vencido

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-ELI-004.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-ELI-004 |
| Nombre | Impedir eliminar un dispositivo con préstamo vencido |
| Descripción | Verificar que un dispositivo con un préstamo vencido no se puede eliminar y que el equipo y el préstamo se conservan. |
| Número de orden de ejecución | 5 |
| Requerimiento asociado | RF-017 · HU-017 · Criterio: CA-HU-017-03 |
| Escenario | ESC-INV-ELI-004 · Préstamo vencido · Excepción |
| Origen del análisis | 1.3 · Partición del historial: clase «vencido»; regla 26 |
| Tipo de prueba y técnica | Funcional · Caja negra · Partición del estado del préstamo (clase «vencido») |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado, con dispositivos y préstamos (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `admin.qa@devsys.test`.<br>3. Existe DEV-13 «Proyector BenQ MS560», serie `BNQ-MS5-0013`, con el préstamo PRE-02 en estado vencido. |
| Datos de entrada | D-004: DEV-13 con PRE-02 (vencido); acción Confirmar (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Se impide la eliminación y se explica que el equipo tiene préstamos asociados. DEV-13 sigue en el inventario y PRE-02 sigue vencido en su historial. |
| Postcondición | DEV-13 y PRE-02 sin cambios. |
| Evidencia requerida | Captura del mensaje; captura de DEV-13 y de su historial tras recargar. |
