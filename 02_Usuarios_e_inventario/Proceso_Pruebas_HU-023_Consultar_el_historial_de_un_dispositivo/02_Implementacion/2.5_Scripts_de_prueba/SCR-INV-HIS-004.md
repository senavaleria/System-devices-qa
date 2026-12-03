# SCR-INV-HIS-004 · Informar un fallo de consulta

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-HIS-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-HIS-004 |
| Descripción | Procedimiento manual condicionado para comprobar la comunicación de un fallo sin confundirlo con historial vacío. |
| Caso asociado | INV-HIS-004 · CA-HU-023-04 |
| Antes de empezar | Confirmar PC-HIS-01 y D-004. Obtener el procedimiento autorizado de F-HIS-01, su restauración y el responsable que confirmará la recuperación. PA-08 continúa pendiente: si no existe un procedimiento seguro, reversible y autorizado, detenerse y registrar Bloqueado sin provocar el fallo. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

> **Regla de recuperación:** una vez aplicado F-HIS-01, ejecutar la restauración aunque una verificación falle o el recorrido se interrumpa. Si no puede completarse o confirmarse, suspender las pruebas que usan el ambiente, registrar el bloqueo e informar al responsable; no continuar en condiciones inseguras.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar que existen procedimientos autorizados para aplicar F-HIS-01 y restaurar el ambiente ante finalización normal, fallo o interrupción. | Ambos procedimientos y el responsable de recuperación están identificados; si falta alguno, el script termina como Bloqueado sin alterar el ambiente. |
| 2 | Paso | Abrir Inventario sin sesión. | Se presenta el inventario público. |
| 3 | Paso | Aplicar F-HIS-01 siguiendo únicamente el procedimiento autorizado. | El ambiente queda en la condición de fallo prevista, sin una técnica inventada por este script. |
| 4 | Paso | Abrir el historial de EQ-HIS-01. | La aplicación intenta la consulta bajo la condición de fallo. |
| 5 | Verificación | Revisar el estado presentado. | Se informa un error de consulta. |
| 6 | Verificación | Revisar si se presenta un historial vacío. | El fallo no se comunica como historial vacío. |
| 7 | Verificación | Revisar si aparecen registros inventados atribuidos a la consulta fallida. | No se presenta información inexistente como resultado obtenido correctamente. |
| 8 | Verificación | Revisar si aparece ASG-HIS-03 o cualquier registro de otro dispositivo. | No se muestra información de EQ-HIS-02 como historial de EQ-HIS-01. |
| 9 | Paso | Restaurar el ambiente mediante el procedimiento autorizado, independientemente del resultado de las verificaciones anteriores. | Se ejecuta la recuperación prevista sin agregar instrucciones técnicas no confirmadas. |
| 10 | Verificación | Confirmar con el responsable que finalizó F-HIS-01 y que la consulta normal vuelve a estar disponible. | El ambiente recupera su condición normal. Si no se confirma, se suspenden los casos afectados y este caso queda Bloqueado. |
| 11 | Verificación | Contrastar PC-HIS-01 después de la recuperación. | EQ-HIS-01 a 03 y ASG-HIS-01 a 03 conservan sus valores; si no coinciden, no se continúa con otras pruebas. |

**Estado final esperado:** Ambiente restaurado y PC-HIS-01 sin cambios, incluso si el caso falló o se interrumpió. Si la recuperación no puede confirmarse, las pruebas afectadas quedan suspendidas y el bloqueo se registra sin inventar un resultado. No se presupone mensaje literal ni opción de reintento.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
