# PixelClub — contexto de producto

> Contexto derivado del brief `instrucciones_landing_PixelClub.md`. Las suposiciones se marcan como tales.

## Qué es

PixelClub es un servicio de **videojuegos en la nube por suscripción mensual**: el catálogo corre en servidores y el cliente solo entra con el navegador. No hay consola, no hay descargas y no hace falta un computador potente.

- **Precio:** $25.000 COP / mes. Un solo pago fijo.
- **Problema que resuelve:** consolas, computadores potentes y juegos sueltos cuestan demasiado para el público objetivo.
- **Tecnología:** computación en la nube (streaming del juego) y Big Data (recomendaciones según género y comportamiento).
- **Cliente ideal:** jóvenes colombianos de 16 a 30 años que buscan ofertas. (Suposición: alta afinidad móvil, mayoritariamente Android, sensibles al precio, juegan en gamelas gratuitas y en el celular.)

## Objetivo de esta superficie

MVP para el **método Mago de Oz**: validar interés real antes de construir la plataforma. La página finge el flujo de registro; detrás, una persona o una hoja de cálculo responde.

**No se cobra ni se piden datos de pago.** Por eso la página no puede prometer nada que ocurra hoy: solo registro, descuento de lanzamiento y encuesta.

## Qué mide la página

Nada. El registro es una demostración académica: valida los campos y confirma con un diálogo de
registro exitoso, sin enviar ni guardar los datos en ningún lado. Queda un envío silencioso a
Google Apps Script como gancho opcional, y solo se activa si alguien configura `URL_REGISTRO`;
con la constante sin configurar no ocurre ninguna petición.

## Restricciones duras

- Un solo archivo `index.html` (CSS y JS embebidos). Sin frameworks, sin build.
- Español de Colombia, tono directo.
- Paleta, tipografías y copia literal del brief: mandan sobre cualquier preferencia de diseño.
- **Sin datos inventados en el producto**: precios, catálogo y capacidades salen del brief.
  Las seis opiniones de la sección de prueba social son texto de maqueta (marcadas en el HTML)
  y deben reemplazarse por las respuestas reales del piloto. Sin calificaciones con estrellas,
  sin cifras de usuarios, sin marcas ni juegos reales.
- Las imágenes son marcadores que se auto-reemplazan si existen en `img/`.
- Mobile first real, no un desktop encogido.

## Qué debe creer un visitante en 5 segundos

Que puede jugar lo que quiera desde el celular que ya tiene, por $25.000 al mes, sin comprar nada más. La acción siguiente es dejar nombre y correo.
