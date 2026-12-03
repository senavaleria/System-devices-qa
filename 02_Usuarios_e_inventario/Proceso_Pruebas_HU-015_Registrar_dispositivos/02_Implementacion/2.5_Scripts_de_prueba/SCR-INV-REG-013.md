# SCR-INV-REG-013 · Solicitar al servicio el alta con perfil sin permiso

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [INV-REG-013](../2.4_Casos_de_prueba/INV-REG-013.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
|---|---|
| Caso y criterios | INV-REG-013 · CA-HU-015-06 · RNF-002 · RNF-003 |
| Antes de empezar | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Contrato de registro y cliente QA disponibles (PA-03). Ver [2.6](../2.6_Ambiente_de_pruebas.md). |
| [D-013](../2.3_Datos_de_prueba.md) | U15 · Servicio · nombre **Aula 013** · serie **QA15013** · tipo **Portátil** · marca **NubiaQA** |

| N.º | Tipo | Acción o punto de control | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Restaurar B0 en la instancia reservada. | Datos restaurados antes del intento. |
| 2 | Verificación | Anotar el inventario completo y el total de préstamos. | Solo Sala base, monitor FaroQA disponible, serie QA15000. Conservar referencia interna. Cero préstamos. |
| 3 | Verificación | Confirmar el contexto del intento. | U15 con el rol descrito en 2.3. |
| 4 | Paso | Preparar la operación de registro documentada con D-013. | Los cuatro campos son válidos y la serie es nueva. |
| 5 | Paso | Enviar una sola solicitud desde el cliente de QA. | El servicio responde al intento. |
| 6 | Verificación | Comprobar el motivo de rechazo en la respuesta. | El servicio deniega el registro al perfil U15. Una caída del servicio o un error ajeno a la condición no demuestra el rechazo esperado. |
| 7 | Verificación | Volver a consultar el inventario sin filtros desde el contexto de control. | Se conserva solo QA15000 con la misma referencia, nombre, tipo, marca y disponibilidad de B0. |
| 8 | Verificación | Consultar el total de préstamos en la instancia de QA. | Cero préstamos. |

**Estado final previsto.** B0 intacto. Solo existe el monitor QA15000 con sus datos originales y cero préstamos.

**Evidencia prevista.** Respuesta y contexto del cliente sin credenciales. Inventario y total de préstamos antes y después.

Al ejecutar, anotar el estado, el primer paso divergente o bloqueo y la referencia de la evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Después cerrar el contexto de prueba y restaurar B0.
