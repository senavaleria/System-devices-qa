# INV-REG-017 · Reconocer el error de nombre sin depender del color

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-017](../2.5_Scripts_de_prueba/SCR-INV-REG-017.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-017 |
| Nombre y acción | Reconocer el error de nombre sin depender del color |
| Objetivo | Comprobar que, al intentar guardar solo con el teclado y con el nombre vacío, el aviso identifica el campo Nombre en texto y el lector de pantalla lo comunica. El inventario y el total de préstamos conservan B0. |
| Orden de ejecución | 17 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-05 · RNF-003 · RNF-004 |
| Escenario | ESC-INV-REG-017 · Calidad |
| Tipo y técnica | Caja negra · Accesibilidad · Recorrido guiado |
| Prioridad | Media |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Teclado y lector de pantalla disponibles. B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-017](../2.3_Datos_de_prueba.md) · S15 · Teclado y lector · nombre **∅** · serie **QA15017** · tipo **Portátil** · marca **NubiaQA** (∅ indica ausencia de valor) |
| Resultado esperado | El error identifica el nombre en texto y es perceptible con lector de pantalla. |
| Postcondición antes de restaurar | B0 intacto. Solo existe el monitor QA15000 con sus datos originales y cero préstamos. |
| Evidencia requerida | Secuencia de foco y transcripción de los anuncios. Inventario y total de préstamos antes y después. |
