# Posicion responsive y Grid

[← Índice general](../00_Indice.md)

## Posición, capas y elementos fijos

Usa Flexbox para distribuir contenido y position para fijar o superponer elementos concretos.

| position | Comportamiento |
| --- | --- |
| `static` | Flujo normal; top, left, right y bottom no lo desplazan. |
| `relative` | Conserva su hueco original. Puede desplazarse y servir de referencia a un hijo absolute. |
| `absolute` | Sale del flujo; se coloca respecto al bloque de referencia, normalmente el ancestro posicionado más cercano. |
| `fixed` | Sale del flujo y normalmente queda respecto al viewport, incluso al hacer scroll. |
| `sticky` | Conserva su hueco y se pega a un límite, como top: 0, dentro de su contenedor de desplazamiento. |

### Etiqueta encima de una imagen

```css
.portada { position: relative; }
.portada .etiqueta {
    position: absolute;
    top: 12px;
    right: 12px;
    z-index: 1;
}
```

### Menú fijo: deja espacio debajo

```css
.capcalera {
    position: fixed; top: 0; left: 0;
    width: 100%; height: 70px;
    z-index: 100; background: white;
}
body { padding-top: 70px; }
section[id] { scroll-margin-top: 90px; }
```

### Fondo y contenido en capas, como el Hero de Strata

```css
.hero { position: relative; isolation: isolate; }
.hero-fons {
    position: absolute; inset: 0;
    z-index: 0; pointer-events: none;
}
.hero > .contenidor { position: relative; z-index: 1; }
```

inset: 0 equivale a top, right, bottom y left en 0. z-index ordena capas dentro de su contexto: 9999 no permite escapar del contexto de un padre. transform, opacity inferior a 1 e isolation pueden crear contextos propios.

Si sticky falla: comprueba que tenga top, que su contenedor tenga espacio para desplazarse y que un ancestro con overflow no esté cambiando el área de scroll. fixed necesita compensar el espacio porque no reserva su hueco.


---

## Responsive: móvil primero

La base sirve para móvil. Las media queries añaden cambios a partir de un ancho concreto.

Dentro de head. Ajusta la escala inicial y permite el zoom del usuario.

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

CSS. Evita usar la misma frontera inclusiva en dos reglas opuestas.

```css
* { box-sizing: border-box; }
body { margin: 0; }
.contenidor { width: min(100% - 40px, 1100px); margin: 0 auto; }
.fila { display: flex; flex-direction: column; gap: 24px; }
.fila > * { flex: 1; min-width: 0; }
img, iframe { max-width: 100%; }
img { height: auto; }
h1 { font-size: clamp(2rem, 4vw + .5rem, 4rem); }

@media (min-width: 768px) {
    .fila { flex-direction: row; }
}
@media (max-width: 767px) {
    .boto { width: 100%; text-align: center; }
}
```

| Unidad / función | Referencia o uso |
| --- | --- |
| `px` | Unidad CSS de tamaño fijo; útil en bordes y detalles. |
| `%` | Depende de la propiedad y del bloque de referencia; width: 80% del contenedor. |
| `rem` | Tamaño de fuente de html. Si html tiene 16px, 1.5rem = 24px. |
| `em` | En font-size depende de la fuente del padre; en padding o margin, de la fuente del propio elemento. |
| `vw / vh` | 1% de la anchura / altura de referencia del viewport. |
| `dvw / dvh` | 1% de la anchura / altura dinámica del viewport, útil con barras móviles. |
| `vmin / vmax` | 1% del lado menor / mayor del viewport. |
| `min(90%, 800px)` | Escoge el menor: ancho del 90%, con tope de 800px. |
| `clamp(1rem, 3vw, 2rem)` | Mínimo 1rem; tamaño preferido 3vw; máximo 2rem. |

### Comprobación en el navegador

Abre las herramientas con F12 o Ctrl+Shift+I y activa la vista de dispositivos. Prueba anchuras de 360, 768 y 1280px, además de teclado y ratón. El contenido debe poder crecer: evita alturas fijas en bloques de texto.

Si aparece scroll horizontal: busca un width fijo demasiado grande, una imagen sin max-width, un hijo flex sin min-width: 0 o un ancho 100% más padding sin border-box. Ocultar overflow no arregla la causa.


---

## Grid: repaso de la teoría

Se trabajó en posicionamiento. En el nuevo proyecto musical NO se puede utilizar.

| Flexbox | Grid |
| --- | --- |
| `Distribuye sobre todo en una dirección: fila o columna.` | Define filas y columnas coordinadas. |
| `display: flex; flex-wrap: wrap;` | display: grid; grid-template-columns: …; |
| `Adecuado para menús, tarjetas y componentes.` | Adecuado para rejillas de dos dimensiones. |
| `Permitido y exigido en el trabajo musical.` | Prohibido en el trabajo musical. |

### Dos columnas y una cabecera que ocupa ambas

HTML

```html
<div class="graella">
    <header class="ample">Capçalera</header>
    <section>Columna A</section>
    <aside>Columna B</aside>
</div>
```

CSS: dos columnas tienen líneas 1, 2 y 3. De 1 a 3 ocupa las dos.

```css
.graella {
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: auto auto;
    gap: 20px;
}
.ample { grid-column: 1 / 3; }
@media (max-width: 767px) {
    .graella { grid-template-columns: 1fr; }
    .ample { grid-column: 1 / -1; }
}
```

fr reparte el espacio disponible por fracciones: 1fr 1fr son dos partes iguales; 2fr 1fr, dos partes para la primera y una para la segunda. auto permite adaptar la pista al contenido. gap separa filas y columnas.

### Equivalente sencillo con Flexbox para el trabajo musical

```css
.dues-columnes { display: flex; gap: 24px; flex-wrap: wrap; }
.dues-columnes > * { flex: 1 1 300px; min-width: 0; }
```

En el examen manda el enunciado concreto. El ejercicio anterior de posicionamiento permitía un `<style>` específico por página. El trabajo musical exige todos los estilos en archivos CSS externos. No traslades automáticamente las reglas de un ejercicio a otro.



## Ampliación PAC1

[Consulta específica basada en los errores reales del examen](../05_Preparacion_PAC1/02_RA2_JSON_Flexbox_Responsive.md)
