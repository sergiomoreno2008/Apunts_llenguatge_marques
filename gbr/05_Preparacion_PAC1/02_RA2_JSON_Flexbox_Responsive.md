# RA2 | JSON, tarjetas de equipo y fichas individuales

[Índice PAC1](00_Indice_PAC1.md) · [Flexbox](../01_Apuntes/03_Flexbox_y_componentes.md) · [Responsive](../01_Apuntes/04_Posicion_responsive_y_Grid.md)

## 1. Leer el JSON y copiar exactamente los datos

```json
{"nom":"Futbol","imatge":"futbol.svg","jugadors":11,"descripcio":"Esport de pilota."}
```

```html
<article class="targeta">
    <img src="imatges/futbol.svg" alt="Futbol">
    <h2>Futbol</h2>
    <p>Jugadors: 11</p>
    <p>Esport de pilota.</p>
</article>
```

Un JSON almacena datos: `{}` objeto, `[]` lista, `"nom"` clave, `"Futbol"` valor. Las comas separan propiedades o elementos. Copia el texto, el número y el nombre de archivo que realmente aparecen. El nombre va **dentro** de la tarjeta. No inventes datos, no traduzcas, no omitas elementos. Las correcciones no demuestran que se exigiera JavaScript para cargar JSON; en este simulacro se traslada manualmente.

## 2. Estructura común de las dos páginas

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
    <header>
        <nav>
            <a href="equip.html">Equip</a>
            <a href="individual.html">Individual</a>
        </nav>
    </header>
    <main> <!-- tarjetas aquí --> </main>
    <footer><p>© 2026 Esports</p></footer>
</body>
</html>
```

El footer debe ser un `<footer>` real y llevar el año pedido. Un texto suelto no cumple el requisito. El menú debe ser `<nav>` y sus enlaces deben funcionar.

## 3. Equip: Flexbox en el padre de las tarjetas

```html
<div class="targetes">
    <article class="targeta">...</article>
    <article class="targeta">...</article>
    <article class="targeta">...</article>
</div>
```

```css
* { box-sizing: border-box; }
.targetes { display: flex; flex-wrap: wrap; gap: 20px; }
.targeta { flex: 0 0 100%; min-width: 0; }
.targeta img { width: 100%; height: auto; display: block; }
@media (min-width: 768px) {
    .targeta { flex-basis: calc((100% - 40px) / 3); }
}
```

El padre distribuye sus hijos directos. `flex-wrap: wrap` permite saltar de fila. Con tres tarjetas hay dos huecos de 20px: resta 40px antes de dividir entre 3. En móvil una por fila; escritorio tres. El número de columnas del examen real no se conoce: adapta la fórmula al enunciado. Si piden dos columnas, resta 20px y divide entre 2. Usa el umbral exacto: 767 px móvil y 768 px escritorio. No basta con que las tarjetas se recolocan de casualidad; el profesor esperaba el cambio a 768 px.

## 4. Individual: Flexbox DENTRO de cada ficha

```html
<div class="fitxes">
    <article class="fitxa">
        <img src="imatges/tennis.svg" alt="Tennis">
        <div class="informacio">
            <h2>Tennis</h2>
            <p>Esport de raqueta.</p>
        </div>
    </article>
</div>
```

```css
.fitxes { display: flex; flex-direction: column; gap: 20px; }
.fitxa { display: flex; flex-direction: column; gap: 20px; }
.fitxa img { width: 100%; max-width: 230px; height: auto; align-self: center; }
.informacio { flex: 1; min-width: 0; }
@media (min-width: 768px) {
    .fitxa { flex-direction: row; align-items: center; }
}
```

En escritorio imagen a la izquierda y texto agrupado a la derecha; en móvil uno debajo del otro. El diseño exacto es una hipótesis de práctica. No repitas la misma distribución de equip.html. Agrupa el texto en un `div`: evita que cada párrafo quede como hijo flex separado. El nombre también va dentro de la ficha.

## 5. Comprobaciones

- Abre ambas páginas y prueba enlaces, imágenes y contenido.
- F12 → modo dispositivo → 375, 767, 768 y 1200 px. Comprueba el cambio real, sin scroll lateral.
- En Elements, selecciona `.targetes` y `.fitxa` y comprueba `display: flex` y la dirección calculada. No confundas el contenedor global con la ficha interna.
- Entrega HTML, CSS, JSON e imágenes juntos, manteniendo rutas y carpeta pedida.
