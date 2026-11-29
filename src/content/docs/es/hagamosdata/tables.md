---
title: Tablas
description: Tus datos en filas y columnas, su nombre y su fuente, y los filtros para el público.
sidebar:
  order: 6
---

Una **tabla** son tus datos en filas y columnas, tal como llegaron. Cada tabla tiene tres pestañas: **Datos**, [Limpiar](/es/hagamosdata/clean/) y [Analizar](/es/hagamosdata/analyze/).

## Pestaña Datos

![La pestaña Datos de una tabla, con el lápiz en cada columna.](../../../../assets/hagamosdata/es/table.jpg)

- **Corregir una celda:** haz clic en ella, escribe y sal de la celda. Se guarda sola.
- **Cambiar una columna:** haz clic en su nombre (tiene un lápiz). Puedes cambiar el **Nombre** y el **Tipo de dato**, o usar **Adivinar por los valores**. Luego **Guardar columna**. Ahí también está **Borrar columna**.
- **Agregar fila** y **Agregar columna**, arriba de la tabla. La × al final de cada fila la borra.
- Si la tabla [sigue una hoja de Google](/es/hagamosdata/get-data/#hoja-de-google-conectada), sus celdas son de solo lectura: los cambios se hacen en la hoja.
- **Celdas en naranja:** no parecen del tipo de dato de su columna (por ejemplo, «n/d» en una columna de números). Arréglalas aquí o en Limpiar. Arriba se cuenta cuántas hay en la página.

La tabla se muestra de 100 en 100 filas.

:::tip
Para arreglar muchas celdas a la vez sin tocar el original, usa [Limpiar](/es/hagamosdata/clean/).
:::

## Nombre y fuente

Debajo de la tabla. Decir de dónde vienen los datos hace que tus visualizaciones sean confiables: la fuente se muestra debajo de cada una.

- **Nombre de la tabla**
- **Quién publicó los datos**, por ejemplo: Comisión Nacional del Agua
- **Enlace a los datos originales**
- **Fecha en que los obtuviste**
- **Licencia o condiciones de uso**, por ejemplo: CC BY 4.0, datos abiertos
- **Cada fila es un…** (en singular) y **…y varios son** (en plural), por ejemplo «incendio» e «incendios». Las gráficas y las preguntas usan estas palabras en vez de «filas».

## Filtros para el público

En el mismo cuadro elige hasta dos columnas (**Filtro 1** y **Filtro 2**) de categorías, sí / no o fechas. Quienes visitan una página con esos filtros pueden ver un año, un país o un tipo, y todas las gráficas de esa tabla cambian a la vez.

Ponlos en una página con **Crear una página** (por preguntas) o con el código que aparece ahí, por ejemplo `[hagamosdata_filtros tabla="3"]`. Mira [En tu sitio](/es/hagamosdata/pages/#filtros).

## Borrar una tabla

Al final, **Borrar la tabla**: marca **Sí, borrar esta tabla y sus filas** y confirma. No se puede deshacer.
