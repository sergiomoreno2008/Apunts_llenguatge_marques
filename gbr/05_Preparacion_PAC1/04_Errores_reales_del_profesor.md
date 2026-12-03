# Todos los fallos detectados en la otra clase

[Índice PAC1](00_Indice_PAC1.md)

Fuente: los comentarios que compartiste para 11 alumnos. Se agrupan errores repetidos, sin identificadores. Los recuentos se refieren a observaciones explícitas (no se imputan los errores individuales a entregas vacías). Las soluciones son recomendaciones de práctica.

## RA1

| Observación del profesor | Casos | Cómo evitarlo |
|---|---:|---|
| No corrige `<!DOCTYPE html>` | 4 | Primera línea exacta `<!DOCTYPE html>`. |
| No añade `<title>` en `<head>` | 4 | Título útil dentro de head. |
| Documento mal formado: etiquetas mal anidadas/cerradas | 4 | Cerrar en orden inverso; no usar `</img>` (1 caso explícito). |
| Federación sin `https://`, se busca archivo local | 10 | Añadir esquema conservando el dominio. |
| Modifica enlaces válidos y dejan de funcionar | 4 | Mantener los enlaces existentes y probarlos. |
| Aceptado: título «index» | 1 | Usar nombre comprensible para el usuario. |
| Aceptado: carpeta distinta de la pedida | 1 | Entregar en ruta exacta del enunciado. |

## RA2

| Observación del profesor | Casos | Cómo evitarlo |
|---|---:|---|
| HTML5 incompleto: falta title o meta viewport en head | 2 | Plantilla HTML5 completa en ambas páginas. |
| Falta nav | 2 | Crear `<nav>` con enlaces. |
| Footer incompleto: falta etiqueta o año | 2 | `<footer>` real con año. |
| Datos de equipo no coinciden con esports.json o falta nombre | 5 | Copiar todos los valores exactos; nombre dentro. |
| Contenedor de equipo sin display:flex y flex-wrap | 4 | Aplicarlos al padre directo de las tarjetas. |
| equip.html no se adapta a móvil/escritorio | 4 | Media query a 768px; prueba ambos lados. |
| Datos individuales no coinciden o falta nombre | 3 | Copiar datos exactos; nombre dentro de la tarjeta. |
| Fichas sin Flexbox interno imagen/texto (un caso repetía equip.html) | 5 | `.fitxa` con flex; imagen y div de texto como hijos. |
| individual.html no cambia de disposición | 8 | Cambiar flex-direction en la media query. |
| No entrega ejercicio | 1 | Verificar carpeta final y contenido. |
| Solo imágenes, sin datos ni estilos | 1 | Entregar HTML/CSS con datos, no solo recursos. |
| Aceptado: equip se adapta sin @media | 2 | Usar @media para respetar el cambio a 768px. |
| Aceptado: Flexbox de ficha sin agrupar texto | 1 | Agrupar título y texto en un div. |
| Aceptado: Flexbox de ficha solo en escritorio | 1 | Definir flex en base y cambiar dirección en escritorio. |
| Aceptado: datos presentados de forma distinta al JSON | 2 | Copiar tal como aparecen. |
| Aceptado: carpeta distinta | 2 | Respetar carpeta. |

## RA3

| Observación del profesor | Casos | Cómo evitarlo |
|---|---:|---|
| Títulos no clicables; faltan labels/radios ocultos | 6 | input radio + label for; mismo name; id únicos. |
| Cuatro secciones no contienen datos de capes.json con estructura de ejemplo | 3 | Copiar todos los campos; cerrar los div (1 caso explícito). |
| No se muestra solo la capa seleccionada | 6 | Ocultar todas y mostrar la elegida por :checked ~. |
| Título seleccionado no cambia de color con :checked | 6 | input:checked + label. |
| Contenido no aparece progresivamente | 6 | Animación de aparición, por ejemplo opacity 0→1. |
| Plantilla sin modificar | 4 | Trabajar los cinco criterios; guardar y probar. |
| Aceptado: estructura de secciones distinta del ejemplo | 1 | Respetar el patrón que dé el profesor. |
| Aceptado: carpeta distinta | 1 | Entregar en carpeta indicada. |

No se conoce el resto de criterios que todos cumplieron, ni el método exacto de descuento. Que el profesor aceptara una desviación en otra clase no garantiza que la acepte en tu examen.

## Localiza la solución rápidamente

- DOCTYPE, title, HTTPS, img → [RA1](01_RA1_Corregir_HTML.md)
- JSON, footer, nav, flex-wrap, media, fichas → [RA2](02_RA2_JSON_Flexbox_Responsive.md)
- radio, label, checked, capas, animation → [RA3](03_RA3_Capas_y_Animaciones.md)
- Más errores generales → [anexo original](../02_Correccion/Corregir_una_web.md)
