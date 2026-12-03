# SCR-INV-REG-001 · Registrar un portátil con todos los datos como soporte

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [INV-REG-001](../2.4_Casos_de_prueba/INV-REG-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
|---|---|
| Caso y criterios | INV-REG-001 · CA-HU-015-01 · CA-HU-015-03 |
| Antes de empezar | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Inventario y formulario operativos para los perfiles autorizados. Ver [2.6](../2.6_Ambiente_de_pruebas.md). |
| [D-001](../2.3_Datos_de_prueba.md) | S15 · Interfaz · nombre **Aula 001** · serie **QA15001** · tipo **Portátil** · marca **NubiaQA** |

| N.º | Tipo | Acción o punto de control | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Restaurar B0 en la instancia reservada. | Datos restaurados antes del intento. |
| 2 | Verificación | Anotar el inventario completo y el total de préstamos. | Solo Sala base, monitor FaroQA disponible, serie QA15000. Conservar referencia interna. Cero préstamos. |
| 3 | Verificación | Confirmar el contexto del intento. | S15 con el rol descrito en 2.3. |
| 4 | Paso | Abrir el formulario de registro desde Inventario. | Formulario disponible para S15. |
| 5 | Paso | Escribir Aula 001 en nombre. | Aula 001 figura en el control. |
| 6 | Paso | Escribir QA15001 en serie. | QA15001 figura en el control. |
| 7 | Paso | Elegir Portátil en tipo. | Portátil figura en el control. |
| 8 | Paso | Escribir NubiaQA en marca. | NubiaQA figura en el control. |
| 9 | Paso | Intentar guardar una vez. | Se acepta el alta. |
| 10 | Verificación | Volver a consultar el inventario sin filtros desde el contexto de control. | Dos registros. QA15000 conserva su referencia y sus datos. Un único equipo nuevo con Aula 001 · QA15001 · Portátil · NubiaQA · Disponible. |
| 11 | Verificación | Consultar el total de préstamos en la instancia de QA. | Cero préstamos. |

**Estado final previsto.** Dos equipos disponibles, una sola coincidencia exacta de QA15001 y cero préstamos. QA15000 conserva su ficha.

**Evidencia prevista.** Formulario y resultado del intento. Inventario y total de préstamos antes y después.

Al ejecutar, anotar el estado, el primer paso divergente o bloqueo y la referencia de la evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Después cerrar el contexto de prueba y restaurar B0.
