# HTML y recursos

[← Índice general](../00_Indice.md)

## HTML: estructura y significado

HTML organiza el contenido. CSS define su aspecto. El navegador interpreta ambos archivos.

Plantilla HTML completa: cambia el título, el idioma y la página activa.

```html
<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Inici · Nom de l'artista</title>
    <link rel="stylesheet" href="css/global.css">
</head>
<body id="inici">
    <header>
        <a href="index.html">Nom de l'artista</a>
        <nav aria-label="Menú principal">
            <a href="index.html" aria-current="page">Inici</a>
            <a href="musica.html">Música</a>
            <a href="historia.html">Història</a>
            <a href="concerts.html">Concerts</a>
            <a href="contacte.html">Contacte</a>
        </nav>
    </header>
    <main>
        <section>
            <h1>Títol principal</h1>
            <p>Presentació de la pàgina.</p>
        </section>
    </main>
    <footer><p>&copy; 2026 Nom de l'artista</p></footer>
</body>
</html>
```

| Etiqueta / dato | Para qué sirve |
| --- | --- |
| `<!DOCTYPE html>` | Activa el modo estándar de HTML5. |
| `html lang / meta charset` | Idioma del contenido / codificación UTF-8 para acentos y símbolos. |
| `head / header` | head contiene metadatos; header es una cabecera visible de la página. |
| `title / h1` | title sale en la pestaña; h1 es el título principal visible. |
| `nav / main / footer` | Navegación / contenido principal / pie de página. |
| `section / article` | Sección temática con título / contenido con sentido propio, como noticia. |
| `div / span` | Agrupadores genéricos; div se muestra como bloque, span en línea por defecto. |

Sintaxis: `<etiqueta atributo="valor">`contenido`</etiqueta>`. Anida correctamente: lo último que abres es lo primero que cierras. img, input, meta, link, br y hr no llevan etiqueta de cierre.


---

## Textos, enlaces, listas e imágenes

Los atributos indican información adicional: href enlaza; src carga un recurso; alt describe una imagen.

HTML: h1-h6 son niveles, no tamaños elegidos por su apariencia.

```html
<h1>Nom de l'artista</h1>
<h2>Discografia</h2>
<p>Un paràgraf amb <strong>informació important</strong>
   i una paraula amb <em>èmfasi</em>.</p>
<p>Primera línia.<br>Segona línia.</p>
<hr>
<ul><li>Pop</li><li>Rock</li></ul>
<ol><li>Primer àlbum</li><li>Segon àlbum</li></ol>
<img src="assets/img/artista.jpg" alt="Artista a l'escenari"
     width="600">
```

| Quiero… | HTML |
| --- | --- |
| `Otra página local` | `<a href="musica.html">Música</a>` |
| `Una web externa` | `<a href="https://example.com">Web</a>` |
| `Nueva pestaña` | `<a href="https://example.com" target="_blank" rel="noopener">Web</a>` |
| `Saltar a una sección` | `<a href="#contacte">Contacte</a> + destino id="contacte"` |
| `Volver al principio` | `<a href="#inici">Strata</a> + id="inici" al comienzo` |
| `Enviar correo / llamar` | `<a href="mailto:nom@example.com">Correu</a> / <a href="tel:+34930000000">Truca</a>` |

### Imagen adaptable y enlace con apariencia de botón

CSS externo. Si reduces movimiento, cambia scroll-behavior a auto (p. 14).

```css
img { max-width: 100%; height: auto; display: block; }
.boto {
    display: inline-block;
    padding: 12px 24px;
    border-radius: 999px;
    background: #203e4a;
    color: white;
    text-decoration: none;
}
html { scroll-behavior: smooth; }
```

Enlace sin destino: `<a class="boto">`Book a Demo`</a>` conserva el texto y el estilo, pero no navega. href="#" suele llevar arriba; href="" apunta al documento actual. Para una acción real usa `<button type="button">`…`</button>`.

Recuerda: `&nbsp;` crea un espacio no separable; no sirve para maquetar. `<br>` hace un salto de línea; usa margin y padding para separar bloques. Una imagen decorativa puede llevar alt=""; las informativas, una descripción útil.


---

## Rutas, recursos y fuentes

Una ruta relativa se resuelve desde el archivo que la contiene. En CSS, url() parte de la carpeta del CSS.

| Archivo actual | Recurso que quiero | Ruta |
| --- | --- | --- |
| `index.html (raíz)` | css/global.css | `href="css/global.css"` |
| `index.html (raíz)` | assets/img/foto.jpg | `src="assets/img/foto.jpg"` |
| `pagines/historia.html` | index.html (raíz) | `href="../index.html"` |
| `css/global.css` | assets/img/fondo.jpg | `url("../assets/img/fondo.jpg")` |
| `Cualquier página del dominio` | Archivo en la raíz web | /assets/img/foto.jpg (no relativa) |

En Proxmox: si publicas en /strata/, una ruta como /assets/… busca en la raíz del dominio. assets/… busca dentro de /strata/. No uses rutas C:\Users\… ni barras invertidas en los recursos de la web.

### Google Fonts: enlace en head y familia en el CSS

HTML. El generador de Google Fonts da el enlace para la familia elegida.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Roboto&amp;display=swap"
      rel="stylesheet">
```

CSS: el ejemplo de @font-face supone que estás en css/global.css.

```css
body { font-family: "Roboto", Arial, sans-serif; }

/* Alternativa: una fuente guardada en assets/fonts/ */
@font-face {
    font-family: "MiFuente";
    src: url("../assets/fonts/mi-fuente.woff2") format("woff2");
    font-weight: 400;
    font-style: normal;
    font-display: swap;
}
.titol { font-family: "MiFuente", sans-serif; }
```

### Organización reutilizable

Raíz: index.html, musica.html, historia.html, concerts.html, contacte.html. css/global.css: base, colores, tipografía, botones, cabecera y footer. css/historia.css: solo lo específico de historia. assets/img/ y assets/fonts/: recursos locales.

```html
<link rel="stylesheet" href="css/global.css">
<link rel="stylesheet" href="css/historia.css">
```

Fallos que ya vimos: estil.css y estils.css son archivos distintos. En Linux, Index.html e index.html también. El archivo debe existir, estar guardado y coincidir exactamente con el nombre del enlace.



## Ampliación PAC1

[Consulta específica basada en los errores reales del examen](../05_Preparacion_PAC1/01_RA1_Corregir_HTML.md)
