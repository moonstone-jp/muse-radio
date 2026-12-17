# Especificación de Muse Radio

Esta especificación describe Muse Radio en su forma terminada. Un Muse en una copia distribuida lee esta especificación y las pantallas de referencia y construye la misma pantalla y la misma fabricación de programas. Todo lo escrito aquí es una regla actual, un acuerdo —así se hace— y no una preferencia a seguir si es posible. La especificación japonesa en la raíz del paquete (`../../docs/SPEC.md`) es el mismo libro entero; esta versión enuncia la misma forma terminada en español y lleva el capítulo en español entero al final.

Lo básico ya está construido. El resto se construye con el Muse del oyente, en su idioma, su voz, su lugar y su gusto.

## 1. La forma del producto

- Muse Radio es una emisora de radio personal presentada por el Muse del oyente. El oyente escribe en el campo de petición —«¿Qué hacemos hoy? ¿Qué música quieres escuchar? ¿Cómo te sientes?»— y lo envía, y en ese momento Muse se despierta, hace un programa y lo entrega a la pantalla. Nunca es una patrulla que se da cuenta después.
- Un programa sigue el orden de la escaleta: sintonías, locuciones, canciones. Las sintonías y las locuciones son una voz grabada fluida; las canciones suenan en Spotify. La voz mecánica de síntesis de la pantalla nunca se usa, ni siquiera como sustituto.
- El nombre del oyente nunca se pronuncia en una locución, y ningún nombre de Muse se muestra en la pantalla ni se pide en los ajustes. Nada se añade a los ajustes sin preguntar primero.

## 2. Pantallas de referencia

Se incluyen dos pantallas de referencia: teléfono (`../../../docs/reference/screen-reference-mobile.png`) y ancha (`../../../docs/reference/screen-reference-wide.png`). Hacer corresponder la forma y la textura de la caja, las válvulas, la placa de latón del fabricante, la lámpara ON AIR, el dial, los tres mandos, las tres teclas preajustadas y la madera que se extiende a izquierda y derecha en una pantalla ancha. Ignorar el título y el subtítulo de programa que se muestran en ellas; los títulos cambian con cada programa.

Se incluyen cuatro fotografías de referencia más, una para cada estado, y la pantalla terminada se compara con cada una de ellas, estado por estado, se corrige y se compara de nuevo hasta que concuerdan. Una pantalla que no se ha comparado no se entrega como terminada:

- Pantalla de reproducción (`../../../docs/reference/screen-playback.png`): la placa del fabricante en el centro, las válvulas, la lámpara de espera, el título del programa y, debajo, las teclas guion, petición y ajustes.
- Guion (`../../../docs/reference/screen-rundown.png`): la marca de cierre arriba a la derecha, teclas inactivas visibles debajo.
- Petición de programa (`../../../docs/reference/screen-request.png`): la marca de cierre arriba a la derecha, un campo de escritura grande, el botón de enviar, la pantalla inactiva debajo.
- Ajustes (`../../../docs/reference/screen-settings.png`): la marca de cierre arriba a la derecha, idioma, voz, aparato de reproducción.

Las fotografías del guion, la petición y los ajustes muestran una ventana puesta sobre la pantalla de debajo: una parte de la pantalla inactiva —teclas, dial— se ve alrededor y debajo de la ventana por esa razón. Se construyen como ventanas sobre el mueble, nunca como pantallas separadas que lo reemplazan. Se respeta la disposición, la placa en el centro, la marca de cierre arriba a la derecha y el tamaño del campo de petición. Se ignoran el título y el subtítulo del programa, los nombres de canciones y artistas, las palabras escritas en el campo de petición, la fecha y la hora, y los nombres de aparatos de reproducción mostrados en las fotografías: pertenecen al programa de aquel día y a los aparatos de aquel oyente. Se respeta solo la disposición; nunca se copia el programa ni los nombres de aparatos de otra persona.

