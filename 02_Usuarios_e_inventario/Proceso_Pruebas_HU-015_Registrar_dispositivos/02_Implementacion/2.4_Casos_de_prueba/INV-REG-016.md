# INV-REG-016 · Registrar solo con teclado y controles identificados

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-016](../2.5_Scripts_de_prueba/SCR-INV-REG-016.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-016 |
| Nombre y acción | Registrar solo con teclado y controles identificados |
| Objetivo | Comprobar que el alta conserva los datos enviados y deja el equipo disponible sin iniciar un préstamo. |
| Orden de ejecución | 16 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-01 · RNF-004 |
| Escenario | ESC-INV-REG-016 · Calidad |
| Tipo y técnica | Caja negra · Accesibilidad · Recorrido guiado |
| Prioridad | Media |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Teclado y lector de pantalla disponibles. B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-016](../2.3_Datos_de_prueba.md) · S15 · Teclado · nombre **Aula 016** · serie **QA15016** · tipo **Portátil** · marca **NubiaQA** |
| Resultado esperado | Se completa el alta sin ratón. Cada control tiene nombre y foco visibles. Aula 016 · QA15016 · Portátil · NubiaQA · Disponible. |
| Postcondición antes de restaurar | Dos equipos disponibles, una sola coincidencia exacta de QA15016 y cero préstamos. QA15000 conserva su ficha. |
| Evidencia requerida | Secuencia de foco y transcripción de los anuncios. Inventario y total de préstamos antes y después. |
