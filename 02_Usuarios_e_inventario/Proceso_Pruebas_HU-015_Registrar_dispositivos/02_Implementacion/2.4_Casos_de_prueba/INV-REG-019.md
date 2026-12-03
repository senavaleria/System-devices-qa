# INV-REG-019 · Completar el registro en móvil

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-019](../2.5_Scripts_de_prueba/SCR-INV-REG-019.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-019 |
| Nombre y acción | Completar el registro en móvil |
| Objetivo | Comprobar que el alta conserva los datos enviados y deja el equipo disponible sin iniciar un préstamo. |
| Orden de ejecución | 19 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-01 · RNF-005 |
| Escenario | ESC-INV-REG-019 · Calidad |
| Tipo y técnica | Caja negra · Usabilidad · Recorrido por pantalla |
| Prioridad | Media |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Pantalla o emulador configurables. B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-019](../2.3_Datos_de_prueba.md) · S15 · 390 × 844 · nombre **Aula 019** · serie **QA15019** · tipo **Portátil** · marca **NubiaQA** |
| Resultado esperado | Campos, acción y confirmación se leen y usan en móvil. Aula 019 · QA15019 · Portátil · NubiaQA · Disponible. |
| Postcondición antes de restaurar | Dos equipos disponibles, una sola coincidencia exacta de QA15019 y cero préstamos. QA15000 conserva su ficha. |
| Evidencia requerida | Capturas del formulario y del resultado con dimensiones visibles. Inventario y total de préstamos antes y después. |