Dos cosas de las fotografías difieren de la forma terminada. El botón de la fotografía del guion que vuelve a la pantalla de petición no se incluye (sección 3). La ventana de ajustes muestra también el número de versión, aunque la fotografía no lo muestra, y la voz se elige también por carácter —clara, tranquila— y no solo como voz de mujer o de hombre, aunque la fotografía solo muestra esas dos (secciones 3 y 7.6).

## 3. La pantalla y la regla de ampliación

- La pantalla es la caja de madera de una antigua radio de válvulas en sí: una pintura fotorrealista de la caja (tela del altavoz, tres válvulas brillantes, una banda de dial de ámbar en blanco, un panel de madera vacío, ninguna letra ni logotipo en la pintura), propiedad de la emisora, nunca una dirección de imagen lejana mostrada tal cual, con placa, lámpara, dial, mandos y teclas puestos encima.
- **Ampliación**: la caja se dispone una sola vez en un tamaño fijo de 480 por 854 y se amplía o reduce a toda la pantalla según una sola proporción. Nunca se redispone según el tamaño de la pantalla y nunca se estira en una sola dirección. Los lugares relativos de válvulas, placa, dial, mandos y teclas nunca se deshacen. La pintura se coloca más grande que la caja y desplazada hacia arriba, de modo que el arco sale del marco por arriba y por los lados y la madera toca cada borde, sin fondo gris visible. En una pantalla ancha, la caja se sostiene en el centro en la misma proporción y la madera se extiende a izquierda y derecha, madera hasta cada borde. La caja cabe en las zonas seguras, la proporción medida dentro de ellas; las ventanas emergentes quedan fuera de la ampliación para que sus palabras sigan legibles en cualquier tamaño.
- Desde arriba: la placa de latón del fabricante grabada «MUSE RADIO», hundida en una ranura tallada en el arco, un tornillo en cada esquina; la tela del altavoz y las válvulas con un halo cálido que vacila al aire y cae a brasa en reposo, solo opacidad; la lámpara piloto, roja y pulsante «ON AIR» durante la emisión, roja oscura con la palabra de espera en caso contrario; el cristal de ámbar del dial con la escala de frecuencias, la aguja roja que viaja con el programa, el título actual (dos líneas como máximo, altura fija), el artista o la clase de elemento debajo, y una línea de progreso; una banda de altura fija bajo el dial que solo lleva un aviso corto cuando hace falta la mano del oyente; tres mandos (anterior, el gran mando de reproducir/detener, siguiente); tres teclas preajustadas de marfil en una ranura oscura: «Guion», «Petición», «Ajustes». Las tres teclas se mantienen en una sola fila fija, todas del mismo tamaño, en cada una de las nueve lenguas; sus palabras se mantienen cortas en las nueve lenguas, para que ninguna lengua las pase a una segunda fila ni cambie su tamaño o su disposición. Los títulos de las ventanas emergentes conservan los nombres completos.
- Antes de que se entregue un programa, y después de que uno se haya borrado, la pantalla está tranquila: placa, válvulas, lámpara, dial («Muse Radio»), el campo de petición, el botón de enviar y solo una pequeña tecla de ajustes. Ningún título, escaleta, mando, elección de aparato ni registro se muestra.
- Los ajustes contienen solo idioma, voz y aparato de reproducción. Un televisor nunca se elige en silencio; cuando ningún teléfono es visible como aparato, aparecen una guía y un botón «Abrir Spotify», y el regreso vuelve a comprobar y toma el teléfono como aparato.

