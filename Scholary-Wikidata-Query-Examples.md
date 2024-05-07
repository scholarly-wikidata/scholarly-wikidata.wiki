# Table of content

1. [List of conferences in a given conference series](#q1)
2. [Acceptance rates of different tracks in a given conference series](#q2)
3. [Number of attendees throughout years in a given conference series](#q3)
4. [Number of roles a researcher has had in a given conference series](#q4)
5. [Gender balance in organization committees of a given conference series](#q5)
6. [Imortant dates related to a given conference](#q6)
7. [List of program committee members of a specific track with a specific role, e.g. SPC of research track](#q7)
8. [List the sponsors of a conference with their sponsorship level (if available)](#q8)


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

<a id="q4">Number of roles a researcher has had in a given conference series</a> [Try it in Wikidata](https://query.wikidata.org/#SELECT%20%28COUNT%28%3Frole%29%20AS%20%3Fnumber_of_roles%29%20%3Fperson%20%3FpersonLabel%20%28GROUP_CONCAT%28DISTINCT%20%3Frole%3B%20separator%3D%22%2C%20%22%29%20AS%20%3Froles%29%20WHERE%20%7B%0A%20%20%20%20%23%20set%20the%20conference%20series%0A%20%20%20%20BIND%20%28wd%3AQ6053150%20as%20%3Fconf%20%29%0A%20%20%20%20%7B%0A%20%20%20%20%20%20%23%20speaker%0A%20%20%20%20%20%20%3Fconf%20%5Ewdt%3AP179%20%2F%20wdt%3AP823%20%3Fperson%20.%0A%20%20%20%20%20%20BIND%28%22speaker%22%20AS%20%3Frole%29%0A%20%20%20%20%7D%0A%20%20%20%20UNION%0A%20%20%20%20%7B%0A%20%20%20%20%20%20%23%20organizer%0A%20%20%20%20%20%20%3Fconf%20%5Ewdt%3AP179%20%2F%20wdt%3AP664%20%3Fperson%20.%0A%20%20%20%20%20%20BIND%28%22organizer%22%20AS%20%3Frole%29%0A%20%20%20%20%7D%0A%20%20%20%20UNION%0A%20%20%20%20%7B%0A%20%20%20%20%20%20%23%20participant%0A%20%20%20%20%20%20%3Fperson%20%28wdt%3AP1344%20%7C%20%5Ewdt%3AP710%29%20%2F%20wdt%3AP179%20%3Fconf%20.%0A%20%20%20%20%20%20BIND%28%22participant%22%20AS%20%3Frole%29%0A%20%20%20%20%7D%0A%20%20%20%20UNION%0A%20%20%20%20%7B%0A%20%20%20%20%20%20%23%20editor%0A%20%20%20%20%20%20%3Fperson%20%28%5Ewdt%3AP98%20%2F%20wdt%3AP4745%29%20%2F%20wdt%3AP179%20%3Fconf%20.%0A%20%20%20%20%20%20BIND%28%22editor%20of%20proceedings%22%20AS%20%3Frole%29%0A%20%20%20%20%7D%0A%20%20%20%20UNION%0A%20%20%20%20%7B%0A%20%20%20%20%20%20%23%20author%0A%20%20%20%20%20%20%3Fperson%20%28%5Ewdt%3AP50%20%2F%20wdt%3AP1433%20%2F%20wdt%3AP4745%29%20%2F%20wdt%3AP179%20%3Fconf%20.%0A%20%20%20%20%20%20BIND%28%22author%22%20AS%20%3Frole%29%0A%20%20%20%20%7D%0A%20%20%20%20UNION%0A%20%20%20%20%7B%0A%20%20%20%20%20%20%23%20program%20committee%20member%0A%20%20%20%20%20%20%3Fconf%20%5Ewdt%3AP179%20%2F%20wdt%3AP5804%20%3Fperson%20.%0A%20%20%20%20%20%20BIND%28%22program%20committee%20member%22%20AS%20%3Frole%29%0A%20%20%20%20%7D%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22%5BAUTO_LANGUAGE%5D%2Cen%2Cda%2Cde%2Ces%2Cfr%2Cjp%2Cno%2Cru%2Csv%2Czh%22.%20%7D%0A%7D%0AGROUP%20BY%20%3Fperson%20%3FpersonLabel%0AORDER%20BY%20DESC%28%3Fnumber_of_roles%29%0ALIMIT%201000%0A)
```sparql
SELECT (COUNT(?role) AS ?number_of_roles) ?person ?personLabel (GROUP_CONCAT(DISTINCT ?role; separator=", ") AS ?roles) WHERE {
    # set the conference series
    BIND (wd:Q6053150 as ?conf )
    {
      # speaker
      ?conf ^wdt:P179 / wdt:P823 ?person .
      BIND("speaker" AS ?role)
    }
    UNION
    {
      # organizer
      ?conf ^wdt:P179 / wdt:P664 ?person .
      BIND("organizer" AS ?role)
    }
    UNION
    {
      # participant
      ?person (wdt:P1344 | ^wdt:P710) / wdt:P179 ?conf .
      BIND("participant" AS ?role)
    }
    UNION
    {
      # editor
      ?person (^wdt:P98 / wdt:P4745) / wdt:P179 ?conf .
      BIND("editor of proceedings" AS ?role)
    }
    UNION
    {
      # author
      ?person (^wdt:P50 / wdt:P1433 / wdt:P4745) / wdt:P179 ?conf .
      BIND("author" AS ?role)
    }
    UNION
    {
      # program committee member
      ?conf ^wdt:P179 / wdt:P5804 ?person .
      BIND("program committee member" AS ?role)
    }
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en,da,de,es,fr,jp,no,ru,sv,zh". }
}
GROUP BY ?person ?personLabel
ORDER BY DESC(?number_of_roles)
LIMIT 1000
```

<a id="q5">Gender balance in organization committees of a given conference series</a> [Try it in Wikidata](https://w.wiki/9nnJ)
```sparql
SELECT ?short_name 
       ?genderLabel 
       (COUNT(?genderLabel) AS ?genderCount) 
       (group_concat((?name); SEPARATOR=", ") as ?organizers) WHERE {
  ?conf wdt:P179 wd:Q6053150;
        wdt:P664 ?organizer;
        wdt:P1813 ?short_name .
  ?organizer wdt:P21 ?gender;
             rdfs:label ?name .
  FILTER(lang(?name) = "en")
             
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
GROUP BY ?short_name ?genderLabel
ORDER BY ?short_name
```

<a id="q6">Imortant dates related to a given conference</a> [Try it in Wikidata](https://w.wiki/9$J7)
```sparql 
SELECT ?eventLabel ?trackLabel ?date WHERE {
  wd:Q119153957 p:P793 ?st .
  ?st ps:P793 ?event;
      pq:P585 ?date .
  OPTIONAL { ?st pq:P518 ?track }
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
ORDER BY ?date
```

<a id="q7">List of program committee members of a specific track with a specific role, e.g. SPC of research track</a> [Try it in Wikidata](https://w.wiki/9$KL)
```sparql 
SELECT ?memberLabel WHERE {
  wd:Q119153957 p:P5804 ?st .
  ?st ps:P5804 ?member;
      pq:P518 wd:Q125208100; # research track
      pq:P3831 wd:Q125364314 . # senior member
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```

<a id="q8">List the sponsors of a conference with their sponsorship level (if available)</a> [Try it in Wikidata](https://w.wiki/9$Ki)
```sparql 
SELECT ?sponsorLabel ?sponsorLevelLabel WHERE {
  wd:Q119153957 p:P859 ?st .
  ?st ps:P859 ?sponsor .
  OPTIONAL { ?st pq:P3831 ?sponsorLevel }
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```

