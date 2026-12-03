# SCR-INV-REG-002 · Registrar una tableta sin marca como administrador

[Índice](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [INV-REG-002](../2.4_Casos_de_prueba/INV-REG-002.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Borrador · No ejecutado**

| Elemento | Contenido |
|---|---|
| Caso y criterios | INV-REG-002 · CA-HU-015-01 · CA-HU-015-02 · CA-HU-015-03 |
| Antes de empezar | Instancia QA aislada, B0 restaurable y consulta independiente del inventario y de préstamos. Inventario y formulario operativos para los perfiles autorizados. Ver [2.6](../2.6_Ambiente_de_pruebas.md). |
| [D-002](../2.3_Datos_de_prueba.md) | A15 · Interfaz · nombre **Aula 002** · serie **QA15002** · tipo **Tableta** · marca **∅** (∅ indica ausencia de valor) |

| N.º | Tipo | Acción o punto de control | Resultado esperado |
| --- | --- | --- | --- |
| 1 | Paso | Restaurar B0 en la instancia reservada. | Datos restaurados antes del intento. |
| 2 | Verificación | Anotar el inventario completo y el total de préstamos. | Solo Sala base, monitor FaroQA disponible, serie QA15000. Conservar referencia interna. Cero préstamos. |
| 3 | Verificación | Confirmar el contexto del intento. | A15 con el rol descrito en 2.3. |
| 4 | Paso | Abrir el formulario de registro desde Inventario. | Formulario disponible para A15. |
| 5 | Paso | Escribir Aula 002 en nombre. | Aula 002 figura en el control. |
| 6 | Paso | Escribir QA15002 en serie. | QA15002 figura en el control. |
| 7 | Paso | Elegir Tableta en tipo. | Tableta figura en el control. |
| 8 | Paso | Dejar marca en blanco. | El campo queda sin valor. |
| 9 | Paso | Intentar guardar una vez. | Se acepta el alta. |
| 10 | Verificación | Volver a consultar el inventario sin filtros desde el contexto de control. | Dos registros. QA15000 conserva su referencia y sus datos. Un único equipo nuevo con Aula 002 · QA15002 · Tableta · sin marca asignada · Disponible. |
| 11 | Verificación | Consultar el total de préstamos en la instancia de QA. | Cero préstamos. |

**Estado final previsto.** Dos equipos disponibles, una sola coincidencia exacta de QA15002 y cero préstamos. QA15000 conserva su ficha.

**Evidencia prevista.** Formulario y resultado del intento. Inventario y total de préstamos antes y después.

Al ejecutar, anotar el estado, el primer paso divergente o bloqueo y la referencia de la evidencia en [3.2](../../03_Ejecucion/3.2_Registro_de_ejecucion.md). Después cerrar el contexto de prueba y restaurar B0.