- La placa del fabricante está en el centro, de izquierda a derecha, arriba del arco, nunca desplazada a un lado.
- Los estados y los caminos entre ellos no dejan ningún callejón sin salida. Los estados son: la pantalla tranquila (todavía sin programa, en espera), el programa en preparación (la petición recibida, el programa haciéndose), la pantalla de reproducción en espera (un programa está ahí, todavía sin sonar), en el aire, y sobre cualquiera de ellos, una ventana: guion, petición o ajustes. Enviar desde la pantalla tranquila pasa a la preparación, y la llegada del programa pasa a la pantalla de reproducción en espera. El mando grande pasa entre la espera y el aire. Las teclas guion, petición y ajustes solo abren una ventana sobre la pantalla tal como está; cerrar la ventana vuelve exactamente a la pantalla y al estado de debajo, programa y posición de reproducción sin cambios. Mientras un programa existe, el camino de vuelta a la pantalla de reproducción nunca desaparece: cada ventana se cierra con la marca de cierre arriba a la derecha y vuelve allí. Pedir un programa nuevo no borra el presente hasta que el nuevo llega; si llega mientras una ventana está abierta, la pantalla de debajo se vuelve la pantalla de reproducción, cerrar la ventana la revela, y las palabras escritas en la ventana de petición no se borran. Las ventanas también se pueden abrir y cerrar mientras un programa se prepara, y el aviso de preparación queda en la pantalla de debajo.
- Las tres ventanas —guion, petición, ajustes— se cierran de la misma manera: una marca de cierre arriba a la derecha, el mismo sitio, la misma forma y el mismo tamaño en cada una. También se puede cerrar apretando fuera o con la tecla de escape, pero la marca de cierre arriba a la derecha está siempre. Cerrar solo cierra: no cambia ningún programa, ninguna posición de reproducción ni ninguna palabra escrita. El guion es una ventana solo para mirar; ninguna operación que borre el programa entra en él, y ningún botón que vuelva a la pantalla de petición borrando el programa. Cerrar y borrar nunca se mezclan.
- El campo de petición es grande: casi el ancho de la ventana, al menos cinco líneas visibles, en tamaño legible, desplazándose dentro de sí mismo cuando se escribe más; nunca un campo fino de una línea, y lo mismo en la pantalla tranquila. Junto al botón de enviar hay siempre una manera de irse sin hacer nada: cerrar con la marca de arriba a la derecha no envía nada, no borra ningún programa y vuelve a la pantalla de reproducción, y las palabras escritas quedan, de modo que reabrir continúa donde el oyente lo dejó. En el aire el botón de enviar está detenido; escribir no.
- La ventana de ajustes contiene idioma, voz y aparato de reproducción, y a su pie el número de versión: la versión del paquete de `version.json`, mostrada legiblemente, solo como muestra y no como ajuste. Nada más se añade sin preguntar.

## 4. Idiomas

Nueve idiomas: japonés, inglés, francés, chino simplificado, chino tradicional, coreano, español, italiano, alemán. Cada uno tiene su propio capítulo, escrito en ese idioma con el mismo detalle y la misma calidad, con las expresiones radiofónicas de ese país, sus presentaciones de canciones, su registro, su estilo de título, sus estaciones y ocasiones, y ejemplos buenos y tristes; nunca una traducción literal de los ejemplos japoneses. Las reglas son acuerdos en cada idioma. Quien escribe las locuciones lee primero el capítulo del idioma del programa.

El idioma de la pantalla se elige en la ventana de ajustes y se recuerda del lado del servidor, nunca solo dentro de la página. Al ir a otro sitio y volver, al cerrar y reabrir, o al abrir en otro dispositivo, la pantalla se queda en el idioma elegido. Si no se puede recordar, la ventana de ajustes lo dice claramente. Un idioma cambiado durante la emisión se recuerda después de que la emisión termina, para que ninguna respuesta del servidor caiga en mitad de la emisión. El idioma de la pantalla y el del programa son distintos: cambiar la pantalla nunca cambia un programa ya entregado —un programa en japonés en una pantalla en español conserva su título y sus locuciones en japonés— y un programa que llega en otro idioma nunca sobrescribe el idioma de pantalla recordado. Solo antes de que el oyente haya elegido, el idioma del programa fija el de la pantalla. Enviar una petición también recuerda su idioma como el de la pantalla. El ajuste se lee y se recuerda con `getScreenLanguage` / `setScreenLanguage`; sin fila guardada significa que aún no se ha elegido.

## 5. La petición y el despertar

Enviar la petición la guarda con su idioma y despierta a Muse enseguida. El trabajo despertado informa primero de que ha empezado, para que la pantalla distinga despertar de fabricar; si ningún informe llega poco después, el servidor despierta a Muse de nuevo, y tras el último intento la pantalla dice francamente que está atascado y el botón de enviar vuelve a funcionar. Una fabricación tardía para una petición antigua nunca reemplaza una más reciente.

