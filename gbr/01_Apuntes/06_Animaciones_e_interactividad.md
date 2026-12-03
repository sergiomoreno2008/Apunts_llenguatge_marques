# Animaciones e interactividad

[← Índice general](../00_Indice.md)

## Transiciones y animaciones

transition suaviza un cambio de estado. @keyframes define una secuencia que puede repetirse.

CSS. La transición se declara en el estado base para suavizar ida y vuelta.

```css
.targeta {
    transition: transform .2s ease, box-shadow .2s ease;
}
.targeta:hover, .targeta:focus-within {
    transform: translateY(-4px);
    box-shadow: 0 12px 28px rgb(0 0 0 / 15%);
}
@keyframes flotar {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-10px); }
}
.portada { animation: flotar 3s ease-in-out infinite; }
```

| Propiedad / valor | Función |
| --- | --- |
| `translateX / translateY` | Desplaza horizontal / verticalmente. translate(-4px) mueve en X. |
| `scale(1.03) / rotate(4deg)` | Amplía / gira. Las transformaciones no recolocan las otras cajas. |
| `animation: flotar 3s ease infinite` | Nombre, duración, ritmo y repeticiones. Puede incluir delay y dirección. |
| `animation-fill-mode: forwards` | Conserva el último estado después de acabar. |
| `animation-play-state: paused` | Pausa; running reanuda desde el punto en que estaba. |

### Interruptor sin JavaScript para pausar

HTML: input y .escena deben ser hermanos, en este orden.

```html
<input type="checkbox" id="pausa">
<label for="pausa">Pausa l'animació</label>
<div class="escena"><img class="portada"
     src="assets/img/album.jpg" alt="Portada de l'àlbum"></div>
```

CSS: aquí !important se limita al control global de movimiento reducido.

```css
#pausa:checked ~ .escena .portada { animation-play-state: paused; }
@media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
        animation: none !important;
        transition: none !important;
    }
    html { scroll-behavior: auto; }
}
```

Accesibilidad: ofrece foco visible y no dependas solo de hover. Evita destellos. Una animación debe ayudar a mostrar un cambio o guiar la atención. Si dos animaciones usan transform en el mismo elemento, pueden competir; aplica una a un contenedor.


---

## Menú móvil con checkbox

Plantilla del trabajo musical: el estado :checked abre el menú y una media query lo deja visible en escritorio.

HTML: conserva el input y el nav dentro del mismo header.

```html
<header class="capcalera">
    <a href="index.html">Nom de l'artista</a>
    <input id="menu-obert" type="checkbox">
    <label for="menu-obert" class="menu-control">Menú</label>
    <nav class="menu" aria-label="Menú principal">
        <a href="index.html" aria-current="page">Inici</a>
        <a href="musica.html">Música</a>
        <a href="historia.html">Història</a>
        <a href="concerts.html">Concerts</a>
        <a href="contacte.html">Contacte</a>
    </nav>
</header>
```

CSS: el checkbox sigue visible y utilizable en móvil.

```css
.capcalera { display: flex; flex-wrap: wrap; align-items: center; gap: 12px; }
.menu {
    width: 100%; display: flex; flex-direction: column;
    max-height: 0; overflow: hidden;
    opacity: 0; visibility: hidden;
    transition: max-height .3s ease, opacity .3s, visibility .3s;
}
.menu a { padding: 12px; }
.menu a[aria-current="page"] { color: #087f73; font-weight: 700; }
.menu-control { cursor: pointer; padding: 12px; }
#menu-obert:checked ~ .menu {
    max-height: 400px; opacity: 1; visibility: visible;
}
#menu-obert:focus-visible + .menu-control {
    outline: 2px solid #087f73;
}
@media (min-width: 768px) {
    #menu-obert, .menu-control { display: none; }
    .menu {
        width: auto; margin-left: auto; flex-direction: row;
        max-height: none; overflow: visible;
        opacity: 1; visibility: visible;
    }
}
```

Cómo funciona: label for="menu-obert" cambia el checkbox con ese id. Cuando está marcado, #menu-obert:checked ~ .menu encuentra el nav hermano posterior. max-height y opacity crean la transición; visibility oculta los enlaces cerrados también para la navegación por teclado.

No uses display: none en un control que necesites manejar con teclado. En este ejemplo solo se oculta el checkbox en escritorio, donde la navegación permanece abierta. Prueba Tab y la barra espaciadora en móvil simulado.


---

## Pestañas con radio y :checked

Los radios con el mismo name forman un grupo: solo uno puede estar seleccionado.

HTML de ejemplo: amplía hasta las cuatro publicaciones que pide el enunciado.

