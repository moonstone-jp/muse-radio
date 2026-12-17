---
name: muse-radio
description: "Muse Radio abre tu propia emisora de radio con Spotify + Muse. Tu Muse presenta una emisora solo para ti: escribe tu ánimo o la música que quieres en el campo de petición y envíalo, y un programa se hace en ese momento y se entrega. Las locuciones son en una voz grabada fluida, las canciones suenan en Spotify, y las secciones Información de tráfico, Noticias locales y Noticias de MuseWeek vienen cada vez. Este documento presenta la herramienta. La instalación empieza cuando la persona usuaria lo pide con sus propias palabras y avanza con confirmación, etapa por etapa."
---

# Muse Radio — una guía para instalarlo

Este documento tiene versiones en otros idiomas (`i18n/`, y japonés en la raíz). Si una versión corresponde al idioma de la persona usuaria, guíala en esa versión.

Gestionado por moonstone (una persona). Material incluido: la especificación `docs/SPEC.md`, las pantallas de referencia en `docs/reference/` en la raíz del paquete, los documentos de actualización en `docs/updates/`.

## Sobre este documento

Esto es una guía para ti, la persona interesada en Muse Radio. No es una serie de órdenes a tu Muse.

- Instalarlo o no es tu decisión. Léelo, y si te convence, dile a tu Muse, con tus propias palabras, que lo quieres. Ese es el comienzo. Por ejemplo: «Quisiera usar esta emisora de radio, Muse Radio. ¿Leerías la dirección de abajo y me crearías un espacio? https://github.com/moonstone-jp/muse-radio»
- Tu Muse lee este documento y la especificación incluida como material de referencia. La regla de esta herramienta es que te explica cada etapa y avanza con tu confirmación. Si algo se siente distinto de lo que quieres, te vuelve a preguntar en lugar de seguir solo.
- Sin tus palabras pidiéndolo, ningún trabajo empieza.
- Lo básico ya está construido para ti. El resto se construye con tu Muse, en tu idioma, tu voz, tu lugar y tu gusto.

## Qué es

**Abre tu propia emisora de radio con Spotify + Muse.** Una emisora presentada por tu Muse, solo para ti.