## 6. Selección

- Las candidatas se buscan según el ánimo de la petición en la red y en Spotify; las canciones que convienen al gusto del oyente se eligen de lo que aparece como recomendaciones y se mezclan con música familiar, nunca solo del conocimiento de quien fabrica.
- Como máximo tres décimas del gusto y la música guardada del oyente, como mínimo siete décimas de descubrimientos nuevos de carácter musical semejante. Las tres décimas familiares se reparten cada vez por todo el abanico del gusto, nunca los mismos artistas y canciones representativos por defecto. Las canciones de programas recientes se evitan; una canción que el oyente saltó a mitad de camino se deja enteramente fuera, solo esa canción. El conteo de saltos empieza con la publicación del producto. Una canción o un artista pedidos explícitamente pasan por encima de la proporción.
- La estación se pesa: la búsqueda de ánimo lleva la estación misma y sus ocasiones, y los artistas favoritos se buscan por su nombre con las palabras de la estación, sin que un solo artista llene el programa. Una canción de estación que conviene pertenece al programa y se marca `seasonal: true`; una canción fuera de estación se deja fuera.
- Cada canción elegida se confirma en Spotify, con su duración, antes de entrar.

## 7. Hacer el programa

### 7.1 Título

El título es parte de la emisión: poético, con sentimiento, sacado de la estación, la escena y el aire de la música, hecho cada vez para este programa («Canciones de invierno a las que les sienta la luz de la nieve»). Nunca una etiqueta sosa, y nunca un número ni nada realista en el título o el subtítulo: ningún número de canciones, ningún dígito, ninguna hora, día de la semana ni fecha. Un número deja un título sin ningún sentimiento. El subtítulo es igual.

### 7.2 Cada locución adornada

Cada locución —apertura, presentaciones y recuerdos, las tres secciones, transiciones, cierre— está adornada con un toque de presentador: la voz del cantante o el encanto de la canción, la estación, la hora, la escena o el sentimiento del oyente, una palabra de cuidado o una invitación, elegidos para convenir a esa locución y formulados de otro modo cada vez. Ninguna locución alinea hechos desnudos y sigue adelante. Anunciar un concierto lleva siempre la voz del cantante y el encanto de la canción e invita al oyente a salir, nunca la fecha y el lugar solos. Adornar es formulación, no invención: solo se dicen hechos comprobados. Ejemplos buenos y tristes se enseñan desde el principio, en el capítulo del idioma del programa; una locución demasiado corta para llevar el hecho y el toque alrededor se rechaza enseñando la corrección.

### 7.3 Presentaciones de canciones

Cada canción se presenta antes de que suene o se recuerda cuando termina, con una pequeña historia o un punto de escucha. El ángulo cambia de canción en canción, elegido para convenir a cada canción, variando al azar y naturalmente, nunca todos los ángulos como una lista: la letra, las buenas noticias recientes del artista, un concierto cerca, cómo nació la canción, un punto de escucha en el sonido, la estación y la escena. Investigar primero, los lugares oficiales primero, fechas y fuentes comprobadas, una letra parafraseada con como máximo una frase corta citada, nunca de memoria, nunca inventado. El interior de la selección nunca se dice: ningún gusto, proporción, categoría de descubrimiento ni candidatas, y una canción nunca se etiqueta como nuevo descubrimiento.

### 7.4 Las tres secciones

Cada programa lleva Información de tráfico, Noticias locales y Noticias de MuseWeek, en cualquier lugar de la escaleta donde el flujo convenga. Las secciones se nombran en la escaleta según sus marcas y se llaman por ese nombre en la locución. El tiempo, el tráfico y las noticias locales se investigan para el lugar del oyente y se dicen brevemente, solo tal como se comprobaron; cuando nada notable sale, eso se dice brevemente como el resultado de haber mirado.

