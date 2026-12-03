# RA1 | Corregir una web sin romper lo que funciona

[Índice PAC1](00_Indice_PAC1.md) · [HTML original de los apuntes](../01_Apuntes/01_HTML_y_recursos.md)

## 1. DOCTYPE

Incorrecto: `<!DOCTYPE>` o `<!DOCTYPE htm>`.

Correcto, en la primera línea:

```html
<!DOCTYPE html>
```

No es una etiqueta que se cierre. Indica HTML5 en modo estándar.

## 2. Title dentro de head

```html
<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Esports d'equip</title>
    <link rel="stylesheet" href="estils.css">
</head>
<body>
    <h1>Esports d'equip</h1>
</body>
</html>
```

`title` aparece en la pestaña; `h1` aparece en la página. El profesor aceptó un title «index», pero pide un título comprensible. El viewport sirve para adaptar a móvil.

## 3. Etiquetas anidadas y cerradas

Mal:

```html
<div><strong>Text</div></strong>
<img src="imatges/futbol.svg"></img>
```

Bien:

```html
<div><strong>Text</strong></div>
<img src="imatges/futbol.svg" alt="Futbol">
```

Cierra en orden inverso: la última etiqueta abierta se cierra primero. `img`, `meta`, `link`, `input`, `br`, `hr` son elementos vacíos: no llevan `</img>` ni etiquetas de cierre equivalentes. El navegador puede disimular errores de anidación; revisa el código fuente, no solo el resultado visual. `p` no debe contener un `div`.

## 4. Enlace externo: el error más repetido (10/11)

Mal:

```html
<a href="www.example.org">Federació</a>
```

Bien:

```html
<a href="https://www.example.org">Federació</a>
```

Sin esquema, el navegador interpreta el destino como una ruta relativa. `example.org` es un dominio ilustrativo; en el examen conserva el dominio real dado. No conviertas los enlaces locales a HTTPS.

## 5. No romper enlaces válidos

```html
<a href="equip.html">Equip</a>
<a href="individual.html">Individual</a>
<a href="#contacte">Contacte</a>
<section id="contacte">...</section>
```

Si la página está en otra carpeta, `../` sube un nivel. Respeta nombres y mayúsculas. No hace falta Internet para detectar una URL externa mal escrita. No alteres rutas que ya funcionan; comprueba los enlaces locales haciendo clic tras guardar.

## Orden rápido de trabajo

Primera línea → head → etiquetas → enlaces → prueba en navegador → carpeta de entrega exacta. No te quedes solo en el aspecto visual.
