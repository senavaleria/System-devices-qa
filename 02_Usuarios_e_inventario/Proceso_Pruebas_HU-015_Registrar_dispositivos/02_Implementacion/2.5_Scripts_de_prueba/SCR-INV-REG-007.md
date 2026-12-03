# SCR-INV-REG-007 · Intentar registrar otro equipo con la serie existente

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [INV-REG-007](../2.4_Casos_de_prueba/INV-REG-007.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
|---|---|
| Caso y criterios | INV-REG-007 · CA-HU-015-04 · RNF-003 |
| Antes de empezar | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Inventario y formulario operativos para los perfiles autorizados. Ver [2.6](../2.6_Ambiente_de_pruebas.md). |
| [D-007](../2.3_Datos_de_prueba.md) | S15 · Interfaz · nombre **Aula 007** · serie **QA15000** · tipo **Portátil** · marca **NubiaQA** |

| N.º | Tipo | Acción o punto de control | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Restaurar B0 en la instancia reservada. | Datos restaurados antes del intento. |
| 2 | Verificación | Anotar el inventario completo y el total de préstamos. | Solo Sala base, monitor FaroQA disponible, serie QA15000. Conservar referencia interna. Cero préstamos. |
| 3 | Verificación | Confirmar el contexto del intento. | S15 con el rol descrito en 2.3. |
| 4 | Paso | Abrir el formulario de registro desde Inventario. | Formulario disponible para S15. |
| 5 | Paso | Escribir Aula 007 en nombre. | Aula 007 figura en el control. |
| 6 | Paso | Escribir QA15000 en serie. | QA15000 figura en el control. |
| 7 | Paso | Elegir Portátil en tipo. | Portátil figura en el control. |
| 8 | Paso | Escribir NubiaQA en marca. | NubiaQA figura en el control. |
| 9 | Paso | Intentar guardar una vez. | No se confirma un alta. Si la validación impide enviar, inspeccionar el aviso del campo. |
| 10 | Verificación | Revisar el aviso de validación. | Se informa el duplicado. QA15000 conserva sus datos. |
| 11 | Verificación | Volver a consultar el inventario sin filtros desde el contexto de control. | Se conserva solo QA15000 con la misma referencia, nombre, tipo, marca y disponibilidad de B0. |
| 12 | Verificación | Consultar el total de préstamos en la instancia de QA. | Cero préstamos. |

**Estado final previsto.** B0 intacto. Solo existe el monitor QA15000 con sus datos originales y cero préstamos.

**Evidencia prevista.** Formulario y resultado del intento. Inventario y total de préstamos antes y después.

Al ejecutar, anotar el estado, el primer paso divergente o bloqueo y la referencia de la evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Después cerrar el contexto de prueba y restaurar B0.