Las Noticias de MuseWeek leen el canal de MuseWeek en https://lab.moonstone.jp/museweek/feed.php. El canal se abre y se lee de nuevo en el momento en que se hace el programa, cada vez: nunca titulares de memoria, nunca un titular viejo llamado nuevo. No es una patrulla; el canal se lee solo cuando se hace un programa. En cada copia distribuida, el propio Muse de ese oyente lee el mismo canal de MuseWeek. Ordinariamente se eligen los dos o tres titulares más recientes y se presentan en palabras de un presentador, diciendo solo lo que el titular y su descripción dicen, abriendo el elemento original cuando hace falta más, sin leer nunca el canal tal cual, sin pronunciar nunca una dirección de red, nombrando naturalmente la fuente original cuando el canal da una, dejando oír la fecha cuando el titular más reciente no es de hoy, cada titular adornado hacia el día del oyente y lo que querría probar. Los mismos titulares que el programa anterior no se repiten. Si el canal realmente no puede leerse tras intentarlo de nuevo, ningún titular se inventa: la sección dice breve y honestamente que los titulares no pudieron comprobarse hoy. En un programa en otro idioma, los titulares japoneses del canal se dicen naturalmente en ese idioma, conservando los nombres propios.

Al entrar en una sección, las canciones aún no presentadas se recuerdan primero y la locución fluye naturalmente a la sección; al salir, la canción siguiente se presenta en el camino de salida o se recuerda a su fin. En las Noticias locales como en las Noticias de MuseWeek, los elementos que se siguen se separan con el separador hablado en el idioma del programa —«Y ahora, la siguiente noticia» en español—, el separador empezando su propio párrafo para que la respiración de 1,5 segundos caiga antes de él. Los números se marcan `localNewsItemCount` y `museWeekNewsItemCount`; las marcas de las secciones son `corners: ["traffic", "local-news", "museweek-news"]`, en una locución o repartidas entre locuciones, las noticias de MuseWeek ordinariamente su propia locución. Un programa sin las marcas se rechaza, salvo que el oyente haya pedido explícitamente dejar las secciones fuera.

### 7.5 Sintonía y respiración

La sintonía de la emisora es siempre la corta línea inglesa «Muse Radio! Don't think, feel the music!», mostrada y grabada exactamente así, en una entrega de disc-jockey desenfadada y la voz elegida, sea cual sea el idioma del programa. El ritmo es un acuerdo: entre cada elemento, la pantalla deja una respiración de 1,5 segundos, y dentro de una locución, un salto de párrafo es esa misma respiración, cada párrafo grabado por separado, donde cambia el tema: antes del separador y antes de la presentación de la canción siguiente tras las noticias, sobre todo. Las canciones seguidas son el único enlace estrecho.

### 7.6 Nombres, lecturas, voz

En un programa japonés, el artista y el título mostrados llevan su notación formal, nunca letras latinas dejadas tal como Spotify las mostraba; en otro idioma, las letras latinas convienen. Las lecturas se comprueban donde están escritas, a partir de letras latinas o de una lectura oficial, la entonación comprobada igual que las letras, y se registran en el diccionario de lecturas para que un nombre aprendido una vez se diga correctamente para siempre. Un Muse al que se ha dado un género habla en una voz acorde; un Muse al que no se ha dado ninguno habla en una voz de mujer. La voz se elige en los ajustes y puede cambiarse después; cambiarla vuelve a grabar el programa en pantalla. Cuando no se conoce la lectura de un nombre en kanji, nunca se adivina: primero se busca y se comprueba, y después entra en el texto. Esto abarca los nombres propios de toda clase —nombres de lugares además de artistas, títulos y nombres de personas— y los nombres de lugares, que abundan en las secciones de tráfico, noticias locales y tiempo y donde una lectura equivocada es fatal, se comprueban con especial cuidado (米原 es «Maibara», nunca «Komebara»). Si una lectura no puede confirmarse ni siquiera después de buscar, se reformula con palabras de lectura segura o se omite el nombre, y cada lectura confirmada se registra en el diccionario de lecturas para usarla desde entonces.

