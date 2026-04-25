## GitHub Copilot

Se ha utilizado **GitHub Copilot** (Asistente IA) en el desarrollo de este proyecto para optimizar y mejorar varios aspectos del código.

### Áreas de Utilización

#### 1. **Corrección de Errores en SPARQL**
Utilize Copilot para identificar y corregir errores en la consulta SPARQL que se utilizaba para obtener datos de Wikidata.
Ya que no estaba extrayendo correctamente las coordenadas geográficas, lo que impedía que los marcadores se situaran en los lugares correctos.
A lo que Copilot sugirió cambiar la sintaxis de `geof:latitude` y `geof:longitude` por `wikibase:geoLatitude` y `wikibase:geoLongitude`, que es el formato correcto para Wikidata.
Esto permitió que las coordenadas se extrajeran correctamente y los marcadores se situaran en los lugares exactos.

#### 2. **Diseño y Mejora de Interfaz**
El principal problema que tenía es que la interfaz era muy básica y que ponerse a probar colores, posición etc, todo el rato era muy tedioso,
por lo que le pedí a Copilot que me ayudara a mejorar el diseño visual de la aplicación.
Copilot me sugirió varias mejoras de diseño como gradientes modernos, animaciones suaves, efectos de hover y
sobre todo la posición de los botones textos y el mapa para que se viera mejor y porque hacer eso
a mano me iba a llevar mucho tiempo, lo que me permitió crear una mejor interfaz sin tener que invertir horas en diseño.
Como por ejemplo:
```css
.status-text {
color: #667eea;
font-size: 0.95em;
font-weight: 500;
}
```
Ya que me parece muy tedioso estar probando colores y fuentes todo el rato, lo que me permitió crear una interfaz más atractiva y profesional sin tener que invertir horas en diseño.

#### 3. **CreateMap**
También le pedí que me ayudara haciendo createMap para nada más abrir la página se viere el mapa de España y no todo y asi sea más cómodo para el usuario.

#### 4. **Funciones Principales de JavaScript**
Ayudó a estructurar funciones clave como `addPOIs()` para:
- Iterar sobre datos de Wikidata
- Construir popups interactivos con HTML dinámico
- Integrar Leaflet correctamente con los marcadores
- Gestionar imágenes y validar datos ausentes


#### 5. **README**
Y por último le pedí que me ayudara a escribir el README para explicar el proyecto
y como lo hice, lo que me ayudo a organizar mis ideas y a comunicar claramente el proceso de desarrollo.

