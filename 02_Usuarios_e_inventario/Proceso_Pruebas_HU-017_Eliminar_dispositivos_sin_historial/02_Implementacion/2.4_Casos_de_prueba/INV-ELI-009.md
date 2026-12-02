# INV-ELI-009 · Conservar la eliminación y los rechazos tras reiniciar el servicio

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-ELI-009.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-ELI-009 |
| Nombre | Conservar la eliminación y los rechazos tras reiniciar el servicio |
| Descripción | Verificar que la eliminación aceptada se mantiene y el rechazo no modifica el equipo ni sus préstamos después de reiniciar el servicio. |
| Número de orden de ejecución | 11 |
| Requerimiento asociado | RF-017 · HU-017 · Criterio: RNF-003 / CC-004 |
| Escenario | ESC-INV-ELI-009 · Persistencia tras reinicio · Calidad |
| Origen del análisis | 1.2 · RNF-003 / CC-004 |
| Tipo de prueba y técnica | No funcional · Caja negra · Comparación antes / después del reinicio |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado, con dispositivos y préstamos (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `admin.qa@devsys.test`.<br>3. Existe DEV-16 «Monitor LG 24MK430H», serie `LGE-24M-0016`, sin préstamos.<br>4. DEV-14 tiene el préstamo devuelto PRE-03.<br>5. Permiso del responsable del ambiente para reiniciar el servicio. |
| Datos de entrada | D-009A: eliminar DEV-16 (aceptado). D-009B: intentar eliminar DEV-14 (rechazado) (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Después del reinicio, `LGE-24M-0016` no aparece en el inventario; DEV-14 sigue en el inventario y PRE-03 sigue en su historial como devuelto. |
| Postcondición | DEV-16 eliminado; DEV-14 y PRE-03 sin cambios. |
| Evidencia requerida | Capturas del inventario y del historial de DEV-14 antes y después; hora del reinicio. |
