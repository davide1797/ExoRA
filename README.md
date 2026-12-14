# ExoRA: A Human-Centred Exposome Ontology for Rheumatoid Arthritis

| Prefix | IRI |
|----------|----------|
| exora: | https://w3id.org/Exora  |

## Scope 
<p style="text-align: justify;">
ExoRA is the first ontological resource aiming to represent all the necessary human factors that can lead to the transition towards Rheumatoid Arthritis (RA). This resource is integrated in the INTEGRAAL (Interoception, Exposome, Gut Microbiota,
Rheumatoid Arthritis, Artificial Intelligence \& ontological Linking) project, an ExposUM Doctoral Nexus, University of Montpellier. It relies on PROMESS, a French national cohort of individuals at risk of RA, defined by the presence of ACPA, who are followed for two years with biological,
clinical, exposure and psychosocial data. Its goal is to predict the transition towards RA with hybrid models that combine machine learning and
ontologies, so that predictions remain explainable and traceable.
</p>

<p align="center">
  <img src="ontology/schemas/schema.png" width="1000">
</p>

## Evaluation

A static [evaluation](https://github.com/davide1797/ExoRA/tree/main/evaluations) has been assessed by evaluating the following aspects:
- [answers](https://github.com/davide1797/ExoRA/blob/main/evaluations/CQs.csv) to the competency questions,
- the correct information distribution measured by [OntoMetrics](https://github.com/davide1797/ExoRA/blob/main/evaluations/ontometrics.csv),
- the avoidance of conceptual pitfalls measured by [OOPS](https://github.com/davide1797/ExoRA/blob/main/evaluations/OOPS!.pdf),
- the respect for the FAIR principles measured by [FOOPS](https://github.com/davide1797/ExoRA/blob/main/evaluations/FOOPS.xlsx),
- [shapes](https://github.com/davide1797/ExoRA/blob/main/shapes/exora_shapes.ttl) for information completeness.


## Content

The repository comprises the following resources:
- functional requirements expressed by experts and translated into the form of [competency questions](https://github.com/davide1797/ExoRA/blob/main/evaluations/CQs.csv),
- [schemas](https://github.com/davide1797/ExoRA/blob/main/schemas/) of the ontology expressed with [Diagrams.net](https://www.drawio.com/),
- [source](https://github.com/davide1797/ExoRA/blob/main/ontology/) of the ontology (available in RDF and TTL),
- [evaluation](https://github.com/davide1797/ExoRA/blob/main/evaluations/) results,
- [documentation](https://github.com/davide1797/ExoRA/blob/main/index.html) of the resource.

## Publications
- Nushrat Jahan, Davide Di Pierro, Lylia Abrouk, Sandra Bringay, Zubeyir Salis, Claire Daien: _ExoRA: A Human-Centred Exposome Ontology
for Rheumatoid Arthritis._ European Semantic Web Conference 2027 (submitted).

## Authored by:
Nushrat Jahan nushrat.jahan@lirmm.fr  <br/>
Davide Di Pierro davide.di-pierro@lirmm.fr <br/>
Lylia Abrouk lylia.abrouk@lirmm.fr <br/>
Sandra Bringay sandra.bringay@lirmm.fr 
