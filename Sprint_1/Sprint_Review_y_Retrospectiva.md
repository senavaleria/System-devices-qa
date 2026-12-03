# Sprint Review y retrospectiva · Sprint 1 · Grupo 4

| Campo | Valor |
|---|---|
| Fecha | 03/12/2026 |
| Participantes | PO: instructor Carlos Navia · QA: Valeria Usuga, Juan David Bastidas, Yhojan Caro, Mariana Suarez |
| Objetivo del Sprint | Bancos de prueba trazables y revisados para HU-014, HU-015, HU-016, HU-017 y HU-023 |
| Estado de ejecución | No ejecutado: la entrega es el diseño de las pruebas |

## 1. Sprint Review

### Qué se entregó

| HU | Criterios cubiertos | Casos | Revisor (Grupo 3) | Estado |
|---|:-:|:-:|---|---|
| HU-014 Consultar el inventario | 7 / 7 | 15 | Mariana Uribe Muñoz | Revisado |
| HU-015 Registrar dispositivos | 6 / 6 | 19 | Diego Rojas | Revisado |
| HU-016 Editar dispositivos | 8 / 8 | 18 | Davier Quinto | Revisado |
| HU-017 Eliminar dispositivos sin historial | 6 / 6 | 11 | Davier Quinto | Revisado |
| HU-023 Consultar el historial de un dispositivo | 5 / 5 | 7 | Ismael Mira Correa | Revisado |
| **Total** | **32 / 32** | **70** | | |

### Cadena demostrada (HU-014)

Tablero, issue #2 → `CA-HU-014-06` → `ESC-INV-CON-008` → `INV-CON-008` → `D-008A` / `D-008B` → `SCR-INV-CON-008` → resultado esperado: mensaje de error con opción de reintentar, sin «sin coincidencias».

### Cambio surgido de la revisión

OBS-01 de la revisión de HU-014: con el servicio caído no hay respuesta, así que el aviso no puede mostrar un identificador de atención. Se agregó esa verificación en `SCR-INV-CON-008` (ver [2.7](../02_Usuarios_e_inventario/Proceso_Pruebas_HU-014_Consultar_el_inventario/02_Implementacion/2.7_Revision_por_pares.md)).

## 2. Retrospectiva

| Qué salió bien | Qué se puede mejorar |
|---|---|
| Plantillas y guía del equipo listas desde el primer día | La primera PR se fusionó antes de la revisión del grupo revisor |
| Ramas, PR y commits individuales: la autoría de cada uno es visible | Una PR usó «Closes» y cerró issues antes de cumplir la DoD |
| Preguntas al PO registradas con interpretación provisional | Las preguntas al PO quedaron sin respuesta durante el Sprint |

### Mejoras acordadas

| N.º | Mejora | Responsable | Momento para verificarla |
|---:|---|---|---|
| 1 | Fusionar solo cuando apruebe la persona designada por el grupo revisor y el 2.7 esté diligenciado | Valeria Usuga | Sprint Planning del siguiente Sprint |
| 2 | Usar «Refs #N» en commits y PR; cerrar las issues a mano al cumplir la DoD | Cada autor de HU | Daily Scrum |
| 3 | Llevar las preguntas PA al refinamiento antes de empezar a diseñar | Valeria Usuga | Refinamiento del Product Backlog |