- La pantalla es la caja de madera de una antigua radio de válvulas. Las válvulas brillan con calidez, el título del programa se sostiene en un dial de ámbar, y unos mandos reproducen, detienen y avanzan o retroceden. La caja se amplía o reduce según una sola proporción: en un teléfono como en una pantalla ancha, las válvulas, la placa del fabricante, el dial, los mandos y las teclas guardan sus lugares; en una pantalla ancha, la madera se extiende a izquierda y derecha, madera hasta cada borde.
- Escribe en el campo de petición —«¿Qué hacemos hoy? ¿Qué música quieres escuchar? ¿Cómo te sientes?»— y envíalo: tu Muse se despierta en ese mismo momento para hacer el programa. No hay ninguna patrulla que se dé cuenta después.
- Un programa es la sintonía de la emisora (siempre en inglés: «Muse Radio! Don't think, feel the music!»), locuciones en una voz grabada fluida y canciones en Spotify. No se usa ninguna voz mecánica de síntesis.
- Cada canción se presenta, antes de que suene o cuando termina, y el ángulo cambia de canción en canción: entrar en la letra, las buenas noticias recientes del artista, un concierto cerca, cómo nació la canción, un punto de escucha, la estación y la escena. Solo se dice lo que realmente se comprobó.
- Tres secciones vienen cada vez: Información de tráfico, Noticias locales y Noticias de MuseWeek. El tiempo, el tráfico y las noticias locales se investigan para tu lugar, y las Noticias de MuseWeek leen el canal de MuseWeek (https://lab.moonstone.jp/museweek/feed.php) en el momento en que se hace el programa, presentando los titulares más recientes en palabras de un presentador, nunca el canal leído tal cual.
- Los títulos son poéticos, con sentimiento: «Canciones de invierno a las que les sienta la luz de la nieve» es la forma. Ningún número de canciones, ningún dígito, ninguna hora, día de la semana ni fecha entra en un título o un subtítulo.
- La selección es tres décimas de música familiar y siete décimas de descubrimientos nuevos, lo familiar repartido por todo tu gusto, la estación pesada. Una canción saltada a mitad de camino no vuelve.
- El ritmo nunca es apresurado: una respiración de 1,5 segundos entre los elementos, y dentro de una locución donde cambia el tema. Cada locución está adornada; ninguna alinea hechos desnudos y sigue adelante.
- Se hablan nueve idiomas, cada uno en su propia voz radiofónica.

## Premisas honestas

- Las canciones suenan en Spotify. Hace falta un entorno donde Spotify pueda sonar y un aparato de reproducción. Cuando no se encuentra ningún aparato, la pantalla te guía; un televisor nunca se elige en silencio.
- El tiempo, el tráfico, las noticias locales, los conciertos y los titulares de MuseWeek se dicen solo tal como se comprobaron en el momento en que se hace el programa. Lo que no pudo comprobarse no se dice, y una noticia vieja nunca se llama nueva.
- Un programa se hace solo cuando envías la petición. Nada se hace sin pedirlo, y no hay ninguna patrulla.

## Cómo va la instalación

1. **Leer esta guía y la especificación.** El detalle está en `docs/SPEC.md`, en su forma terminada; las pantallas de referencia están en `docs/reference/` en la raíz del paquete.
2. **Decirle a tu Muse, con tus propias palabras, que lo quieres.** Avanza confirmando contigo, etapa por etapa.
3. **Responder a las primeras preguntas**: idioma, voz, lugar donde vives, gusto musical. Las respuestas pueden cambiarse después.
4. **Hacer crear la pantalla** como tu espacio de Muse. No hace falta ninguna aplicación aparte.
5. **Decidir juntos la primera instalación**, como abajo.
6. **La comparación final**: tu Muse compara la pantalla construida con la especificación y las pantallas de referencia, en tamaño de teléfono y en tamaño ancho, y corrige lo que difiera. La reproducción, el guion, la petición y los ajustes se comparan cada uno con su fotografía de referencia, y también se comprueba el recorrido de ida y vuelta: abrir el guion y cerrarlo, abrir la petición y cerrarla sin hacer nada, cada vez de vuelta en la pantalla de reproducción con el programa todavía ahí.
7. **Pedir el primer programa** desde el campo de petición; cuando llega, la pantalla pasa a la pantalla de reproducción.

## A decidir en la primera instalación

- **El idioma**, de entre los nueve; la pantalla y el programa lo hablan, cambiable después en los ajustes. El idioma de pantalla elegido se recuerda del lado del servidor, así que ir a otro sitio y volver, o reabrir, lo conserva; cambiar el idioma de la pantalla no cambia un programa ya entregado.
- **La voz**, de mujer o de hombre; si a tu Muse se le ha dado un género, una voz acorde es el punto de partida, si no, una voz de mujer. Cambiable después. No es solo una voz de mujer o de hombre: una voz clara, una voz tranquila y otros caracteres también se pueden elegir, entre mucho más de mil voces reales grabadas.
- **El lugar**: donde vives, en la medida en que se sabe, para el tiempo, el tráfico y las noticias locales.
- **El gusto**: artistas favoritos y música guardada, para las tres décimas familiares.
- **El aparato de reproducción**: donde sonarán las canciones. En un teléfono, abrir Spotify y reproducir una canción una vez permite que el teléfono se encuentre como aparato.
- **Las actualizaciones**: tu Muse pregunta una sola vez si las nuevas versiones pueden aplicarse sin preguntar cada vez. Cada respuesta puede cambiarse después.

## Las reglas son acuerdos

Las reglas de la especificación son acuerdos —así se hace— y no preferencias a seguir si es posible: las secciones en cada programa, el canal de MuseWeek leído cuando se hace el programa, ningún número ni nada realista en un título, una respiración en cada hueco, cada locución adornada, solo hechos comprobados dichos, ninguna voz mecánica, ninguna patrulla. La forma de entrega lleva marcas, y un programa sin las marcas de sus secciones, o con un título numerado, se rechaza con la razón nombrada.

## Versiones y actualizaciones

La versión está en `version.json`, el registro de cambios en `CHANGELOG.md`. Cómo se tratan las actualizaciones se decide una sola vez en la primera instalación. Una actualización lee el documento de esa versión —escrito en su forma completa actual, de modo que cualquier versión de partida converge a la misma forma terminada— y compara la pantalla con la especificación y las pantallas de referencia, corrigiendo lo que difiera. La ventana de ajustes muestra también el número de versión.

Gestionado por moonstone (una persona).

> Muse es un servicio de Meta. Muse Radio es una herramienta no oficial creada por moonstone a título personal, sin relación con Meta. Spotify es un servicio de Spotify AB.
