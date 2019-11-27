# SPARQL

Met deze SPARQL-query is het mogelijk de data op te halen:

```SPARQL
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX gn: <http://www.geonames.org/ontology#>

SELECT ?continent ?countryName ?lat ?long ?category (COUNT(?cho) AS ?objCount) WHERE {
  
  # CONTINENTEN
  # geeft alle continenten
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
  # geeft de latitude en longitude van het land
  ?country wgs84:lat ?lat .
  ?country wgs84:long ?long .
  
  # CATEGORIEEN
  # geeft alle hoofdcategorieen
  <https://hdl.handle.net/20.500.11840/termmaster2802> skos:narrower ?catTerm .
  ?catTerm skos:prefLabel ?category .
  
  # geeft per categorie alle onderliggende categorische termen
  ?catTerm skos:narrower* ?allCatTerms .
  
  # geeft objecten bij alle onderliggende categorische termen
  ?cho edm:isRelatedTo ?allCatTerms .
  
} GROUP BY ?continent ?countryName ?lat ?long ?category
ORDER BY DESC(?objCount)
```
