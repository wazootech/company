---
type: sh:NodeShape
rdfs:label: PersonShape
rdfs:comment: Validation rules for person records (schema:Person).
sh:targetClass: schema:Person
sh:property:
  - sh:path: schema:name
    sh:minCount: 1
    sh:maxCount: 1
    sh:datatype: xsd:string
    sh:message: Person must have exactly one name string.
  - sh:path: schema:sameAs
    sh:nodeKind: sh:IRI
    sh:message: Person's sameAs link must be an IRI, not a plain string.
  - sh:path: schema:url
    sh:nodeKind: sh:IRI
    sh:message: Person's url must be an IRI, not a plain string.
---

# PersonShape

This document defines SHACL validation rules enforced on any `schema:Person` document in this wiki. It requires every person record to carry exactly one `schema:name` string and constrains `schema:sameAs` and `schema:url` to IRIs, so org records referencing a person by IRI resolve against a uniformly shaped node.
