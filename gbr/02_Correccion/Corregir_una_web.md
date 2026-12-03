# Corregir una web en el examen

Anexo práctico a los apuntes de HTML y CSS. Cada caso incluye un síntoma, el fragmento que provoca el problema y su corrección. Puedes tapar la solución e intentar arreglarlo antes de leerla.

### Cómo localizar el fallo

1. Guarda los archivos y reproduce el problema. Comprueba qué URL y qué copia del proyecto tienes abiertas.

2. En Elements, localiza el elemento. Mira sus clases, su padre y la estructura que ha interpretado el navegador.

3. En Styles, busca reglas tachadas o valores inválidos. En Computed, confirma qué valor se aplica.

4. En Network, recarga y mira si el HTML, el CSS o las imágenes dan 404. Comprueba rutas y mayúsculas.

5. Corrige una causa cada vez. Guarda, recarga y prueba la misma acción o tamaño de pantalla.

### Encuentra el caso por síntoma

01. La página carga sin CSS · Pág. 2

02. No aparece la imagen de fondo · Pág. 2

03. El enlace del menú no lleva a la sección · Pág. 3

04. Las tarjetas se apilan a pesar de usar Flexbox · Pág. 3

05. La regla del botón aparece tachada · Pág. 4

06. En móvil hay desplazamiento horizontal · Pág. 4

07. El menú fijo tapa el título · Pág. 5

08. El formulario acepta un correo sin arroba · Pág. 5

09. El checkbox se marca, pero el menú sigue cerrado · Pág. 6

10. El CSS de abajo deja de aplicarse · Pág. 6

11. El HTML muestra el pie dentro de una tarjeta · Pág. 7

12. No se puede pulsar un botón del Hero · Pág. 7

[← Índice general](../00_Indice.md)

## 01  La página carga sin CSS

El archivo se llama global.css y está en la misma carpeta que index.html. En Network, la petición de estils.css muestra 404.

### Código con el fallo

```html
<link rel="stylesheet" href="estils.css">
```

### Código corregido

```html
<link rel="stylesheet" href="global.css">
```

Comprueba el nombre, la ubicación y las mayúsculas. Si el CSS está en una subcarpeta, usa href="css/global.css". En Network, vuelve a cargar y comprueba que la petición se completa.

## 02  No aparece la imagen de fondo

global.css está dentro de css/ y la imagen está en assets/img/, junto a css/. La regla se muestra aplicada, pero el recurso no carga.

### Código con el fallo

```css
.hero {
    background-image: url("assets/img/fondo.jpg");
}
```

### Código corregido

```css
.hero {
    background-image: url("../assets/img/fondo.jpg");
}
```

Las rutas de url() se resuelven desde el archivo CSS. Dos puntos y una barra (../) suben desde css/ a la raíz del proyecto.

---

## 03  El enlace del menú no lleva a la sección

El menú cambia el fragmento de la URL a #concerts, pero el navegador no salta al título. Revisa el destino en el inspector.

### Código con el fallo

```html
<a href="#concerts">Concerts</a>
<h2 id="concert">Pròxims concerts</h2>
```

### Código corregido

```html
<a href="#concerts">Concerts</a>
<h2 id="concerts">Pròxims concerts</h2>
```

El texto de href después de # debe coincidir con un id único. Para ir a otra página, escribe el nombre completo del archivo, por ejemplo concerts.html.

## 04  Las tarjetas se apilan a pesar de usar Flexbox

El inspector muestra display: flex en cada tarjeta. El contenedor que reúne las tarjetas sigue en display: block.

### Código con el fallo

```css
.targeta { display: flex; gap: 20px; }
```

### Código corregido

```css
.targetes { display: flex; flex-wrap: wrap; gap: 20px; }
.targeta { flex: 1 1 260px; min-width: 0; }
```

Aplica Flexbox al padre que distribuye las tarjetas. Los elementos con clase targeta deben ser hijos directos de targetes. En Roba Urbana, esta estructura sirve para productos.

---

## 05  La regla del botón aparece tachada

El inspector muestra que #inici .boto gana sobre .boto. El id permanece en el HTML y quieres cambiar solo el botón de inicio.

### Código con el fallo

```css
#inici .boto { background: green; }
.boto { background: navy; }
```

### Código corregido

```css
.boto { background: navy; }
#inici .boto { background: #125c78; }
```