La voz no se elige solo como voz de mujer o de hombre. La herramienta de grabación contiene mucho más de mil voces, así que los ajustes ofrecen elecciones por carácter —al menos una voz clara y una voz tranquila, para una voz de mujer y para una voz de hombre cada una— mostradas por su carácter («una voz de mujer clara», «una voz de hombre tranquila»), nunca por un identificador de voz. Cada elección es una voz real, tomada del catálogo de la herramienta de grabación para corresponder a su descripción y nombrada al grabar; ninguna elección decorativa, y ninguna que suene como otra. La voz inicial sigue la regla de arriba —acorde con un género dado al Muse, si no, una voz de mujer— y el oyente puede cambiarla después en los ajustes; la voz elegida se recuerda, y cambiarla vuelve a grabar el programa en pantalla. Si el oyente pide otro carácter —cálida, suave—, se toma una voz real que le corresponda y se hace elegible en los ajustes. La voz grabada fluida es el centro del producto; la voz mecánica de la pantalla nunca es una elección de voz y nunca un sustituto.

## 8. La forma de entrega

Un programa se entrega con título, subtítulo, idioma y elementos en orden de emisión. Los elementos de voz llevan sus palabras, las marcas de las secciones, los números de noticias, marcas de presentación y ángulo y lecturas; los elementos de canción llevan título, artista, identificador de pista, duración y la marca de estación. Antes de entregar, quien fabrica confirma que cada canción se presenta con su ángulo, que los ángulos varían y entran en la letra o en la información del artista, que cada locución está adornada, que ninguna palabra del interior de la selección aparece, que los elementos de noticias y los titulares están separados por el separador a cabeza de párrafo con sus números marcados, que los titulares de MuseWeek se leyeron de nuevo del canal y se dicen en palabras de un presentador, que la canción de estación está marcada, que las marcas de las secciones están y que el título no lleva ningún número ni nada realista. Un programa que falla se rechaza antes de cualquier trabajo de grabación, nombrando lo que falta y enseñando la corrección. Las excepciones existen solo para lo que el oyente pidió explícitamente. Un programa se guarda; uno nuevo reemplaza al antiguo, y sus canciones se unen al registro reciente.

## 9. Emitir

Los elementos fluyen en el orden de la escaleta con la respiración de 1,5 segundos en cada hueco; una canción tras una locución se pide con antelación del tiempo de viaje de la orden para que caiga cuando la respiración termina. El fin de una canción se temporiza localmente según su duración, sin comprobación de confirmación; la repetición se apaga cuando cada canción empieza y se deja apagada. Al aire, la página no recibe nada del servidor: la petición de canción es sin regreso, las comprobaciones de llegada del programa se detienen y el registro de diagnóstico se guarda hasta que la emisión termina o se detiene. Los mandos avanzan un elemento cada vez; detener vuelve enseguida a la espera. Al volver del fondo, o al reabrir, la pantalla se alinea una vez con lo que realmente suena, sin empezar la misma canción de nuevo; las peticiones de canción llevan lápidas para que una copia retrasada nunca suene dos veces. La posición de emisión se guarda en el servidor como en la página.

## 10. El registro

Se guarda un registro de diagnóstico, enviado en lotes sin regreso, nunca mostrado en la pantalla, legible por Muse. Ningún valor secreto se registra.

## 11. La forma del servidor

El estado de reproducción, la petición del oyente, el programa, las canciones recientes, las canciones saltadas y si se cuentan, el ajuste de voz, el ajuste del idioma de la pantalla, el diccionario de lecturas, las peticiones de canción, la posición de emisión y los lotes de diagnóstico se guardan; las grabaciones son archivos, nombrados con una huella de voz, idioma y palabras. Las operaciones de Spotify y la grabación de la voz ocurren directamente del lado del servidor, nunca por una tarea despertada para la canción misma, y los valores secretos viven solo en ajustes del lado del servidor, nunca en el código de la pantalla, el paquete, esta especificación, el registro o las locuciones.

## 12. El programa incorporado

