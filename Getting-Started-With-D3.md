<!-- - [x] Zorg dat jouw onderzoeksvraag duidelijk in je Readme staat
- [ ] Schrijf daarbij welke variabelen uit welke dataset je denkt nodig te hebben (als je dat nog niet weet schrijf dat dan op)
- [ ] Als je meerdere onderzoeksvragen hebt zet ze dan op volgorde met de meest interessante bovenaan (onderzoeksvraag 1, data1; onderzoeksvraag 2, data 2)
- [ ] Benoem bij elke vraag jouw assumpties. Bijv: Ik verwacht dat er meer parkeerplek is voor invaliden in gemeentes waar de gemiddelde leeftijd hoog is. De assumpties zijn heel handig om op zoek te gaan naar patronen en trends in de data.
- [ ] Als dit stuk te lang wordt zet dan een duidelijke link naar je Wiki pagina waar dit allemaal staat

--- 

Benodigdheden concreet concept:

- [ ] Onderzoeksvraag met eventuele deelvragen
- [ ] Data die nodig is om die onderzoeksvraag te beantwoorden (beschrijf de variabelen en datasets die je denkt te gaan gebruiken)
- [ ]	Schets(en) van mogelijke datavisualisatie(s) die een antwoord kunnen bieden op de onderzoeksvraag.
- - [ ]	Probeer verschillende soorten grafieken uit, kijk terug naar de vormen die je bij DV1/2 hebt gezien
- - [ ]	Maak de schets zo realistisch mogelijk. Dat betekent niet alleen de assen labels geven maar ook een trend/patroon schetsen dat jij verwacht.
- - [ ]	Zet er een titel bij.

---

- Er zijn veel onderzoeksvragen over EVs. -->

# Getting Started with D3
> D3.js is a JavaScript library for manipulating documents based on data. D3 helps you bring data to life using HTML, SVG, and CSS. D3’s emphasis on web standards gives you the full capabilities of modern browsers without tying yourself to a proprietary framework, combining powerful visualization components and a data-driven approach to DOM manipulation.

## Basic Setup

Getting started with D3 is quite simple. You don't need much more than this:
```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>

<body>
  <svg width="500" height="500"></svg>
</body>

</html>
```

### Installing D3
D3 can be installed in multiple ways, such as from a CDN like [unpkg](https://unpkg.com/d3@6) or by installing via [npm](https://npmjs.org) — which is what I'll be doing.
To installed the latest version of D3, run the following command in your terminal.
```sh
yarn add d3@6 # or npm install d3@6
```

Next, make a new JavaScript file and include it before your `HTML`'s closing `</body>` tag:
```html
<body>
  ...
  <script src="./index.js" type="module"/>
</body>
```

## DOM manipulation
D3 comes with a set of useful tools to work with the DOM (Document Object Model). One of these is `select`. 
```js
import d3 from 'd3'
const svg = d3.select('svg')
```

You can also import specific modules only, instead of the entire D3 package.
```js
import { select } from 'd3'
const svg = select('svg')
```

