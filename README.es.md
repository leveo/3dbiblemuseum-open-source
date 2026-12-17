# Museo Bíblico 3D · Modelos abiertos de Blender

<p align="center"><a href="README.md">English</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.de.md">Deutsch</a> · <b>Español</b> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

[![License: CC BY-SA 4.0](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue.svg)](LICENSE)

Modelos editables de Blender de lugares de la Biblia y de los primeros siglos de la historia de la Iglesia. Cada obra citada lleva su crédito y un enlace al original. Son los modelos del museo en línea **[3dbiblemuseum.org](https://3dbiblemuseum.org/?lang=es)**.

**[Visitar el museo](https://3dbiblemuseum.org/?lang=es)** · **[Recorrer el Segundo Templo](https://3dbiblemuseum.org/jerusalem?lang=es)** · **[Comprobar, corregir o contribuir](#comprobar-corregir-o-contribuir)**

![El vestíbulo y el atrio interior del Segundo Templo](previews/second-temple.jpg)

| El Gran Teatro, mediados del siglo I | El Gran Teatro, mediados del siglo II | La Basílica de San Juan, finales del siglo VI |
| --- | --- | --- |
| ![El teatro de Éfeso en tiempos de Pablo](previews/great-theatre-1st-century.jpg) | ![El teatro romano tras su remodelación](previews/great-theatre-2nd-century.jpg) | ![La basílica con cúpulas en la colina de Ayasuluk](previews/basilica-of-st-john.jpg) |

## Modelos

| Lugar | Edificio | Con su entorno | Créditos |
| --- | --- | --- | --- |
| Jerusalén, hacia el año 66 d. C. | [second-temple.blend](models/01-jerusalem-second-temple/second-temple.blend) | [second-temple-surroundings.blend](models/01-jerusalem-second-temple/second-temple-surroundings.blend) | [Obras citadas](models/01-jerusalem-second-temple/CREDITS.md) |
| Éfeso, mediados del siglo I | [great-theatre-1st-century.blend](models/02-ephesus/great-theatre-1st-century.blend) | [great-theatre-1st-century-surroundings.blend](models/02-ephesus/great-theatre-1st-century-surroundings.blend) | [Obras citadas](models/02-ephesus/CREDITS.md) |
| Éfeso, mediados del siglo II | [great-theatre-2nd-century.blend](models/02-ephesus/great-theatre-2nd-century.blend) | [great-theatre-2nd-century-surroundings.blend](models/02-ephesus/great-theatre-2nd-century-surroundings.blend) | [Obras citadas](models/02-ephesus/CREDITS.md) |
| Éfeso, finales del siglo VI | [basilica-of-st-john.blend](models/02-ephesus/basilica-of-st-john.blend) | [basilica-of-st-john-surroundings.blend](models/02-ephesus/basilica-of-st-john-surroundings.blend) | [Obras citadas](models/02-ephesus/CREDITS.md) |

El Segundo Templo y [Éfeso](https://3dbiblemuseum.org/ephesus?lang=es) ya se pueden visitar en el sitio. También puedes descargar aquí sus modelos.

El sitio, la audioguía y las películas están en nueve idiomas: inglés, hebreo, griego, alemán, español, portugués, francés y chino, tanto tradicional como simplificado.

## Abrir un modelo

En la [página principal del repositorio](https://github.com/leveo/3dbiblemuseum-open-source), pulsa **Code › Download ZIP** para descargar todos los modelos (unos 200 MB). No necesitas Git. Si solo quieres un archivo, elígelo en la tabla de arriba y pulsa **Download raw file**. Usa Blender 5.2 o una versión posterior. Las texturas van incluidas en cada archivo de edificio. El archivo con el entorno está vinculado al del edificio que tiene al lado, así que guarda los dos en la misma carpeta.

- Una unidad equivale a un metro y el eje Z apunta hacia arriba.
- Las colecciones (collections) separan las partes reconstruidas de los añadidos hipotéticos y de los elementos expositivos.
- En los archivos de edificios, cada objeto lleva en sus propiedades personalizadas un identificador `id`, el elemento al que pertenece, `component`, y un título, `title`.
- En el Segundo Templo, muestra una sola entrada del vestíbulo a la vez: `B · 14A` o las dos colecciones `14B`. Siguen relatos antiguos distintos. El archivo se abre con `14A`.
- En ese mismo archivo, **Scene › Custom Properties › Walk openings** abre las puertas del Templo y aparta el velo delantero.
- El interior del Santo de los Santos sigue la Misná: dos velos, paredes cubiertas con láminas de oro y una piedra baja. Cuando el texto no da medidas ni motivos, los detalles son propuesta nuestra.
- En la sala anterior están el candelabro, la mesa con los panes y el altar del incienso. La Biblia y los textos rabínicos indican su orden. Las distancias exactas son elección nuestra.
- El sumo sacerdote aparece junto al gran altar, con una oveja para el holocausto, y otra vez en la sala. Otras seis ofrendas están ocultas en `B · 11B`. Muestra una sola a la vez y oculta la oveja.
- En los archivos con el entorno, la línea de tiempo tiene marcadores para las estaciones y las horas de luz solar.

## Hasta qué punto son fiables

Son reconstrucciones basadas en la investigación, no levantamientos. Se ha perdido gran parte de cada edificio. Donde no llegan los datos, la forma es propuesta nuestra, y en algunas partes sobre las que los especialistas discrepan tuvimos que elegir una opción. Las casas, los árboles y la vegetación del entorno son ilustrativos. Ninguno de los autores o instituciones de los créditos ha revisado ni avalado este trabajo, y ningún especialista independiente ha revisado todavía los modelos.

Los modelos se hicieron para el Museo Bíblico 3D con OpenAI Codex, Claude de Anthropic, Blender y Python. En el Segundo Templo, el sumo sacerdote, algunos animales y los recipientes de harina parten de mallas generadas con Tripo Studio. La oveja y el toro adaptan modelos CC0 de Grab3D, y los árboles de todos los entornos se generaron con ProcThreeTree. Los [créditos](models/01-jerusalem-second-temple/CREDITS.md) detallan este material y sus condiciones.

Esta traducción se preparó con ayuda de inteligencia artificial. Aún está pendiente de revisión por especialistas independientes y hablantes nativos.

## Comprobar, corregir o contribuir

Nos gustaría que los especialistas pusieran a prueba estos modelos. Si trabajas en arqueología, historia antigua, estudios bíblicos o judíos, arquitectura o conservación, tu criterio es el que más nos ayudaría. También son muy bienvenidos los museos y los modeladores con experiencia.

- **Comprobar.** Contrasta con los datos una medida, un muro o un edificio entero. Cuéntanos tanto lo que se sostiene como lo que no.
- **Corregir.** Dinos qué está mal y qué fuente lo demuestra.
- **Contribuir.** Aporta una publicación que se nos haya escapado, tu propia investigación, una lectura mejor de un plano o una idea para un nuevo lugar.

[Abre una incidencia (issue)](https://github.com/leveo/3dbiblemuseum-open-source/issues/new) e indica el modelo, el `id` del objeto y una fuente que podamos consultar. Para escribirnos en privado, usa el [formulario del sitio](https://3dbiblemuseum.org/about?lang=es&kind=review#contribute) o la dirección [contributions@3dbiblemuseum.org](mailto:contributions@3dbiblemuseum.org).

En el modo [Investigar](https://3dbiblemuseum.org/jerusalem?lang=es&audience=research) del Segundo Templo, cada parte muestra en qué se basa, las otras interpretaciones y lo que aún se desconoce. [El museo](https://3dbiblemuseum.org/about?lang=es) explica cómo trabajamos y qué hizo la IA.

**Qué ocurre después.** Contrastamos cada aviso con su fuente. Las ediciones terminadas se exportan aquí desde el taller del museo, de modo que una corrección aparece con la edición siguiente. Por eso te pedimos que propongas los cambios en un `.blend` mediante una incidencia y no con un pull request.

Si lo deseas, te nombramos en los créditos. Lo que envías sigue siendo tuyo. Al enviarlo, nos permites usarlo en las exposiciones, en nuestras publicaciones y en estos modelos, según la licencia de cada uno.

## Licencia

Copyright (C) 2026 3dbiblemuseum.

Los modelos, las texturas y las imágenes de vista previa se publican con la licencia [Creative Commons Atribución/Reconocimiento-CompartirIgual 4.0 Internacional](https://creativecommons.org/licenses/by-sa/4.0/deed.es) (CC BY-SA 4.0). Puedes compartirlos y adaptarlos, también con fines comerciales, siempre que:

- cites la autoría y enlaces la licencia
- indiques qué has cambiado
- compartas el modelo adaptado con la misma licencia.

Un crédito que puedes copiar:

> 3dbiblemuseum, CC BY-SA 4.0, https://github.com/leveo/3dbiblemuseum-open-source

**Las imágenes y los vídeos solo necesitan el crédito.** Es un permiso adicional que damos: lo que renderices a partir de los modelos, como una diapositiva, un vídeo o una página impresa, no tiene que llevar la misma licencia.

Este resumen no es asesoramiento jurídico. El texto válido es el de [`LICENSE`](LICENSE).

Las obras de los créditos pertenecen a sus autores y conservan sus propias condiciones. Cada `.blend` contiene los mismos créditos en un bloque de texto llamado `LICENCE AND CREDITS`.
