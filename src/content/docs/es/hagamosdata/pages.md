---
title: En tu sitio
description: Pon visualizaciones en páginas, arma una página por preguntas con índice y filtros, compártelas y muéstralas en otros sitios.
sidebar:
  order: 11
---

## Agregar una visualización a una página

![Las visualizaciones dibujadas dentro del editor de páginas.](../../../../assets/hagamosdata/es/block-editor.jpg)

Tres formas:

- **Desde la visualización:** en **Muéstrala en tu sitio → Agrégala a una página**, elige la página (o una nueva, en borrador) y haz clic en **Agregarla**.
- **Con el bloque:** en el editor de páginas, agrega el bloque **Red Jaguar Hagamos Data** y elige la visualización o la infografía. Quienes usan Hagamos Data la ven dibujada en el editor, tal como saldrá publicada. Otras personas que editan páginas, como quienes tienen el rol de autor, ven su nombre y solo pueden elegir las que ya son públicas (mira [Privacidad](/es/hagamosdata/privacy/#visualizaciones-sin-publicar)).
- **Con el código corto:** `[hagamosdata id="37"]` para una visualización y `[hagamosdata_infografia id="2"]` para una infografía, en un bloque «Código corto». Cada una muestra su código en el editor y en la página del proyecto.

En Elementor, usa el widget **Red Jaguar Hagamos Data** y elige la visualización o la infografía.

## Una página por preguntas

![Una página por preguntas: el índice arriba y los filtros por fecha y por país.](../../../../assets/hagamosdata/es/page.jpg)

En el proyecto, **Para publicarlo → En una página → Crear una página: por preguntas, con índice** arma una página en borrador con:

- un **índice** arriba, que lleva a cada sección y se queda a la vista al bajar;
- los **filtros** de la tabla;
- una sección por pregunta («Las cifras», «¿Cómo cambió?», «¿Dónde pasa?», «¿Cómo se comparan?», «¿Cómo se reparte?»…) con sus visualizaciones.

Cambia los textos, el orden y lo que quieras antes de publicarla. Es una página normal de WordPress.

## Filtros

Los filtros dejan a quien visita ver un año, un país o un tipo. **Todas las gráficas de esa tabla en la página cambian a la vez**, y cada una dice qué filtro tiene. Las que no cambian lo avisan.

1. Elige las columnas en la [tabla](/es/hagamosdata/tables/#filtros-para-el-público), en **Filtros para el público**.
2. Ponlos en la página con **Crear una página** (por preguntas) o con `[hagamosdata_filtros tabla="3"]`.

Los colores no cambian al filtrar: cada valor conserva el suyo.

## Índice y modo oscuro

- `[hagamosdata_indice]`: el índice de la página, con un enlace a cada título.
- `[hagamosdata_modo]`: el botón de modo oscuro en el lugar que elijas. Se activa en [Estilo](/es/hagamosdata/style/#modo-oscuro).

## Lo que ven quienes visitan

Debajo de cada visualización, según lo que elegiste en su editor:

- **Ver los datos:** los números de la gráfica en una tabla, también para lectores de pantalla.
- **Descargar imagen:** para la web (como en la página), publicación cuadrada (1080 × 1080), publicación vertical (1080 × 1350) o historia (1080 × 1920), con título, fuente y fecha.
- **Descargar los datos (CSV):** solo los números de la gráfica.
- **Compartir:** compartir la imagen desde el celular, WhatsApp, X, Facebook, LinkedIn, Bluesky, Telegram y copiar enlace. Son enlaces simples: nada de las redes se carga en tu página. El enlace lleva a esa gráfica, con los filtros que tenía.

## En otro sitio

Para mostrar una visualización o una infografía en otro sitio (el de una organización aliada, por ejemplo):

1. En su editor, abre **Mostrarla en otro sitio** y marca **Permitir que otros sitios la muestren**. Está apagado por defecto: desde afuera solo se ve lo que tú permites.
2. Guarda y pega el código en el otro sitio, en un bloque HTML. Ajusta su altura sola, y los números siguen saliendo de tu sitio.
