# SCR-INV-REG-012 · Intentar registrar desde Inventario con perfil sin permiso

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [INV-REG-012](../2.4_Casos_de_prueba/INV-REG-012.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
|---|---|
| Caso y criterios | INV-REG-012 · CA-HU-015-06 · RNF-002 · RNF-003 |
| Antes de empezar | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Inventario y formulario operativos para los perfiles autorizados. Ver [2.6](../2.6_Ambiente_de_pruebas.md). |
| [D-012](../2.3_Datos_de_prueba.md) | U15 · Interfaz · nombre **Aula 012** · serie **QA15012** · tipo **Portátil** · marca **NubiaQA** |

| N.º | Tipo | Acción o punto de control | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Restaurar B0 en la instancia reservada. | Datos restaurados antes del intento. |
| 2 | Verificación | Anotar el inventario completo y el total de préstamos. | Solo Sala base, monitor FaroQA disponible, serie QA15000. Conservar referencia interna. Cero préstamos. |
| 3 | Verificación | Confirmar el contexto del intento. | U15 con el rol descrito en 2.3. |
| 4 | Paso | Abrir Inventario como U15. | Inventario accesible con el perfil sin permiso. |
| 5 | Verificación | Localizar la acción de registro. | Si no se ofrece o está deshabilitada, registrar qué ocurrió y continuar en el paso 9. |
| 6 | Paso | Si la acción está habilitada, intentar abrir el formulario. | Si el acceso se deniega, registrar cómo se indicó y continuar en el paso 9. |
| 7 | Paso | Si el formulario se muestra, completarlo con D-012. | Datos válidos preparados. Si guardar está deshabilitado, registrarlo y continuar en el paso 9. |
| 8 | Paso | Si permite el envío, intentar guardar una vez. | Se deniega el alta. No aparece confirmación de éxito. Continuar en el paso 9. |
| 9 | Verificación | Volver a consultar el inventario sin filtros desde el contexto de control. | Se conserva solo QA15000 con la misma referencia, nombre, tipo, marca y disponibilidad de B0. |
| 10 | Verificación | Consultar el total de préstamos en la instancia de QA. | Cero préstamos. |

**Estado final previsto.** B0 intacto. Solo existe el monitor QA15000 con sus datos originales y cero préstamos.

**Evidencia prevista.** Acciones disponibles para U15 y eventual denegación. Inventario y total de préstamos antes y después.

Al ejecutar, anotar el estado, el primer paso divergente o bloqueo y la referencia de la evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Después cerrar el contexto de prueba y restaurar B0.
