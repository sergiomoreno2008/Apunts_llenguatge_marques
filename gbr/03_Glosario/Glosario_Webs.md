# Glosario actualizado de Webs

[← Índice general](../00_Indice.md)

Consulta rápida por tema. Puedes buscar cualquier código con Ctrl+F.

## Estructura HTML

| Término / código | Explicación |
| --- | --- |
| `HTML` | Organiza el contenido de la página. |
| `CSS` | Define cómo se ve y se coloca ese contenido. |
| `<!DOCTYPE html>` | Hace que el navegador use el modo estándar de HTML. |
| `<html lang="ca">` | Es el elemento que contiene el documento. lang indica el idioma del texto. |
| `<head> / <body>` | head guarda la configuración. body contiene lo que aparece en la página. |
| `<meta charset="UTF-8">` | Indica la codificación para que se lean bien los acentos y otros caracteres. |
| `<title>` | Es el nombre que ves en la pestaña del navegador. |
| `<link rel="stylesheet" href="global.css">` | Carga una hoja de estilos externa. |
| `<style> / style="..."` | La etiqueta añade CSS a la página. El atributo aplica CSS a un elemento. El trabajo musical pide CSS en archivos externos. |
| `<header> / <nav> / <main> / <footer>` | Marcan la cabecera, la navegación, el contenido principal y el pie de página. |
| `<section> / <article>` | section agrupa un tema. article es un contenido con sentido propio, como una ficha o noticia. |
| `<div> / <span>` | Agrupan contenido. Por defecto div ocupa un bloque y span va en línea con el texto. |
| `<h1> a <h6>` | Ordenan los títulos por nivel. h1 suele ser el título principal de la página. |
| `<p> / <strong> / <em>` | p crea un párrafo, strong señala importancia y em da énfasis. |
| `<ul> / <ol> / <li>` | Lista con viñetas, lista numerada y elemento de una lista, respectivamente. |
| `<br> / <hr>` | br hace un salto de línea. hr marca un cambio de tema o sección. |

## Enlaces, recursos y formularios

| Término / código | Explicación |
| --- | --- |
| `<a href="productes.html">` | Crea un enlace. href señala la página o destino al que lleva. |
| `href="#concerts" / id="concerts"` | El enlace salta al elemento cuyo id coincide con lo que va después de #. |
| `tel: / mailto:` | Prefijos que puedes usar en href para llamar o iniciar un correo. |
| `<img src="..." alt="...">` | src señala el archivo. alt describe una imagen informativa. Una imagen puramente decorativa puede llevar alt vacío. |
| `Ruta relativa / ../` | Parte del archivo que contiene la referencia. ../ sube un nivel. En CSS, url() parte del propio archivo CSS. |
| `<iframe> / <audio controls>` | iframe incrusta contenido, como un mapa. audio controls muestra un reproductor de audio. |
| `<form> / action / method` | form agrupa campos. action señala el destino y method indica cómo se envían los datos. |
| `<label for="correu"> / id="correu"` | Al pulsar la etiqueta se activa el campo si for coincide con su id. |
| `<input> / <select> / <textarea>` | Campo de entrada, lista de opciones y campo de texto de varias líneas. |
| `name / placeholder` | name identifica el dato al enviarlo. placeholder muestra una pista dentro del campo. |
| `type="email" / type="tel"` | email comprueba el formato básico del correo. tel facilita la entrada del teléfono. Usa pattern si necesitas exigir un formato. |
| `required / pattern="[0-9]{9}"` | required exige rellenar el campo. Ese pattern pide exactamente nueve cifras cuando hay un valor. |
| `<button type="submit">` | Intenta enviar el formulario y activa su validación normal. |
| `<button type="button">` | Es un botón de acción que por sí mismo no envía el formulario. |

## Selectores y estilos

| Término / código | Explicación |
| --- | --- |
| `class="targeta" / .targeta` | class asigna un nombre reutilizable en HTML. El punto selecciona esa clase en CSS. |
| `class="targeta producte" / .targeta.producte` | El HTML asigna dos clases. El selector exige que estén las dos en el mismo elemento. |
| `id / #inici` | id identifica un elemento único en la página. En CSS se selecciona escribiendo # delante. |
| `.menu a / .menu > a` | El espacio selecciona enlaces dentro del menú a cualquier nivel. > selecciona solo sus hijos directos. |
| `input + label / input ~ nav` | + exige el hermano siguiente. ~ busca un hermano posterior, aunque haya otros elementos entre ambos. |
| `h1, h2, h3` | La coma aplica las mismas reglas a todos los selectores de la lista. |
| `{ } / ; / /* comentario */` | Las llaves encierran las declaraciones. El punto y coma las separa. El comentario sirve para dejar una nota. |
| `Cascada y especificidad` | Si dos reglas normales del mismo origen y capa coinciden, un id pesa más que una clase y una clase pesa más que una etiqueta. Si empatan, gana la escrita después. |
| `:hover / :focus-visible` | hover aplica el estilo con el ratón encima. focus-visible muestra el foco cuando el navegador considera necesario indicarlo, por ejemplo con Tab. |
| `:checked / :valid / :invalid` | Seleccionan un control marcado, un campo que cumple sus reglas o uno que no las cumple. |
| `::before / ::after` | Añaden contenido generado por CSS antes o después del contenido de un elemento. |
| `background-color / color` | El primero cambia el fondo. El segundo cambia el texto. |
| `font-family / font-size / font-weight` | Controlan la familia, el tamaño y el grosor de la letra. bold equivale normalmente a negrita. |
| `text-align / text-decoration` | El primero alinea el texto. El segundo controla decoraciones, como el subrayado. |

## Cajas, posición y móvil

