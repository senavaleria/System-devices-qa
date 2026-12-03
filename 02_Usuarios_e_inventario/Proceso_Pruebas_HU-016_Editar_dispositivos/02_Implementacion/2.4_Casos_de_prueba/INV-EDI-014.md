# INV-EDI-014 · Conservar cambios aceptados y rechazados tras reiniciar el servicio

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-EDI-014.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-EDI-014 |
| Nombre | Conservar cambios aceptados y rechazados tras reiniciar el servicio |
| Descripción | Verificar que los cambios aceptados permanecen y los rechazados no aparecen después de reiniciar el servicio. |
| Número de orden de ejecución | 18 |
| Requerimiento asociado | RF-016 · HU-016 · Criterio: RNF-003 / CC-004 |
| Escenario | ESC-INV-EDI-014 · Persistencia tras reinicio · Calidad |
| Origen del análisis | 1.2 · RNF-003 / CC-004 |
| Tipo de prueba y técnica | No funcional · Caja negra · Comparación antes / después del reinicio |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con `soporte.qa@devsys.test`.<br>3. Existe DEV-08 «Tableta Apple iPad 9», serie `APL-IPD-0008`.<br>4. Existe DEV-09 «Proyector ViewSonic PA503S», serie `VSN-PA5-0009`.<br>5. Permiso del responsable del ambiente para reiniciar el servicio. |
| Datos de entrada | D-014A: Nombre de DEV-08 = «Tableta Apple iPad 9 64 GB» (aceptado). D-014B: serie de DEV-09 = `APL-IPD-0008` (rechazado por duplicada) (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | Antes y después del reinicio: DEV-08 tiene el nombre «Tableta Apple iPad 9 64 GB»; DEV-09 conserva la serie `VSN-PA5-0009`. |
| Postcondición | DEV-08 con nombre nuevo; DEV-09 sin cambios. |
| Evidencia requerida | Capturas de DEV-08 y DEV-09 antes y después del reinicio; constancia del reinicio (hora). |
