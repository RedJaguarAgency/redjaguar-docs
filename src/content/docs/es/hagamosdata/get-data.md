---
title: Cargar datos
description: Sube un Excel o CSV, pega celdas, conecta una hoja de Google o haz tu tabla a mano.
sidebar:
  order: 5
---

En el proyecto, haz clic en **Cargar datos**. Todo lo que cargas se queda en tu sitio. Solo se publica lo que pongas en una visualización.

## Cuatro formas

| Forma | Cómo |
|---|---|
| **Subir un archivo** | Excel (.xlsx) o CSV. Desde Hojas de cálculo de Google: Archivo → Descargar → Microsoft Excel. El tamaño máximo lo pone tu servidor y se muestra debajo. Haz clic en **Subir y revisar**. |
| **Pegar desde una hoja de cálculo** | Selecciona las celdas en Excel o en Google Sheets, con sus títulos, cópialas y pégalas en el cuadro. Haz clic en **Revisar**. |
| **Hacer la tabla aquí** | Escribe el **Nombre de la tabla** y las **Columnas, una por línea**. Haz clic en **Crear la tabla** y llénala a mano. |
| **Conectar una hoja de Google** | Pega el **Enlace de la hoja** y elige **Volver a leerla cada** 1, 6 o 24 horas. Haz clic en **Leer la hoja y revisar**. |

Una tabla puede tener hasta 50,000 filas y 100 columnas.

## Revisa tus datos antes de cargarlos

![Revisar los datos antes de cargarlos: qué es cada fila y el tipo de cada columna.](../../../../assets/hagamosdata/es/get-data.jpg)

Antes de cargar, el plugin te muestra lo que encontró:

- **La primera fila tiene los nombres de las columnas:** desmárcala si tus datos empiezan en la primera fila.
- **Hoja:** si el Excel tiene varias, elige cuál.
- **Nombre de la tabla.**
- **¿Qué es cada fila?** (opcional): por ejemplo «reporte» y «reportes». Así las gráficas y las preguntas dirán «reportes» en vez de «filas».
- **Columnas:** para cada una, **Cargar** (desmarca las que no necesitas, como correos o teléfonos), el **Nombre**, el **Tipo de dato**, cómo **Se escribe así** (para fechas y números) y unos **Ejemplos**.
- **Primeras filas:** cómo se ven tus datos.

Haz clic en **Cargar los datos**. Si te equivocaste, **Cancelar y borrar los datos subidos**.

### Tipos de dato

El plugin adivina el tipo de cada columna. Revísalo: de eso depende lo que podrás hacer con la columna después.

| Tipo | Para qué |
|---|---|
| **Texto** | Nombres, descripciones, cualquier cosa para leer. |
| **Categoría** | Pocos valores que se repiten (estado, sexo, tipo): sirven para agrupar y contar. |
| **Número** | Cantidades que puedes sumar, promediar o comparar. |
| **Fecha** | Días, meses o años: para ver cómo cambia algo con el tiempo. |
| **Sí / No** | Solo dos respuestas: sí o no, verdadero o falso. |
| **Enlace** | Direcciones web. |

Puedes cambiar el tipo después, en la [tabla](/es/hagamosdata/tables/). Tus datos nunca se reescriben al cambiarlo.

## Hoja de Google conectada

Sigue trabajando en tu hoja: la tabla la sigue sola y tus [pasos de limpieza](/es/hagamosdata/clean/) se vuelven a aplicar a los datos nuevos.

- Para poder leerla, la hoja debe estar compartida con «Cualquier persona con el enlace» o publicada en la web.
- Cada lectura reemplaza las filas por las de la hoja. Por eso, en la tabla las celdas son de solo lectura: arregla los datos en la hoja o con pasos de limpieza.
- En la tabla, el cuadro **Sigue una hoja de Google** tiene **Leer la hoja ahora** y **Dejar de seguir la hoja**.

:::caution[Datos sensibles]
Quien consiga el enlace puede leer toda la hoja. Para datos sensibles, conecta una copia que tenga solo las columnas que necesitas.
:::
