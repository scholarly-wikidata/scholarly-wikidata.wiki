# Table of content

1. [List of conferences in a given conference series](#q1)
2. [Acceptance rates of different tracks in a given conference series](#q2)
3. [Number of attendees throughout years in a given conference series](#q3)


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

<a id="q2">Acceptance rates of different tracks in a given conference series (e.g., ISWC)</a> [Try it in Wikidata](https://w.wiki/9nh2)

```sparql
SELECT ?year ?acceptance_rate ?trackLabel
WHERE {
  ?event wdt:P179 wd:Q6053150;
         wdt:P580 ?datetime ;
         p:P5822 ?acceptance_rate_statement .
  ?acceptance_rate_statement ps:P5822 ?acceptance_rate .
  OPTIONAL { ?acceptance_rate_statement pq:P518 ?track_ . }
  BIND(COALESCE(?track_, "total") AS ?track)
  
  BIND(STR(YEAR(?datetime)) AS ?year)
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
ORDER BY ?year
```

<a id="q3">Number of attendees throughout years in a given conference series (e.g., ISWC)</a> [Try it in Wikidata](https://w.wiki/9rW5)

```sparql
SELECT ?year ?number_of_participants WHERE {
  ?event wdt:P179 wd:Q6053150 ;
         wdt:P580 ?datetime ;
         wdt:P1132 ?number_of_participants .
  
  BIND(STR(YEAR(?datetime)) AS ?year)
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
ORDER BY ?year
```




```

