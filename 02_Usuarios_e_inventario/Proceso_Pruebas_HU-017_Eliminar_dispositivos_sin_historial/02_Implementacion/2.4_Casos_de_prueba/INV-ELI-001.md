# INV-ELI-001 · Eliminar con confirmación un dispositivo sin préstamos

[Índice de casos](00_Indice_de_casos.md) · [Matriz de trazabilidad](../2.2_Matriz_de_trazabilidad.md) · [Script asociado](../2.5_Scripts_de_prueba/SCR-INV-ELI-001.md)

**Estado del artefacto:** Borrador · **Estado de ejecución:** No ejecutado

| Elemento | Contenido |
|---|---|
| Identificador | INV-ELI-001 |
| Nombre | Eliminar con confirmación un dispositivo sin préstamos |
| Descripción | Verificar que un administrador puede eliminar, después de confirmar, un dispositivo que nunca tuvo préstamos, y que este deja de aparecer en el inventario. |
| Número de orden de ejecución | 3 |
| Requerimiento asociado | RF-017 · HU-017 · Criterio: CA-HU-017-01 |
| Escenario | ESC-INV-ELI-001 · Eliminación confirmada de un equipo sin historial · Básico |
| Origen del análisis | 1.3 · Tabla de decisión R1; regla 28 |
| Tipo de prueba y técnica | Funcional · Caja negra · Tabla de decisión (R1: administrador, confirma, sin préstamos) |
| Prioridad | Alta |
| Precondición | 1. Punto de control de datos del ambiente restaurado, con dispositivos y préstamos (ver [2.3](../2.3_Datos_de_prueba.md)).<br>2. Sesión vigente con la cuenta de administrador `admin.qa@devsys.test`.<br>3. Existe DEV-10 «Monitor Dell P2422H», serie `DLL-P24-0010`, sin ningún préstamo asociado. |
| Datos de entrada | D-001: DEV-10 (serie `DLL-P24-0010`); acción Confirmar (ver [2.3 Datos](../2.3_Datos_de_prueba.md)) |
| Resultado esperado | El diálogo muestra el equipo que se eliminará y las opciones Confirmar y Cancelar. Tras Confirmar, la aplicación informa la eliminación. Al recargar, DEV-10 no aparece, buscar `DLL-P24-0010` no devuelve equipos y el total de dispositivos es uno menos. |
| Postcondición | DEV-10 eliminado; los demás equipos y préstamos sin cambios. |
| Evidencia requerida | Captura del diálogo; captura del aviso de eliminación; búsqueda por serie y total antes y después. |
