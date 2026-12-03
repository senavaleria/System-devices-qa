# Nomenclatura y codificación · HU-015 Registrar dispositivos

[Portada](README.md) · [Flujo metodológico](00_Flujo_metodologico.md)

**Versión 0.1 · Borrador · No ejecutado**

La [matriz](02_Implementacion/2.2_Matriz_de_trazabilidad.md) relaciona cada criterio con sus escenarios, casos, datos y scripts. Las corridas y las incidencias tendrán códigos propios cuando se registren.

## 1. Anatomía de un código de prueba

```text
   SCR - INV - REG - 001
    │     │     │     └── Consecutivo de tres dígitos desde 001
    │     │     └──────── Funcionalidad (3–4 letras)
    │     └────────────── Módulo (3 letras)
    └──────────────────── Tipo de artefacto
```

## 2. Códigos de los requisitos (vienen de la especificación)

| Prefijo | Significado | Formato |
|---|---|---|
| HU | Historia de usuario | `HU-NNN` |
| RF | Requisito funcional | `RF-NNN` |
| RN | Regla de negocio | `RN-NNN` |
| RNF | Requisito no funcional | `RNF-NNN` |
| CA | Criterio de aceptación | `CA-HU-NNN-NN` |
| CC | Criterio de calidad verificable | `CC-NNN` |

## 3. Códigos del banco de pruebas (los crea el equipo)

| Prefijo | Artefacto | Formato | Regla |
|---|---|---|---|
| ESC | Escenario | `ESC-INV-REG-NNN` | Distingue una condición y un resultado observable |
| *(sin prefijo)* | Caso de prueba | `INV-REG-NNN` | Un caso por escenario |
| SCR | Script | `SCR-INV-REG-NNN` | Un script por caso, mismo consecutivo |
| D | Dato de prueba | `D-NNN` o `D-NNNX` | Mismo número que el caso. La letra distingue variantes si las hay. |
| PA | Pregunta abierta al PO | `PA-NN` | Se resuelve en el refinamiento |
| C | Corrida de ejecución | `C-NNN` | Cada ejecución o reprueba es una corrida nueva |
| INC | Incidencia | `INC-INV-REG-NNN` | Consecutivo propio |

## 4. Códigos de esta historia

| Elemento | Valor |
|---|---|
| Módulo | `INV` · Inventario, módulo 02 Usuarios e inventario |
| Funcionalidad | `REG` · Registrar dispositivos |
| Prefijo resultante | `INV-REG`, asignado exclusivamente a HU-015 en la [guía del equipo](../../GUIA_EQUIPO.md) |
| Requisito y regla | `RF-015` · `RN-001` |
| Aceptación | `CA-HU-015-01` a `CA-HU-015-06` |
| Calidad | `RNF-002`, `RNF-003`, `RNF-004`, `RNF-005` |
| Consecutivos de diseño | `001` a `019`, compartidos por escenario, caso, dato y script |

Los códigos de datos y preguntas son locales a la historia. Al citarlos fuera de la carpeta, indicar la HU, por ejemplo `HU-015 · D-007`. El consecutivo de un caso puede diferir del número de criterio y un caso puede cubrir varios criterios.

## 5. Estados

| Registro | Estados |
|---|---|
| Artefacto | Borrador · Revisado · Aprobado · Obsoleto |
| Ejecución del caso | No ejecutado · Pasó · Falló · Bloqueado |
| Incidencia | Nuevo → Abierto → Asignado → Corregido → Verificado → Cerrado. También puede quedar en Rechazado, Diferido o Reabierto. |

## 6. Clasificación de escenarios

| Tipo | Significado |
|---|---|
| Básico (*happy path*) | Recorrido principal con datos válidos |
| Alterno | Variante válida del recorrido |
| Excepción (*error path*) | El sistema debe rechazar o informar un error |
| Calidad | Verifica una condición no funcional |

## 7. Nombres de archivos

| Patrón | Ejemplo |
|---|---|
| `<código>.md` por caso o script | `INV-REG-001.md`, `SCR-INV-REG-001.md` |
| Evidencia | `C-<corrida>_<caso>_paso<N>.png` |

## 8. Reglas de estabilidad

1. Conservar los códigos oficiales de la ficha.
2. Mantener los consecutivos de tres dígitos sin renumerar.
3. Marcar como *Obsoleto* un artefacto retirado y reservar su código.
4. Mantener un script por caso con el mismo consecutivo.
