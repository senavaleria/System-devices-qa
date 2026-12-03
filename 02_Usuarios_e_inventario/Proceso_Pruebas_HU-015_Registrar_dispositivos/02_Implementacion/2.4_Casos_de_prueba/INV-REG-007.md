# INV-REG-007 · Intentar registrar otro equipo con la serie existente

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-007](../2.5_Scripts_de_prueba/SCR-INV-REG-007.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-007 |
| Nombre y acción | Intentar registrar otro equipo con la serie existente |
| Objetivo | Comprobar el rechazo sin altas parciales, sustituciones ni cambios en los préstamos. |
| Orden de ejecución | 7 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-04 · RNF-003 · RN-001 |
| Escenario | ESC-INV-REG-007 · Excepción |
| Tipo y técnica | Caja negra · Funcional · Partición de equivalencia |
| Prioridad | Alta |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Inventario y formulario operativos para los perfiles autorizados. B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-007](../2.3_Datos_de_prueba.md) · S15 · Interfaz · nombre **Aula 007** · serie **QA15000** · tipo **Portátil** · marca **NubiaQA** |
| Resultado esperado | Se informa el duplicado. QA15000 conserva sus datos. |
| Postcondición antes de restaurar | B0 intacto. Solo existe el monitor QA15000 con sus datos originales y cero préstamos. |
| Evidencia requerida | Formulario y resultado del intento. Inventario y total de préstamos antes y después. |
