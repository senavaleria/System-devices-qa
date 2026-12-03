# Acta de refinamiento · Sprint 1 · Grupo 4

> **BORRADOR – pendiente de validación del equipo.** Contiene solo las preguntas de HU-014. Cada integrante agrega las de su HU en su sección.

| Campo | Valor |
|---|---|
| Fecha | __/__/____ |
| Participantes | PO: Instructor Carlos Navia · QA: Valeria Usuga, Juan David Bastidas, Yhojan Caro, Mariana Suarez |
| HU revisadas | HU-014, HU-015, HU-016, HU-017, HU-023 |

> Regla: una pregunta no detiene el diseño. Se trabaja con la **interpretación provisional** y se ajusta cuando el PO responda. No se convierte una suposición en requisito.

---

## HU-014 Consultar el inventario · Valeria Usuga

| ID | Pregunta para el PO | Interpretación provisional | CA afectados | Respuesta del PO | Cambio en escenarios |
|---|---|---|---|---|---|
| PA-01 | La ficha dice que la búsqueda se hace «cuando la persona deja de escribir». ¿Cuánto tiempo sin escribir cuenta como «dejar de escribir»? | Se comprueba que una escritura continua genera **una sola** consulta al terminar; no se mide un tiempo exacto. | CA-HU-014-04 | Sin respuesta al 03/12/2026; se mantiene la interpretación provisional | — |
| PA-02 | ¿Qué opciones tiene el filtro de disponibilidad (por ejemplo, disponible / no disponible)? | Se usan dos valores: disponible y no disponible. | CA-HU-014-03 | Sin respuesta al 03/12/2026; se mantiene la interpretación provisional | — |
| PA-03 | ¿Las opciones del filtro de tipo son los seis tipos admitidos en HU-015 (portátil, tableta, proyector, cámara, enrutador, monitor)? | Sí, se usan esos seis tipos. | CA-HU-014-03 | Sin respuesta al 03/12/2026; se mantiene la interpretación provisional | — |
| PA-04 | ¿Qué datos debe mostrar cada tarjeta además de la disponibilidad? | Nombre, marca, tipo, serie y disponibilidad. | CA-HU-014-01, CA-HU-014-03 | Sin respuesta al 03/12/2026; se mantiene la interpretación provisional | — |
| PA-05 | La búsqueda no distingue mayúsculas. ¿Tampoco distingue tildes (por ejemplo «cámara» y «camara»)? | Solo se prueba mayúsculas/minúsculas; las tildes quedan fuera hasta que el PO responda. | CA-HU-014-02 | Sin respuesta al 03/12/2026; se mantiene la interpretación provisional | — |
| PA-06 | En «Dependencias» la ficha nombra RNF-005, pero en «Condiciones de calidad» aplica RNF-004, RNF-005 y RNF-008. ¿Se prueban los tres? | Sí, se prueban los tres que aparecen en «Condiciones de calidad». | Escenarios de calidad | Sin respuesta al 03/12/2026; se mantiene la interpretación provisional | — |
| PA-07 | Si el texto de búsqueda queda vacío, ¿se muestran de nuevo todos los equipos que cumplen los filtros? | Fuera de alcance hasta la respuesta; no se diseña caso. | — | Sin respuesta al 03/12/2026; se mantiene la interpretación provisional | — |
| PA-08 | ¿Qué pasa con las tarjetas que había en pantalla cuando falla la consulta? | Solo se verifica que ninguna tarjeta se presenta como resultado de la búsqueda que falló. | CA-HU-014-06 | Sin respuesta al 03/12/2026; se mantiene la interpretación provisional | — |

---

## HU-015 Registrar dispositivos · Juan David Bastidas