```html
<section class="discografia">
    <h2>Discografia</h2>
    <input type="radio" name="tipus" id="albums" checked>
    <label for="albums">Àlbums</label>
    <input type="radio" name="tipus" id="singles">
    <label for="singles">Senzills</label>

    <div class="panells">
        <div class="panell panell-albums">
            <article class="targeta">
                <h3>Àlbum 1</h3><p>2026 · Descripció.</p>
            </article>
        </div>
        <div class="panell panell-singles">
            <article class="targeta">
                <h3>Senzill 1</h3><p>2026 · Descripció.</p>
            </article>
        </div>
    </div>
</section>
```

CSS: conserva el CSS común de .targeta en global.css.

```css
.discografia > label {
    display: inline-block; padding: 10px 16px;
    border-radius: 999px; cursor: pointer;
    transition: background .2s, color .2s;
}
.discografia > input:checked + label {
    background: #203e4a; color: white;
}
.discografia > input:focus-visible + label {
    outline: 2px solid #087f73; outline-offset: 2px;
}
.panell { display: none; flex-wrap: wrap; gap: 20px; }
.panell .targeta { flex: 1 1 240px; }
#albums:checked ~ .panells .panell-albums { display: flex; }
#singles:checked ~ .panells .panell-singles { display: flex; }
```

### Las tres relaciones que debes reconocer

name="tipus" agrupa opciones. for="albums" conecta label con id="albums". :checked ~ .panells alcanza el contenedor que aparece más adelante bajo el mismo padre. Los paneles ocultos con display: none dejan de ocupar espacio.

Si no cambia el contenido: comprueba el name compartido, los id únicos y el orden del HTML. CSS no puede usar ~ para seleccionar un hermano anterior. Si introduces un div entre el input y el label, el selector + label deja de coincidir.

Teclado: Tab lleva al grupo y las flechas cambian la opción en los radios nativos. Mantenerlos visibles facilita comprobar la interacción. No añadas roles de pestañas ARIA si no implementas su comportamiento completo.


---

## Carrusel de imágenes sin JavaScript

Tres radios seleccionan qué imagen aparece. Flexbox coloca las diapositivas en fila y transform desplaza la pista.

HTML. Añade los archivos reales con estos nombres o cambia las rutas.

```html
<section class="carrusel" aria-label="Fotografies de la trajectòria">
    <input type="radio" name="foto" id="foto1" checked>
    <label for="foto1">1 · Inicis</label>
    <input type="radio" name="foto" id="foto2">
    <label for="foto2">2 · Primer disc</label>
    <input type="radio" name="foto" id="foto3">
    <label for="foto3">3 · Gira</label>
    <div class="finestra">
        <div class="pista">
            <figure class="diapo">
                <img src="assets/img/inicis.jpg" alt="Primers assajos">
                <figcaption>Els primers assajos</figcaption>
            </figure>
            <figure class="diapo">
                <img src="assets/img/disc.jpg" alt="Gravació del primer disc">
                <figcaption>El primer disc</figcaption>
            </figure>
            <figure class="diapo">
                <img src="assets/img/gira.jpg" alt="Concert durant la gira">
                <figcaption>La gira</figcaption>
            </figure>
        </div>
    </div>
</section>
```

CSS. Se presupone el estilo común img { display: block; max-width: 100%; }.

```css
.finestra { overflow: hidden; margin-top: 20px; }
.pista { display: flex; transition: transform .5s ease; }
.diapo { flex: 0 0 100%; min-width: 0; margin: 0; }
.diapo img { width: 100%; height: 320px; object-fit: cover; }
.carrusel label { display: inline-block; padding: 10px; cursor: pointer; }
.carrusel input:checked + label { color: #087f73; font-weight: 700; }
#foto1:checked ~ .finestra .pista { transform: translateX(0); }
#foto2:checked ~ .finestra .pista { transform: translateX(-100%); }
#foto3:checked ~ .finestra .pista { transform: translateX(-200%); }
@media (prefers-reduced-motion: reduce) {
    .pista { transition: none; }
}
```

Por qué funciona: cada diapo mide el 100% del ancho visible y no se encoge. La pista conserva el ancho de la ventana; sus hijos sobresalen. Moverla -100% muestra la segunda imagen y -200%, la tercera. overflow: hidden oculta el resto.

Para este ejemplo, evita poner enlaces o botones dentro de las diapositivas: las que quedan fuera de la ventana siguen en el documento. Los controles nativos permiten cambiar con clic, toque o teclado; no hay avance automático.


---

## Historia, SVG y scroll

Una línea temporal puede ser una lista ordenada. Cada etapa tiene fecha, título, texto e imagen.

HTML de muestra: sustituye fechas y datos por la trayectoria elegida.

