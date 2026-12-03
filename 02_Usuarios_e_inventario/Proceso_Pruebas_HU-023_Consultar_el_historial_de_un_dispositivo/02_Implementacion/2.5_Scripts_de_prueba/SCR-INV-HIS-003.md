# SCR-INV-HIS-003 · Consultar un equipo sin préstamos

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-HIS-003.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-HIS-003 |
| Descripción | Procedimiento manual para distinguir una consulta exitosa sin préstamos de un fallo. |
| Caso asociado | INV-HIS-003 · CA-HU-023-03 |
| Antes de empezar | Confirmar que EQ-HIS-03 existe sin asignaciones y que el servicio está disponible. Usar D-003. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Abrir Inventario sin sesión. | Se presenta el inventario público. |
| 2 | Paso | Seleccionar EQ-HIS-03. | El dispositivo sin préstamos queda identificado. |
| 3 | Paso | Abrir su historial. | La consulta termina sin fallo. |
| 4 | Verificación | Revisar el estado presentado. | Se informa un historial vacío de manera comprensible. |
| 5 | Verificación | Revisar si se presenta un error. | No aparece un estado de error. |
| 6 | Verificación | Revisar si aparecen asignaciones. | No se muestra ningún préstamo inventado. |

**Estado final esperado:** EQ-HIS-03 continúa Disponible y sin asignaciones.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
