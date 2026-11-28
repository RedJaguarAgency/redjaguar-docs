---
title: Limpiar
description: Arregla espacios, nombres escritos de distintas formas y filas vacías o repetidas, sin tocar tus datos originales.
sidebar:
  order: 7
---

La pestaña **Limpiar** de cada tabla arregla tus datos con **pasos**. Los pasos se aplican en orden, de arriba abajo, sobre tus datos originales, que **nunca cambian**. Puedes quitar o desmarcar un paso cuando quieras.

## Problemas encontrados

El plugin revisa tus datos y te dice qué encontró, por ejemplo:

- **En «Colonia», 6 valores parecen estar escritos de distintas formas.** Abre **Verlos y unificar**: cada grupo («Centro» (54), «centro» (4)) tiene un cuadro **Escribirlos así**. Desmarca los que no son lo mismo y haz clic en **Agregar el paso que los unifica**.
- **Valores que no parecen del tipo de su columna.** Con **Ir a la tabla** los corriges a mano, o cambia el tipo de dato de la columna.

## Pasos de limpieza

![La pestaña Limpiar: problemas encontrados, pasos de limpieza y cómo quedan los datos.](../../../../assets/hagamosdata/es/clean.jpg)

En **Agregar un paso…** eliges:

| Paso | Qué hace |
|---|---|
| **Quitar espacios de más** | Al principio, al final y dobles. |
| **Cambiar mayúsculas y minúsculas** | Primera letra en mayúscula, Cada Palabra Con Mayúscula, TODO EN MAYÚSCULAS o todo en minúsculas. |
| **Cambiar un valor por otro** | Por ejemplo, «CDMX» por «Ciudad de México». |
| **Rellenar celdas vacías** | Con el valor que escribas, en las columnas que elijas. |
| **Quitar filas con celdas vacías** | Cuando están vacías las columnas que elijas (alguna o todas). |
| **Quitar filas repetidas** | Las que se repiten en las columnas que elijas; queda la primera. |
| **Quedarse solo con algunas filas** | Las que cumplen una condición en una columna, por ejemplo, solo un año o solo un estado. |

Cada paso se puede desmarcar (para ver los datos sin él), subir, bajar o quitar con la ×.

Haz clic en **Guardar los pasos** para conservarlos, o en **Descartar cambios**. Si sales con pasos sin guardar, el plugin te avisa.

## Así quedan tus datos

A la derecha ves el resultado mientras eliges: cuántas filas había antes y cuántas quedan, y cuántas filas tienen celdas cambiadas. Marca **Mostrar solo las filas con cambios** para revisar solo esas, resaltadas.

Las [visualizaciones](/es/hagamosdata/visualizations/) y el [análisis](/es/hagamosdata/analyze/) usan siempre los datos limpios.

:::tip[Con una hoja de Google]
Si la tabla [sigue una hoja de Google](/es/hagamosdata/get-data/#hoja-de-google-conectada), tus pasos se vuelven a aplicar cada vez que llegan datos nuevos.
:::