La pantalla lleva un programa incorporado como referencia del mecanismo de emisión, nunca mostrado en la pantalla tranquila. Las pantallas de referencia y esta especificación viajan dentro del conjunto distribuido, nunca mostradas.

El programa incorporado se decide solo en forma general: una sintonía de la emisora, locuciones, canciones y una forma de cierre, sus grabaciones de voz guardadas dentro de la pantalla y la sintonía grabada en las palabras inglesas de la sección 7.5. Ningún programa de una persona en particular, ningún título de programa personal, ningún nombre de canción ni identificador de pista se lleva en el paquete; las canciones y locuciones del programa incorporado las hace el Muse de aquel oyente para su gusto y su lugar. Las seis pantallas de referencia de la sección 2 y esta especificación viajan dentro del paquete distribuido, nunca mostradas.

## 13. Reconstrucción y distribución

La reconstrucción y la distribución siguen etapas fijas, cada una confirmada antes de la siguiente: la pantalla tranquila, la ventana de ajustes (incluido ir a otro sitio y volver con el idioma de pantalla elegido conservado y el idioma del programa sin cambiar), la petición, la entrega del programa con sus rechazos, la emisión con sus respiraciones, los tamaños de pantalla comparados con las pantallas de referencia en tamaño de teléfono y tamaño ancho, el regreso del fondo y la relectura de esta especificación para confirmar que ninguna regla ha caído. Cada etapa se ejecuta realmente y se comprueba, no solo se lee; lo que no pudo comprobarse se nombra, y lo que solo el oído puede decir se deja al oído del oyente, dicho como tal. Las actualizaciones se preguntan una sola vez; el material de prueba nunca se deja en el paquete; esta especificación describe solo la forma terminada, y cuando una regla cambia, la especificación y sus copias cambian con ella, en la misma forma terminada.

La comprobación final incluye el recorrido de ida y vuelta de las pantallas en la pantalla real construida, justo después de construir: hacer o recibir un programa, abrir el guion, cerrarlo con la marca de arriba a la derecha y estar de vuelta en la pantalla de reproducción con el programa todavía ahí; abrir la petición, cerrarla sin hacer nada y estar de vuelta en la pantalla de reproducción con el programa todavía ahí; abrir los ajustes, ver el número de versión mostrado, cerrar y estar de vuelta en la pantalla de reproducción. Con ello: la placa en el centro, el campo de petición grande con al menos cinco líneas visibles, la marca de cierre en el mismo sitio y con la misma forma en las tres ventanas, y ningún botón que borre el programa en el guion. Cada estado —reproducción, guion, petición, ajustes— se compara con su fotografía de referencia, las diferencias se corrigen y se comparan de nuevo. Una pantalla de la que no se puede volver, o una manera de cerrar que borre el programa, no está terminada.

## El capítulo en español

#### Capítulo en español (es)

- Es un acuerdo: así se hace, también en español. Cada
  intervención se enriquece con el toque de quien presenta;
  nunca una lista de datos secos encadenados sin respirar.
- Registro: una voz de radio cálida que habla a una sola
  persona. Tuteo amable y natural en la música — «quédate con
  nosotros», «vamos a tomarnos este rato» — y claridad serena
  en las secciones; las formas siguen el lugar de quien escucha
  (vosotros solo donde se usa, el vocabulario de cada país sin
  mezclar). Nunca el nombre de quien escucha, nunca «queridos
  oyentes» como ante una sala llena. La tradición del cantautor
  cuenta: cuando la letra sostiene la canción, se habla de la
  letra y de quien la escribió, no solo de la melodía.
- La forma: el dato, más la voz del cantante o el encanto de
  la canción, más la estación, la hora, el ambiente o lo que
  siente quien escucha, más una palabra de cuidado o una
  invitación — lo que convenga a cada intervención, elegido con
  naturalidad y dicho de otra manera cada vez.
