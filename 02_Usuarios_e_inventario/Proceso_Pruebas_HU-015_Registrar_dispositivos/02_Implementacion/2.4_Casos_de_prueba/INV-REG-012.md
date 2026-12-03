# INV-REG-012 · Intentar registrar desde Inventario con perfil sin permiso

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-012](../2.5_Scripts_de_prueba/SCR-INV-REG-012.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-012 |
| Nombre y acción | Intentar registrar desde Inventario con perfil sin permiso |
| Objetivo | Comprobar el rechazo sin altas parciales, sustituciones ni cambios en los préstamos. |
| Orden de ejecución | 12 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-06 · RNF-002 · RNF-003 |
| Escenario | ESC-INV-REG-012 · Excepción |
| Tipo y técnica | Caja negra · Permisos · Tabla de decisión |
| Prioridad | Alta |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Inventario y formulario operativos para los perfiles autorizados. B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-012](../2.3_Datos_de_prueba.md) · U15 · Interfaz · nombre **Aula 012** · serie **QA15012** · tipo **Portátil** · marca **NubiaQA** |
| Resultado esperado | El perfil no puede completar el alta en Inventario. |
| Postcondición antes de restaurar | B0 intacto. Solo existe el monitor QA15000 con sus datos originales y cero préstamos. |
| Evidencia requerida | Acciones disponibles para U15 y eventual denegación. Inventario y total de préstamos antes y después. |
