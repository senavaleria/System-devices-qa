# INV-CON-007 · Informar que no hay coincidencias sin mostrar un error

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-007.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-007 |
| Nombre | Informar que no hay coincidencias sin mostrar un error |
| Descripción | Verificar que cuando la consulta funciona pero ningún equipo cumple el texto, se informa que no hay coincidencias, sin datos simulados y sin confundirlo con un fallo. |
| Número de orden de ejecución | 7 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · RF-029 (HU-029) · regla 31 · HU-014 · Criterio: **CA-HU-014-05** |
| Escenario | ESC-INV-CON-007 · Sin coincidencias · Alterno |
| Tipo de prueba y técnica | Funcional · Caja negra · transición de estados (Cargando → Sin coincidencias) |
| Prioridad | Alta |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**. |
| Datos de entrada | Texto `zafiro` (D-007). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | No se muestra ninguna tarjeta. Aparece un aviso que dice que no hay coincidencias. No aparece un mensaje de error ni la opción de reintentar. |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Captura del aviso de «sin coincidencias». |
