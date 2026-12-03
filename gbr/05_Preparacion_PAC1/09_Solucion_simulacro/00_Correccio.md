# Corrección del simulacro PAC1

No abras este documento durante la prueba. Esta es una solución posible, no el código original del profesor. Los requisitos confirmados proceden de los comentarios; la rúbrica y los aspectos no documentados son decisiones de práctica.

## RA1 (10 puntos propuestos)

[HTML corregido](RA1/index.html) · [CSS](RA1/estils.css)

| Comprobación | Puntos |
|---|---:|
| DOCTYPE HTML5 | 2 |
| Title dentro de head y comprensible | 2 |
| Anidación y cierre válidos, sin `</img>` | 2 |
| HTTPS en federación, conserva dominio | 2 |
| Enlaces locales siguen funcionando | 2 |

Los cuatro errores iniciales (DOCTYPE, title, anidación/cierre, HTTPS) están introducidos deliberadamente. Los enlaces locales son correctos desde el inicio: no los cambies. El quinto criterio se usa como criterio de práctica, no sabemos si era un punto oficial independiente. En la corrección real, los enlaces rotos aparecen como observación adicional.

## RA2 (10 puntos propuestos)

[Equip HTML](RA2/equip.html) · [Individual HTML](RA2/individual.html) · [CSS](RA2/estils.css)

| Comprobación | Puntos |
|---|---:|
| HTML5, title, viewport en ambas páginas | 1 |
| Nav en ambas páginas | 1 |
| Footer con año | 1 |
| Datos de equipo exactos, nombre dentro | 1 |
| Flexbox y flex-wrap en contenedor de equipo | 1 |
| Equip cambia a 768 px | 1 |
| Datos individuales exactos, nombre dentro | 1 |
| Flexbox interno con texto agrupado en cada ficha | 1 |
| Individual cambia de disposición en móvil/escritorio | 1 |
| Recursos, enlaces y entrega completa | 1 |

Los primeros nueve criterios aparecen en las correcciones; el décimo es una comprobación propuesta para completar la práctica. El CSS aplica flex a `.targetes` y también a `.fitxa`, que son dos niveles distintos. Los campos del JSON se copian sin modificaciones. No es necesario usar JavaScript para leerlos en este simulacro. La media query min-width 768px modifica las dos distribuciones. Se pueden usar otras clases o reglas si cumplen el resultado y las condiciones del ejercicio.

## RA3 (10 puntos propuestos)

[HTML](RA3/index.html) · [CSS](RA3/estils.css)

| Comprobación | Puntos |
|---|---:|
| Cuatro labels vinculados a radios ocultos, mismo grupo | 2 |
| Cuatro capas con datos de capes.json y estructura completa | 2 |
| Solo una capa visible según el radio | 2 |
| Título seleccionado cambia de color con :checked | 2 |
| Animación de aparición progresiva | 2 |

Esta distribución de dos puntos por criterio concuerda con las notas observadas (0, 2 y 10), pero no está confirmada como oficial. Los radios y `.continguts` tienen el mismo padre, por eso funciona `~`. El label va inmediatamente después de su radio, por eso funciona `+`. Los estilos ocultan todas las capas y muestran solo la correspondiente. `animation` inicia la aparición al mostrarla. Se respeta el movimiento reducido del usuario.

## Cómo comprobar tu nota

- Puntúa cada criterio si funciona completamente. Anota qué falla y corrígelo después de guardar tu primera entrega.
- Es posible que tu solución use una estructura diferente a la mía; compárala con el enunciado antes de penalizarla.
- El examen real podría tener requisitos distintos, incluso una puntuación diferente. No combines las tres notas como PAC1 oficial sin confirmación del profesor.
- Consulta la [lista de revisión](../05_Checklist_entrega.md) y [todos los fallos reales](../04_Errores_reales_del_profesor.md).
