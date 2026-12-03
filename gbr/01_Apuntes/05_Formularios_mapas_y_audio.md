# Formularios mapas y audio

[← Índice general](../00_Indice.md)

## Formularios: HTML completo

label identifica el campo; for coincide con id. name es el nombre que tendría el dato al enviarse.

HTML de práctica. No guarda datos en un servidor: envía a # con GET si es válido.

```html
<form action="#" method="get" class="formulari">
    <div class="camp">
        <label for="nom">Nom</label>
        <input id="nom" name="nom" type="text"
               autocomplete="name" minlength="2" required>
    </div>
    <div class="camp">
        <label for="telefon">Telèfon</label>
        <input id="telefon" name="telefon" type="tel"
               autocomplete="tel" pattern="[0-9]{9}"
               title="Escriu 9 xifres sense espais" required>
    </div>
    <div class="camp">
        <label for="correu">Correu electrònic</label>
        <input id="correu" name="correu" type="email"
               autocomplete="email" placeholder="nom@example.com" required>
    </div>
    <div class="camp">
        <label for="motiu">Motiu de contacte</label>
        <select id="motiu" name="motiu" required>
            <option value="">Selecciona un motiu</option>
            <option value="concert">Contractació de concerts</option>
            <option value="premsa">Premsa</option>
            <option value="altres">Altres</option>
        </select>
    </div>
    <div class="camp">
        <label for="missatge">Missatge</label>
        <textarea id="missatge" name="missatge" rows="5"
                  minlength="10" required></textarea>
    </div>
    <button type="submit">Comprova les dades</button>
</form>
```

required: obligatorio. minlength / maxlength: longitud. min / max / step: límites y pasos para números o fechas, según el tipo. placeholder: ejemplo, no sustituye al label. autocomplete: ayuda a rellenar datos. rows: altura inicial de textarea.

Validación automática: al pulsar submit, el navegador comprueba las restricciones. Un botón type="button" no valida por sí solo. No dejes disabled fijo si esperas que se pueda enviar: sin JavaScript no se activará automáticamente solo por rellenar campos.

method="get" coloca campos con name en la URL; post los envía en el cuerpo de la petición. Un servidor estático no procesa automáticamente un formulario POST. En el trabajo musical solo se pide la interfaz y su validación.


---

## Validación, foco, mapas y audio

Los estados del formulario se pueden diseñar con CSS. El tipo tel no valida el formato por sí mismo.

CSS externo. Un required vacío puede aparecer inválido desde el inicio.

```css
.formulari { display: flex; flex-direction: column; gap: 18px; }
.camp { display: flex; flex-direction: column; gap: 6px; }
input, select, textarea {
    width: 100%; padding: 12px; font: inherit;
    border: 1px solid #aebdc4; border-radius: 8px;
    transition: border-color .2s, box-shadow .2s;
}
input:valid, select:valid, textarea:valid { border-color: #16805d; }
input:invalid, select:invalid, textarea:invalid { border-color: #c84b4b; }
input:focus, select:focus, textarea:focus {
    outline: 2px solid #186b94; outline-offset: 2px;
    box-shadow: 0 0 0 4px rgb(24 107 148 / 12%);
}
```

### pattern: expresiones regulares sencillas

| Patrón | Acepta |
| --- | --- |
| `[0-9]{9}` | Exactamente nueve cifras. Es una regla de ejemplo, no todos los teléfonos del mundo. |
| `[A-Za-z]{2,20}` | De 2 a 20 letras ASCII; no incluye acentos ni espacios. |
| `[0-9]{5}` | Cinco cifras, por ejemplo un código postal con ese formato. |
| `[A-Za-z0-9]+` | Una o más letras ASCII o cifras. |
| `required + pattern` | required impide el vacío; pattern comprueba el formato del valor no vacío. |

Reglas: [ ] define un conjunto; {n} repite n veces; {n,m}, entre n y m; +, una o más; ?, opcional. En HTML, pattern comprueba el valor completo, sin escribir /…/. No sirve para textarea. Para nombres reales, usa una regla que admita sus caracteres o solo minlength.

### Mapa y reproductor

HTML: para un lugar exacto, copia el iframe de Compartir > Insertar un mapa.

```html
<iframe class="mapa" title="Mapa de Barcelona" loading="lazy"
        src="https://www.google.com/maps?q=Barcelona&amp;output=embed">
</iframe>
<audio controls preload="metadata">
    <source src="assets/audio/canco.mp3" type="audio/mpeg">
    El navegador no pot reproduir aquest àudio.
</audio>
```

```css
.mapa { width: 100%; height: 320px; border: 0; }
audio { width: 100%; }
```

Un reproductor externo de Spotify o YouTube se inserta con su código oficial de iframe. Revisa el ancho en móvil. Los mapas y las fuentes externas necesitan conexión a Internet.

