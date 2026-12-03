# INV-REG-018 · Completar el registro en computador

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-018](../2.5_Scripts_de_prueba/SCR-INV-REG-018.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-018 |
| Nombre y acción | Completar el registro en computador |
| Objetivo | Comprobar que el alta conserva los datos enviados y deja el equipo disponible sin iniciar un préstamo. |
| Orden de ejecución | 18 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-01 · RNF-005 |
| Escenario | ESC-INV-REG-018 · Calidad |
| Tipo y técnica | Caja negra · Usabilidad · Recorrido por pantalla |
| Prioridad | Media |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Pantalla o emulador configurables. B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-018](../2.3_Datos_de_prueba.md) · S15 · 1366 × 768 · nombre **Aula 018** · serie **QA15018** · tipo **Portátil** · marca **NubiaQA** |
| Resultado esperado | Campos, acción y confirmación se leen y usan en computador. Aula 018 · QA15018 · Portátil · NubiaQA · Disponible. |
| Postcondición antes de restaurar | Dos equipos disponibles, una sola coincidencia exacta de QA15018 y cero préstamos. QA15000 conserva su ficha. |
| Evidencia requerida | Capturas del formulario y del resultado con dimensiones visibles. Inventario y total de préstamos antes y después. |
