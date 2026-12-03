# PAC1 · Llenguatges de marques — Simulacre reconstruït

**DAM1 · MP04 · RA1, RA2 i RA3**

> Material de pràctica no oficial, deduït dels comentaris de correcció. Els textos, els recursos, la distribució exacta i la durada són propostes, no l’enunciat original.

## Instruccions

- Temps orientatiu: 90 minuts (20 RA1, 35 RA2, 35 RA3). No coneixem la durada real.
- Fes servir VS Code i els apunts locals. No necessites Internet ni extensions.
- Treballa en una còpia d'aquesta carpeta. No consultis la carpeta de solucions durant la prova.
- HTML5 i CSS extern. En aquest simulacre no utilitzis JavaScript ni Grid; són condicions de pràctica per assolir els comportaments amb HTML i CSS.
- Respecta l'estructura RA1, RA2 i RA3, i conserva els noms dels recursos. Entrega la carpeta completa amb HTML, CSS, JSON i imatges.
- Cada RA es practica sobre 10 punts. La rúbrica és proposada i no és l'oficial.

## RA1 — Correcció d'un document HTML (10 punts)

Fitxer: [RA1/index.html](RA1/index.html). La pàgina és incompleta i conté errors. Mantén el contingut i l'estil existents.

1. Corregeix la declaració DOCTYPE perquè sigui HTML5.
2. Afegeix un títol entenedor dins de `head`.
3. Corregeix les etiquetes mal tancades o mal niades. No afegeixis tancaments als elements buits.
4. Corregeix l'enllaç extern a la federació perquè el navegador no busqui un fitxer local. El domini example.org és fictici en aquest simulacre: no cal visitar-lo.
5. Mantén els enllaços locals que ja funcionen: Inici, Informació i Contacte.

## RA2 — Dues pàgines d'esports (10 punts)

Fitxers: [equip.html](RA2/equip.html), [individual.html](RA2/individual.html), [estils.css](RA2/estils.css), [esports.json](RA2/esports.json). Les imatges són a `RA2/imatges/`.

Completa les dues pàgines. Han de tenir documents HTML5 complets amb `title` i `meta viewport` dins de `head`, menú amb `nav`, i peu amb `footer` i l'any 2026. El menú permet passar d'una pàgina a l'altra.

### 2.1 Esports d'equip

- Llegeix `esports.json` i crea una targeta per a cadascun dels sis esports de `equip`. Copia el nom, la imatge, el nombre de jugadors i la descripció exactes. El nom ha d'estar dins de la targeta.
- El contenidor fa servir `display: flex`, `flex-wrap: wrap` i separació de 20px.
- Per sota de 768px hi ha una targeta per fila. A partir de 768px hi ha tres targetes per fila. Utilitza una media query explícita.
- Referències del resultat de pràctica:

**Escriptori:**

![Equip escriptori](referencies/equip_escriptori.png)

**Mòbil:**

![Equip mòbil](referencies/equip_mobil.png)

### 2.2 Esports individuals

- Crea una fitxa per a cadascun dels quatre esports de `individual`. Copia nom, imatge, material i descripció del JSON. El nom ha d'estar dins de la fitxa.
- Cada fitxa ha de tenir Flexbox intern: imatge i bloc de text agrupat en un `div` com a fills directes.
- En mòbil, imatge sobre text; a partir de 768px, imatge a l'esquerra i text a la dreta. Fes servir Flexbox i media query.
- Mantén un disseny coherent amb equip.html; evita desplaçament horitzontal.

**Escriptori:**

![Individual escriptori](referencies/individual_escriptori.png)

**Mòbil:**

![Individual mòbil](referencies/individual_mobil.png)

## RA3 — Capes interactives (10 punts)

Fitxers: [index.html](RA3/index.html), [estils.css](RA3/estils.css), [capes.json](RA3/capes.json). Completa la plantilla.

1. Converteix els quatre títols en controls clicables utilitzant `label` associats a `input type="radio"` ocults visualment. Agrupa els radios perquè només un estigui seleccionat. Marca el primer inicialment.
2. Crea quatre seccions dins de `.continguts` amb les dades de `capes.json`, mantenint l'estructura de l'exemple i els div ben tancats:

```html
<div class="capa capa1">
    <h2>Nom de la capa</h2>
    <h3>Subtítol</h3>
    <img src="ruta de la imatge" alt="Nom de la capa">
    <p>Descripció</p>
    <p>Detall</p>
</div>
```

3. Mostra només el contingut de la capa seleccionada. No utilitzis JavaScript.
4. Canvia el color del títol seleccionat amb `:checked`.
5. Fes que el contingut aparegui progressivament quan es canvia de capa, amb una animació CSS d'uns 0,6 segons.

**Referència amb la primera capa seleccionada:**

![Capa seleccionada](referencies/capes_1.png)

**Referència amb la tercera capa seleccionada:**

![Una altra capa seleccionada](referencies/capes_3.png)

## Revisió final

Comprova el RA1 al navegador, el RA2 a 375, 767, 768 i 1200 px, i el RA3 fent clic en les quatre opcions. Verifica que els fitxers estiguin desats i entrega les tres carpetes amb els recursos. El model visual és una guia de pràctica, no una captura de l'examen original.