| ID | Pregunta para el PO | Interpretación provisional | CA afectados | Respuesta del PO | Cambio en escenarios |
|---|---|---|---|---|---|
| PA-01 | ¿Qué formatos y longitudes se admiten y cómo se tratan los campos con solo espacios? | Probar obligatorios vacíos y tipo fuera de catálogo. Los demás límites quedan sujetos a aclaración. | CA-HU-015-05 | Pendiente | Por determinar (INV-REG 008–011, 017) |
| PA-02 | ¿Se normalizan las mayúsculas y los espacios al comparar series? | Probar coincidencia exacta con QA15000. | CA-HU-015-04 | Pendiente | Por determinar (INV-REG 007) |
| PA-03 | ¿Cuál es el contrato de registro y qué señales distinguen los rechazos de tipo, permiso y sesión? | Usar la operación documentada por desarrollo. Si falta el contrato, registrar el bloqueo de los casos de servicio. | CA-HU-015-03, CA-HU-015-05, CA-HU-015-06 | Pendiente | Por determinar (INV-REG 011, 013–014) |
| PA-04 | ¿Cómo se presenta y almacena una marca omitida? | Comprobar que el equipo no tenga una marca asignada, sin exigir una representación específica. | CA-HU-015-02 | Pendiente | Por determinar (INV-REG 002) |

## HU-016 Editar dispositivos · Yhojan Caro

| ID | Pregunta para el PO | Interpretación provisional | CA afectados | Respuesta del PO | Cambio en escenarios |
|---|---|---|---|---|---|
| PA-01 | La ficha no define longitud máxima ni caracteres admitidos para nombre, serie y marca. ¿Cuáles son? | Solo se prueba lo que dice la ficha: obligatorio, no vacío y no compuesto solo por espacios. No se prueban longitudes. | CA-HU-016-05 | Pendiente | — |
| PA-02 | ¿Guardar un cambio que conserva la serie del mismo equipo es válido? | Sí. La serie solo es duplicada si la usa otro dispositivo (CA-HU-016-03 dice «otro equipo»). | CA-HU-016-03 | Pendiente | — |
| PA-03 | ¿La comparación de series distingue mayúsculas, minúsculas y espacios al inicio o al final? | Se prueba solo la igualdad exacta. Las variaciones quedan fuera de alcance hasta la respuesta. | CA-HU-016-03 | Pendiente | — |
| PA-04 | En la web, ¿«actualización vacía» significa que Guardar queda deshabilitado sin cambios, o que se envía y se rechaza con un aviso? | Se acepta cualquiera de las dos, siempre que no se presente como guardado. En el servicio, la solicitud sin campos debe rechazarse con un aviso. | CA-HU-016-04 | Pendiente | — |
| PA-05 | ¿Qué salidas deben advertir: el menú, el botón Atrás del navegador, recargar o cerrar la pestaña? | Es obligatoria la advertencia al navegar por el menú de la aplicación. Atrás, recargar y cerrar se anotan como observación. | CA-HU-016-06 | Pendiente | — |
| PA-06 | ¿Se puede editar un equipo que tiene un préstamo activo (por ejemplo, cambiarle la serie)? | La ficha no lo restringe. Queda fuera de alcance de este banco. | — | Pendiente | — |

## HU-017 Eliminar dispositivos sin historial · Yhojan Caro

| ID | Pregunta para el PO | Interpretación provisional | CA afectados | Respuesta del PO | Cambio en escenarios |
|---|---|---|---|---|---|
| PA-01 | ¿Qué debe pasar si se elimina un dispositivo inexistente o ya eliminado (por ejemplo, desde otra sesión)? | La ficha no tiene un CA para esto. Queda fuera de alcance; se registra si se observa. | — | Pendiente | — |
| PA-02 | ¿La opción Eliminar se oculta a soporte y usuario, o se muestra y el servicio rechaza? | Se registra lo que se observe en la interfaz. La prueba decisiva es la solicitud directa al servicio (RNF-002). | CA-HU-017-05 | Pendiente | — |
| PA-03 | ¿Hay un texto definido para la explicación de la restricción? | No se fija un texto. Basta con que diga que el equipo tiene préstamos o historial asociados. | CA-HU-017-03, CA-HU-017-04 | Pendiente | — |
| PA-04 | ¿La eliminación es definitiva o se marca el registro como retirado? | Se verifica lo observable: el equipo deja de aparecer en el inventario y no vuelve tras el reinicio. | CA-HU-017-01, RNF-003 | Pendiente | — |
| PA-05 | ¿Qué control recibe el foco al abrir el diálogo (Cancelar o Confirmar)? | Se acepta cualquier control dentro del diálogo; se recomienda Cancelar. | CA-HU-017-06 | Pendiente | — |
| PA-06 | ¿Tocar fuera del diálogo lo cierra como cancelación? | La ficha no lo define. Si ocurre, no debe eliminar; se anota como observación. | CA-HU-017-02 | Pendiente | — |

