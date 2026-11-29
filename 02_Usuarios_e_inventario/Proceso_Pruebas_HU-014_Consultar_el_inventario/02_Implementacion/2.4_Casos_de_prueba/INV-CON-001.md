# INV-CON-001 · Consultar el inventario sin iniciar sesión

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-001.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-001 |
| Nombre | Consultar el inventario sin iniciar sesión |
| Descripción | Verificar que la pantalla Inventario muestra las tarjetas de los equipos con su disponibilidad a una persona sin sesión, sin pedirle autenticarse. |
| Número de orden de ejecución | 1 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · HU-014 · Criterio: **CA-HU-014-01** |
| Escenario | ESC-INV-CON-001 · Consulta pública sin sesión · Básico |
| Tipo de prueba y técnica | Funcional · Caja negra · partición de equivalencia (clase «sin sesión») |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**. |
| Datos de entrada | Ninguna búsqueda ni filtro (D-001). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Se muestran 9 tarjetas (EQ-01 a EQ-09), cada una con sus datos y su disponibilidad: 7 «Disponible» y 2 «No disponible» (EQ-02 y EQ-07). En ningún momento se pide iniciar sesión. |
| Postcondición | Inventario sin cambios; sigue sin sesión iniciada. |
| Evidencia requerida | Captura de la pantalla Inventario con las 9 tarjetas. |
