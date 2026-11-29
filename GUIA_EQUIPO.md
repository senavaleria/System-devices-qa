# Guía del equipo · Cómo trabajar tu HU en System-devices-qa

> 📌 **Lee esta guía completa antes de empezar.** La nota de esta evidencia es **individual**: cada persona diseña **solo su HU**, en **su propia rama** y con **su propia Pull Request (PR)**. Así el instructor puede ver qué hizo cada quien.

| Enlace | Para qué |
|---|---|
| [Repositorio](https://github.com/senavaleria/System-devices-qa) | Donde se guarda todo |
| [Tablero (GitHub Project)](https://github.com/users/senavaleria/projects/4) | Estado de cada tarea |
| [Ficha del equipo](00_Organizacion/Ficha_equipo_QA.md) | Roles y reparto de revisión del Grupo 5 |
| Ficha de las HU | `Historias_de_Usuario_Device_Systems.pdf` (Classroom) |
| Ejemplo y plantilla | `Ejemplo_Proceso_Pruebas_HU-001.zip` y `Plantilla_Proceso_Pruebas_HU-XXX.zip` (Classroom). El ejemplo sirve **para ver la estructura y el nivel de detalle**, no para copiar sus datos |
| Guías de apoyo (Notion) | Tema 6 (proceso de pruebas de una HU) y Tema 7 (guía para equipos de QA) |

---

## 1. Tus datos

| Integrante | HU | Issue | Rama | Prefijo de códigos | Carpeta |
|---|---|:-:|---|---|---|
| Valeria Usuga | HU-014 Consultar el inventario | [#2](https://github.com/senavaleria/System-devices-qa/issues/2) | `qa/hu-014` | `INV-CON` | `Proceso_Pruebas_HU-014_Consultar_el_inventario/` |
| Juan David Bastidas | HU-015 Registrar dispositivos | [#3](https://github.com/senavaleria/System-devices-qa/issues/3) | `qa/hu-015` | `INV-REG` | `Proceso_Pruebas_HU-015_Registrar_dispositivos/` |
| Yhojan Caro | HU-016 Editar dispositivos | [#4](https://github.com/senavaleria/System-devices-qa/issues/4) | `qa/hu-016` | `INV-EDI` | `Proceso_Pruebas_HU-016_Editar_dispositivos/` |
| Yhojan Caro | HU-017 Eliminar dispositivos sin historial | [#5](https://github.com/senavaleria/System-devices-qa/issues/5) | `qa/hu-017` | `INV-ELI` | `Proceso_Pruebas_HU-017_Eliminar_dispositivos_sin_historial/` |
| Mariana Suarez | HU-023 Consultar el historial de un dispositivo | [#6](https://github.com/senavaleria/System-devices-qa/issues/6) | `qa/hu-023` | `INV-HIS` | `Proceso_Pruebas_HU-023_Consultar_el_historial_de_un_dispositivo/` |

Todas las carpetas están dentro de `02_Usuarios_e_inventario/`.

> **Yhojan:** tienes 2 HU → **2 ramas, 2 PR y 2 juegos de issues de tarea.** Termina una antes de empezar la otra.

En esta guía, cambia `0XX` por el número de tu HU y `MOD-FUN` por tu prefijo.

---

## 2. Cómo se mueve tu trabajo en el tablero

```text
 🔴 Pendiente  →  🟡 En curso  →  🔵 En revisión  →  🟢 Hecho
 (aún no empiezas)  (estás diseñando)  (abriste tu PR)    (PR fusionada y cumple la DoD)
```

> 💡 **Analogía:** `main` es el cuaderno limpio del equipo. Tu rama es una **fotocopia** donde escribes tranquilo. La PR es pedir: «revisen mi fotocopia y, si está bien, pásenla al cuaderno». Nadie puede escribir directo en el cuaderno: `main` está **protegida**.

---

## 3. Antes de empezar (una sola vez)

### 3.1 Acepta la invitación
Revisa tu correo o entra a <https://github.com/notifications> y haz clic en **Accept invitation**.

### 3.2 Configura tu nombre en Git
Así tus commits quedan **a tu nombre** en GitHub. Es importante, porque así se demuestra tu autoría.

```bash
git config --global user.name "Tu Nombre Apellido"
git config --global user.email "el-correo-de-tu-cuenta-de-github@ejemplo.com"
```

| Comando | Qué hace |
|---|---|
| `git config --global user.name` | Guarda tu nombre para todos tus commits |
| `git config --global user.email` | Guarda tu correo. **Debe ser el mismo de tu cuenta de GitHub** para que el commit se vea con tu foto y usuario |

### 3.3 Clona el repositorio

```bash
git clone https://github.com/senavaleria/System-devices-qa.git
cd System-devices-qa
```

| Comando | Qué hace |
|---|---|
| `git clone <url>` | Descarga una copia del repositorio a tu computador |
| `cd System-devices-qa` | Entra a la carpeta descargada |

---

## 4. Organiza tus tareas en el tablero

1. Abre tu issue de HU (tabla de la sección 1).
2. Crea **3 issues de tarea** (**Issues → New issue**), con estos títulos:

| Título | Esfuerzo (h) | Estado inicial |
|---|:-:|---|
| `[HU-0XX] Análisis y escenarios (1.1–1.4)` | según tu estimación | En curso |
| `[HU-0XX] Plan, matriz, datos, casos y scripts (2.1–2.6)` | según tu estimación | Pendiente |
| `[HU-0XX] Atender revisión por pares (2.7)` | según tu estimación | Pendiente |

3. En la descripción de cada una escribe `Parte de #N`, donde N es el número de tu issue de HU.
4. En el panel derecho: **Assignees** = tú · **Projects** = `Grupo 4 · QA Sprint 1`.
5. En el tablero, llena los campos de **tus** tarjetas (la de HU y las 3 de tarea):

| Campo | Valor |
|---|---|
| `HU` | HU-0XX |
| `Módulo` | 02 Usuarios e inventario |
| `Iteración` | Sprint 1 (la primera iteración) |
| `Esfuerzo (h)` | Las horas de tu estimación |
| `Status` | Pasa tu issue de HU y la tarea de análisis a **En curso** |

> Modelo: mira las issues #7, #8 y #9 de Valeria.
> Si te bloqueas, escríbelo en un comentario de la issue: **causa** y **quién puede resolverlo**. Nunca muevas una tarea a «Hecho» para esconder un bloqueo.

---

## 5. Crea TU rama

```bash
git switch main
git pull
git switch -c qa/hu-0XX
```

| Comando | Qué hace |
|---|---|
| `git switch main` | Se para en la rama principal |
| `git pull` | Trae los últimos cambios de GitHub |
| `git switch -c qa/hu-0XX` | Crea tu rama y te cambia a ella (`-c` = crear) |

Comprueba con `git branch` que estás en tu rama: debe aparecer con `*`.

---

## 6. Qué archivos tocas (y cuáles no)

| ✅ Puedes modificar | Qué haces |
|---|---|
| Tu carpeta `Proceso_Pruebas_HU-0XX_.../` | Diseñas tu HU (sección 7) |
| `Sprint_1/Estimacion_QA_HU-0XX.md` | **Lo creas tú.** Copia el de HU-014 como modelo y pon tus números |
| `Sprint_1/Acta_de_refinamiento.md` | Escribes tus preguntas **solo en la sección de tu HU** |
| `Sprint_1/Capacidad_QA.md` | Llenas **solo tu fila** con tus horas reales y tus horas estimadas |

Para crear tu estimación a partir del modelo:

```bash
cp Sprint_1/Estimacion_QA_HU-014.md Sprint_1/Estimacion_QA_HU-0XX.md
```

(`cp` = copiar: primero el original, después el nombre nuevo.)

| ⛔ NO toques | Por qué |
|---|---|
| Carpetas de HU de otras personas | Tu PR debe mostrar solo tu trabajo |
| `README.md`, `GUIA_EQUIPO.md`, `00_Organizacion/` | Los mantiene la líder; si ves algo para cambiar, avísale |
| Secciones del acta o filas de capacidad de otros | Evita conflictos |

---

## 7. Diseña tu HU, archivo por archivo

Trabaja **en orden**: cada archivo usa lo que hiciste en el anterior. Tu única fuente de verdad es **la ficha de tu HU**.

### 7.1 Primero: códigos y portada

| Archivo | Qué haces |
|---|---|
| `00_Nomenclatura.md` | En la sección 4 pon tu módulo `INV` (Inventario), tu función (`CON`, `REG`, `EDI`, `ELI` o `HIS`) y tu prefijo |
| `README.md` (de tu carpeta) | Llena la tabla «Control del banco»: proyecto, HU, responsable, estado **Borrador**, ejecución **No ejecutado** |
| `00_Flujo_metodologico.md` | Completa los insumos (reglas, RNF, dependencias) y las cantidades de CA y escenarios |

### 7.2 Fase 1 · Preparación

| Archivo | Qué debe tener |
|---|---|
| `1.1_Analisis_de_la_HU.md` | Ficha (historia, actor, RF, prioridad, reglas, dependencias, RNF, resultado) · elementos verificables con su origen · **preguntas para el PO** (PA-01…) con interpretación provisional |
| `1.2_Criterios_de_aceptacion.md` | **Cada CA con su código original** (CA-HU-0XX-NN) en Dado–Cuando–Entonces **sin cambiar el sentido** · condiciones que generan escenarios · RNF convertidos en criterios verificables |
| `1.3_Tipos_y_tecnicas_de_prueba.md` | Tipo de prueba (funcional / no funcional, caja negra) y **técnica justificada** (partición, valores límite, tabla de decisión, transición de estados) |
| `1.4_Escenarios_de_prueba.md` | Escenarios `ESC-MOD-FUN-NNN` (básico, alternos, excepción, calidad) · **cada CA tiene escenario** · no hay dos escenarios con la misma condición y el mismo resultado |

### 7.3 Fase 2 · Implementación

| Archivo | Qué debe poder comprobar el revisor |
|---|---|
| `2.1_Plan_de_pruebas.md` | Objetivo, alcance, riesgos, prioridades, recursos y criterios de entrada y salida |
| `2.2_Matriz_de_trazabilidad.md` | Una fila por caso: **CA → escenario → caso → dato → script**, con el RNF pertinente. Resultado e incidencia quedan vacíos |
| `2.3_Datos_de_prueba.md` y `.csv` | Cada `D-NNN` con **valores ficticios concretos** y un estado inicial reproducible |
| `2.4_Casos_de_prueba/` | **Un caso por escenario** (`MOD-FUN-NNN.md`, copiado de `_Plantilla_Caso.md`): ID, objetivo, precondiciones, acción, datos y resultado observable. Regístralos en `00_Indice_de_casos.md` |
| `2.5_Scripts_de_prueba/` | **Un script por caso, con el mismo número** (`SCR-MOD-FUN-NNN.md`): preparación, pasos numerados, verificación por paso y estado final |
| `2.6_Ambiente_de_pruebas.md` | Versión o recurso previsto, roles, datos, dependencias y condiciones que impedirían ejecutar |

### 7.4 Lo que NO llenas todavía

| Archivo o carpeta | Cómo queda |
|---|---|
| `2.7_Revision_por_pares.md` | Lo llena el revisor del Grupo 3; tú respondes ahí sus hallazgos |
| `03_Ejecucion/` | Con la plantilla. En el registro se marca **«No ejecutado»** |
| `04_Evaluacion/` | Con la plantilla. **No se inventan resultados, capturas ni defectos** |

---

## 8. Reglas de contenido (lo que revisa el instructor)

| Regla | Ejemplo |
|---|---|
| Conserva los códigos originales de los CA | `CA-HU-015-04`, no «CA-4» |
| El caso **no** lleva prefijo «CP»; el script **sí** lleva «SCR» | `INV-REG-003` · `SCR-INV-REG-003` |
| Consecutivos de tres dígitos; no renumeres ni reutilices | `001`, no `1` |
| Un caso ↔ un script, con el mismo número | `INV-REG-003` ↔ `SCR-INV-REG-003` |
| Vincula **solo los RNF que lista tu ficha** | No pongas los ocho RNF en todas las HU |
| **No inventes** URL de servicio, códigos de respuesta ni textos de error | Si la ficha no lo dice → pregunta al PO (PA-NN) en 1.1 y en el acta |
| No conviertas una suposición en requisito | Escribe la interpretación provisional y márcala como pendiente |
| **Solo datos ficticios** | Nada de Excel, cédulas, notas, correos ni contraseñas reales |
| Escenarios de rechazo o límite **solo si la regla los sustenta** | No inventes límites que la ficha no da |

> 🔎 **Modelo dentro del repo:** cuando se fusione la PR de HU-014 (Valeria), úsala como referencia de formato. Copia la forma, **no el contenido**.

---

## 9. Guarda y sube tu trabajo (commit y push)

Haz commits pequeños cada vez que termines un archivo o una fase:

```bash
git status
git add .
git commit -m "HU-0XX: análisis y criterios (1.1-1.2)"
git push -u origin qa/hu-0XX
```

| Comando | Qué hace |
|---|---|
| `git status` | Muestra qué cambiaste. **Revisa que sean solo tus archivos** |
| `git add .` | Prepara todos tus cambios para guardarlos |
| `git commit -m "..."` | Guarda una «foto» de tus cambios con un mensaje |
| `git push -u origin qa/hu-0XX` | Sube tu rama a GitHub. Después del primero, basta con `git push` |

---

## 10. Antes de abrir tu PR · lista de chequeo

- [ ] Todos los CA de mi ficha aparecen en 1.2, en 1.4 y en la matriz 2.2.
- [ ] Cada escenario tiene caso, dato y script.
- [ ] Cada caso tiene su script con el mismo consecutivo.
- [ ] Los datos son ficticios y concretos (.md y .csv coinciden).
- [ ] Mis preguntas al PO están en 1.1 y en mi sección del acta.
- [ ] Creé `Sprint_1/Estimacion_QA_HU-0XX.md` y llené mi fila en `Capacidad_QA.md`.
- [ ] 2.7, 03 y 04 siguen con la plantilla; la ejecución dice «No ejecutado».
- [ ] `git status` muestra solo mis archivos.

---

## 11. Abre tu Pull Request hacia `main`

1. En GitHub aparece un aviso amarillo **Compare & pull request**. Haz clic.
2. Revisa: **base: `main`** ← **compare: `qa/hu-0XX`**.
3. Título: `[HU-0XX] Diseñar pruebas: <nombre de la HU>`
4. Descripción (copia y completa):

```markdown
## HU-0XX <nombre>

- Issue: #N
- Carpeta: 02_Usuarios_e_inventario/Proceso_Pruebas_HU-0XX_<nombre>/
- Matriz: 02_Usuarios_e_inventario/Proceso_Pruebas_HU-0XX_<nombre>/02_Implementacion/2.2_Matriz_de_trazabilidad.md
- CA cubiertos: CA-HU-0XX-01 … CA-HU-0XX-NN (N de N)
- RNF vinculados: ___
- Escenarios / casos / scripts: ___ / ___ / ___
- Estado de ejecución: No ejecutado

Revisión solicitada a: @usuario-del-revisor (Grupo 3)
```

5. En **Reviewers**, agrega a la persona que designe el Grupo 3.
6. Haz clic en **Create pull request**.
7. En el tablero, mueve tu issue de HU a **En revisión**.

> ⛔ No escribas `Closes #N` en la PR: la issue se cierra a mano cuando se cumpla la DoD.

---

## 12. Durante la revisión

| Situación | Qué haces |
|---|---|
| El revisor comenta o pide cambios | Corrige **en tu misma rama** y haz `git add .`, `git commit -m "HU-0XX: corrige observación de revisión"` y `git push`. La PR se actualiza sola |
| Para dejar constancia | Anota la observación y tu corrección en `2.7_Revision_por_pares.md` |
| No estás de acuerdo con un comentario | Justifícalo en la conversación de la PR, citando la ficha |
| Todas las conversaciones resueltas y PR aprobada | Haz **Merge**. GitHub no lo permite antes: necesita 1 aprobación y todos los comentarios resueltos |
| Después del merge | En tu issue, comenta el enlace a tu carpeta en `main` y a la PR. Mueve la tarjeta a **Hecho** solo si cumple la [DoD](00_Organizacion/DoD.md) |

### Si GitHub dice que hay conflicto

Pasa si alguien cambió las mismas líneas del acta o de la capacidad antes que tú.

```bash
git switch qa/hu-0XX
git pull origin main
```

(`git pull origin main` trae a tu rama lo último de `main`.) Abre el archivo marcado, conserva **tu** sección y la de tus compañeros, y borra las líneas `<<<<<<<`, `=======` y `>>>>>>>`. Luego haz `git add .`, `git commit -m "Resuelve conflicto con main"` y `git push`. **Si te enredas, avísale a Valeria antes de borrar nada.**

---

## 13. Tu revisión al Grupo 5 (también es nota individual)

Cada integrante revisa al menos una HU del Grupo 5, según la [Ficha del equipo](00_Organizacion/Ficha_equipo_QA.md):

| Integrante | Revisa |
|---|---|
| Valeria | HU-018 |
| Juan David | HU-019 y HU-028 |
| Yhojan | HU-020 |
| Mariana Suarez | HU-021 |

Cómo revisar, según la guía:

1. En la PR del Grupo 5, **elige un CA de riesgo** y sigue sus enlaces hasta el script.
2. Haz un **recorrido de escritorio sin ayuda del autor**: ¿puedo preparar el dato?, ¿sé qué acción realizar?, ¿podría distinguir el resultado correcto de uno incorrecto?
3. **Contrasta toda la matriz** con los CA originales de la ficha.
4. Registra en **su** `2.7_Revision_por_pares.md` y en la PR: la observación, el artefacto afectado y la corrección esperada. Si no encuentras hallazgos, **deja constancia de qué verificaste**.
5. Cuando el autor corrija, **comprueba su respuesta** y aprueba la PR.

> Recuerda: revisar un script **no es ejecutarlo**.

---

## 14. Pendientes en equipo (no los hace nadie solo)

| Pendiente | Cuándo |
|---|---|
| Validar los borradores 🟡 (DoR, DoD, riesgos, tipos de prueba, alcance) | En la próxima reunión |
| Armar el `Sprint_Backlog_QA.md` | Cuando estén todas las estimaciones y la capacidad |
| Llevar las preguntas PA al instructor (Product Owner) y anotar sus respuestas en el acta | En el refinamiento |
| Sprint Review y retrospectiva | Al cierre del Sprint |

---

## ⛔ Resumen de lo que NO se hace

| No | Por qué |
|---|---|
| Push directo a `main` | Está protegida; todo entra por PR revisada |
| Tocar carpetas o secciones de otras personas | La nota es individual |
| Aprobar tu propia PR o revisar tu propia HU | El autor nunca es revisor |
| Subir datos reales | Lo prohíbe la guía |
| Inventar URL, códigos, errores, resultados o capturas | Si no está en la ficha → pregunta al PO; si no hubo corrida → «No ejecutado» |
| Mover a «Hecho» algo que no cumple la DoD | El tablero debe mostrar el estado real |
