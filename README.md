# Universidades de España - Mapa Interactivo

## Descripción del Proyecto

Este proyecto es una aplicación web interactiva que visualiza todas las universidades públicas de España
en un mapa. Los datos se obtienen directamente de Wikidata a través de consultas
SPARQL, lo que garantiza información actualizada y verificada.

## ¿Qué hace?

La aplicación permite:

- Visualizar universidades en un mapa interactivo de España con precisión geográfica
- Consultar datos en tiempo real desde Wikidata mediante SPARQL
- Ver detalles de cada universidad (nombre, ubicación exacta, imagen)
- Cargar dinámicamente todos los marcadores con animaciones suave
- Adaptarse a cualquier dispositivo (responsive design)

## Tecnologías Utilizadas

### Frontend
Para la interfaz se han utilizado:
- HTML5
- CSS3
- JavaScript (jQuery)

### Librerías Externas
- Leaflet.js
- jQuery

## Componentes Principales

### 1. **Consulta SPARQL** (`queryUniversidades()`)

```sparql
SELECT ?uni ?uniLabel ?lat ?lon ?img WHERE {
  ?uni wdt:P31 wd:Q3918;        # Propiedad: es una Universidad (Q3918)
       wdt:P17 wd:Q29.          # Localización: en España (Q29)
  
  OPTIONAL { ?uni wdt:P18 ?img. }  # Imagen (opcional)
  
  ?uni p:P625/psv:P625 [        # Coordenadas geográficas
    wikibase:geoLatitude ?lat;
    wikibase:geoLongitude ?lon
  ].
  
  SERVICE wikibase:label { bd:serviceParam wikibase:language "es". }
}
```
La consulta SPARQL lo que hace es buscar todas las entidades que sean universidades (`Q3918`),
filtra solo las que estén en España (`Q29`), obtiene coordenadas geográficas precisas y
intenta descargar imagen si existe.

### 2. **Petición AJAX** (`makeSPARQLQuery()`)

```javascript
function makeSPARQLQuery(endpointUrl, sparqlQuery, callback) {
  return $.ajax(endpointUrl, {
    data: { query: sparqlQuery },
    headers: { Accept: 'application/sparql-results+json' }
  }).then(callback);
}
```
Lo que hace esta función es enviar la consulta SPARQL al servidor de Wikidata,
solicitar la respuesta en formato JSON, ejecuta callback con los datos cuando llegan y
maneja promesas para manejo de errores.

### 3. **Creación del Mapa** (`createMap()`)

```javascript
function createMap() {
  var map = L.map('map').setView([40.4, -3.7], 6);
  
  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '© OpenStreetMap contributors',
    maxZoom: 19
  }).addTo(map);
  
  return map;
}
```
Lo que hace esta función es inicializar un mapa Leaflet centrado en España,
con un zoom adecuado para mostrar todo el país,
y añade las capas de OpenStreetMap para mostrar el mapa base.

### 4. **Adición de Marcadores** (`addPOIs()`)

```javascript
function addPOIs(pois, map) {
    var count = 0;

    pois.forEach(function(info, index){

        var img = info.img ? info.img.value : "";
        var nombre = info.uniLabel.value;

        var popupContent = `
      <div class="marker-popup">
        <h3>${nombre}</h3>
        ${img ? `<img src="${img}" width="200" alt="${nombre}">` : '<p style="color: #999;">Sin imagen disponible</p>'}
        <div class="info-badge">Ubicación en España</div>
      </div>
    `;

        var marker = L.marker([info.lat.value, info.lon.value])
            .bindPopup(popupContent)
            .addTo(map);

        count++;
    });
```

Lo que hace esta función es iterar sobre cada universidad recibida,
construir un popup con su nombre, imagen y descripción, crear un marcador en las coordenadas exactas.

## Cómo Conseguimos Hacerlo

### Paso 1: Aprender SPARQL y Wikidata
Primero hacemos la consulta en Wikidata la cual ya tenia hecha de la practica anterior,
pero la adapte para obtener coordenadas y imagenes.

### Paso 2: Configurar Leaflet.js
Elegi Leaflet por ser una librería de mapas ligera, fácil de usar y con buena documentación.
Configuré OpenStreetMap como proveedor de tiles porque es gratuito, libre y tiene buena cobertura.

### Paso 3: Conectar Wikidata con el Mapa
Luego implemente la función `makeSPARQLQuery` para enviar la consulta al endpoint de Wikidata,
procesar la respuesta JSON, extraer los datos relevantes (nombre, coordenadas, imagen)
y mapearlos a marcadores en el mapa usando Leaflet.

### Paso 4: Mejorar la Interfaz
Para mejorar la interfaz me ayudé de la IA para
diseñar un layout moderno y atractivo, con colores suaves y tipografía clara.


## Conclusión

Este proyecto demuestra cómo combinar:
- **Datos abiertos** (Wikidata)
- **APIs web** (SPARQL)
- **Visualización interactiva** (Leaflet)
- **Diseño moderno** (HTML5/CSS3)

Para crear una aplicación útil, educativa y visualmente atractiva.

---

**Desarrollador**: Javier Navas Pulido  
**Fecha**: 2026-04-27
**Fuente de datos**: Wikidata (CC0 - Dominio Público)
