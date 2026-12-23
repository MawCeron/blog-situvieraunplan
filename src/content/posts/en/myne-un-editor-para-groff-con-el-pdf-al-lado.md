---
title: 'Myne: un editor para groff con el PDF al lado'
description: 'Myne junta editor, compilador y PDF en una ventana para escribir con groff y mom: guardas y compila. Por qué se llama así y qué le falta.'
pubDate: 2026-12-23
tags: [groff, gtk, rust, linux]
categories: [Herramientas, Programación]
heroImage: '../../../assets/images/posts/heroes/myne.png'
heroImageAlt: 'Myne en modo oscuro: a la izquierda, un documento escrito con mom; a la derecha, el PDF ya compilado'
---

Tres ventanas para escribir un documento. Así se trabaja con **groff** en 2026: el editor en una, la terminal donde compilas en otra y un visor de PDF que hay que recargar a mano cada vez que cambias una coma. Para quien no lo conozca, groff es un sistema para componer documentos de los tiempos de Unix, y **mom** es un conjunto de macros para escribir documentos con él en un archivo de texto plano, con comandos que empiezan con un punto. El flujo, en teoría, es sencillísimo: escribes, corres `pdfmom` y sale un PDF. En la práctica, son esas tres ventanas y una danza que cansa rápido.

Por eso escribí **Myne**: las tres en una sola ventana. Escribes a la izquierda, ves el PDF a la derecha y cada vez que guardas, compila. Es lo mismo que hace TeXmaker con LaTeX, pero para groff. Además tiene un panel de registro con los mensajes del compilador, que se abre solo cuando algo falla; si el mensaje es de tu documento, le haces clic y te lleva a la línea.

![Myne en modo claro, con el archivo informe.mom a la izquierda, su PDF a la derecha y abajo el aviso de que compiló sin errores ni advertencias](../../../assets/images/posts/myne/ventana-clara.png)

Se llama Myne por la protagonista de _Ascendance of a Bookworm_, la misma serie de la que hablé en [el artículo de los isekais](/posts/clichekai-la-era-de-los-isekais/): una chica que renace en un mundo donde los libros son un lujo y se pone a hacerlos ella misma, desde el papel. Un editor para armar documentos parecía el lugar perfecto para su nombre. El ícono es un shumil, esa bestia pequeña parecida a un conejo que sale en las novelas, sentado sobre una hoja rayada, en un dibujo original (no es arte de la serie, que conste).

Por dentro es una sola aplicación en Rust, unas 9,500 líneas. La primera versión usaba GTK 4 y libadwaita; la 0.1.0, que salió el 18 de diciembre, ya está hecha con [iced](https://iced.rs), que dibuja la ventana por software (no necesita GPU), y con pdfium, que dibuja el PDF. Y el **dato nerdo**: el editor de texto es propio, y casi la mitad del código se va en él, porque al dejar GTK también dejé GtkSourceView, que ya traía todo eso resuelto. groff no viene incluido: lo pone tu distribución. `pdfmom` corre como proceso hijo, sus errores se van leyendo línea por línea y nada lento toca el hilo que dibuja, así que la ventana no se congela mientras compila.

## Los detalles

Ninguno se ve a simple vista. El primero: Myne le pasa siempre `-k` a `pdfmom`, porque sin eso groff lee el archivo como Latin-1 y **todas las letras con acento salen mal en el PDF** —sí, todavía en 2026—. En un documento en español eso no es un detalle: es el documento entero. Por eso Myne lee las fuentes como UTF-8 y se niega a abrir un archivo que no lo sea, diciéndote por qué.

El segundo: groff es como un mesero que te dice "todo bien" mientras la cocina se incendia. Puede escupir errores, terminar con estado 0 y dejarte de todos modos un PDF que sirve. Así que Myne no hace drama: si groff terminó bien y hay PDF, lo usa, y los mensajes se van al registro para que tú decidas. Para eso el compilador (`compiler.rs`) tiene un analizador que lee lo que groff escribe en stderr y lo convierte en filas con severidad, programa, archivo y línea, y casi todas sus pruebas usan salida real de groff 1.23, no mensajes inventados.

Lo tercero es lo menos vistoso, pero es el que más se nota: **una compilación fallida nunca toca el PDF.** `pdfmom` escribe en un archivo temporal oculto junto al fuente, y solo si todo salió bien lo renombra encima del PDF. Mientras tanto sigues viendo el PDF anterior, con un aviso de que la última compilación falló. Nunca ves un archivo a medio escribir ni una página en blanco. Y si guardas varias veces seguidas (Ctrl+S como metralleta), cada guardado cancela el anterior. `pdfmom` arranca a su vez groff, troff, preconv y gropdf, así que cada compilación corre en su propio grupo de procesos: cancelarla los detiene a todos y no queda nada corriendo en segundo plano.

El visor también tiene sus mañas. Dibuja solo las páginas cercanas a lo que estás viendo, a la escala de tu pantalla (así los documentos largos no se arrastran y todo se ve nítido en pantallas HiDPI). Al recargar el PDF mantiene la página, la posición y el zoom, y mientras la nueva versión se dibuja sigue mostrando la anterior, escalada, para que no haya parpadeos en blanco. Por defecto ajusta la página al ancho, y con `Ctrl` y la rueda haces zoom.

## Lo que todavía no hay

Primero lo que sí: ya hay paquetes `.deb` y `.rpm`, y un `.tar.gz` para las demás distribuciones. Los dos primeros instalan groff si te falta; con el `.tar.gz` lo instalas tú. Ahora la parte fea: es solo para Linux, los paquetes son solo para x86-64 y el editor todavía no tiene resaltado de sintaxis. Sí, un editor de código que muestra todo del mismo color.

Lo que viene tiene dos etapas. La 0.2 es para escribir con comodidad: ese resaltado para mom, autocompletado de macros y archivos recientes. La 0.3 es trabajar desde el PDF: seleccionar y copiar texto, hacer clic para ir al fuente y recompilar cuando el archivo cambie fuera de Myne. Ahí prefiero dejar algo claro: el salto del PDF al fuente va a empezar buscando en el fuente el texto bajo el clic; un mapeo exacto, con marcadores en la salida intermedia de groff, es investigación y no lo prometo.

Myne es GPLv3 y el código está en [github.com/MawCeron/myne](https://github.com/MawCeron/myne). Tres ventanas convertidas en una, y el resto lo sigue haciendo groff, que después de todo este tiempo sigue igual de bueno y de quisquilloso. Si escribes con groff o te da curiosidad, descarga el paquete de la [página de versiones](https://github.com/MawCeron/myne/releases) y pruébalo. Los issues están abiertos, sobre todo para quien venga a decirme que TeXmaker ya hacía esto desde hace años.