```html
<ol class="cronologia">
    <li class="fita">
        <time datetime="2020">2020</time><h2>Els inicis</h2>
        <p>Origen de l'artista i primers concerts.</p>
        <img src="assets/img/inicis.jpg" alt="Assaig de l'any 2020">
    </li>
    <li class="fita">
        <time datetime="2023">2023</time><h2>El primer àlbum</h2>
        <p>Publicació i inici de la primera gira.</p>
    </li>
</ol>
```

CSS: si el navegador no lo admite, las etapas siguen visibles sin animación.

```css
.cronologia { list-style: none; padding: 0 0 0 28px; border-left: 2px solid; }
.fita { position: relative; margin-bottom: 36px; }
.fita::before {
    content: ""; position: absolute; left: -35px; top: 5px;
    width: 12px; height: 12px; border-radius: 50%; background: #087f73;
}
@keyframes revelar {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
}
@supports (animation-timeline: view()) {
    .fita {
        animation: revelar 1s linear both;
        animation-timeline: view();
        animation-range: entry 0% cover 30%;
    }
}
@media (prefers-reduced-motion: reduce) {
    .fita { animation: none; }
}
```

Scroll-driven: el progreso depende del desplazamiento, no del tiempo normal. Declara animation-timeline después de animation, porque el atajo puede reiniciarla. Comprueba esta función en los dos navegadores de la entrega; no uses su animación para ocultar contenido imprescindible.

### SVG vectorial animado con CSS

HTML. SVG es marcado vectorial, no CSS incrustado ni JavaScript.

```html
<svg viewBox="0 0 100 20" width="150" role="img" aria-label="Ona sonora">
    <circle class="pols" cx="50" cy="10" r="6" fill="currentColor" />
</svg>
```

```css
@keyframes polsar { 50% { opacity: .3; } }
.pols { animation: polsar 1.2s ease-in-out infinite; }
```

Con flotar (p. 14), revelar y polsar tienes tres ejemplos distintos de @keyframes. Dales una función en el diseño y aplica el control general de movimiento reducido de la página 14.


---

## Filtrar conciertos con CSS

Los radios escogen un estado. Las clases de cada tarjeta indican si es próxima, pasada o agotada.

HTML: hay tres tarjetas para mostrar la lógica; la entrega pide al menos seis.

```html
<section class="concerts">
    <h1>Concerts</h1>
    <input id="tots" type="radio" name="filtre" checked>
    <label for="tots">Tots</label>
    <input id="proxims" type="radio" name="filtre">
    <label for="proxims">Pròxims</label>
    <input id="esgotats" type="radio" name="filtre">
    <label for="esgotats">Esgotats</label>
    <div class="llista-concerts">
        <article class="concert proxim">
            <time datetime="2027-06-12">12 juny 2027</time>
            <h2>Barcelona</h2><p>Sala Exemple · Entrades disponibles</p>
            <a href="contacte.html" class="boto">Consulta entrades</a>
        </article>
        <article class="concert proxim esgotat">
            <time datetime="2027-07-03">3 juliol 2027</time>
            <h2>Girona</h2><p>Sala Exemple · Esgotat</p>
            <span class="estat">Entrades esgotades</span>
        </article>
        <article class="concert passat esgotat">
            <time datetime="2026-05-04">4 maig 2026</time>
            <h2>Lleida</h2><p>Sala Exemple · Concert passat</p>
        </article>
    </div>
</section>
```

CSS: al seleccionar Tots no se aplica ninguna regla que oculte tarjetas.

```css
.llista-concerts { display: flex; flex-wrap: wrap; gap: 20px; }
.concert { flex: 1 1 260px; padding: 20px; border: 1px solid #aebdc4; }
.concert.esgotat { border: 2px dashed #a53838; background: #fff1f1; }
.concerts > label {
    display: inline-block; padding: 12px; border-radius: 999px;
    cursor: pointer; transition: background .2s, color .2s;
}
.concerts > input:checked + label { background: #203e4a; color: white; }
#proxims:checked ~ .llista-concerts .concert { display: none; }
#proxims:checked ~ .llista-concerts .proxim { display: block; }
#esgotats:checked ~ .llista-concerts .concert { display: none; }
#esgotats:checked ~ .llista-concerts .esgotat { display: block; }
```

Un concierto puede ser próximo y estar agotado a la vez. CSS no compara fechas con el día actual: mantén las clases manualmente. Los filtros animan el estado de sus controles; display: none se usa para ocultar tarjetas sin dejar huecos.

Estructura de :checked: los tres radios deben estar antes de .llista-concerts y ser sus hermanos. Escribe también el texto “Esgotat”; el color por sí solo no comunica bien la disponibilidad.



## Ampliación PAC1

[Consulta específica basada en los errores reales del examen](../05_Preparacion_PAC1/03_RA3_Capas_y_Animaciones.md)
