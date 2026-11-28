---
title: Cómo funcionan las licencias
description: Qué incluye una licencia de Red Jaguar y qué pasa cuando vence.
sidebar:
  order: 1
---

Los plugins de pago de Red Jaguar (News Sitemap & Schema, DataMaps y Hagamos Data) funcionan con una **licencia por sitio**. Se compra en [redjaguar.agency/plugins](https://redjaguar.agency/plugins/).

## En resumen

- **Una licencia, un dominio.** La licencia funciona en un dominio y en sus copias de prueba `staging.`, `dev.` y `test.` de ese dominio. Las copias en tu computadora (`localhost`, `.local`, `.test`) no necesitan licencia. Mira [Copias de prueba y de desarrollo](/es/licenses/test-copies/).
- **Dura un año y se renueva sola.** Puedes cancelar la renovación cuando quieras desde tu cuenta. Mira [Renovación y vencimiento](/es/licenses/renewal-and-expiration/).
- **Si vence, el plugin sigue funcionando.** Solo se detienen las actualizaciones y el soporte. No se borra nada.
- **Sin licencia, el plugin se bloquea en ese sitio.** Solo muestra su pantalla de Licencia hasta que actives una. Tus ajustes y tus datos se conservan y vuelven como estaban.
- **Puedes pasarla a otro sitio.** Libérala en el sitio anterior o desde tu cuenta, y actívala en el nuevo. Mira [Pasar una licencia a otro sitio](/es/licenses/move-to-another-site/).

## Estados de la licencia

| Estado | Lo que ves en el plugin | Qué funciona |
|---|---|---|
| Activa | "Activa: recibes actualizaciones y soporte." | Todo, con actualizaciones y soporte. |
| Vencida | "Vencida: el plugin sigue funcionando, sin actualizaciones." | Todo, sin actualizaciones ni soporte. |
| No activada en este sitio | El plugin solo muestra su pantalla de Licencia. | Nada hasta que actives una licencia. Los datos se conservan. |
| Cancelada (después de un reembolso o un contracargo) | "Esta licencia fue cancelada." | Lo mismo que sin licencia. |

## Qué le manda el plugin a la tienda

Una vez al día, el plugin le pregunta a la tienda de Red Jaguar (redjaguar.agency) si la licencia es válida y si hay una versión nueva. Solo manda la clave de licencia, el dominio del sitio y la versión del plugin. Nada de tu contenido, tus usuarios ni tus visitantes.

Si tu servidor no puede conectarse con la tienda por un tiempo, el plugin sigue funcionando con la última respuesta durante **14 días**. Después te pide revisar la conexión.
