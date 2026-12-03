# INV-REG-002 · Registrar una tableta sin marca como administrador

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-002](../2.5_Scripts_de_prueba/SCR-INV-REG-002.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-002 |
| Nombre y acción | Registrar una tableta sin marca como administrador |
| Objetivo | Comprobar que el alta conserva los datos enviados y deja el equipo disponible sin iniciar un préstamo. |
| Orden de ejecución | 2 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-01 · CA-HU-015-02 · CA-HU-015-03 |
| Escenario | ESC-INV-REG-002 · Alterno |
| Tipo y técnica | Caja negra · Funcional · Partición de equivalencia |
| Prioridad | Alta |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Inventario y formulario operativos para los perfiles autorizados. B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-002](../2.3_Datos_de_prueba.md) · A15 · Interfaz · nombre **Aula 002** · serie **QA15002** · tipo **Tableta** · marca **∅** (∅ indica ausencia de valor) |
| Resultado esperado | Alta disponible de tipo tableta sin marca. Aula 002 · QA15002 · Tableta · sin marca asignada · Disponible. |
| Postcondición antes de restaurar | Dos equipos disponibles, una sola coincidencia exacta de QA15002 y cero préstamos. QA15000 conserva su ficha. |
| Evidencia requerida | Formulario y resultado del intento. Inventario y total de préstamos antes y después. |