Edita la regla que gana en lugar de añadir otra genérica. Si quisieras usar la misma regla en toda la web, podrías eliminar la regla específica tras comprobar sus efectos.

## 06  En móvil hay desplazamiento horizontal

En una ventana de 360 px, la tarjeta mide más de 600 px. En Computed, el ancho viene de una regla fija.

### Código con el fallo

```css
.targeta { width: 600px; padding: 24px; }
```

### Código corregido

```css
.targeta {
    width: 100%; max-width: 600px;
    box-sizing: border-box; padding: 24px;
}
.targeta img { max-width: 100%; height: auto; }
```

Con border-box, el padding queda incluido en el ancho. Prueba la página en modo dispositivo. Si el problema continúa, busca otros elementos con tamaños fijos.

---

## 07  El menú fijo tapa el título

La cabecera de 70 px se mantiene arriba. El inicio de main queda por debajo de ella visualmente y los saltos a secciones tapan su título.

### Código con el fallo

```css
.capcalera { position: fixed; top: 0; width: 100%; height: 70px; }
```

### Código corregido

```css
.capcalera { position: fixed; top: 0; width: 100%; height: 70px; }
body { margin: 0; padding-top: 70px; }
section[id] { scroll-margin-top: 90px; }
```

Un elemento fixed sale del flujo. El padding reserva espacio al abrir la página. scroll-margin-top deja separación al navegar a un ancla.

## 08  El formulario acepta un correo sin arroba

El input tiene tipo text y el label apunta a otro id. Puedes comprobar ambos problemas intentando escribir un correo inválido y pulsando la etiqueta.

### Código con el fallo

```html
<label for="email">Correu</label>
<input id="correu" name="correu" type="text">
```

### Código corregido

```html
<label for="correu">Correu</label>
<input id="correu" name="correu" type="email" required>
```

for e id deben coincidir. Prueba enviar con un botón type="submit": required impide el vacío y email comprueba el formato.

---

## 09  El checkbox se marca, pero el menú sigue cerrado

La regla #obert:checked ~ nav no coincide. El input está dentro de un div y el nav solo es hermano de ese div.

### Código con el fallo

```html
<div><input id="obert" type="checkbox"></div>
<nav>Menú</nav>
```

### Código corregido

```html
<input id="obert" type="checkbox">
<label for="obert">Mostra el menú</label>
<nav>Menú</nav>
```

Con nav { display: none; } y #obert:checked ~ nav { display: block; }, el input y nav comparten padre y nav viene después. Prueba clic, Tab y Espacio.

## 10  El CSS de abajo deja de aplicarse

Una regla nueva empezó a fallar después de editar .hero. Mira si falta el punto y coma entre propiedades o una llave de cierre.

### Código con el fallo

```css
.hero {
    color: white
    background: navy;
.targeta { padding: 20px; }
```

### Código corregido

```css
.hero {
    color: white;
    background: navy;
}
.targeta { padding: 20px; }
```

El punto y coma separa declaraciones. La llave cierra la regla. Corrige el primer fallo de sintaxis y vuelve a comprobar las reglas siguientes.

---

## 11  El HTML muestra el pie dentro de una tarjeta

La vista Elements muestra que footer se ha quedado dentro de article. Encuentra las etiquetas que faltan al comparar el HTML con el árbol del navegador.

### Código con el fallo

```html
<main>
    <article><h2>Concert</h2>
<footer>Peu de pàgina</footer>
```

### Código corregido

```html
<main>
    <article><h2>Concert</h2></article>
</main>
<footer>Peu de pàgina</footer>
```

Cierra los contenedores en orden inverso al que los abriste. Verifica en el inspector que main y footer sean hermanos.

## 12  No se puede pulsar un botón del Hero

El fondo absoluto cubre el botón. Al seleccionar el punto con el inspector, el elemento que aparece es .hero-fons.

### Código con el fallo

```css
.hero-fons { position: absolute; inset: 0; z-index: 3; }
```

### Código corregido

```css
.hero { position: relative; isolation: isolate; }
.hero-fons { position: absolute; inset: 0; pointer-events: none; }
.hero > .contenidor { position: relative; z-index: 1; }
```

Si el fondo es decorativo, pointer-events: none deja pasar el clic. El contenido se sitúa por encima. Comprueba también que el botón recibe foco con Tab.


## Ampliación PAC1

[Consulta específica basada en los errores reales del examen](../05_Preparacion_PAC1/04_Errores_reales_del_profesor.md)
