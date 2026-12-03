# INV-HIS-004 · Informar un fallo de consulta

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-HIS-004.md)

**Versión:** 1.1 · **Estado del artefacto:** Revisado · **Revisor:** Ismael Mira Correa · **Fecha de revisión:** 03/12/2026 · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-HIS-004 |
| Nombre | Informar un fallo de consulta |
| Descripción | Verificar que un fallo al obtener el historial se informa como error, sin inventar préstamos ni afirmar que el historial está vacío. |
| Número de orden de ejecución | 7 |
| Requerimiento asociado | RF-023 · HU-023 · Criterio: CA-HU-023-04 |
| Escenario | ESC-INV-HIS-004 · Fallo al consultar el historial · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · tabla de decisión R4 y transición al estado de error |
| Prioridad | Alta |
| Precondición | 1. PC-HIS-01 preparado.<br>2. EQ-HIS-01 tiene ASG-HIS-01 y ASG-HIS-02; EQ-HIS-02 tiene ASG-HIS-03.<br>3. Existe un procedimiento autorizado, reversible y confirmado para aplicar F-HIS-01 y restaurar el ambiente incluso si la prueba falla o se interrumpe; PA-08 continúa pendiente hasta que el PO confirme el mecanismo.<br>4. Está identificado el responsable autorizado para confirmar la recuperación.<br>5. Si no existen condiciones seguras de aplicación y restauración, el caso no se ejecuta y se registra como Bloqueado. |
| Datos de entrada | D-004 de [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Se informa un error de consulta sin presentar el estado de historial vacío. No se inventan registros ni se muestra ASG-HIS-03 de EQ-HIS-02 como parte del historial solicitado para EQ-HIS-01. No se exige mensaje literal ni reintento mientras PA-05 siga pendiente. |
| Postcondición | Se intenta la restauración autorizada aunque el caso falle o se interrumpa. El servicio queda en su condición normal y PC-HIS-01 permanece sin cambios. Si no puede confirmarse la restauración, se registra el bloqueo, se informa al responsable del ambiente y se suspenden INV-HIS-001 a 007 que dependan de ese ambiente hasta recuperar condiciones seguras. |
| Evidencia requerida | En una ejecución futura: captura del estado de error y constancia del procedimiento autorizado usado, sin inventar información técnica. |
