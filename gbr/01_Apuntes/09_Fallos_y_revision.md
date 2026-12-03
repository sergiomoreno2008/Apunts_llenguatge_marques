# Fallos y revision

[← Índice general](../00_Indice.md)

## Fallos habituales: dónde mirar

Haz una comprobación cada vez y verifica el resultado. Evita copiar más archivos o duplicar reglas antes de encontrar la causa.

| Síntoma | Causa probable y comprobación |
| --- | --- |
| `La web sale sin estilos` | Revisa link rel="stylesheet", href, nombre exacto del CSS y carga de ese archivo. Abre la URL del CSS. |
| `Una regla no se aplica` | Clase distinta, selector incorrecto, regla posterior o especificidad mayor. Inspecciona estilos calculados y reglas tachadas. |
| `No sale lo de mi compañero` | Comprueba la rama, que la PR esté Merged, que main se haya actualizado y que abras el index correcto. |
| `Tengo dos CSS parecidos` | Busca estil.css y estils.css en todos los HTML. Antes de borrar, revisa si cada uno se está usando en otra página. |
| `La imagen no aparece` | Ruta relativa, nombre, mayúsculas o archivo no subido. Desde CSS, url() parte del CSS. |
| `Book a Demo sigue abriendo demo` |  Busca demo.html en todas las copias del index; sube la correcta y recarga. Un archivo borrado localmente puede seguir en el servidor. |
| `Todos los campos aparecen en fila` |  Has incluido todo el formulario dentro de un contenedor flex en row. Limita esa fila a los campos que deban compartirla. |
| `Un menú fixed tapa el contenido` |  El menú no reserva espacio. Añade padding-top al body o separación equivalente. |
| `La tarjeta se mueve a un lado` | translate(-4px) desplaza X. Para elevarla usa translateY(-4px). |
| `Una capa tapa los clics` | Revisa position y z-index. Para un fondo decorativo, pointer-events: none. |
| `El móvil tiene scroll lateral` | Ancho fijo, imágenes grandes, padding más width o hijo flex que no encoge. Usa border-box y min-width: 0 cuando corresponda. |
| `Los radios no cambian nada` | Mismo name para el grupo; for = id; input antes del hermano seleccionado por ~. |
| `La web funciona local y falla en Linux` |  Revisa Index.html frente a index.html y nombres de recursos: Linux distingue mayúsculas. |
| `VS Code dice M o U` | Son estados de Git, no errores HTML. Revisa y haz add + commit en el repositorio correcto. |
| `Solo veo Hola món en el dominio` |  Puede estar abriéndose public/index.html mientras tu web está en public/strata/index.html: prueba /strata/. |
| `El enlace descarga un archivo` | Revisa el atributo download y que el destino sea un HTML servido con el tipo adecuado. Comprueba nombre, extensión y URL real. |

### Herramientas de navegador que sí ayudan

Elements / Inspector: estructura real y reglas CSS. Computed: valor final de cada propiedad. Network: peticiones que fallan, por ejemplo un CSS con 404. Los cambios hechos desde el inspector son temporales: debes llevarlos al archivo y guardarlos.


---

## Revisión final y alcance del trabajo

Usa esta lista antes de entregar. Los requisitos concretos del examen pueden ser distintos a los del proyecto musical.

### Base común del proyecto musical

Repositorio: DAM1M04-TreballHTML, dos colaboradores, main y una rama por alumno. README con artista, descripción, integrantes e instrucciones. Las tareas se organizan con Issues y los cambios se integran por Pull Requests. Cinco páginas: index.html, musica.html, historia.html, concerts.html y contacte.html. Misma identidad visual, Google Fonts y componentes comunes. Todo con Flexbox, CSS externo y rutas relativas. Sin Grid, style ni JavaScript para la interactividad.

### Tu parte: footer y tareas 8, 9 y 10

| Parte | Debe incluir |
| --- | --- |
| `Footer (tarea 5)` | Copyright a la derecha; Instagram, TikTok, YouTube y Spotify con iconos; hover; mismo diseño en todas las páginas. |
| `Historia (8)` | Origen y trayectoria; línea temporal; imágenes; carrusel interactivo sin JS con transiciones; animaciones CSS. |
| `Conciertos (9)` | Mínimo seis; fecha, ciudad, recinto y disponibilidad; agotados destacados; botones; filtros todos / próximos / agotados sin JS. |
| `Contacto (10)` | Dirección, Google Maps, tel: y mailto:. Formulario: nombre, teléfono, email, motivo y mensaje; validación HTML5, pattern cuando corresponda; :valid, :invalid y :focus. |

### Comprobación conjunta

Interactividad: menú móvil con checkbox; música con radios; tres @keyframes en elementos distintos; dos controles que activen o desactiven efectos; transition, transform, hover, focus, animation-play-state y prefers-reduced-motion. Calidad: móvil y escritorio, sin scroll horizontal no deseado; imágenes con alt; controles con teclado y pantalla táctil; prueba en dos navegadores; enlaces y recursos correctos. Entrega: cambios integrados en main, Issues completadas y cerradas, cinco páginas publicadas en Proxmox, README con URL. Entregar enlace del repositorio y enlace de la web e identificar a los dos integrantes, según Moodle.

### Material usado para estos apuntes

Teoria_HTML.txt, Teoria_CSS.txt, Teoria_Posicionament.txt y Teoria_Mobils.txt; enunciados de currículum, CSS y posicionamiento; código de los ZIP adjuntos; práctica de Strata y conversaciones de Git/Proxmox; enunciado del trabajo musical. Las plantillas nuevas se identifican como tales.

Consulta técnica oficial para los puntos ampliados: MDN: pattern · MDN: animation-timeline · GitHub: ramas en Desktop · PM2: arranque y lista de procesos.

Para consultar deprisa: usa Ctrl+F con el nombre exacto de una propiedad, etiqueta o comando. Los fragmentos son ejemplos: sustituye nombres de archivos, contenido, URLs y datos ficticios antes de usarlos.

