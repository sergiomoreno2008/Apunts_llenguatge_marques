# RA3 | Cuatro capas interactivas sin JavaScript

[Índice PAC1](00_Indice_PAC1.md) · [Animaciones e interactividad de los apuntes anteriores](../01_Apuntes/06_Animaciones_e_interactividad.md)

El profesor valora cinco comportamientos: títulos clicables con radio/label ocultos, cuatro secciones con datos y estructura correctos, solo una visible, título activo de otro color y aparición progresiva. Este patrón sirve aunque cambien textos, nombres y tema.

## HTML completo del componente

```html
<div class="capes">
    <input type="radio" name="capa" id="c1" checked>
    <label for="c1">Capa 1</label>
    <input type="radio" name="capa" id="c2">
    <label for="c2">Capa 2</label>
    <input type="radio" name="capa" id="c3">
    <label for="c3">Capa 3</label>
    <input type="radio" name="capa" id="c4">
    <label for="c4">Capa 4</label>
    <div class="continguts">
        <div class="capa capa1"><h2>Capa 1</h2><p>Text 1</p></div>
        <div class="capa capa2"><h2>Capa 2</h2><p>Text 2</p></div>
        <div class="capa capa3"><h2>Capa 3</h2><p>Text 3</p></div>
        <div class="capa capa4"><h2>Capa 4</h2><p>Text 4</p></div>
    </div>
</div>
```

## CSS completo del componente

```css
.capes { position: relative; }
.capes input[type="radio"] {
    position: absolute;
    width: 1px;
    height: 1px;
    opacity: 0;
}
.capes label {
    display: inline-block;
    cursor: pointer;
    padding: 10px 15px;
    color: #334155;
}
.capes input:checked + label {
    color: #1264a3;
    font-weight: bold;
}
.capes input:focus-visible + label { outline: 2px solid #1264a3; }
.continguts .capa { display: none; }
#c1:checked ~ .continguts .capa1,
#c2:checked ~ .continguts .capa2,
#c3:checked ~ .continguts .capa3,
#c4:checked ~ .continguts .capa4 {
    display: block;
    animation: apareixer 0.6s ease;
}
@keyframes apareixer {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
}
@media (prefers-reduced-motion: reduce) {
    .continguts .capa { animation: none !important; }
}
```

## Qué hace cada parte

| Código | Explicación |
|---|---|
| `name="capa"` | Todos pertenecen al mismo grupo; solo uno marcado. |
| `id="c1"` y `for="c1"` | Pulsar el label selecciona el radio. Los id son únicos. |
| `checked` | Marca la primera opción inicialmente. |
| `opacity: 0` | Oculta visualmente el radio; sigue siendo un control de teclado. |
| `:checked + label` | Selecciona el label inmediatamente después del radio marcado. |
| `:checked ~ .continguts` | Selecciona el contenedor hermano posterior, con el mismo padre. |
| `.continguts .capa {display:none}` | Oculta todas las capas por defecto. |
| `display:block` | Muestra solo la capa cuya regla coincide. |
| `@keyframes` + `animation` | Al mostrar la capa, hace una entrada gradual de opacidad y posición. |

## Errores típicos al implementar

- Todos los contenidos visibles: falta `display: none` inicial o el selector es incorrecto.
- Todos ocultos: no hay radio inicial `checked`, nombres de clases no coinciden o el selector `~` no encuentra un hermano.
- El título no selecciona: `for` no coincide con `id`. Un h2 solo no selecciona un radio.
- Se pueden marcar varios: los radios tienen distintos `name` o se usó checkbox.
- No cambia el color: el label no está inmediatamente después del radio o la regla está sobrescrita.
- El contenido sale de golpe: falta `animation` o `@keyframes`, no basta poner `transition: opacity` si se alterna `display:none` sin otra técnica.
- Cuatro secciones mal cerradas: cierra todos los div en orden y copia datos exactos de `capes.json`.
- No dejar la plantilla sin hacer: incluso crear las cuatro secciones correctas y luego implementar los controles por pasos permite avanzar en la rúbrica de práctica.

## Prueba de 30 segundos

Clic en 1, 2, 3 y 4 → exactamente un panel visible, exactamente un título activo. Vuelve a 1 y observa que la animación se repite. Usa Tab y flechas para comprobar selección por teclado. Si el sistema prefiere movimiento reducido, la animación puede estar desactivada intencionalmente.
