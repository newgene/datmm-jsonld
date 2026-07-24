# DATMM 6.0.0 JSON-LD conversions

Source: <https://www.nlm.nih.gov/DATMM/datmm6-0-0.rdf>

## Files

- `datmm6-0-0.jsonld` is a semantics-preserving RDF/XML to JSON-LD conversion. It retains the original OWL classes, OWL properties, RDFS domains/ranges, language tags, and source URIs. It is valid JSON-LD but is not directly compatible with DDE's Schema.org-style profile.
- `datmm6-0-0-dde.jsonld` is normalized for the current `biothings_schema` parser and DDE application.

## DDE normalization

The DDE version:

- converts `owl:Class` to `rdfs:Class`;
- converts OWL datatype/object properties to `rdf:Property`;
- converts `rdfs:domain` and `rdfs:range` to `schema:domainIncludes` and `schema:rangeIncludes`;
- converts `skos:definition` to `rdfs:comment`;
- assigns missing datatype ranges as `schema:Text`, except URLs and issued dates;
- gives every class and property a unique DATMM-local identifier so DDE's label validation succeeds;
- retains source mappings through `owl:equivalentClass` and `owl:equivalentProperty`;
- maps the dangling `http://id.nlm.nih.gov/datmm/Collection` domain reference to the local `datmm:Collection` class.

Four source property names require unique DDE names because DDE rejects duplicate labels:

| Source property | DDE property |
| --- | --- |
| `dct:identifier` | `datmm:dctIdentifier` |
| `schema:identifier` | `datmm:schemaIdentifier` |
| `schema:name` | `datmm:schemaName` |
| `foaf:name` | `datmm:foafName` |

The DDE file passes strict `biothings_schema.Schema` validation and was processed successfully by `discovery.utils.adapters.SchemaAdapter` with 8 classes and 31 properties.
