# INV-HIS-001 · Consultar el historial público con y sin sesión

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-HIS-001.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-HIS-001 |
| Nombre | Consultar el historial público con y sin sesión |
| Descripción | Verificar que un visitante sin sesión y una persona usuaria autenticada pueden consultar el mismo historial público de un equipo identificable, sin exigir autenticación al visitante. |
| Número de orden de ejecución | 1 |
| Requerimiento asociado | RF-023 · HU-023 · Criterio: CA-HU-023-01 |
| Escenario | ESC-INV-HIS-001 · Consulta pública de un equipo con historial · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · partición de equivalencia por estado de sesión |
| Prioridad | Alta |
| Precondición | 1. Ambiente y PC-HIS-01 preparados según [2.6](../2.6_Ambiente_de_pruebas.md).<br>2. El navegador inicia como VIS-01, sin sesión autenticada.<br>3. Servicio disponible y acceso desde Inventario; otras rutas siguen pendientes de PA-02.<br>4. EQ-HIS-01 contiene ASG-HIS-01 y ASG-HIS-02.<br>5. USR-01 puede iniciar y cerrar una sesión ficticia sin exponer credenciales. |
| Datos de entrada | D-001A y D-001B de [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Sin sesión, se abre el historial público de EQ-HIS-01 sin pedir autenticación y se distinguen su asignación actual y anterior. Con USR-01 autenticada se consulta el mismo historial público. No se exigen campos, orden ni textos literales pendientes de PA-01 y PA-03. |
| Postcondición | EQ-HIS-01, sus asignaciones y su disponibilidad permanecen sin cambios. La sesión de USR-01 se cierra y el navegador vuelve al estado VIS-01 sin sesión, de modo que el caso no condiciona la ejecución de los demás. |
| Evidencia requerida | En una ejecución futura: captura del historial como visitante y como persona usuaria autenticada, sin incluir credenciales. |
