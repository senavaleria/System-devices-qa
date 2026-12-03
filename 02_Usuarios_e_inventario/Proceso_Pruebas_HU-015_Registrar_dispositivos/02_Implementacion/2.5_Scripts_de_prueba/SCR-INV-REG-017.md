# SCR-INV-REG-017 · Reconocer el error de nombre sin depender del color

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [INV-REG-017](../2.4_Casos_de_prueba/INV-REG-017.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
|---|---|
| Caso y criterios | INV-REG-017 · CA-HU-015-05 · RNF-003 · RNF-004 |
| Antes de empezar | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Teclado y lector de pantalla disponibles. Ver [2.6](../2.6_Ambiente_de_pruebas.md). |
| [D-017](../2.3_Datos_de_prueba.md) | S15 · Teclado y lector · nombre **∅** · serie **QA15017** · tipo **Portátil** · marca **NubiaQA** (∅ indica ausencia de valor) |

| N.º | Tipo | Acción o punto de control | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Restaurar B0 en la instancia reservada. | Datos restaurados antes del intento. |
| 2 | Verificación | Anotar el inventario completo y el total de préstamos. | Solo Sala base, monitor FaroQA disponible, serie QA15000. Conservar referencia interna. Cero préstamos. |
| 3 | Verificación | Confirmar el contexto del intento. | S15 con el rol descrito en 2.3. |
| 4 | Paso | Activar el lector de pantalla. | Se anuncian los controles al recibir foco. Usar solo teclado en el formulario. |
| 5 | Paso | Abrir el formulario de registro desde Inventario con teclado. | Formulario disponible para S15. |
| 6 | Verificación | Recorrer controles con Tab y Mayús+Tab. | Foco visible, orden comprensible y sin bloqueos. El lector identifica los cuatro campos y la acción de guardar. |
| 7 | Paso | Dejar nombre en blanco. | El campo queda sin valor. |
| 8 | Paso | Escribir QA15017 en serie. | QA15017 figura en el control. |
| 9 | Paso | Elegir Portátil en tipo. | Portátil figura en el control. |
| 10 | Paso | Escribir NubiaQA en marca. | NubiaQA figura en el control. |
| 11 | Paso | Activar guardar con el teclado. | No se confirma un alta. Si la validación impide enviar, inspeccionar el aviso del campo. |
| 12 | Verificación | Revisar el aviso de validación. | El error identifica el nombre en texto y es perceptible con lector de pantalla. Se reconoce el campo afectado sin usar el color y puede alcanzarse de nuevo con el teclado. |
| 13 | Verificación | Volver a consultar el inventario sin filtros desde el contexto de control. | Se conserva solo QA15000 con la misma referencia, nombre, tipo, marca y disponibilidad de B0. |
| 14 | Verificación | Consultar el total de préstamos en la instancia de QA. | Cero préstamos. |

**Estado final previsto.** B0 intacto. Solo existe el monitor QA15000 con sus datos originales y cero préstamos.

**Evidencia prevista.** Secuencia de foco y transcripción de los anuncios. Inventario y total de préstamos antes y después.

Al ejecutar, anotar el estado, el primer paso divergente o bloqueo y la referencia de la evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Después cerrar el contexto de prueba y restaurar B0.