| Término / código | Explicación |
| --- | --- |
| `margin / padding / border` | Espacio exterior, espacio interior y borde de la caja. margin-top afecta solo al margen superior. |
| `margin: 20px 0` | Con dos valores, el primero se aplica arriba y abajo y el segundo a izquierda y derecha. padding sigue la misma regla. |
| `border-radius` | Redondea las esquinas de la caja. |
| `width / height / max-width` | Anchura, altura y tope de anchura. |
| `width: 100%; height: auto` | En una imagen, llena el ancho disponible y mantiene la proporción. max-width: 100% sirve para limitarla sin obligarla a crecer. |
| `height: 100% / min-height: 100vh` | El porcentaje necesita una altura de referencia definida. min-height hace que el bloque mida al menos lo que mide la ventana. |
| `max-width: 1100px; margin: 0 auto` | Limita la anchura y centra el bloque si sobra espacio a los lados. |
| `box-sizing: border-box` | Incluye el padding y el borde dentro del tamaño declarado. |
| `display: block / inline / inline-block / none` | Bloque en línea nueva, elemento dentro del texto, elemento en línea con ancho y alto ajustables, o elemento oculto sin ocupar espacio. |
| `position: relative / absolute` | relative conserva el hueco y puede servir de referencia. absolute sale del flujo y normalmente se coloca respecto al ancestro posicionado más cercano. |
| `position: fixed / sticky` | fixed suele quedar anclado a la ventana. sticky conserva su hueco y se pega a un límite durante el scroll si hay espacio suficiente. |
| `top: 0; left: 0 / z-index` | Los dos primeros colocan un elemento posicionado junto a los bordes superior e izquierdo. z-index ordena capas dentro de su contexto. |
| `px / % / rem / vw` | Píxeles CSS, proporción de una referencia, tamaño de letra raíz y porcentaje del ancho de la ventana. |
| `<meta name="viewport" ...> / @media` | El meta adapta la escala inicial al móvil. @media aplica reglas cuando se cumple una condición, como min-width: 768px. |

## Flexbox, Grid e interacción

| Término / código | Explicación |
| --- | --- |
| `display: flex / flex-direction` | Flex se pone en el padre para ordenar a sus hijos directos. row los coloca en fila y column los apila. |
| `justify-content / align-items` | justify-content actúa en el eje principal y align-items en el perpendicular. Si pasas de row a column, los ejes cambian. |
| `center / space-evenly / gap` | center centra. space-evenly reparte huecos iguales en el eje principal. gap fija la separación entre elementos. |
| `flex-wrap: wrap` | Permite que los elementos salten a otra línea si no caben. |
| `flex: 1 1 260px / flex: 1 0 auto` | El primero crece y encoge desde 260px. El segundo crece desde su tamaño base automático y no encoge. |
| `display: grid / grid-template-columns: 1fr 1fr` | Grid usa filas y columnas. El ejemplo reparte el espacio disponible en dos partes iguales. El trabajo musical exige Flexbox. |
| `transition / transform` | transition suaviza un cambio entre estados. transform permite mover, girar o escalar visualmente un elemento. |
| `translateX() / translateY()` | Mueven un elemento en horizontal o vertical. translateY(-4px) lo sube. |
| `@keyframes / animation` | @keyframes define los pasos. animation indica qué secuencia se ejecuta y con qué duración. |
| `animation-play-state / prefers-reduced-motion` | El primero pausa o reanuda una animación. El segundo permite reducir movimiento si el usuario así lo prefiere. |
| `checkbox / radio` | El checkbox se activa o desactiva de forma independiente. Los radios con el mismo name permiten escoger una opción del grupo. |
| `animation-timeline: view()` | Vincula el progreso de una animación a cómo entra y sale el elemento de la zona visible. |

## Depuración, Git y servidor

| Término / código | Explicación |
| --- | --- |
| `Inspector / Styles / Computed` | Inspector muestra el HTML interpretado. Styles enseña las reglas, incluidas las tachadas. Computed indica el valor final. |
| `Network / HTTP 404` | Network lista las peticiones del navegador. Si un recurso devuelve 404, comprueba su ruta, su nombre y sus mayúsculas. |
| `Overflow horizontal` | Aparece si algo supera el ancho de la pantalla. Revisa anchos fijos, padding, imágenes y elementos Flex que no encogen. |
| `git status / git add` | status muestra qué archivos cambiaron. add prepara los que quieres incluir en el siguiente commit. |
| `git commit / git push` | commit guarda una versión local. push sube commits al repositorio remoto. |
| `git fetch / git pull` | fetch descarga información del remoto. pull también integra cambios en tu rama actual. |
| `Rama / main` | Una rama permite trabajar por separado. main es la rama principal del proyecto. |
| `Pull Request / merge` | La PR propone incorporar cambios. Merge los integra. Busca el estado Merged para confirmar que ocurrió. |
| `Repositorio / origin` | El repositorio guarda código e historial. origin suele ser el nombre del remoto principal. |
| `SSH / SCP` | SSH abre una sesión en el servidor. SCP copia archivos entre máquinas. |
| `Proxmox / Express / PM2` | Proxmox aloja el entorno del servidor. Express sirve la web y PM2 mantiene el proceso en marcha. |
| `public / localhost` | En la configuración de clase, public contiene archivos servidos por Express. localhost apunta a la propia máquina. |
| `Local / remoto` | Local es la copia de tu ordenador. GitHub guarda otra copia y el servidor publica la que has subido allí. |

Revisado con la lista de términos, los apuntes de Webs y el anexo de corrección.


## Ampliación PAC1

[Consulta específica basada en los errores reales del examen](../05_Preparacion_PAC1/00_Indice_PAC1.md)
