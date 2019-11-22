# Week 1

## Maandag 18 november

Vandaag begonnen met het kopiëren van de repo functional-programming, aanmaken repo frontend-data en dat daarin zetten om daar verder mee te itereren. Ik heb content in de html gezet links naar de website van de collectie en de verschillende musea. Ik heb de pagina gestijld met css. Ik heb het responsive gemaakt en ik heb animaties toegevoegd. Als laatst heb ik eindelijk d3 werkend gekregen zonder errors in de browser, dus ik ga daar weer mee verder.

## Dinsdag 19 november

Vandaag verder gegaan met het maken van de wereldkaart. Ik heb de `.geoPatterson()` projectie gebruikt om de map te maken. En het is gelukt om de wereldkaart te laten maken! Verder heb ik de website met CSS verder gestijld en heb ik met d3 in de `<div>` met id `#map` de elementen in gezet voor de visualisatie. Ik wil daarin een titel, uitleg, de visualisatie zelf en een legenda maken. Daarna ben ik weer begonnen met de juiste data binnenkrijgen. Ik heb de SPARQL-voorbeelden van Ivo op Slack bekeken en daarmee begonnen met het testen om de juiste data binnen te krijgen. Daarna wilde ik in de functie die de data transformeerd een `switch` statement schrijven die de data transformeerd als het in het dataobject zit, maar ik krijg een leeg object terug. Ik ga daar weer verder mee om het op te lossen.

## Woensdag 20 november

Vandaag verder gegaan met het `switch`-statement. Het is niet gelukt om de switch statement goed te schrijven. Ik heb de `hasOwnProperty()` methode geprobeerd te gebruiken om te kijken of het object een property heeft van de SPARQL query, maar ik heb nog niet uitgevonden hoe ik dat moet doen.

Ik ging daarna weer aan de gang met de SPARQL query zelf, omdat de data die ik daar uit krijg nog compleet was. Ik wilde eerst de data van elk continent en daarbij het totaal aantal objecten gevonden uit dat continent. Ik heb naar de code gekeken van Ivo uit slack en ben daarmee gaan proberen het uit de database te halen. Dat is gelukt en heb daarmee de volgende SPARQL-code geschreven:

```SPARQL
SELECT ?continent (COUNT(?cho) AS ?objCount) WHERE {
  # zoek alle continenten
  <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?geoTerm .
  ?geoTerm skos:prefLabel ?continent .

  # geef per continent de onderliggende geografische termen
  ?geoTerm skos:narrower* ?allGeoTerms .

  # geef objecten bij de onderliggende geografische termen
  ?cho dct:spatial ?allGeoTerms .
  
} GROUP BY ?continent
```

Daarna wilde ik weten hoeveel objecten er in elke categorie zit. Ik heb daarbij de code gebruikt die ik heb geschreven en heb in de plaats van de termen van de geografische herkomst de termen van de categorieen gebruikt. Ik heb daarmee de volgende code gemaakt:

```SPARQL
SELECT ?category (COUNT(?cho) AS ?objCount) WHERE {
  # geef de categorieen
  <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower ?catTerm .
  ?catTerm skos:prefLabel ?category .
  
  # geef per categorie de onderliggende categorische termen
  ?catTerm skos:narrower* ?allCatTerms .
  
  # geef objecten bij de onderliggende categorische termen
  ?cho edm:isRelatedTo ?allCatTerms .
}
```

Daarna zag ik dat je Regex ook kan gebruiken in SPARQL. Die heb ik later gebruikt om data te krijgen van een continent i.p.v. alle continenten. Een voorbeeld van hoe ik het gebruikt heb is als volgt:

```SPARQL
SELECT ?continent (COUNT(?cho) AS ?objCount)  WHERE {
  # zoek alle continenten
  <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?geoTerm .
  ?geoTerm skos:prefLabel ?continent .
  FILTER(REGEX(?continent, "Eurazi"))

  # geef per continent de onderliggende geografische termen
  ?geoTerm skos:narrower* ?allGeoTerms .

  # geef objecten bij de onderliggende geografische termen
  ?cho dct:spatial ?allGeoTerms .
  
} GROUP BY ?continent
```

Hiermee kreeg ik alleen de data van het continent Eurazië.

Daarna wilde ik de twee combineren. Ik wilde bij elk continent zien hoeveel objecten er in alle categorieen zaten. Om dat te checken heb ik gefilterd Regex op het 'continent' Oceanen. Zo kreeg ik een idee of het werkte. De code ziet er alsvolgt uit:

```SPARQL
SELECT ?continent ?category (COUNT(?cho) AS ?objCount) WHERE {
  
  # CONTINENTEN
  # zoek op continent Antartica
  <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?geoTerm .
  ?geoTerm skos:prefLabel ?continent .
  FILTER(REGEX(?continent, "Oceanen"))

  # geef van Oceanen de onderliggende geografische termen
  ?geoTerm skos:narrower* ?allGeoTerms .

  # geef objecten bij de onderliggende geografische termen
  ?cho dct:spatial ?allGeoTerms .
  
  # CATEGORIEEN
  # zoek alle categorieen
  <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower ?catTerm .
  ?catTerm skos:prefLabel ?category .
  
  # geef per categorie de onderliggende categorische termen
  ?catTerm skos:narrower* ?allCatTerms .
  
  # geef objecten bij de onderliggende categorische termen
  ?cho edm:isRelatedTo ?allCatTerms .
  
} ORDER BY DESC(?objCount)
```

Hiermee kreeg ik het continent en de categorie met daarbij de hoeveelheid objecten in de categorie. Ik heb toen de Regex filter weggehaald en de data die ik kreeg was nog steeds wat ik wilde hebben.

Als laatst wilde ik de coordinaten van het continent hebben, alleen is dat nog niet gelukt. Wel heb ik de coordinaten van de landen binnengekregen. Dit deed ik met de volgende code:

```SPARQL
SELECT ?continent ?countryLabel ?lat ?long (COUNT(?cho) AS ?objCount) WHERE {
  # zoek alle continenten
  <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?geoTerm .
  ?geoTerm skos:prefLabel ?continent .

  # geef per continent de onderliggende geografische termen
  ?geoTerm skos:narrower* ?allGeoTerms .

  # geef objecten bij de onderliggende geografische termen
  ?cho dct:spatial ?allGeoTerms .
  ?allGeoTerms skos:exactMatch/gn:parentFeature ?country .
  ?country gn:name ?countryLabel .
  ?country wgs84:lat ?lat .
  ?country wgs84:long ?long .
} GROUP BY ?continent ?countryLabel ?lat ?long
```

Hiermee kreeg ik het continent en de landen in dat continent. Van de landen kreeg ik ook de latitude- en longtitude-coordinaten. Ook kreeg ik het totaal aantal objecten in dat land.

Door dit weer te combineren met de SPARQL-code waarbij ik het continent en de categorieen kreeg, had ik de uiteindelijke SPARQL-query:

```SPARQL
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?continent ?countryName ?lat ?long ?category (COUNT(?cho) AS ?objCount) WHERE {
  
  # CONTINENTEN
  # zoekt alle continenten
  <https://hdl.handle.net/20.500.11840/termmaster2> skos:narrower ?geoTerm .
  ?geoTerm skos:prefLabel ?continent .

  # geeft per continent de onderliggende geografische termen
  ?geoTerm skos:narrower* ?allGeoTerms .

  # geeft objecten bij de onderliggende geografische termen
  ?cho dct:spatial ?allGeoTerms .

  # LANDEN
  # zoekt in GeoNames naar de naam van het land
  ?allGeoTerms skos:exactMatch/gn:parentCountry ?country .
  ?country gn:name ?countryName .

  # COORDINATEN
  # geeft de latitude en longtitude van het land (coordinaten zijn niet precies)
  ?country wgs84:lat ?lat .
  ?country wgs84:long ?long .
  
  # CATEGORIEEN
  # zoekt alle hoofdcategorieen
  <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower ?catTerm .
  ?catTerm skos:prefLabel ?category .
  
  # geeft per categorie alle onderliggende categorische termen
  ?catTerm skos:narrower* ?allCatTerms .
  
  # geeft objecten bij alle onderliggende categorische termen
  ?cho edm:isRelatedTo ?allCatTerms
  
} GROUP BY ?continent ?countryName ?lat ?long ?category
ORDER BY DESC(?objCount)
```

Hiermee ben ik de data gaan ophalen en wil ik het gaan transformeren en opschonen, zodat het leesbaar wordt voor d3.

Als laatst vandaag ben ik verder gegaan met het transformeren van de data. Ik wil de data die ik binnen heb gekregen leesbaarder maken door het onnodige eruit te halen. Ik wil dat de data er ongeveer zo uit komt te zien:

```javascript
let data = [{
    continent: "Afrika",
    lat: "-1231",
    long: "14",
    objCount: 71936,
    categories: [{
        category: "communicatie",
        amount: 15986
    }, {
        category: "kleding en persoonlijke versiering",
        amount: 13770
    }, {
        category: "nijverheid, handel en dienstverlening",
        amount: 9073
    }],
    countries: [{
        country: "Angola",
        lat: ""
    }]
}];
```

Om dat te doen heb ik in de async functie, die ik heb gemaakt om de data op te halen, deze code:

```javascript
const normalizedData = await data.map(item => {
        let newArr = {};
        newArr.amount = Number(item.objCount.value);
        newArr.category = item.type.value;
        newArr.place = item.placeName.value;
        return newArr;
    });
```

veranderd in:

```javascript
const normalizedData = await data.map(item => {
    let newArr = {};
    if (item.hasOwnProperty("placeName") === true) {
        newArr.place = item.placeName.value;
    }
    if (item.hasOwnProperty("continent") === true) {
        newArr.continent = item.continent.value;
    }
    if (item.hasOwnProperty("countryName") === true) {
        newArr.country = item.countryName.value;
    }
    if (item.hasOwnProperty("lat") === true) {
        newArr.lat = Number(item.lat.value);
    }
    if (item.hasOwnProperty("long") === true) {
        newArr.long = Number(item.long.value);
    }
    if (item.hasOwnProperty("category") === true) {
        newArr.category = item.category.value;
    }
    if (item.hasOwnProperty("objCount") === true) {
        newArr.amount = Number(item.objCount.value);
    }
    if (item.hasOwnProperty("type") === true) {
        newArr.type = item.type.value;
    }
    return newArr;
});
```

Deze code kijkt of er een property van een object bestaat en zet het nieuwe object. Deze code wil ik eigenlijk opdelen in een eigen functie, zodat ik een functie krijg die data ophaald en een functie krijg die de data omvormd en opschoond. Ik heb er daarom een functie van gemaakt genaamd *transformData()*:

```javascript
function transformData (data) {
    console.log(data);
    const transformed = data.map(item => {
                let newArr = {};
                if (item.hasOwnProperty("placeName") === true) {
                    newArr.place = item.placeName.value;
                }
                if (item.hasOwnProperty("continent") === true) {
                    newArr.continent = item.continent.value;
                }
                if (item.hasOwnProperty("countryName") === true) {
                    newArr.country = item.countryName.value;
                }
                if (item.hasOwnProperty("lat") === true) {
                    newArr.lat = Number(item.lat.value);
                }
                if (item.hasOwnProperty("long") === true) {
                    newArr.long = Number(item.long.value);
                }
                if (item.hasOwnProperty("category") === true) {
                    newArr.category = item.category.value;
                }
                if (item.hasOwnProperty("objCount") === true) {
                    newArr.amount = Number(item.objCount.value);
                }
                if (item.hasOwnProperty("type") === true) {
                    newArr.type = item.type.value;
                }
                return newArr;
            });
    return transformed;
}
```

Ik wil later uitzoeken hoe ik de opgehaalde data met deze functie kan opschonen.

## Donderdag 21 november

Ik ben vandaag verdergegaan met het transformeren van de data. Ik heb `d3.nest()` gebruikt om de landen en de categorieen van de landen te groeperen. Met de `key()` methode kon ik een groep maken van de landen per continent en een groep maken van de categorieen per land. Dit heb ik zo gedaan:

```javascript
d3.nest()
    .key(function (d) { return d.continent; })
    .key(function (d) { return d.country; })
    .entries(normalizedData);
```

Daarna wilde ik bij het continent het aantal landen hebben. Ik heb daarvoor opgezocht hoe dat moest en zag dat je `.forEach` moet gebruiken. Daarmee heb ik de volgende code gemaakt:

```javascript
data.forEach(function (continent) {
    continent.countries = continent.values.length;
    return continent.countries;
});
```

Hiermee maak ik een nieuw eigenschap aan (*countries*) met daarbij het aantal landen.

Daarna ontdekte ik in de data dat de landen een engelse naam hadden, terwijl de namen van de continenten en categorieen in het nederlands waren. Ik wilde liever dat alles in dezelfde taal was, zodat er eenheid is in de data. Ik ben toen weer naar mijn SPARQL-query gaan kijken en wilde met GeoNames de nederlandse naam hebben. Ik ben gaan kijken in het .rdf-bestand van de landen. Ik zag daar dat je met `gn:alternateName` de alternatieve namen kon krijgen. Ik zag daarbij ook `lang` staan, wat betekent dat de naam van het land in verschillende talen zijn meegegeven. Ik wist nog van de stories van Ivo dat je kunt filteren op taal dus heb ik dat gebruikt. Om op taal te filteren heb ik de volgende code gemaakt:

```SPARQL
# zoekt Nederlandse naam van land
?country gn:alternateName ?countryName .
FILTER langMatches(lang(?countryName), "nl") .
```

Door dit toe te voegen aan mijn SPARQL-query die de continenten, landen, categorieen en het totaal aantal objecten zoekt, dacht ik dat ik de data binnen kon krijgen. Het tegenovergestelde was het geval. Ik kreeg in plaats van de data een time-out bericht. Daarom ga ik nu de landen in JavaScript maar zelf vertalen naar het Nederlands.

Later in de middag kwam ook Rik langs. Hij vertelde dat hij wilde gaan kijken naar de projecten maar dat de titels van de projecten niet zeggen waar het project over gaat. Ik heb daarom in mijn readme de titel aangepast en heb daarbij een korte beschrijving gegeven van de visualisatie. Omdat ik dit deed op een andere branch en de master-branch nog niet geupdate was, heb ik de branch gemerged met de master-branch. Nu is de 'hoofdpagina' van de repo up-to-date.