## HU-023 Consultar el historial de un dispositivo · Mariana Suarez

| ID | Pregunta para el PO | Interpretación provisional | CA afectados | Respuesta del PO | Cambio en escenarios |
|---|---|---|---|---|---|
| PA-01 | ¿Qué campos de cada asignación actual o anterior deben mostrarse y cuáles de ellos son públicos para visitantes? | Se comprobará únicamente que cada registro ficticio esperado pueda distinguirse y que pertenezca al equipo elegido; no se exigirán campos ni textos literales no definidos. | CA-HU-023-01, CA-HU-023-02 · RNF-005 | Pendiente | — |
| PA-02 | ¿Desde cuáles pantallas relacionadas, además del inventario, debe poder abrirse el historial y qué control inicia la consulta? | Se diseñará el acceso desde el inventario y se dejarán las demás rutas pendientes; no se supondrán nombres de controles. | CA-HU-023-01 | Pendiente | — |
| PA-03 | ¿Las asignaciones deben tener un orden o agrupación específica para diferenciar las actuales de las anteriores? | Se verificará la presencia y pertenencia de los registros esperados, sin exigir un orden o agrupación no especificados. | CA-HU-023-01, CA-HU-023-02 | Pendiente | — |
| PA-04 | ¿Cómo debe comunicarse el historial vacío? | Solo se comprobará que el estado vacío sea comprensible y distinto de un error, sin exigir un mensaje literal. | CA-HU-023-03 | Pendiente | — |
| PA-05 | ¿Cómo debe comunicarse el fallo y debe ofrecerse alguna acción posterior, como reintentar? | Solo se comprobará que se informe el error y que no se presenten préstamos inventados ni un historial vacío; no se exigirá texto literal ni una acción de reintento. | CA-HU-023-04 | Pendiente | — |
| PA-06 | Para RNF-003, ¿cuál es la fuente de referencia que se usará para comprobar la coherencia entre el historial, las asignaciones y el registro del dispositivo? | Se usará un conjunto controlado de datos ficticios y se compararán historial, préstamos y disponibilidad antes y después de consultar, sin asumir acceso a una base de datos. | CA-HU-023-02, CA-HU-023-05 · RNF-003 | Pendiente | — |
| PA-07 | Para RNF-007, ¿la hora local corresponde a la zona configurada en el dispositivo de la persona usuaria y qué formato de fecha en español se espera? | Se usará la zona local configurada en el navegador y se comprobará el idioma español y la conservación del instante, sin imponer un formato literal. | RNF-007 | Pendiente | — |
| PA-08 | ¿Qué mecanismo autorizado estará disponible en el ambiente de pruebas para simular el fallo del servicio de historial? | El escenario se conserva diseñado, pero no se supondrán URL, códigos, respuestas ni herramientas; su ejecución quedará condicionada a que se defina un mecanismo seguro. | CA-HU-023-04 | Pendiente | — |

---

## Escenarios acordados

| HU | Total | Agregados | Eliminados |
|---|:-:|:-:|:-:|
| HU-014 | 15 (propuesta) | — | — |
| HU-015 | | | |
| HU-016 | | | |
| HU-017 | | | |
| HU-023 | 7 (propuesta pendiente de validación) | — | — |

## Acuerdos y pendientes

| N.º | Acuerdo o pendiente | Responsable | Fecha |
|---|---|---|---|
| 1 | Llevar las preguntas PA al Product Owner y anotar sus respuestas | Cada responsable de HU | |
