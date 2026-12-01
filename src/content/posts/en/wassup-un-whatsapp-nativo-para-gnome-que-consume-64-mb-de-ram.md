---
title: 'Wassup: un WhatsApp nativo para GNOME que consume 64 MB de RAM'
description: 'Hice un cliente de WhatsApp para GNOME que no usa navegador: 64 MB contra los 1.3 GB de Karere. Cómo está hecho y qué le falta todavía.'
pubDate: 2026-11-26
heroImage: ../../../assets/images/posts/heroes/wassup-whatsapp-gnome.jpg
heroImageAlt: 'El logotipo de Wassup, un globo de diálogo verde con una W blanca y su nombre en letras redondas, sobre un fondo verde claro con el patrón de manitas y otros motivos'
tags: [gnome, rust, go, whatsapp]
categories: [Herramientas, Programación]
---

Odio WhatsApp Web con la intensidad de mil soles. No por lo que hace, sino por lo que cuesta: en Linux no hay un WhatsApp oficial, y todo lo que hay termina siendo lo mismo con otro vestido: un navegador que abre WhatsApp Web y una ventana que lo muestra. Karere es el que usaba. Con una cuenta real, abierto nomás para leer y mandar mensajes, ocupaba **1.3 GB de RAM**. Mil trescientos megas para una aplicación que vive abierta todo el día.

¿Y quién quiere un cliente de WhatsApp que se come un giga de memoria en segundo plano? Yo no. Por eso hice **Wassup**, un cliente para GNOME que no usa navegador: con esa misma cuenta y el mismo historial ocupa unos **64 MB**. La razón es aburrida. Meter WhatsApp Web en un navegador es contratar un camión de mudanza para llevar una carta: funciona, pero ocupas un camión entero.

Wassup habla el protocolo de WhatsApp directamente, se vincula a tu teléfono como un dispositivo más (con el QR de siempre) y dibuja los chats con GTK 4 y libadwaita, como cualquier aplicación de GNOME. El método y todas las cifras están en el repo, para quien prefiera revisarlas antes que creerme.

![Captura de Wassup: a la izquierda la lista de chats con contadores de no leídos; a la derecha una conversación grupal con una foto, una vista previa de un enlace, una respuesta citada y una mención](../../../assets/images/posts/wassup-whatsapp-gnome/chat-claro.png)

El nombre viene de _what's up_, y de la manita 🤙 que sirve igual para saludar que para despedirse: «qué onda», «ahí nos vidrios». Esa mano no se quedó en el nombre; vive escondida como motivo en el fondo del chat, dibujada en el patrón que se repite detrás de los mensajes. Búsquenla.

El ícono es una W redonda dentro de un globo de diálogo, en un verde que evoca a WhatsApp pero que no es el suyo (cosas de copyright, no vaiga a ser); la idea era que se sintiera parte de la familia sin que nadie lo confunda con el original, que es a final de cuentas lo que uno quiere de un primo.

Aunque la mano iba a ser el ícono. Hay una primera versión con ella sola dentro del globo —la de aquí abajo—, y a tamaño de lanzador no se entendía: lo mismo parecía un saludo que un pulgar arriba que una mano pidiendo la cuenta. Para una aplicación de mensajería eso es fatal, porque el ícono tiene que decir «mensaje» antes que nada. Así que quedó la W, que se lee de un vistazo, y la manita terminó de adorno en el fondo, donde nadie la tiene que descifrar.

![Primer ícono de Wassup: una mano blanca dentro de un globo de diálogo verde](../../../assets/images/posts/wassup-whatsapp-gnome/icono-original.png)

Hasta aquí lo que se ve. Lo que sigue es lo que hay debajo, y eso salió de una pregunta obvia: si cierro la ventana, ¿sigo recibiendo mensajes? Un cliente que solo vive con la ventana abierta no sirve de mucho. Así que son dos procesos.

