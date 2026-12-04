# Tablero de ReflexIA 2.0

Tablero del programa ReflexIA 2.0, el programa institucional sobre el uso de la inteligencia artificial (IA) del Instituto Tecnológico y de Estudios Superiores de Occidente (ITESO), 2025 a 2030.

El tablero responde tres preguntas sobre el programa:

| Pregunta | Vista | Qué muestra |
|---|---|---|
| ¿Qué hay? | Panorama | Las líneas de acción y sus componentes, en un diagrama que se puede explorar |
| ¿Qué hemos logrado? | Línea del tiempo | Los antecedentes, el inicio formal en O26 y, por calendario, los hitos cumplidos y pendientes y cómo se reparten entre las líneas |
| ¿Cómo vamos? | Indicadores | Cuántos proyectos e indicadores tiene cada línea, en qué fase están y el avance de cada indicador frente a su meta |

## Cómo funciona

La página lee los archivos de Excel del programa que están en la carpeta `data/` y hace todos los cálculos en el navegador de quien la abre. No hay que cargar nada: basta con abrir la dirección del tablero.

Los archivos de Excel se publican junto con la página. Cualquier persona con la dirección del tablero puede descargarlos.

## Estructura del repositorio

```
index.html                           La página completa: estilos, lógica y logotipo
data/                                Los archivos de Excel del programa que lee la página
data/LEEME.md                        Qué archivos van en la carpeta y con qué nombres
docs/estructura-de-los-registros.md  Hojas y columnas que el tablero espera de cada Excel
README.md                            Este documento
.gitignore                           Archivos que no se suben (temporales de Excel, configuración local)
.nojekyll                            Indica a GitHub Pages que publique los archivos tal cual
img/aliados/                         Logos de los aliados que aparecen en la línea del tiempo
```

La página no necesita compilación ni instalación. Usa una sola biblioteca externa, SheetJS 0.18.5, que se carga desde cdnjs para leer los archivos de Excel.

## Archivos que lee

| Archivo | Canal de Teams | Obligatorio |
|---|---|---|
| ORG_registro_maestro_proyectos.xlsx | ORG | Sí |
| ORG_registro-productos.xlsx | ORG | No |
| L1-FOR_registro-actividades-formativas.xlsx | L1 | No |
| L3-EMB_registro-actividades-red.xlsx | L3 | No |
| L4A-PIA_registro-pap.xlsx | L4 | No |
| L5D-PUB_registro-publicaciones.xlsx | L5 | No |
| L5E-DIV_registro-divulgacion.xlsx | L5 | No |
| L7-OPT_registro-pilotos.xlsx | L7 | No |

El registro de reuniones transversales (`ORG_registro-reuniones.xlsx`) no se publica en `data/`, porque el tablero no lo lee.

Los archivos deben tener exactamente estos nombres. No cambies los nombres de las hojas ni los encabezados de las columnas: el detalle está en `docs/estructura-de-los-registros.md`.

## Actualizar los datos

En cada revisión quincenal:

1. Descarga de Teams los archivos de Excel actualizados.
2. En GitHub, abre el repositorio y entra a la carpeta `data`.
3. Pulsa **Add file** y luego **Upload files**.
4. Arrastra los archivos actualizados. Como tienen el mismo nombre, sustituyen a los anteriores.
5. Escribe una descripción breve, por ejemplo "Datos de la revisión del 24 de noviembre", y pulsa **Commit changes**.
6. Espera uno o dos minutos y recarga el tablero.

La fecha de corte que aparece en el encabezado es la fecha de modificación más reciente guardada en los archivos de Excel.

## Cómo publicar en GitHub Pages

1. En GitHub, abre el repositorio.
2. Entra a **Settings** y, en el menú de la izquierda, a **Pages**.
3. En **Build and deployment**, en **Source**, elige **Deploy from a branch**.
4. En **Branch**, elige **main** y la carpeta **/ (root)**. Pulsa **Save**.
5. Espera uno o dos minutos y recarga la página de Settings. Arriba aparecerá la dirección del tablero.

Cada vez que se suban cambios a la rama main, GitHub Pages actualiza el tablero solo.

## Probar en una computadora

Abierta con doble clic, la página no puede leer los archivos de Excel. Para probarla en una computadora hace falta un servidor local con Python.

**En Windows (PowerShell)**

1. Abre PowerShell en la carpeta del repositorio, la que contiene `index.html`.
2. Ejecuta `python -m http.server 8000`.
3. Abre http://localhost:8000 en el navegador.

**En Ubuntu (incluido Ubuntu dentro de Windows)**

1. Entra a la carpeta del repositorio. En Ubuntu dentro de Windows, las carpetas de Windows están en `/mnt/c/`, por ejemplo: `cd /mnt/c/Users/tu-usuario/Documents/proyectos/mock_rep`.
2. Ejecuta `python3 -m http.server 8000`. En Ubuntu el comando se llama `python3`.
3. Abre http://localhost:8000 en el navegador.

Para terminar, vuelve a la terminal y pulsa Ctrl y C al mismo tiempo.
