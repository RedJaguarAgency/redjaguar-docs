---
title: Mapas
description: Mapas de cualquier país por estados o municipios, tu propio mapa, círculos, puntos y densidad.
sidebar:
  order: 10
---

El tipo **Mapa** responde «¿Dónde pasa?». Elige la pregunta **Mostrar dónde pasa** o el tipo Mapa en el editor de la [visualización](/es/hagamosdata/visualizations/).

## El mapa

En **Mapa de** eliges:

- **Mundo (países).** Viene con el plugin.
- **Los estados, provincias o municipios de un país.** Elige el **País** y el **Nivel** (estados, provincias; o municipios, distritos) y haz clic en **Descargar su mapa**. Se descarga una sola vez de [geoBoundaries](https://www.geoboundaries.org/) y queda guardado en tu sitio. Puede tardar un minuto.
- **Usar tu propio mapa (GeoJSON):** sube el archivo, ponle un nombre («Municipios de Nicaragua 2024») y quién lo hizo, que se muestra bajo el mapa.

Tus páginas nunca piden nada a otros servidores: el mapa se sirve desde tu sitio.

### Que los nombres coincidan

Tu columna de lugares debe tener los nombres o códigos de los países, estados o provincias. Si alguno no coincide con el mapa, el editor te dice cuáles. Corrígelos en [Limpiar](/es/hagamosdata/clean/) con **Cambiar un valor por otro**, escribiéndolos como los escribe el mapa.

Si dos municipios se llaman igual en distintos estados, escríbelos como «Nombre, Estado».

:::note
En algunos países, geoBoundaries tiene el primer nivel incompleto (por ejemplo, 12 de 17 departamentos). El nombre del mapa lo avisa: «— incompleto: 12 de 17».
:::

## Cuatro estilos

![Un mapa de densidad: dónde se concentran los incendios, sin publicar lugares.](../../../../assets/hagamosdata/es/maps.jpg)

| Estilo | Para qué |
|---|---|
| **Regiones de color** | Cada región se colorea según su valor: más oscuro es más. Sirve para ver dónde; para comparar valores exactos, las barras se leen mejor. |
| **Círculos** | Un círculo en cada región, más grande cuanto más. Mejor para conteos: un país grande no parece «peor» por su tamaño. |
| **Puntos** | Un punto por fila, con dos columnas de números: **Latitud** y **Longitud**. Opcional: el nombre de cada punto y un color por grupo. |
| **Densidad** | Dónde se concentran las filas con latitud y longitud, en una cuadrícula de colores. |

:::caution[Puntos y datos sensibles]
El mapa de **puntos publica lugares**: la latitud y la longitud de cada fila. No lo uses con datos sensibles (víctimas, personas en riesgo, domicilios). Usa **densidad**: solo publica cuántas filas hay en cada celda de la cuadrícula, redondea la zona a esa cuadrícula y no muestra las celdas con menos de 3 filas.
:::
