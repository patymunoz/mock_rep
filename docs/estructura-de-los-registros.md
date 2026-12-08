# Estructura de los registros que lee el tablero

El tablero reconoce cada archivo de Excel por los nombres de sus hojas y de sus columnas. Si se cambia una hoja o un encabezado, el tablero deja de leerlo bien. Antes de modificar la estructura de un registro, conviene revisar este documento y ajustar el tablero.

Todas las hojas tienen los encabezados en la fila 1.

## Registro maestro de proyectos

Archivo: `ORG_registro_maestro_proyectos.xlsx` (obligatorio).

| Hoja | Columnas que se leen |
|---|---|
| 1 Líneas | Código de la línea, Línea de acción, Meta de la línea en el documento institucional, Meta estratégica definitiva |
| 2 Proyectos | Línea, Código, Proyecto, Estado (Por iniciar, En planeación, En ejecución, En revisión, Finalizado, Pausado, Bloqueado o Cancelado; lista en Catálogos), Meta, Etiqueta en Planner, Responsable, Observaciones, Tipo de componente (Proyecto, Proyecto que pasa a operación u Operación), Meta operativa definitiva, Indicadores ("No aplica" si el componente se verifica solo con hitos; vacío si lleva indicadores) |
| 3 Actividades del cronograma | Código del proyecto, Actividad del cronograma, Descripción de la actividad, Desde, Hasta, Nota |
| 4 Hitos | Línea, Proyecto (cada hito pertenece a un proyecto), Código del hito, Hito, Calendario del hito, Estado (Propuesta, Validado, Cumplido o No cumplido) |
| 5 Indicadores | Línea, Proyecto, Hito relacionado (opcional; códigos de hitos separados por comas, se dibujan como rombos en la gráfica del indicador), Código del indicador, Indicador, Meta del proyecto, Fuente de datos, Fórmula o criterio de medición, Frecuencia, Responsable, Valor actual, Estado, Tipo de indicador (Producto o Resultado), Meta numérica, Periodo de la meta (Acumulada, Al corte, Por calendario, Por año o Por mes; Al corte es el valor vigente en cada fecha, como los encargos de la red, y se calcula igual que Acumulada), Origen del dato (Registro de línea, Registro de productos o Captura manual), Meta desde (opcional: calendario a partir del cual se evalúa la meta; antes, el tablero no calcula porcentaje ni marca la meta) |

En la hoja 3, la fila con Código del proyecto "Sin proyecto" (gobernanza institucional) se ignora.

## Registros de operación

Cada uno tiene una hoja llamada `Registro` con una tabla. A la derecha puede haber un cuadro de conteos separado por una columna vacía; el tablero lo ignora.

| Archivo | Tabla | Columnas |
|---|---|---|
| L1-FOR_registro-actividades-formativas.xlsx | tbl_Formacion | Fecha, Calendario, Proyecto, Actividad, Formato, Duración (h), Público, Modalidad, Asistentes, Evidencia, Observaciones, Clave |
| L3-EMB_registro-actividades-red.xlsx | tbl_Red | Fecha, Calendario, Dependencia, Embajadora o embajador, Función, Actividad, Participantes, Evidencia, Observaciones |
| L4A-PIA_registro-pap.xlsx | tbl_PAP | PAP, Calendario (una fila por PAP acompañado en cada calendario), Departamento, Uso de la IA, Etapa, Fecha de la etapa, Fondo semilla, Difusión, Subcarpeta, Observaciones |
| L5D-PUB_registro-publicaciones.xlsx | tbl_Publicaciones | Fecha, Calendario, Título, Tipo, Autoras y autores, Origen, Proyecto de origen, Medio de publicación, Estado, Enlace o DOI, Evidencia, Observaciones |
| L5E-DIV_registro-divulgacion.xlsx | tbl_Divulgacion | Fecha, Calendario, Título, Tipo, Ámbito, Organiza o medio, Participación del programa, Alcance, Evidencia, Observaciones, Clave |
| L7-OPT_registro-pilotos.xlsx | tbl_Pilotos | Piloto, Descripción, Área dueña del proceso, Proyecto, Tipo de herramienta (Apoyo a decisiones o Automatización), Etapa, Fecha de la etapa, Solicitud de origen, Subcarpeta, Observaciones |
| ORG_registro-productos.xlsx | tbl_Productos | Fecha, Calendario, Indicador, Proyecto, Producto, Cantidad, Evidencia, Observaciones, Clave |

