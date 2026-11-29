# INV-CON-014 · Consultar el inventario en computador y en móvil

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-CON-014.md)

**Estado del artefacto:** Borrador para revisión por pares · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-CON-014 |
| Nombre | Consultar el inventario en computador y en móvil |
| Descripción | Verificar que en un computador y en un teléfono móvil se leen las tarjetas y los mensajes y se usan la búsqueda, los filtros y las acciones, sin texto cortado ni acciones ocultas. |
| Número de orden de ejecución | 12 (ver el [índice de casos](00_Indice_de_casos.md)) |
| Requerimiento asociado | RF-014 · RNF-005 · HU-014 · Criterio: **RNF-005 / CC-010 (sobre CA-HU-014-01 y CA-HU-014-03)** |
| Escenario | ESC-INV-CON-014 · Adaptación a computador y móvil · Calidad |
| Tipo de prueba y técnica | No funcional (adaptación) · Caja negra · dos tamaños de pantalla |
| Prioridad | Media |
| Precondición | 1. Ambiente preparado y verificado (ver [2.6 Ambiente](../2.6_Ambiente_de_pruebas.md)); inventario restaurado al punto de control **PC-INV-01** (9 equipos de [2.3](../2.3_Datos_de_prueba.md)).<br>2. Navegador sin sesión iniciada en Device Systems.<br>3. Servicio de consulta de inventario **activo**.<br>4. Navegador de escritorio en 1366 × 768 y teléfono real o emulación de 390 × 844. |
| Datos de entrada | Texto `atlas` · Tipo `Portátil` · Marca `Lumexa` · Disponibilidad `Disponible`, en computador (D-014A) y en móvil (D-014B). Ver [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | En los dos tamaños se leen las tarjetas y los mensajes, y se usan la búsqueda, los tres filtros y las acciones, **sin texto cortado ni acciones ocultas** (CC-010). Al final solo aparece EQ-01. |
| Postcondición | Inventario sin cambios. |
| Evidencia requerida | Una captura por tamaño de pantalla. |
