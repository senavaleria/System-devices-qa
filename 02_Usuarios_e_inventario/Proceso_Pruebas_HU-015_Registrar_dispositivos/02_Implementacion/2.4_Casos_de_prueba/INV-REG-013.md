# INV-REG-013 · Solicitar al servicio el alta con perfil sin permiso

[Índice](00_Indice_de_casos.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md) · [SCR-INV-REG-013](../2.5_Scripts_de_prueba/SCR-INV-REG-013.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
| --- | --- |
| Identificador | INV-REG-013 |
| Nombre y acción | Solicitar al servicio el alta con perfil sin permiso |
| Objetivo | Comprobar el rechazo sin altas parciales, sustituciones ni cambios en los préstamos. |
| Orden de ejecución | 13 |
| Requerimiento asociado | RF-015 · HU-015 · CA-HU-015-06 · RNF-002 · RNF-003 |
| Escenario | ESC-INV-REG-013 · Excepción |
| Tipo y técnica | Caja negra · Permisos · Tabla de decisión |
| Prioridad | Alta |
| Precondición | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Contrato de registro y cliente QA disponibles (PA-03). B0 contiene solo QA15000 disponible y cero préstamos. |
| Datos de entrada | [D-013](../2.3_Datos_de_prueba.md) · U15 · Servicio · nombre **Aula 013** · serie **QA15013** · tipo **Portátil** · marca **NubiaQA** |
| Resultado esperado | El servicio deniega el registro al perfil U15. |
| Postcondición antes de restaurar | B0 intacto. Solo existe el monitor QA15000 con sus datos originales y cero préstamos. |
| Evidencia requerida | Respuesta y contexto del cliente sin credenciales. Inventario y total de préstamos antes y después. |
