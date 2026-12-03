# INV-REG-001 · Registrar un portátil con todos los datos como soporte

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-001](../2.5_Scripts_de_prueba/SCR-INV-REG-001.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-001 |
| Nombre y acción | Registrar un portátil con todos los datos como soporte |
| Objetivo | Comprobar que el alta conserva los datos enviados y deja el equipo disponible sin iniciar un préstamo. |
| Orden de ejecución | 1 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-01 · CA-HU-015-03 |
| Escenario | ESC-INV-REG-001 · Básico |
| Tipo y técnica | Caja negra · Funcional · Partición de equivalencia |
| Prioridad | Alta |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Inventario y formulario operativos para los perfiles autorizados. B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-001](../2.3_Datos_de_prueba.md) · S15 · Interfaz · nombre **Aula 001** · serie **QA15001** · tipo **Portátil** · marca **NubiaQA** |
| Resultado esperado | Alta disponible de tipo portátil. Aula 001 · QA15001 · Portátil · NubiaQA · Disponible. |
| Postcondición antes de restaurar | Dos equipos disponibles, una sola coincidencia exacta de QA15001 y cero préstamos. QA15000 conserva su ficha. |
| Evidencia requerida | Formulario y resultado del intento. Inventario y total de préstamos antes y después. |