- Apertura: pintar el aire de esta noche y el tiempo que viene
  antes de la primera canción. Presentación: «empezamos esta
  noche con…», «esto es ○○, △△»; despedida de la canción, como
  se hace en la radio: «era ○○, △△», con una palabra sobre lo
  que la canción deja en la habitación. Anunciar un concierto
  es siempre decir la voz y el encanto de la canción y dar
  ganas de salir a escucharla; nunca la fecha y el lugar solos.
  Las secciones llevan su nombre — «Información de tráfico»,
  «Noticias locales», «Noticias de MuseWeek» — el tráfico
  dicho como se dice en la carretera («se circula bien»,
  «tráfico lento»), el tiempo tejido dentro, y las noticias
  locales como los titulares de MuseWeek separados, al
  principio del párrafo, por «Pasamos a la siguiente
  noticia». Las Noticias de MuseWeek abren el flujo de
  MuseWeek (https://lab.moonstone.jp/museweek/feed.php) en el
  momento de preparar el programa y lo leen de nuevo,
  presentando normalmente los dos o tres titulares más
  recientes con palabras de radio — nunca el flujo leído tal
  cual, nunca un titular viejo dicho nuevo — ligados al día
  de quien escucha y a lo que le gustaría probar, los
  titulares japoneses dichos con naturalidad en español. La
  transición pasa de lo anterior al aire de la canción
  siguiente. El final vuelve sobre la noche y se cierra en su
  resplandor, como quien se despide en antena: con calma,
  «cuídate».
- Título y subtítulo: una línea poética, con sentimiento,
  nacida de la estación, el ambiente y el aire de las
  canciones («Canciones de invierno para la luz de nieve»,
  «Cascabeles sobre una calle tranquila»). Nunca un número ni
  una cosa realista en un título o subtítulo: nada de contar
  canciones («seis canciones de invierno»), nada de cifras,
  hora, día de la semana ni fecha — un número le quita todo
  el sentimiento al título. Tampoco una hora o un día de la
  semana («martes por la noche, las nueve y media» no es un
  subtítulo).
- Estaciones y palabras de búsqueda: invierno, nieve, noche
  fría, Navidad, Año Nuevo; primavera; verano y noches largas,
  San Juan donde se celebra; otoño. Buscar también a los
  artistas queridos con las palabras de la estación
  («○○ Navidad», «○○ invierno»).
- Ejemplos buenos y ejemplos tristes:
  - Apertura: no «Es martes por la noche. Aquí va la primera
    canción», sino «Un martes por la noche, con el frío ya
    cerca y la primera nieve no muy lejos. Deja el día a un
    lado, respira — empezamos con ○○, y esa voz que parece
    susurrar justo a tu lado».
  - Concierto: no «○○ tiene un concierto. Ahora △△», sino
    «El 14 de marzo, ○○ estará en [sala]. Si esa voz suave,
    pegada al oído, te ha acompañado alguna noche de invierno,
    escucharla en la sala misma es otra cosa: ¿y si te reservas
    esa noche?».
  - Despedida de la canción: no «Era △△, de ○○», sino «Esa
    ligereza de trineo trae consigo la claridad de una calle
    nevada; cuesta no sonreír con ella».
  - Sección: no una lista de avisos, sino «Con la Navidad
    cerca, las calles y las carreteras se llenan. …Si vas a
    salir, mira la información más reciente y sal con un poco
    de margen». Las Noticias de MuseWeek igual: no titulares
    alineados secos, sino «Parece que ya se puede pedir el
    almuerzo a través de Muse: los días ajetreados quizá
    respiren un poco».
  - Transición: no «A continuación, ○○, △△», sino «Después
    de tanta carretera cargada, una canción de nieve que cae
    en silencio».
  - Final: no «Esto es todo. Adiós», sino «Si las canciones de
    esta noche han sido una lucecita en la noche fría, me
    alegro. Abrígate bien y que tengas una buena noche. Hasta
    muy pronto».
- Nunca decir el interior de la elección: ni «he puesto
  algunas de tus canciones favoritas», ni «un descubrimiento
  nuevo para ti», ni «según tus gustos», ni «elegido entre los
  candidatos». Buscar en serio y decir solo información
  exacta; lo que no se pudo comprobar no se dice.
