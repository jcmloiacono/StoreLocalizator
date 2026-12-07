# StoreLocalizator

Interactive store locator developed for Luca Tomasello, a producer of gluten-free biscuits. Built with JavaScript and Mapbox GL JS, it displays retailers on a map and in a list so visitors can find points of sale.

[English](#english) | [Italiano](#italiano)

## English

### Features

- Displays retailer locations from a GeoJSON-style feature collection embedded in `maps.js`.
- Groups nearby points into clusters and expands the map when a cluster is selected.
- Shows the location name and address in a popup when an individual point is selected.
- Builds a sidebar list and moves the map to the selected location.

### Technology

HTML, CSS, JavaScript and Mapbox GL JS 2.6.1. The repository also contains GeoJSON files and page styling assets.

### Run locally

1. Clone the repository and start a local web server from its root, for example:

   ~~~sh
   python3 -m http.server 8000
   ~~~

2. Open `http://localhost:8000/map.html`. An internet connection and a valid Mapbox public access token with suitable permissions are required. The token is configured in `maps.js`; review its allowed URLs and usage limits before reuse.

### Current limitations

- This is an existing implementation rather than a packaged application. Some navigation links and referenced assets belong to a larger website and are not included in this repository.
- The sidebar click handler calls `createPopUp`, which is not defined in `maps.js`. Selecting an item moves the map, but the popup call needs to be implemented or removed.
- `map.html` references `/maps.js` from the web server root; adapt the path if hosting the project under a subdirectory.
- Compatibility with current versions of Mapbox GL JS or other dependencies has not been verified in this review.

## Italiano

Localizzatore di punti vendita sviluppato per Luca Tomasello, produttore di biscotti senza glutine. Realizzato con JavaScript e Mapbox GL JS, mostra i rivenditori su una mappa e in un elenco, aiutando i visitatori a trovare i punti vendita.

### Funzionalità

- Mostra le sedi a partire da una raccolta di dati in formato GeoJSON incorporata in `maps.js`.
- Raggruppa i punti vicini e ingrandisce la mappa selezionando un gruppo.
- Visualizza nome e indirizzo in un popup selezionando un singolo punto.
- Genera un elenco laterale e sposta la mappa sulla sede selezionata.

### Tecnologie

HTML, CSS, JavaScript e Mapbox GL JS 2.6.1. Il repository contiene anche file GeoJSON e risorse di stile per la pagina.

### Avvio locale

1. Clona il repository e avvia un server web dalla cartella principale, ad esempio:

   ~~~sh
   python3 -m http.server 8000
   ~~~

2. Apri `http://localhost:8000/map.html`. Sono necessari una connessione Internet e un token pubblico Mapbox valido con permessi adeguati. Il token è configurato in `maps.js`; verifica le restrizioni sugli URL e i limiti di utilizzo prima di riutilizzarlo.

### Limitazioni attuali

- Si tratta di un'implementazione esistente, non di un'applicazione pronta come pacchetto. Alcuni link di navigazione e risorse appartengono a un sito più ampio e non sono inclusi nel repository.
- Il clic nell'elenco laterale richiama `createPopUp`, che non è definita in `maps.js`. La selezione sposta la mappa, ma la chiamata al popup deve essere implementata o rimossa.
- `map.html` carica `/maps.js` dalla radice del server; modifica il percorso se il progetto viene pubblicato in una sottocartella.
- In questa revisione non è stata verificata la compatibilità con le versioni attuali di Mapbox GL JS o delle altre dipendenze.