Uno es un daemon en Go, con [whatsmeow](https://github.com/tulir/whatsmeow) para el protocolo y SQLite para guardar todo, que corre como servicio de usuario de systemd: es el portero que recibe el correo aunque no estés en casa. El otro es la interfaz, en Rust, que es la ventana por la que te asomas cuando quieres ver qué llegó. Y sí, Go y Rust en el mismo proyecto, por qué porque no...

Se hablan por un socket Unix con Protocol Buffers. El socket tiene permisos `0600`, o sea que solo tu usuario puede conectarse. Si el sistema no tiene `XDG_RUNTIME_DIR`, ninguno de los dos se cae a `/tmp`, porque ahí cualquiera tiene acceso. Perdón, me salió lo ñoño... Pero es que prefiero que falle a que se vuelva inseguro: si se cae, lo arreglo; si queda abierto, ni me entero.

## De dónde salen los 64 MB

Si algo aprendí con este proyecto es que siempre hay que medir, porque descubres que no siempre es tu culpa.

En una de las primeras mediciones la interfaz marcaba 138 MB. Lo primero que piensa cualquiera es que hay una fuga de memoria en el código, y te sientas a revisar sus líneas una por una con tu mejor cara de detective. Pues no. Resulta que unos 70 MB eran drivers gráficos: el renderizado por GPU de GTK carga las librerías OpenGL de NVIDIA y varios drivers Vulkan, incluido el de software de Mesa, que arrastra LLVM, y todo eso se suma a la cuenta de mi aplicación aunque yo no haya escrito una sola línea al respecto. Yo era inocente, el culpable era la herramienta.

![Meme de Los Simpson: Bart en camisa de fuerza, con el director Skinner y un paramédico, bajo el texto «Lo ven? Yo tenía razón»](../../../assets/images/posts/wassup-whatsapp-gnome/meme-tenia-razon.jpg)

Así que la interfaz dibuja **por software** por defecto. Lo probé con un chat de 200 mensajes y 40 fotos, dándole scroll durante ocho segundos: los tres modos (GPU, GPU solo con Mesa y software) llegaban a unos 60 cuadros por segundo. El de software gasta más CPU mientras haces scroll, y nada en reposo, pero en ese chat bajó de unos 100 MB a unos 40. Un trato más que razonable.

Después llegaron los emojis, que son una de esas cosas que uno no cree que puedan ser un problema hasta que lo son. La fuente de emojis por defecto del sistema hace que la interfaz **crezca cientos de megas** en cuanto aparece uno, y en una medición el daemon y la interfaz juntos llegaron a 334 MB. Por un emoji.

![Meme de Los Simpson: Homero con los brazos al aire y la leyenda «¿Por qué me persigue la desgracia?»](../../../assets/images/posts/wassup-whatsapp-gnome/meme-desgracia.jpg)

No podía permitir eso, menos por un emoji, así que el paquete trae su propia fuente de mapa de bits: Twemoji, armada por mí. Porque, para colmo, la versión que viene empaquetada en las distribuciones está vieja y no había una actualizada. La armé con [twemoji-cbdt](https://github.com/MawCeron/twemoji-cbdt), un script en Python que genera una CBDT (una fuente de mapa de bits en color) a partir de los gráficos de Twemoji. Con esa volvió a unos 64 MB. Una fuente de emojis que pesa más que toda la aplicación: esa sí no me la esperaba.

Hoy soporta lo esencial y algo más: texto, fotos, videos, documentos, stickers, GIFs y notas de voz, con respuestas, reacciones, vistas previas de enlaces y menciones. Respeta los chats restringidos y los mensajes temporales como en el teléfono, busca en los chats y dentro de cada uno, y notifica aunque cierres la ventana (puede incluso ocultar el texto del mensaje). Y está traducido al español, que era lo mínimo para una aplicación que uso yo.

![La misma conversación en modo oscuro, con el patrón de manitas 🤙 y otros motivos dibujado en el fondo](../../../assets/images/posts/wassup-whatsapp-gnome/chat-oscuro.png)

La 0.1.0 salió el 28 de octubre, trece días después del primer commit. Entre el 26 y el 27 de octubre hice 138 commits. Sí, en dos días. No hagan preguntas.

Las víctimas de esas pruebas fueron mis amigos: no hay mejor manera de probar un cliente de mensajería que con chats reales, y si algo se rompía, se rompía con ellos, y me enteraba al instante. Ellos y mi marida son los únicos con una paciencia que no me merezco.

La 0.1.1, del 3 de noviembre, existe por cuatro bugs, y dos de ellos son de los que se notan mucho.

El primero: escribías una respuesta larga, llegaba un mensaje nuevo en el mismo chat y la respuesta se evaporaba. Ese me hizo creer que me estaba volviendo loco; yo juraba y perjuraba que ya había empezado a responder, y el mensaje no estaba en ningún lado.

El segundo: el chat que tenías abierto se llenaba de mensajes sin leer, de los que estaban llegando mientras lo veías. O sea, tu propia conversación te regañaba por no leerla.

Los otros dos eran menos vistosos: las notificaciones dejaban de funcionar cuando se cerraba la conexión con el bus de sesión, y los chats restringidos podían fallar al verificarse contra el servidor. Ahora Wassup le pide una copia buena al teléfono, y los chats restringidos siguen restringidos.

## Lo que todavía no hace

No he tenido mucho chance de meterle mano estos últimos días, así que aún no hace muchas cosas, y prefiero decirlo yo antes de que me lo digan en un issue (que probándolo estas semanas ya le he encontrado varios). Solo soporta una cuenta. Nomás lo he probado en Fedora 44 y 45, que es lo que uso y para lo que creé un RPM (si lo quieren probar en otras distribuciones toca compilar desde el código). Y el roadmap va por versiones y sin fechas, porque la neta todavía no sé pa'cuándo salga cada una.

La 0.2 buscará que el chat sea tan fiel como el del teléfono: mensajes editados y borrados, notificaciones de reacciones, reenvío. La 0.3, más tipos de mensaje: encuestas, contactos, ubicaciones, ondas en las notas de voz. La 0.4, administrar chats: archivar, silenciar, fijar, borrar. La 0.5, varias cuentas, vincular por número o passkey y un bloqueo de la aplicación. También quiero un repositorio COPR para instalarlo con `dnf` porque, aceptémoslo, es más rápido. Llamadas, solo las habrá si algún día el protocolo lo permite (y parece que ya va pa'lla).

Y una advertencia, porque no quiero que nadie me reclame después: es un cliente no oficial, y Meta podría restringir las cuentas que lo usen. Pruébenlo primero con un número secundario. En serio, con uno que no te duela perder el acceso a WhatsApp.

Si usas Fedora y quieres jugar con él, el RPM está en la [última versión](https://github.com/MawCeron/Wassup/releases/latest) (`sudo dnf install ./wassup-*.x86_64.rpm`) y el código en [github.com/MawCeron/Wassup](https://github.com/MawCeron/Wassup). Son 1.2 GB de RAM menos que con un navegador disfrazado de aplicación, y a final de cuentas eso es todo lo que promete. Los issues y las críticas a mi código siguen abiertos, como siempre.
