# INV-REG-008 · Intentar guardar sin nombre

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-008](../2.5_Scripts_de_prueba/SCR-INV-REG-008.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-008 |
| Nombre y acción | Intentar guardar sin nombre |
| Objetivo | Comprobar el rechazo sin altas parciales, sustituciones ni cambios en los préstamos. |
| Orden de ejecución | 8 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-05 · RNF-003 |
| Escenario | ESC-INV-REG-008 · Excepción |
| Tipo y técnica | Caja negra · Funcional · Partición de equivalencia |
| Prioridad | Alta |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Inventario y formulario operativos para los perfiles autorizados. B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-008](../2.3_Datos_de_prueba.md) · S15 · Interfaz · nombre **∅** · serie **QA15008** · tipo **Portátil** · marca **NubiaQA** (∅ indica ausencia de valor) |
| Resultado esperado | Se identifica la falta de nombre. |
| Postcondición antes de restaurar | B0 intacto. Solo existe el monitor QA15000 con sus datos originales y cero préstamos. |
| Evidencia requerida | Formulario y resultado del intento. Inventario y total de préstamos antes y después. |
