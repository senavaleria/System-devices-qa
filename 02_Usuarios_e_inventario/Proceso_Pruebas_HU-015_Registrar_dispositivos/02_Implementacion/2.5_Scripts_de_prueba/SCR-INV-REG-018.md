# SCR-INV-REG-018 · Completar el registro en computador

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [INV-REG-018](../2.4_Casos_de_prueba/INV-REG-018.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
|---|---|
| Caso y criterios | INV-REG-018 · CA-HU-015-01 · RNF-005 |
| Antes de empezar | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Pantalla o emulador configurables. Ver [2.6](../2.6_Ambiente_de_pruebas.md). |
| [D-018](../2.3_Datos_de_prueba.md) | S15 · 1366 × 768 · nombre **Aula 018** · serie **QA15018** · tipo **Portátil** · marca **NubiaQA** |

| N.º | Tipo | Acción o punto de control | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Restaurar B0 en la instancia reservada. | Datos restaurados antes del intento. |
| 2 | Verificación | Anotar el inventario completo y el total de préstamos. | Solo Sala base, monitor FaroQA disponible, serie QA15000. Conservar referencia interna. Cero préstamos. |
| 3 | Verificación | Confirmar el contexto del intento. | S15 con el rol descrito en 2.3. |
| 4 | Paso | Ajustar el área visible a 1366 × 768 píxeles CSS. | Dimensiones verificadas. Mantenerlas durante todo el recorrido. |
| 5 | Paso | Abrir el formulario de registro desde Inventario. | Formulario disponible para S15. |
| 6 | Verificación | Recorrer el formulario en el tamaño elegido. | Etiquetas y controles legibles, sin solapamientos ni recortes que impidan completar el alta. |
| 7 | Paso | Escribir Aula 018 en nombre. | Aula 018 figura en el control. El valor se lee completo. |
| 8 | Paso | Escribir QA15018 en serie. | QA15018 figura en el control. El valor se lee completo. |
| 9 | Paso | Elegir Portátil en tipo. | Portátil figura en el control. El valor se lee completo. |
| 10 | Paso | Escribir NubiaQA en marca. | NubiaQA figura en el control. El valor se lee completo. |
| 11 | Paso | Intentar guardar una vez. | Se acepta el alta. |
| 12 | Verificación | Comprobar cómo se comunica el resultado. | Se distingue el alta y se lee el resultado sin cambiar el tamaño ni perder controles. |
| 13 | Verificación | Volver a consultar el inventario sin filtros desde el contexto de control. | Dos registros. QA15000 conserva su referencia y sus datos. Un único equipo nuevo con Aula 018 · QA15018 · Portátil · NubiaQA · Disponible. |
| 14 | Verificación | Consultar el total de préstamos en la instancia de QA. | Cero préstamos. |

**Estado final previsto.** Dos equipos disponibles, una sola coincidencia exacta de QA15018 y cero préstamos. QA15000 conserva su ficha.

**Evidencia prevista.** Capturas del formulario y del resultado con dimensiones visibles. Inventario y total de préstamos antes y después.

Al ejecutar, anotar el estado, el primer paso divergente o bloqueo y la referencia de la evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Después cerrar el contexto de prueba y restaurar B0.
