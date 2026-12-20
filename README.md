# MAD-Onto · An ontology for mobile app development

**[Frontiers in Artificial Intelligence · 2025](https://doi.org/10.3389/frai.2025.1508225)** · [OWL file](MAD-Ontology.owl) · [Term index](terms.csv) · [SPARQL examples](#sparql-examples) · [Cite this work](#citation)

How do mobile platforms, development approaches and frameworks fit together? MAD-Onto provides a vocabulary for these concepts and their relationships. The companion [MAD-KG project](https://github.com/b-abusalih/MAD-KG) uses this vocabulary to organise technical knowledge from developer discussions.

![DevelopmentApproach has three direct subclasses, CrossPlatform, MobileWeb and Native, with six, two and two direct subclasses respectively.](overview.svg)

## Open the ontology

Download [MAD-Ontology.owl](MAD-Ontology.owl) and open the local file in Protégé. In the asserted class hierarchy, locate `DevelopmentApproach` and expand `CrossPlatform`. In the individuals view, inspect the direct types of `dev:Angular`.

To browse without an ontology editor, use the [term index](terms.csv). It lists 273 declarations with their full IRIs, types or parents, and stated domains and ranges. Filter by both **Term** and **Kind** because one IRI can occur in multiple roles.

| Namespace | Classes | Object properties | Annotation properties | Named individuals |
| --- | ---: | ---: | ---: | ---: |
| `dev:` | 36 | 4 | 4 | 102 |
| `mad:` | 46 | 11 | 0 | 14 |
| `ex:` | 3 | 7 | 0 | 46 |
| **Total** | **85** | **22** | **4** | **162** |

The counts cover explicit, top-level named declarations in the RDF/XML file, before inference. The index lists direct references. Consult the OWL file for full axioms, annotations and constraints.

## Resolve identifiers

| Prefix | Namespace |
| --- | --- |
| `dev:` | `http://www.semanticweb.org/user/ontologies/2021/2/untitled-ontology-8#` |
| `mad:` | `http://www.semanticweb.org/user/ontologies//MAD-Ontology#` |
| `ex:` | `http://example.com/ontology/` |

The double slash before `MAD-Ontology` is part of the stored IRI. Keep it when importing the file.

**Why the prefix matters.** `dev:Hybrid` is a subclass of `dev:CrossPlatform`. A separate class, `mad:Hybrid`, is a subclass of `dev:FrontendFramework`. Matching by local name alone would merge these two concepts.

## SPARQL examples

Load the OWL file as RDF/XML into the default graph. Run these examples with inference disabled to compare direct assertions.

### Which development approaches fall directly under CrossPlatform?

```sparql
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX dev: <http://www.semanticweb.org/user/ontologies/2021/2/untitled-ontology-8#>

SELECT DISTINCT ?approach
WHERE {
  ?approach rdfs:subClassOf dev:CrossPlatform .
}
ORDER BY STR(?approach)
```

The expected results are `dev:Cross-compiled`, `dev:Hybrid`, `dev:Interpreted`, `dev:Model-Driven`, `dev:ProgressiveWebApps` and `mad:JavaScriptBridging`.

### How does the vocabulary classify Angular?

```sparql
PREFIX dev: <http://www.semanticweb.org/user/ontologies/2021/2/untitled-ontology-8#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>

SELECT DISTINCT ?class
WHERE {
  dev:Angular a ?class .
  ?class a owl:Class .
}
ORDER BY STR(?class)
```

The individual has two declared class memberships, `dev:FrontendFramework` and `dev:ProgressiveWebApps`. This example connects a concrete framework to both a technology category and a development approach.

## Reuse the vocabulary

Use the complete IRI as the identifier in a mapping or knowledge graph. Preserve the spelling of source properties such as `dev:useProgramingLanguage`. A separate display label lets you normalise spelling without breaking references to the ontology.

## Citation

Bilal Abu-Salih, Marwan Al-Tawil, Ansar Khoury, Dana A. Al-Qudah, Isra’a Abu Zaid, Marwa Alabdale, Dima Azar (2025). [MAD-Onto: an ontology design for mobile app development](https://doi.org/10.3389/frai.2025.1508225). *Frontiers in Artificial Intelligence*, **8**, 1508225.

[BibTeX](paper.bib) · [Citation metadata](CITATION.cff) · [Companion text collections](https://github.com/b-abusalih/MAD-KG)

Record the commit used in your analysis. The figures and counts here refer to [`e0b70f7b`](https://github.com/b-abusalih/MAD-Ontology/tree/e0b70f7b14925d1e13f1b8feda6a207a86d6ddf2). [SHA256SUMS](SHA256SUMS) lists the checksums of the original research files.
