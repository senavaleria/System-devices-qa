# SCR-INV-HIS-001 · Consultar el historial público con y sin sesión

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-HIS-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-HIS-001 |
| Descripción | Procedimiento manual para comprobar el historial público con la clase visitante y la clase persona usuaria autenticada. |
| Caso asociado | INV-HIS-001 · CA-HU-023-01 |
| Antes de empezar | Confirmar PC-HIS-01, servicio disponible, acceso desde Inventario y disponibilidad segura de USR-01. Usar D-001A/B. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Verificación | Confirmar que el navegador no tiene sesión iniciada. | La condición corresponde a VIS-01. |
| 2 | Paso | Abrir Inventario. | Se presenta el inventario sin solicitar autenticación. |
| 3 | Paso | Abrir el historial asociado a EQ-HIS-01 mediante el control disponible. | Se presenta la consulta del equipo seleccionado. |
| 4 | Verificación | Revisar si se solicitó iniciar sesión. | No se exige autenticación al visitante. |
| 5 | Verificación | Contrastar el historial con D-001A. | Se distinguen un registro actual equivalente a ASG-HIS-01 y uno anterior equivalente a ASG-HIS-02. |
| 6 | Paso | Cerrar la vista del historial. | Se vuelve a la pantalla desde la que se abrió. |
| 7 | Paso | Iniciar sesión con USR-01 mediante el procedimiento disponible. | Se establece una sesión con la cuenta ficticia sin registrar credenciales en la evidencia. |
| 8 | Paso | Abrir Inventario. | Se presenta el inventario con la sesión iniciada. |
| 9 | Paso | Abrir nuevamente el historial de EQ-HIS-01. | Se presenta la consulta del mismo equipo. |
| 10 | Verificación | Contrastar el historial con D-001B. | Se distinguen los mismos registros públicos de D-001A. |
| 11 | Verificación | Comparar el alcance visible de ambas variantes. | Visitante y persona usuaria autenticada acceden al historial público del mismo equipo. |

**Estado final esperado:** EQ-HIS-01, ASG-HIS-01, ASG-HIS-02 y su disponibilidad permanecen sin cambios; USR-01 queda con sesión iniciada.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
