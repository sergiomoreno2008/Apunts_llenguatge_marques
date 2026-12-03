# CSS selectores y estilos

[← Índice general](../00_Indice.md)

## CSS: selectores y cascada

Una regla tiene un selector y declaraciones: selector { propiedad: valor; }. Los comentarios son /* … */.

| Selector | Selecciona |
| --- | --- |
| `p` | Todos los párrafos. |
| `.targeta` | Elementos con class="targeta". Una clase se puede reutilizar. |
| `#inici` | El elemento con id="inici". Un id debe ser único en el documento. |
| `.boto.destacat` | Elementos que tienen a la vez ambas clases. |
| `h1, h2` | h1 y h2: la coma agrupa selectores. |
| `nav a` | Todos los enlaces descendientes de nav. |
| `nav > a` | Solo los enlaces hijos directos de nav. |
| `.titol + p` | El párrafo hermano inmediatamente después de .titol. |
| `input ~ .panell` | Un .panell hermano posterior del input, con el mismo padre. |
| `input[type="email"]` | Inputs cuyo atributo type sea email. |

### Pseudoclases: estados o posición

```css
a:hover { color: #087f73; }       /* ratón encima */
button:active { transform: scale(.98); } /* mientras se pulsa */
input:focus { border-color: #087f73; }  /* recibe el foco */
a:focus-visible { outline: 3px solid #087f73; }
li:first-child { font-weight: 700; }
li:last-child { margin-bottom: 0; }
li:nth-child(odd) { background: #eef4f6; }
input:checked { accent-color: #087f73; }
button:disabled { opacity: .5; }
input:required { border-width: 2px; }
```

También: :enabled, :valid, :invalid, :first-of-type y :last-of-type. :first-child exige ser el primer hijo del padre; :first-of-type, el primero de su etiqueta. :nth-child(even) selecciona posiciones pares.

### Pseudoelementos: una parte generada

```css
.etiqueta::before { content: "• "; color: #087f73; }
.etiqueta::after { content: " ↗"; }
```

¿Qué regla gana? En reglas normales del mismo origen y capa: id pesa más que clase, atributo o pseudoclase; estos pesan más que etiqueta. Si empatan, gana la última. Una propiedad aplicada directamente pesa más que un valor heredado. Evita resolver todo con !important.

Ejemplo: #inici p vence a .hero p. En cambio .hero p y .intro p empatan: gana la que aparezca después. Comprueba reglas tachadas en las herramientas del navegador.


---

## Cajas, tamaños y aspecto

Cada elemento ocupa una caja: contenido, padding, borde y margin. margin separa por fuera; padding por dentro.

```css
* { box-sizing: border-box; }
body { margin: 0; font-family: Arial, sans-serif; }
.contenidor {
    width: 100%; max-width: 1100px;
    margin: 0 auto; padding: 0 20px;
}
.targeta {
    padding: 24px;
    margin-bottom: 20px;
    border: 1px solid #ccd5da;
    border-radius: 12px;
    background: #fff; color: #19252d;
    box-shadow: 0 8px 24px rgb(0 0 0 / 8%);
}
```

Sin border-box: width: 300px + padding: 20px a cada lado + borde: 1px a cada lado = 342px de ancho exterior, sin margin. Con border-box, esas partes están incluidas en los 300px.

| Propiedad | Qué controla / ejemplo |
| --- | --- |
| `margin: 10px 20px` | 10 arriba y abajo; 20 izquierda y derecha. Igual para padding. |
| `margin: 1px 2px 3px 4px` | Arriba, derecha, abajo, izquierda, en ese orden. |
| `width / max-width / min-height` | Ancho / límite máximo / altura mínima; min-height permite crecer. |
| `display: block / inline` | Bloque en nueva línea / contenido en línea. En inline normal, width no fija el ancho. |
| `display: inline-block / none` | En línea con tamaño configurable / oculto, sin espacio en el layout. |
| `opacity: 0 / visibility: hidden` | Ambos conservan espacio. opacity: 0 puede seguir recibiendo clics y foco. |
| `object-fit: cover` | Recorta una imagen para llenar una caja con ancho y alto definidos. |

### Texto, colores y fondos

```css
h1 {
    font-size: 3rem; font-weight: 700; line-height: 1.1;
    letter-spacing: -1px; text-align: center;
}
p { line-height: 1.6; max-width: 65ch; }
a { text-decoration: none; }
.hero {
    background: linear-gradient(120deg, #d2f7d1, #e9dbff);
}
.foto { width: 100%; height: 240px; object-fit: cover; }
```

Color: nombre (white), hexadecimal (#203e4a), rgb(32 62 74), con transparencia (rgb(32 62 74 / 30%)). font-weight: 400 normal, 700 negrita; font-style: italic. La familia de respaldo se usa si la primera no carga.

