# Créditos y licencias

| Componente | Uso | Licencia | Fichero |
|---|---|---|---|
| [Astronomy Engine](https://github.com/cosinekitty/astronomy) 2.1.19 (commit `865d3da`), © Don Cross | Efemérides de Sol, Luna y planetas, transformaciones de coordenadas | MIT | [`licenses/astronomy-engine-MIT.txt`](licenses/astronomy-engine-MIT.txt) |
| [Sora](https://github.com/sora-xor/sora-font), © The Sora Project Authors | Tipografía de títulos y cifras (desde v0.12) | SIL OFL 1.1 | [`licenses/sora-OFL.txt`](licenses/sora-OFL.txt) |
| [Inter](https://github.com/rsms/inter), © The Inter Project Authors | Tipografía de texto (desde v0.12) | SIL OFL 1.1 | [`licenses/inter-OFL.txt`](licenses/inter-OFL.txt) |
| AndroidX / Jetpack Compose / Glance / Material Icons / CameraX, Kotlin y kotlinx.coroutines | Interfaz, widgets y cámara | Apache 2.0 | [`licenses/apache-2.0.txt`](licenses/apache-2.0.txt) |
| [d3-celestial](https://github.com/ofrohn/d3-celestial) (commit `7e720a3`), © Olaf Frohn | Estrellas hasta mag 6,5, figuras y nombres de constelaciones, nombres de estrellas (assets/sky) | BSD 3-Clause | [`licenses/d3-celestial-BSD3.txt`](licenses/d3-celestial-BSD3.txt) |
| [HYG Database](https://github.com/astronexus/HYG-Database) v4.1, © David Nash | Origen de las estrellas de d3-celestial; tipo espectral, distancia, luminosidad y números HD/HR de `star_info.tsv` | CC BY-SA 4.0 | [`licenses/hyg-CC-BY-SA-4.0.txt`](licenses/hyg-CC-BY-SA-4.0.txt) |
| [OpenNGC](https://github.com/mattiaverga/OpenNGC), © Mattia Verga | Cielo profundo (`dso.tsv`): posiciones, tipos, tamaños, magnitudes, nombres comunes | CC BY-SA 4.0 | [`licenses/openngc-CC-BY-SA-4.0.txt`](licenses/openngc-CC-BY-SA-4.0.txt) |
| Método de reconocimiento de «Constelaciones en tu foto» | Inspirado en [tetra3](https://github.com/esa/tetra3) (ESA, Apache-2.0): patrones de 4 estrellas por cocientes de distancias. Código Kotlin y tabla de patrones (`assets/sky/patterns.bin`, generada con `tools/constelaciones/build_patterns.py` desde las estrellas de d3-celestial) propios; no se incluye código de tetra3 | Idea publicada; código propio | — |
| [Wikidata](https://www.wikidata.org) (consulta del 15-10-2026) | Títulos de los artículos de Wikipedia y distancias de los objetos de cielo profundo (`tools/catalog/data/wikidata_dso.tsv`) | CC0 | — |
| Efemérides del día (`assets/ephemerides/ephemerides.tsv`) | Tarjeta «Efeméride del día» de Hoy y widget «Efeméride»: textos escritos para la app (español e inglés); fechas contrastadas con [Wikidata](https://www.wikidata.org) y fuentes de referencia (NASA, ESA, IAU) | Textos propios; datos de Wikidata CC0 | — |
| [Wikipedia](https://www.wikipedia.org), artículo «Caldwell catalogue» | Lista Caldwell y distancias de respaldo (`tools/catalog/data/caldwell_wikipedia.txt`) | CC BY-SA 4.0 | — |
| Wikipedia (en tiempo de ejecución, opcional) | Resumen e imagen principal en la ficha de cada objeto, con enlace y atribución en pantalla | Texto CC BY-SA 4.0; imágenes con la licencia de cada fichero en Wikimedia Commons | — |
| [Digitized Sky Survey](https://archive.stsci.edu/dss/) (DSS2 en color) vía [CDS hips2fits](https://alasky.cds.unistra.fr/hips-image-services/hips2fits) (en tiempo de ejecución, opcional) | Fotografías de los objetos de cielo profundo en el mapa y foto de respaldo en la ficha cuando Wikipedia no tiene imagen | Uso no comercial con atribución: STScI/AURA, Palomar/Caltech, UKSTU/AAO; servicio del CDS (Estrasburgo) | — |
| [Digitized Sky Survey](https://archive.stsci.edu/dss/) (DSS2 en color): HiPS `CDS/P/DSS2/color` del CDS servido por la réplica [ESA ESASky](https://skies.esac.esa.int/DSSColor/) (en tiempo de ejecución, opcional; fuente principal desde v0.17.3) y 11 recortes incluidos en `assets/dso` | Fotografías de cielo profundo descargadas (la app reproyecta las teselas HiPS a un recorte TAN de 512 px) y las 11 fotos Messier/Caldwell sin textura de Stellarium | Copyright del DSS: STScI/NASA (AURA, Palomar/Caltech, UKSTU/AAO); uso no comercial con atribución. HiPS del CDS (Estrasburgo), réplica de la ESA (ESAC) | — |
| Mapa de albedo de la Luna (R. Kabatsayev, a partir de LROC WAC; incluido en Stellarium) | Imagen realista de la Luna (`assets/moon/moon_albedo.jpg`) | CC BY-SA 4.0 | — |
| [Texturas de nebulosas de Stellarium](https://github.com/Stellarium/stellarium/tree/master/nebulae/default) (316 imágenes reproyectadas en `assets/dso`) | Fotografías incluidas de objetos Messier, Caldwell y algunos NGC/IC en el mapa y en la ficha | Distribuidas con Stellarium (GPL) con permiso de sus autores; crédito por imagen en `assets/dso/credits.tsv` y en Ajustes | — |
| [Deep Star Maps 2020](https://svs.gsfc.nasa.gov/4851) (NASA/Goddard Space Flight Center Scientific Visualization Studio; datos Gaia DR2: ESA/Gaia/DPAC), `starmap_2020_4k.exr` sin estrellas | Vía Láctea del mapa del cielo, la realidad aumentada y la cúpula del planificador (`assets/sky/milkyway.jpg`, 4096 × 2048, y `assets/sky/milkyway_16k.jpg`, 16384 × 8192 para la vista previa a focales largas; generadas con `tools/catalog/build_milkyway_nasa.py` y `build_milkyway16k_clean.py`) | Dominio público (directrices de uso de medios de la NASA); se cita la fuente | — |
| [Natural Earth](https://www.naturalearthdata.com) 1:110m | Costas del mapa del mundo de la ISS (`assets/world/`) | Dominio público | — |
| Franjas de eclipses (`assets/eclipse/paths.txt`) | Calculadas con Astronomy Engine (npm `astronomy-engine` 2.x, MIT) por `tools/eclipse/build_eclipse_paths.js` | MIT (la biblioteca); datos propios | — |
| Guía de exposición de eclipses, F. Espenak (NASA GSFC) | Valores Q de brillo por fase (ficha del eclipse) | Datos publicados por la NASA (dominio público), citados | — |
| [Natural Earth](https://www.naturalearthdata.com) 1:10m (vía `world-atlas`, ISC) | Contorno de España de los mapas (`assets/map/spain_mask.esm`) | Dominio público | — |
| [CelesTrak](https://celestrak.org) (en tiempo de ejecución) | Órbita (TLE) de la ISS | Datos NORAD de uso libre con crédito | — |
| SGP4 (Vallado et al., *Revisiting Spacetrack Report #3*, 2006) | Método de propagación de la órbita, reescrito en Kotlin | Algoritmo publicado | — |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) (en tiempo de ejecución) | Mapa base | ODbL, «© OpenStreetMap contributors»; política de uso de teselas | — |
| [PNOA](https://pnoa.ign.es) (ortofotos), [mapa topográfico MTN](https://www.ign.es) y «IGN Base Orto» (nombres y carreteras) del Instituto Geográfico Nacional, servicios WMTS sin clave (en tiempo de ejecución) | Satélite, híbrido y topográfico del mapa planificador y de contaminación lumínica en España; nombres sobre el mapa en España (desde v0.19) | CC BY 4.0, «© Instituto Geográfico Nacional» ([scne.es](https://www.scne.es)) | — |
| [Sentinel-2 cloudless 2016](https://cloudless.eox.at), © EOX IT Services GmbH (contiene datos Copernicus Sentinel modificados de 2016 y 2017) (en tiempo de ejecución) | Satélite fuera de España (desde v0.19) | CC BY 4.0 (la edición de 2016; las de 2018 en adelante son CC BY-NC-SA 4.0) | — |
| Esri World Imagery y capas de referencia, sin clave | Satélite, híbrido y nombres hasta v0.18.5; **retirados en v0.19** porque se usaban sin cuenta ni clave | — | — |
| Esri World Imagery e Imagery Labels vía [ArcGIS Location Platform](https://location.arcgis.com/pricing/) con clave propia (en tiempo de ejecución) | Satélite, híbrido y nombres en todo el mundo cuando la compilación lleva `esri.apiKey` | Condiciones de ArcGIS Location Platform; plan gratuito (2 millones de teselas al mes); atribución «Powered by Esri» y proveedores | Clave en `local.properties`, fuera de git |
| [CARTO](https://carto.com/attributions) dark_only_labels (en tiempo de ejecución) | Nombres sobre la capa de contaminación lumínica | «© CARTO, © OpenStreetMap contributors» | — |
| [Overpass API](https://overpass-api.de) (OpenStreetMap, en tiempo de ejecución, sin clave; si no responde, las instancias públicas de maps.mail.ru y private.coffee) | Contorno y altura de un punto de interés al guardarlo (una consulta por punto) | Datos © colaboradores de OpenStreetMap (ODbL); servicio público de uso razonable | — |
| [Nominatim](https://nominatim.org) (OpenStreetMap, en tiempo de ejecución) | Buscador de lugares | Política de uso: ≤ 1 petición/s, sin autocompletado | — |
| [Photon](https://photon.komoot.io) (komoot, sobre OpenStreetMap, en tiempo de ejecución) | Sugerencias mientras se escribe en el buscador de los mapas (lugares, picos, miradores, lagos…) | Servicio público de uso razonable; datos © colaboradores de OpenStreetMap (ODbL) | — |
| [Open-Meteo](https://open-meteo.com) (en tiempo de ejecución, sin clave) | Previsión horaria de nubes, humedad, punto de rocío y viento (tarjeta y diálogo «Nubes»), capa de nubes del mapa planificador (peticiones multipunto de nubosidad, como mucho 144 puntos por vista, caché de 1 h y tope de 3000 puntos al día) y servicio de altitudes del terreno (tarjeta «Geodesia») | Datos CC BY 4.0, «Weather data by Open-Meteo.com»; uso gratuito no comercial | — |
| [Copernicus DEM GLO-90](https://spacedata.copernicus.eu/collections/copernicus-digital-elevation-model) (vía la API de altitudes de Open-Meteo) | Altitud del suelo en la chincheta y en el objetivo | Licencia Copernicus DEM (uso libre con atribución): «© DLR e.V. 2010-2014 y © Airbus Defence and Space GmbH 2014-2018, proporcionado bajo COPERNICUS por la Unión Europea y la ESA» | — |
| [Mapzen Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) (AWS Open Data, formato «terrarium», en tiempo de ejecución, sin clave) | Relieve del horizonte en el mapa planificador: perfil de montañas desde la chincheta y salidas/puestas sobre el relieve (teselas en `filesDir/terrain`) | Datos abiertos con atribución ([tilezen/joerd](https://github.com/tilezen/joerd/blob/master/docs/attribution.md)): «SRTM y GMTED2010 (USGS/NASA), ETOPO1 (NOAA), EU-DEM (Copernicus, producido con fondos de la Unión Europea), Canadian Digital Elevation Model (© Natural Resources Canada), 3DEP (USGS), LINZ (Nueva Zelanda), Geoscience Australia, Kartverket (Noruega), data.gov.uk (Ordnance Survey), INEGI (México)» | — |
| [Light Pollution Atlas 2025](https://djlorenz.github.io/astronomy/lp/), © David J. Lorenz (datos VIIRS/EOG) | Capa de contaminación lumínica | Uso con crédito al autor | — |
| Especificaciones de fabricantes | Tamaño de sensor y megapíxeles de `assets/cameras.tsv` (datos técnicos, recopilados y redondeados) | Hechos, sin licencia | — |
| [Yale Bright Star Catalogue, 5.ª ed.](http://tdc-www.harvard.edu/catalogs/bsc5.html) (Hoffleit & Warren, 1991) | Coordenadas J2000 de las estrellas guía | Datos públicos del NASA ADC | — |

## Notas
- Astronomy Engine se incluye **sin modificar**.
- Sora e Inter se distribuyen como fuentes variables; se generaron instancias estáticas
  (Sora 300/400/600/700, Inter 400/500/600) con `fonttools varLib.instancer`, lo que permite la OFL.
- `dso.tsv` y `star_info.tsv` son **adaptaciones** de OpenNGC y HYG (selección y fusión de
  campos). Se distribuyen con la misma licencia CC BY-SA 4.0. Los nombres en español de
  cielo profundo vienen de d3-celestial (BSD).
- La app **no incluye** imágenes ni textos de Wikipedia. Los descarga solo si el usuario lo
  permite (Ajustes › Información de Wikipedia) y los guarda en el almacenamiento privado de la
  app. La ficha muestra la procedencia, la licencia y un enlace al artículo.
- La app incluye **11 recortes DSS2** (Messier/Caldwell sin textura de Stellarium; crédito en
  `assets/dso/credits.tsv`). El resto de fotografías DSS las descarga a petición (al hacer zoom o
  con «Descargar fotos del resto del catálogo» en Ajustes) y las guarda en su almacenamiento
  privado: desde v0.17.3 descarga las teselas HiPS de la réplica de la ESA
  (`skies.esac.esa.int/DSSColor`) y compone el recorte en el teléfono; CDS hips2fits queda como
  alternativa. El crédito aparece en Ajustes › Fotografías de cielo profundo. Es una app personal
  y no comercial, como piden las condiciones del DSS.

Los textos de las licencias están en [`licenses/`](licenses/) y también dentro de la app, en Ajustes › Acerca de › **Licencias de código abierto**.
