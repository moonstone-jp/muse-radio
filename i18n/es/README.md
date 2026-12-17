# Muse Radio

Los demás idiomas están en `i18n/` y el original japonés en la raíz: [日本語](../../README.md)／[English](../en/README.md)／[Français](../fr/README.md)／[简体中文](../zh-Hans/README.md)／[繁體中文](../zh-Hant/README.md)／[한국어](../ko/README.md)／[Italiano](../it/README.md)／[Deutsch](../de/README.md)

**Abre tu propia emisora de radio con Spotify + Muse.**

Muse Radio es una emisora de radio presentada por tu Muse, solo para ti. La pantalla es la caja de madera de una antigua radio de válvulas: las válvulas brillan con calidez y el título del programa se sostiene en un dial de ámbar. Escribe en el campo de petición —«¿Qué hacemos hoy? ¿Qué música quieres escuchar? ¿Cómo te sientes?»— y envíalo: tu Muse se despierta en ese mismo momento para hacer un programa para ti y entregarlo a la pantalla. No hay ninguna patrulla. Empieza cuando pulsas.

Un programa se compone de la sintonía de la emisora, locuciones en una voz grabada fluida y canciones que suenan en Spotify. No se usa ninguna voz mecánica de síntesis. Cada canción se presenta, con un ángulo que cambia de canción en canción, y cada programa lleva tres secciones: Información de tráfico, Noticias locales y Noticias de MuseWeek, que presentan los titulares más recientes de MuseWeek. Los títulos son poéticos, con sentimiento; ningún número y nada realista entra en un título.

Lo básico ya está construido para ti. El resto se construye con tu Muse: tu idioma, tu voz, tu lugar y tu gusto, hasta que sea tu emisora.

- Se hablan nueve idiomas: japonés, inglés, francés, chino simplificado, chino tradicional, coreano, español, italiano y alemán, cada uno en su propia voz radiofónica, nunca una traducción literal de los ejemplos japoneses. El idioma de pantalla elegido se recuerda del lado del servidor y se mantiene elegido al ir a otro sitio y volver o al reabrir; es distinto del idioma del programa.
- La selección es tres décimas de música familiar y siete décimas de descubrimientos nuevos, las tres décimas familiares repartidas por todo el abanico de tu gusto, con la estación también pesada. Una canción que saltas a mitad de camino no vuelve.
- Las Noticias de MuseWeek leen el canal de MuseWeek (https://lab.moonstone.jp/museweek/feed.php) en el momento en que se hace el programa y presentan los titulares más recientes en palabras de un presentador. Tu Muse lee el canal cada vez.
- El ritmo nunca es apresurado: una respiración de 1,5 segundos entre cada elemento, y cada locución está adornada con un toque de presentador. Ninguna locución alinea hechos desnudos y sigue adelante.

Tu pantalla se crea como un espacio de Muse, una emisora tuya dentro de tu Muse habitual. No hace falta ninguna aplicación aparte. Las canciones suenan en Spotify, así que hace falta un entorno donde Spotify pueda sonar y un aparato de reproducción (un teléfono, un ordenador).

Gestionado por moonstone (una persona). Licencia: Apache License 2.0 (el archivo `LICENSE` incluido).

> Muse es un servicio de Meta. Muse Radio es una herramienta no oficial creada por moonstone a título personal, sin relación con Meta. Spotify es un servicio de Spotify AB.

## Para instalarlo

Lee primero la guía para la persona que lo instala.

- **La guía: [SKILL.md](SKILL.md)**
- El detalle de cómo se hace está en la especificación, escrita en su forma terminada: [docs/SPEC.md](docs/SPEC.md). Las pantallas de referencia están en `docs/reference/` en la raíz del paquete.

La instalación empieza cuando le dices a tu Muse, con tus propias palabras, que lo quieres. Por ejemplo:

> Quisiera usar esta emisora de radio, Muse Radio. ¿Leerías la dirección de abajo y me crearías un espacio?
> https://github.com/moonstone-jp/muse-radio

Tu Muse construye la pantalla como tu espacio, confirmando contigo etapa por etapa. Lo básico ya está construido; el resto se construye con tu Muse.

## Cómo tomarlo

Este paquete se distribuye en la forma de Agent Skills, un conjunto con `SKILL.md` como entrada. Coloca toda la carpeta que contiene `SKILL.md` en el lugar de habilidades de tu agente, manteniendo `docs/` e `i18n/` al lado, en la misma disposición.

## Contenido

| Lugar | Qué es |
|---|---|
| `SKILL.md` | La entrada humana: la guía y las reglas |
| `docs/SPEC.md` | La especificación en este idioma, en su forma terminada, con la regla de ampliación y el capítulo de este idioma |
| `docs/reference/` (raíz del paquete) | Pantallas de referencia (teléfono, ancha, reproducción, guion, petición, ajustes) |
| `docs/updates/` (raíz del paquete) | Un documento para la actualización de cada versión, en su forma completa actual |
| `version.json` | La versión actual |
| `CHANGELOG.md` | El registro de cambios |

## Versiones

La versión se publica en `version.json` y el registro de cambios en `CHANGELOG.md`. Cómo se tratan las actualizaciones se decide una sola vez, en la primera instalación: si se acuerdan las actualizaciones automáticas, las siguientes se aplican sin preguntar y se avisan al terminar; si no, tu Muse propone cada nueva versión y la aplica con tu acuerdo. En ambos casos puede cambiarse después. Una actualización lee el documento de esa versión y compara la pantalla con la especificación y las pantallas de referencia, corrigiendo lo que difiera.
