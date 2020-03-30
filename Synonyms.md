# Synonyms in DBnary

* Description in OPAL deliverable 7.1: https://drive.google.com/file/d/1Vqc5BRJKUVYtYlOomZ6kg2CgOaLcc5wt/
* DBnary endpoint: http://kaiko.getalp.org/about-dbnary/online-access/

## Investigation: Search for english synonyms

* Language is not found in this way
* Endpoint: http://kaiko.getalp.org/sparql
* Further research: https://www.w3.org/2016/05/ontolex/

**Predicates for nouns:**

```sparql
SELECT DISTINCT ?p WHERE {
 ?n a <http://www.lexinfo.net/ontology/2.0/lexinfo#Noun> .
 ?n ?p ?o .
}
LIMIT 100
```

**Search for english 1**

```sparql
SELECT DISTINCT ?o WHERE {
 ?n a <http://www.lexinfo.net/ontology/2.0/lexinfo#Noun> .
 ?n <http://purl.org/dc/terms/language> ?o .
}
LIMIT 100
```

**Search for english 2**

```sparql
SELECT DISTINCT ?o WHERE {
 ?n a <http://www.lexinfo.net/ontology/2.0/lexinfo#Noun> .
 ?n <http://www.w3.org/ns/lemon/lime#language> ?o .
}
LIMIT 100
```

