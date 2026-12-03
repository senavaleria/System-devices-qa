# SCR-INV-HIS-004 · Informar un fallo de consulta

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-HIS-004.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-HIS-004 |
| Descripción | Procedimiento manual condicionado para comprobar la comunicación de un fallo sin confundirlo con historial vacío. |
| Caso asociado | INV-HIS-004 · CA-HU-023-04 |
| Antes de empezar | Confirmar PC-HIS-01 y D-004. Obtener el procedimiento autorizado de F-HIS-01 y su restauración. Si PA-08 sigue sin resolver, detenerse y registrar Bloqueado. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar que existe un procedimiento autorizado para F-HIS-01. | El procedimiento está documentado por el responsable del ambiente; si no existe, el script termina como Bloqueado. |
| 2 | Paso | Abrir Inventario sin sesión. | Se presenta el inventario público. |
| 3 | Paso | Aplicar F-HIS-01 siguiendo únicamente el procedimiento autorizado. | El ambiente queda en la condición de fallo prevista, sin una técnica inventada por este script. |
| 4 | Paso | Abrir el historial de EQ-HIS-01. | La aplicación intenta la consulta bajo la condición de fallo. |
| 5 | Verificación | Revisar el estado presentado. | Se informa un error de consulta. |
| 6 | Verificación | Revisar si se presenta un historial vacío. | El fallo no se comunica como historial vacío. |
| 7 | Verificación | Revisar si aparecen registros inventados atribuidos a la consulta fallida. | No se presenta información inexistente como resultado obtenido correctamente. |
| 8 | Verificación | Revisar si aparece ASG-HIS-03 o cualquier registro de otro dispositivo. | No se muestra información de EQ-HIS-02 como historial de EQ-HIS-01. |
| 9 | Paso | Restaurar el ambiente mediante el procedimiento autorizado. | El responsable confirma que finalizó la condición F-HIS-01. |

**Estado final esperado:** Ambiente restaurado y PC-HIS-01 sin cambios. No se presupone mensaje literal ni opción de reintento.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