En el registro de productos, la columna Indicador lleva el código y el nombre, por ejemplo "L2A-I01 Microcursos publicados". El tablero toma los primeros siete caracteres como código del indicador. La columna Proyecto liga cada producto o constancia a su componente, aunque no sume a ningún indicador; el tablero todavía no la usa. La columna Clave es una fórmula: los siete primeros caracteres de Proyecto y la fecha en formato AAMMDD (por ejemplo, L0B-NOR-260921). Este registro es solo para productos que suman a un indicador. Las conferencias, paneles, foros y demás participaciones en que el equipo da a conocer su trabajo van en el registro de divulgación (L5E-DIV_registro-divulgacion.xlsx): L5E-I01 cuenta sus filas por mes, según la columna Fecha,. La columna Alcance (asistentes o visualizaciones, si se conocen) es solo un dato de referencia: no se usa en ningún indicador, porque en eventos externos no se puede conocer con precisión. La columna Clave de ese registro es L5E-DIV-AAMMDD. Los cursos, webinars, talleres y el evento anual van en el registro de actividades formativas; el evento anual, en una sola fila con formato Conferencia u Otro.

En el registro de actividades formativas, L1B-I01 y L1B-I02 cuentan solo las filas de L1B con formato Webinar o Taller.

La columna Clave del registro de actividades formativas es una fórmula: código del proyecto y fecha en formato AAMMDD (por ejemplo, L1B-TAL-260908). Las actividades de un mismo proyecto y día comparten la clave. La evidencia se guarda en la carpeta del proyecto en Teams con la clave al inicio del nombre del archivo y una palabra que la distinga (por ejemplo, L1B-TAL-260908_canvas-lista-asistencia.pdf). El tablero no usa esta columna.

## Registro que el tablero todavía no lee

| Archivo | Tabla | Columnas |
|---|---|---|
| ORG_registro-reuniones.xlsx | tbl_Reuniones | Fecha, Calendario, Tipo de reunión, Líneas involucradas, Tema, Modalidad, Participantes, Acuerdos, Evidencia, Observaciones |

Documenta las reuniones transversales: las de coordinación, las revisiones quincenales, las reuniones entre líneas y las reuniones con dependencias o aliados externos. En Líneas involucradas se elige "Todas" o un código de línea; si son varias, se escriben sus códigos separados por comas. En Participantes van áreas o dependencias, no nombres de personas.

## Antecedentes

Lo ocurrido antes de que comenzara el programa (O26) se registra con su calendario real (por ejemplo, O25, P26 o V26) y la nota "Antecedente: anterior al inicio del programa en O26." al inicio de Observaciones. El tablero conserva esas filas pero no las cuenta en ningún indicador: solo cuentan las filas con calendario de O26 a O30.

## Cómo reconoce cada archivo

| Si el archivo tiene | Lo reconoce como |
|---|---|
| Hojas "2 Proyectos" y "5 Indicadores" | Registro maestro de proyectos |
| Columnas Formato y Duración (h) | Registro de actividades formativas |
| Columna Embajadora o embajador | Registro de actividades de la red |
| Columnas PAP y Fondo semilla | Registro de PAP |
| Columnas Título y Medio de publicación | Registro de publicaciones |
| Columnas Título y Ámbito | Registro de divulgación |
| Columnas Piloto y Etapa | Registro de pilotos |
| Columnas Indicador y Cantidad | Registro de productos |


## Metas

El registro maestro tiene dos niveles de metas:

- **Meta estratégica** de cada línea de acción (hoja 1 Líneas): enunciado del resultado que se espera en el ITESO, sin plazos.
- **Meta operativa** de cada componente (hoja 2 Proyectos): qué se entrega, cuánto y en qué calendario o periodo.

Cada hoja tiene tres columnas: la meta propuesta, lo que está por definir con la coordinación y la meta definitiva. Las metas se validaron con la coordinación en noviembre de 2026 y ya están en la columna definitiva. El tablero solo muestra las metas definitivas; si alguna está vacía, dice que la meta está en definición.

El programa comenzó en otoño de 2026 (O26). El tablero trabaja con 13 calendarios, de O26 a O30, y el año del programa va de otoño a verano (año 1: O26 a V27).
