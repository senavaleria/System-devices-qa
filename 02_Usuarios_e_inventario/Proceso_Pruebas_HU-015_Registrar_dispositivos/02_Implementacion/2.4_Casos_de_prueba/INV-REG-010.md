# INV-REG-010 · Intentar guardar sin tipo

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-010](../2.5_Scripts_de_prueba/SCR-INV-REG-010.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-010 |
| Nombre y acción | Intentar guardar sin tipo |
| Objetivo | Comprobar el rechazo sin altas parciales, sustituciones ni cambios en los préstamos. |
| Orden de ejecución | 10 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-05 · RNF-003 |
| Escenario | ESC-INV-REG-010 · Excepción |
| Tipo y técnica | Caja negra · Funcional · Partición de equivalencia |
| Prioridad | Alta |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Inventario y formulario operativos para los perfiles autorizados. B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-010](../2.3_Datos_de_prueba.md) · S15 · Interfaz · nombre **Aula 010** · serie **QA15010** · tipo **∅** · marca **NubiaQA** (∅ indica ausencia de valor) |
| Resultado esperado | Se identifica la falta de tipo. |
| Postcondición antes de restaurar | B0 intacto. Solo existe el monitor QA15000 con sus datos originales y cero préstamos. |
| Evidencia requerida | Formulario y resultado del intento. Inventario y total de préstamos antes y después. |
