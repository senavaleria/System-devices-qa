# INV-REG-015 · Consultar el alta tras reiniciar el servicio

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-015](../2.5_Scripts_de_prueba/SCR-INV-REG-015.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-015 |
| Nombre y acción | Consultar el alta tras reiniciar el servicio |
| Objetivo | Comprobar que el alta conserva los datos enviados y deja el equipo disponible sin iniciar un préstamo. |
| Orden de ejecución | 15 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-01 · RNF-003 |
| Escenario | ESC-INV-REG-015 · Calidad |
| Tipo y técnica | Caja negra · Persistencia · Transición de estados |
| Prioridad | Alta |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Ventana exclusiva de reinicio acordada con desarrollo. B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-015](../2.3_Datos_de_prueba.md) · S15 · Interfaz y reinicio · nombre **Aula 015** · serie **QA15015** · tipo **Portátil** · marca **NubiaQA** |
| Resultado esperado | El equipo sigue disponible con los mismos datos después del reinicio. Aula 015 · QA15015 · Portátil · NubiaQA · Disponible. |
| Postcondición antes de restaurar | Dos equipos disponibles, una sola coincidencia exacta de QA15015 y cero préstamos. QA15000 conserva su ficha. |
| Evidencia requerida | Ficha anterior y posterior al reinicio y constancia de reinicio. Inventario y total de préstamos antes y después. |
