# SCR-INV-HIS-006 · Consultar el historial en computador y móvil

[Índice de casos](../2.4_Casos_de_prueba/00_Indice_de_casos.md) · [Caso asociado](../2.4_Casos_de_prueba/INV-HIS-006.md) · [Matriz](../2.2_Matriz_de_trazabilidad.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Nombre | SCR-INV-HIS-006 |
| Descripción | Procedimiento manual comparativo para comprobar datos y controles en computador y móvil. |
| Caso asociado | INV-HIS-006 · RNF-005 |
| Antes de empezar | Confirmar PC-HIS-01, servicio disponible, acceso al Inventario como VIS-01 y recursos de pantalla. Identificar EQ-HIS-01 como Portátil Horizonte 14, serie ficticia FIC-HIS-0001. Usar D-006A/B; las dimensiones son configuraciones de prueba, no requisitos de corte. |

> Un paso = una acción. Cada verificación tiene un resultado esperado observable.

| N.º | Tipo (Paso / Verificación) | Paso o punto de verificación | Resultado esperado |
|---:|---|---|---|
| 1 | Paso | Configurar la vista de computador en 1366 × 768. | La ventana queda en la configuración D-006A. |
| 2 | Paso | Abrir Inventario en la vista de computador. | Se presenta el inventario público. |
| 3 | Verificación | Identificar Portátil Horizonte 14 con serie FIC-HIS-0001. | El equipo que se consultará corresponde a EQ-HIS-01 y no a otro dispositivo. |
| 4 | Paso | Accionar el control disponible en el Inventario para consultar el historial de EQ-HIS-01. | Se presenta el historial del equipo seleccionado con ASG-HIS-01 y ASG-HIS-02 distinguibles. |
| 5 | Verificación | Recorrer todos los datos presentados en computador. | Cada valor mostrado de ambos registros se lee completo, sin cortes ni superposiciones. |
| 6 | Paso | Accionar, uno por uno, los controles disponibles para consultar o recorrer el historial que no modifiquen datos. | Cada control responde conforme a la finalidad comunicada por la interfaz y permanece accesible; no se supone un nombre ni una acción no presentada. |
| 7 | Paso | Usar el control disponible para salir del historial. | Se vuelve al Inventario sin modificar EQ-HIS-01. |
| 8 | Paso | Configurar la vista móvil en 390 × 844. | La pantalla queda en la configuración D-006B. |
| 9 | Paso | Abrir Inventario en la vista móvil. | Se presenta el inventario público adaptado a la pantalla. |
| 10 | Verificación | Identificar Portátil Horizonte 14 con serie FIC-HIS-0001. | El equipo que se consultará corresponde a EQ-HIS-01 y no a otro dispositivo. |
| 11 | Paso | Accionar el control disponible en el Inventario para consultar el historial de EQ-HIS-01. | Se presenta el mismo historial con ASG-HIS-01 y ASG-HIS-02 distinguibles. |
| 12 | Verificación | Recorrer todos los datos presentados en móvil. | Cada valor mostrado de ambos registros se lee completo, sin cortes ni superposiciones. |
| 13 | Paso | Accionar, uno por uno, los controles disponibles para consultar o recorrer el historial que no modifiquen datos. | Cada control puede utilizarse realmente y responde conforme a la finalidad comunicada por la interfaz; ninguno queda oculto, superpuesto o cortado. |
| 14 | Verificación | Comparar datos y acciones disponibles en ambas vistas. | Computador y móvil permiten consultar los mismos registros y utilizar los controles equivalentes. |

**Estado final esperado:** EQ-HIS-01 y sus asignaciones permanecen sin cambios; quedan documentadas ambas configuraciones, los datos revisados y el uso efectivo de los controles disponibles.

**Al terminar:** registrar el estado (Pasó / Falló / Bloqueado), el primer paso divergente y la evidencia en [3.2 Registro de ejecución](../../03_Ejecucion/3.2_Registro_de_ejecucion.md).
