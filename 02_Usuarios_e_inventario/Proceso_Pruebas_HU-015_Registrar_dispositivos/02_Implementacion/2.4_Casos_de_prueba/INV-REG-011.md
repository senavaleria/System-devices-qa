# INV-REG-011 · Enviar un tipo fuera del catálogo

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-011](../2.5_Scripts_de_prueba/SCR-INV-REG-011.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-011 |
| Nombre y acción | Enviar un tipo fuera del catálogo |
| Objetivo | Comprobar el rechazo sin altas parciales, sustituciones ni cambios en los préstamos. |
| Orden de ejecución | 11 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-03 · CA-HU-015-05 · RNF-003 |
| Escenario | ESC-INV-REG-011 · Excepción |
| Tipo y técnica | Caja negra · Funcional · Partición de equivalencia |
| Prioridad | Alta |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Contrato de registro y cliente QA disponibles (PA-03). B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-011](../2.3_Datos_de_prueba.md) · S15 · Servicio · nombre **Aula 011** · serie **QA15011** · tipo **Impresora** · marca **NubiaQA** |
| Resultado esperado | El servicio rechaza el tipo Impresora. |
| Postcondición antes de restaurar | B0 intacto. Solo existe el monitor QA15000 con sus datos originales y cero préstamos. |
| Evidencia requerida | Respuesta y contexto del cliente sin credenciales. Inventario y total de préstamos antes y después. |
