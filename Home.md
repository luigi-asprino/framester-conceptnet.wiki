This wiki describes a set of queries that can be used to query a dataset generated ConceptNet Refactor.
A SPARQL endpoint containing the dataset generated using ConceptNet Refactor for ConceptNet 5.7.0 is available at the following [link](https://w3id.org/framester/sparql).
ConceptNet 5.7.0 data is contained in the named graph with URI <https://w3id.org/framester/conceptnet/5.7.0/schema>.


### Query 1
Intent: To retrieve all possible relations among ConceptNet's concepts

```
SELECT DISTINCT *
WHERE{
  GRAPH <https://w3id.org/framester/conceptnet/5.7.0/schema> {?relation a <https://w3id.org/framester/conceptnet/schema/Relation>}
}
```

### Query 2
Intent: To retrieve 10 facts of a given relation (e.g. <https://w3id.org/framester/conceptnet/5.7.0/r/CapableOf>) with their confidence.

```
SELECT DISTINCT * {
   GRAPH ?g {?c1 <https://w3id.org/framester/conceptnet/5.7.0/r/CapableOf> ?c2}
   ?g <https://w3id.org/framester/metadata/schema/conceptNetWeight> ?confidence .
} LIMIT 10
```
