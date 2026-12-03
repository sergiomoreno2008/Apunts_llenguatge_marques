# Flexbox y componentes

[← Índice general](../00_Indice.md)

## Flexbox: filas, columnas y tarjetas

display: flex se aplica al padre. Su distribución afecta a los hijos directos.

| Propiedad en el padre | Función |
| --- | --- |
| `flex-direction: row` | Eje principal horizontal en el caso habitual; es el valor inicial. |
| `flex-direction: column` | Eje principal vertical: los elementos se apilan. |
| `justify-content` | Alinea en el eje principal: flex-start, center, flex-end, space-between… |
| `align-items` | Alinea en el eje transversal: stretch, center, flex-start, flex-end. |
| `gap: 20px` | Separa los elementos sin añadir margen al borde exterior. |
| `flex-wrap: wrap` | Permite pasar a otra línea cuando falta espacio. |

No memorices justify = horizontal: con row, justify-content va en horizontal; con column, va en vertical. align-items actúa en el otro eje.

### Centrar contenido en ambos ejes

```css
.hero { min-height: 60vh; display: flex;
    justify-content: center; align-items: center; }
```

### Tarjetas que se recolocan solas

HTML

```html
<div class="targetes">
    <article class="targeta">Àlbum 1</article><article class="targeta">Àlbum 2</article>
    <article class="targeta">Àlbum 3</article>
</div>
```

CSS

```css
.targetes { display: flex; flex-wrap: wrap; gap: 20px; }
.targeta { flex: 1 1 260px; min-width: 0; }
```

flex: 1 1 260px = crece (grow: 1), se reduce (shrink: 1) y parte de 260px (basis). flex: 1 reparte espacio; flex: 0 0 100% conserva un ancho del 100%. align-self cambia la alineación de un hijo.

### Distribución responsive en dos columnas

```css
.dues-columnes { display: flex; flex-direction: column; gap: 24px; }
.dues-columnes > * { flex: 1; min-width: 0; }
@media (min-width: 768px) {
    .dues-columnes { flex-direction: row; }
}
```

Si todo queda en una sola fila: comprueba qué elementos has metido dentro del mismo flex. En el formulario Demo solo los campos de nombre y apellido debían compartir fila; el resto iba fuera de ese contenedor.


---

## Componentes reutilizables y footer

Una clase común evita repetir el mismo diseño en todas las páginas. El footer debe conservar la misma estructura.

HTML: sustituye las URLs generales por los perfiles del artista.

```html
<footer class="peu">
    <nav class="xarxes" aria-label="Xarxes socials">
        <a href="https://www.instagram.com/">Instagram</a>
        <a href="https://www.tiktok.com/">TikTok</a>
        <a href="https://www.youtube.com/">YouTube</a>
        <a href="https://open.spotify.com/">Spotify</a>
    </nav>
    <p class="copyright">&copy; 2026 Nom de l'artista</p>
</footer>
```

CSS: main crece y deja el footer al fondo cuando hay poco contenido.

```css
body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
}
main { flex: 1; }
.peu {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 20px;
    padding: 28px;
    background: #17252e;
    color: #fff;
}
.xarxes { display: flex; flex-wrap: wrap; gap: 16px; }
.xarxes a { color: inherit; transition: color .2s; }
.xarxes a:hover, .xarxes a:focus-visible { color: #a6efdc; }
.copyright { margin-left: auto; text-align: right; }
```

Requisito musical: el ejemplo anterior usa texto para entender la distribución. La entrega pide además iconos vectoriales o una biblioteca de iconos. Puedes añadir un SVG de cada red dentro del enlace y conservar un nombre accesible.

### Tarjeta reutilizable con imagen

```html
<article class="targeta">
    <img class="foto" src="assets/img/album.jpg" alt="Portada de l'àlbum">
    <h2>Nom de l'àlbum</h2>
    <p>2026 · Descripció breu.</p>
    <a class="boto" href="musica.html">Escolta'l</a>
</article>
```

Cabecera y navegación: usa Flexbox para repartir logo y menú; indica la página activa con una clase o con a[aria-current="page"]. Aplica los estilos comunes desde el mismo CSS en las cinco páginas.



## Ampliación PAC1

[Consulta específica basada en los errores reales del examen](../05_Preparacion_PAC1/02_RA2_JSON_Flexbox_Responsive.md)
