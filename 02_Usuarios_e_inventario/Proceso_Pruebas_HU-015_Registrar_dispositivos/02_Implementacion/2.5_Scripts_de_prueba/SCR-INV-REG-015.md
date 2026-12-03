# SCR-INV-REG-015 · Consultar el alta tras reiniciar el servicio

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [INV-REG-015](../2.4_Casos_de_prueba/INV-REG-015.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
|---|---|
| Caso y criterios | INV-REG-015 · CA-HU-015-01 · RNF-003 |
| Antes de empezar | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Ventana exclusiva de reinicio acordada con desarrollo. Ver [2.6](../2.6_Ambiente_de_pruebas.md). |
| [D-015](../2.3_Datos_de_prueba.md) | S15 · Interfaz y reinicio · nombre **Aula 015** · serie **QA15015** · tipo **Portátil** · marca **NubiaQA** |

| N.º | Tipo | Acción o punto de control | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Restaurar B0 en la instancia reservada. | Datos restaurados antes del intento. |
| 2 | Verificación | Anotar el inventario completo y el total de préstamos. | Solo Sala base, monitor FaroQA disponible, serie QA15000. Conservar referencia interna. Cero préstamos. |
| 3 | Verificación | Confirmar el contexto del intento. | S15 con el rol descrito en 2.3. |
| 4 | Paso | Abrir el formulario de registro desde Inventario. | Formulario disponible para S15. |
| 5 | Paso | Escribir Aula 015 en nombre. | Aula 015 figura en el control. |
| 6 | Paso | Escribir QA15015 en serie. | QA15015 figura en el control. |
| 7 | Paso | Elegir Portátil en tipo. | Portátil figura en el control. |
| 8 | Paso | Escribir NubiaQA en marca. | NubiaQA figura en el control. |
| 9 | Paso | Intentar guardar una vez. | Se acepta el alta. |
| 10 | Verificación | Volver a consultar el inventario sin filtros desde el contexto de control. | Dos registros. QA15000 conserva su referencia y sus datos. Un único equipo nuevo con Aula 015 · QA15015 · Portátil · NubiaQA · Disponible. |
| 11 | Verificación | Registrar el estado posterior al alta para compararlo tras el reinicio. | Referencia de QA15015, campos, disponibilidad de ambos equipos y cero préstamos. |
| 12 | Paso | Solicitar a desarrollo el reinicio exclusivo del servicio de QA. | Reinicio confirmado. Se conserva el almacenamiento sin restaurar B0 ni repetir el alta. |
| 13 | Verificación | Realizar una consulta nueva al servicio de QA cuando vuelva a estar disponible. | Se observa una respuesta posterior al reinicio. Si se muestra una vista anterior o en caché, registrar que falta evidencia de persistencia. |
| 14 | Verificación | Comparar el inventario de la respuesta nueva con el estado registrado en el paso 11. | Se conservan las referencias, los datos y la disponibilidad de los dos equipos. QA15015 aparece una sola vez. |
| 15 | Verificación | Consultar el total de préstamos en la instancia de QA. | Cero préstamos. |

**Estado final previsto.** Dos equipos disponibles, una sola coincidencia exacta de QA15015 y cero préstamos. QA15000 conserva su ficha.

**Evidencia prevista.** Ficha anterior y posterior al reinicio y constancia de reinicio. Inventario y total de préstamos antes y después.

Al ejecutar, anotar el estado, el primer paso divergente o bloqueo y la referencia de la evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Después cerrar el contexto de prueba y restaurar B0.
