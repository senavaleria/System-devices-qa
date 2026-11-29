# INV-CON-002 · Buscar un equipo por parte de su nombre en minúsculas

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-002.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-002 |
| Nombre | Buscar un equipo por parte de su nombre en minúsculas |
| Descripción | Verificar que al escribir una parte del nombre en minúsculas se muestra el equipo cuyo nombre la contiene. |
| Número de orden de ejecución | 2 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · HU-014 · Criterio: **CA-HU-014-02** |
| Escenario | ESC-INV-CON-002 · Búsqueda parcial por nombre en minúsculas · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · partición de equivalencia (coincidencia en el nombre) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**. |
| Datos de entrada | Texto de búsqueda `faro` (D-002). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Solo se muestra la tarjeta de EQ-06 «Proyector Faro 300». |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Captura del campo de búsqueda con `faro` y del listado resultante. |
