# Table of content

1. [List of conferences in a given conference series](#q1)


# Queries 

<a id="q1">List of conferences in a given conference series (e.g., ISWC)</a> [Try it in Wikidata](https://w.wiki/9ngv)

```sparql
SELECT ?conf ?short_name ?countryLabel 
  (GROUP_CONCAT(?locationLabel; SEPARATOR=", ") AS ?locationLabels) 
  ?startDate ?endDate ?website  
 (GROUP_CONCAT(?proceeding; SEPARATOR=", ") AS ?proceedings) WHERE {
  ?conf wdt:P179 wd:Q6053150;
        wdt:P1813 ?short_name .
  OPTIONAL {?conf wdt:P580 ?startDate }
  OPTIONAL {?conf wdt:P582 ?endDate }
  OPTIONAL {?conf wdt:P17 ?country }
  OPTIONAL {?conf wdt:P276 ?location . ?location rdfs:label ?locationLabel FILTER(LANG(?locationLabel) = "en")}
  OPTIONAL {?conf wdt:P856 ?website}
  OPTIONAL {?book wdt:P4745 ?conf . ?book wdt:P356 ?proceeding }
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
GROUP BY ?conf ?short_name ?countryLabel ?startDate ?endDate ?website
ORDER BY ?short_name
```

