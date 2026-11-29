---
title: "Privacidad: qué se publica"
description: Tus datos se quedan en tu sitio; cada visualización publica solo los números que dibuja.
sidebar:
  order: 16
---

## Lo que se queda en tu sitio

- Todo lo que cargas (archivos, celdas pegadas, hojas de Google, tablas) se guarda en tu WordPress. No pasa por servidores de Red Jaguar ni de terceros.
- Tu tabla completa **nunca se publica**.
- Las páginas públicas no piden nada a otros servidores: ni tipografías, ni mapas, ni botones de redes sociales.

## Lo que publica cada visualización

| Tipo | Qué publica |
|---|---|
| Casi todos (barras, líneas, donas, mapas de regiones o círculos, cifras…) | Solo los números que dibuja: por ejemplo, cuántos reportes hay en cada colonia. |
| **Mapa de densidad** | Cuántas filas hay en cada celda de una cuadrícula. No publica lugares, y no muestra las celdas con menos de 3 filas. |
| **Tabla**, **dispersión**, **línea de tiempo** y **mapa de puntos** | Los valores de cada fila en las columnas que elegiste. El mapa de puntos publica la latitud y la longitud de cada una. El editor lo avisa. |

Con [filtros](/es/hagamosdata/pages/#filtros), cada visualización publica también sus números para cada combinación de filtros, nunca las filas. Cuando son muchos, van en un archivo aparte en la carpeta de archivos subidos de tu sitio (`redjaguar-hagamosdata/public/`), para que la página pese menos; son los mismos números.

:::caution[Datos sensibles]
Con datos de víctimas, personas en riesgo o lugares pequeños, no uses los tipos que publican filas. Para mostrar dónde pasa, usa el [mapa de densidad](/es/hagamosdata/maps/#cuatro-estilos) o un mapa por regiones.
:::

## Cuando corriges o borras datos

- Las visualizaciones que publican filas (tabla, dispersión, línea de tiempo y mapa de puntos) cambian en cuanto guardas.
- Las demás pueden mostrar los números anteriores unos minutos (normalmente hasta 15) mientras se recalculan sin que nadie tenga que esperar.
- Si tu sitio usa un plugin de caché de páginas, vacíalo después de quitar datos sensibles: esas copias las guarda ese plugin, no Hagamos Data.

## Visualizaciones sin publicar

Una visualización que todavía no está en ninguna página publicada solo la ven quienes usan Hagamos Data. Otras personas con cuenta en tu sitio (por ejemplo, con el rol de autor o de colaborador) solo ven y pueden elegir las que ya son públicas:

- las que están en una página o entrada publicada;
- las que están en una infografía publicada;
- las que permitiste mostrar en otros sitios.

En lugar de las demás ven un aviso, también en la vista previa de sus borradores.

## Descargas

Quienes visitan solo pueden descargar lo que tú permites en cada visualización: la imagen y, si lo marcas, un CSV con los mismos números que dibuja.

## Hojas de Google

Una hoja conectada debe estar compartida con un enlace. Quien consiga ese enlace puede leer toda la hoja. Mira [Cargar datos](/es/hagamosdata/get-data/#hoja-de-google-conectada).

## En otros sitios

Una visualización solo se puede mostrar en otro sitio si lo permites en su editor. Está apagado por defecto.

## La licencia

Una vez al día, el plugin le pregunta a la tienda de Red Jaguar si la licencia es válida. Solo manda la clave, el dominio y la versión del plugin. Mira [Cómo funcionan las licencias](/es/licenses/).

¿Encontraste un problema de seguridad? Escribe a [roar@redjaguar.agency](mailto:roar@redjaguar.agency). Por favor no lo publiques.
