# DATMM 6.0.0 JSON-LD conversions

Source: <https://www.nlm.nih.gov/DATMM/datmm6-0-0.rdf>

## Files

- `datmm6-0-0.jsonld` is a semantics-preserving RDF/XML to JSON-LD conversion. It retains the original OWL classes, OWL properties, RDFS domains/ranges, language tags, and source URIs. It is valid JSON-LD but is not directly compatible with DDE's Schema.org-style profile.
- `datmm6-0-0-dde.jsonld` is normalized for the current `biothings_schema` parser and DDE application.

## DDE normalization

Every class and property keeps its **original namespace** (`dct:title`, `foaf:homepage`, `bf:contribution`, `schema:funding`, …); only the terms DATMM itself mints stay under `datmm:` (`datmm:Dataset`, `datmm:Repository`, `datmm:Documentation`). The DDE version:

- converts `owl:Class` to `rdfs:Class`;
- converts OWL datatype/object properties to `rdf:Property`;
- converts `rdfs:domain` and `rdfs:range` to `schema:domainIncludes` and `schema:rangeIncludes`;
- converts `skos:definition` to `rdfs:comment` and drops language tags;
- assigns missing datatype ranges as `schema:Text`, except `foaf:homepage`/`schema:url` (`schema:URL`) and `dct:issued` (`schema:Date`);
- maps the dangling `datmm:Collection` domain reference on `adms:status` to `dcmitype:Collection`, the Collection class the rest of the model uses;
- normalizes the source's `https://www.w3.org/TR/vocab-org/#org:memberOf` id to the `org:memberOf` curie it declares as its own `dct:identifier`;
- drops the `owl:Ontology` header node, which is neither a class nor a property;
- drops each term's `dct:identifier` self-label, now redundant because the `@id` *is* that value;
- drops the 9 `dct:modified` change notes and all `xml:lang="en"` tags.

`owl:equivalentClass`/`owl:equivalentProperty` are no longer needed to point back at the source URIs, since each term's `@id` now *is* the source term. They are only used for the two cases below.

### Duplicate labels

DDE requires `rdfs:label` to be unique across the graph *and* to match the local name of the `@id`, so a term cannot simply be relabeled to break a tie. Two source labels collide, and each pair is merged into a single property whose `schema:domainIncludes` is the union of both domains. **Collisions resolve to the schema.org term**, since schema.org is DDE's base vocabulary:

| Source properties | DDE property | domainIncludes |
| --- | --- | --- |
| `schema:identifier` + `dct:identifier` | `schema:identifier` | `schema:Grant` plus the six classes from `dct:identifier` |
| `schema:name` + `foaf:name` | `schema:name` | `schema:Grant` plus `foaf:Agent` |

The dropped term of each pair is recorded as `owl:equivalentProperty`, and the surviving term keeps its own `rdfs:comment` — so the definition text of the dropped term (`dct:identifier`'s "An unambiguous reference to the resource within a given context.", `foaf:name`'s "The foaf:name of something is a simple textual string.") is not carried over.

### Hash-based namespaces

`biothings_schema` derives a term's name from the last `/` segment of an expanded URI, so a hash namespace yields the wrong name (`http://www.w3.org/2004/02/skos/core#Concept` → `core#Concept`), failing both the label-match and the class/property label checks. The `skos`, `adms`, and `org` prefixes are therefore **deliberately left out of `@context`**, which keeps those `@id`s as unexpanded curies that the parser reads correctly. The full URI of each affected term is recorded as `owl:equivalentClass`/`owl:equivalentProperty`:

- `skos:Concept`, `skos:inScheme`, `adms:status`, `org:memberOf`

`rdfs:label` (the `label` property of `skos:Concept`) is left as a curie for the same reason; the parser never expands `rdfs`.

## Validation

The DDE file passes strict `biothings_schema.Schema` validation (no errors, no warnings) and was processed successfully by `discovery.utils.adapters.SchemaAdapter`, yielding 8 classes with 53 class-property assignments. `schema:Intangible` is the only referenced-but-not-defined class.

## Verification against the source RDF

Both conversions were diffed term by term against a fresh copy of `datmm6-0-0.rdf`:

| | Source RDF | `datmm6-0-0.jsonld` | `datmm6-0-0-dde.jsonld` |
| --- | --- | --- | --- |
| Classes | 8 `owl:Class` | 8 | 8 `rdfs:Class` |
| Properties | 20 `owl:DatatypeProperty` + 11 `owl:ObjectProperty` | 31 | 29 `rdf:Property` |
| `owl:Ontology` header | 1 | 1 | dropped |
| `rdfs:domain` refs | 53 | 53 | 53 `schema:domainIncludes` |
| `rdfs:range` refs | 15 | 15 | 15, plus 18 added datatype ranges |
| `dct:modified` notes | 9 | 9 | dropped |

Every surviving term's label and definition is carried over verbatim, every one of the 37 DDE nodes traces back to a source term, and no domain assertion is lost — including the two merged properties, whose domains are unioned rather than dropped. Apart from the structural conversions above, the DDE file asserts only three things the source does not: the two merges, the `adms:status` domain repair, and the `org:memberOf` id normalization.
