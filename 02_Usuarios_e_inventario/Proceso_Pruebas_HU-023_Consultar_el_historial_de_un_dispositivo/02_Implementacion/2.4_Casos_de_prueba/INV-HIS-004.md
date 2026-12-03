# INV-HIS-004 · Informar un fallo de consulta

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-HIS-004.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-HIS-004 |
| Nombre | Informar un fallo de consulta |
| Descripción | Verificar que un fallo al obtener el historial se informa como error, sin inventar préstamos ni afirmar que el historial está vacío. |
| Número de orden de ejecución | 4 |
| Requerimiento asociado | RF-023 · HU-023 · Criterio: CA-HU-023-04 |
| Escenario | ESC-INV-HIS-004 · Fallo al consultar el historial · Excepción |
| Tipo de prueba y técnica | Funcional · Caja negra · tabla de decisión R4 y transición al estado de error |
| Prioridad | Alta |
| Precondición | 1. PC-HIS-01 preparado.<br>2. EQ-HIS-01 tiene ASG-HIS-01 y ASG-HIS-02; EQ-HIS-02 tiene ASG-HIS-03.<br>3. Existe un procedimiento autorizado y reversible para F-HIS-01, confirmado al resolver PA-08.<br>4. Si el procedimiento no existe, el caso no se ejecuta y se registra como Bloqueado. |
| Datos de entrada | D-004 de [2.3 Datos](../2.3_Datos_de_prueba.md). |
| Resultado esperado | Se informa un error de consulta sin presentar el estado de historial vacío. No se inventan registros ni se muestra ASG-HIS-03 de EQ-HIS-02 como parte del historial solicitado para EQ-HIS-01. No se exige mensaje literal ni reintento mientras PA-05 siga pendiente. |
| Postcondición | El procedimiento autorizado deja el servicio en su condición normal; los datos de PC-HIS-01 permanecen sin cambios. |
| Evidencia requerida | En una ejecución futura: captura del estado de error y constancia del procedimiento autorizado usado, sin inventar información técnica. |
