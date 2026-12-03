# SCR-INV-HIS-001 · Consultar el historial público con y sin sesión

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-HIS-001.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-HIS-001 |
| Descripción | Procedimiento manual para comprobar el historial público con la clase visitante y la clase persona usuaria autenticada. |
| Caso asociado | INV-HIS-001 · CA-HU-023-01 |
| Antes de empezar | Confirmar PC-HIS-01, servicio disponible, acceso desde Inventario, navegador sin sesión y disponibilidad segura de USR-01. Confirmar también que se puede cerrar la sesión al terminar. Usar D-001A/B. |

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
| 12 | Paso | Cerrar la vista del historial. | Se vuelve a la pantalla desde la que se abrió. |
| 13 | Paso | Cerrar la sesión de USR-01 mediante el procedimiento disponible. | La sesión autenticada finaliza sin modificar los datos del equipo. |
| 14 | Verificación | Comprobar el estado de acceso después del cierre de sesión. | El navegador vuelve al estado VIS-01 y permite navegar como visitante sin sesión autenticada. |

**Estado final esperado:** EQ-HIS-01, ASG-HIS-01, ASG-HIS-02 y su disponibilidad permanecen sin cambios; USR-01 queda con la sesión cerrada y se recupera el estado VIS-01 para que cualquier caso pueda ejecutarse de manera independiente.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
