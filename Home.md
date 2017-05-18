## Data and their semantics for humans and machines:
In general most human activities, both professionally and leisurely, produce an ever faster growing amount of very heterogeneous digital data. Also the number and kind of users communicating these data grows steadily, implying a more complex multidisciplinary information landscape. This leads to an increased need for the interoperability of computer systems to enable data exchange, and therefore for a different paradigm in the way digital data are processed. There is an (r)evolution going on wherein a transition from human to machine interpretation of data takes place, leading to more capable systems using the knowledge and experience of many people.
### Heterogeneity of digital data:
Humans have developed more than 7800 natural **languages**, each of them with more or less own interpretation models for observation of reality.  
A lot of data are **little or not structured** (free text). In order to be machine-interpretable these data need conversion (parsing).  
**Terminologies** differ between disciplines but also intra-disciplinary terms not always mean the same.  
Not exhaustively, last but not least **databases**, even containing very similar information, can differ substantially in schemes, and not really representing domain knowledge.
### What do we - and machines - need?
Information needs to be expressed in a format that makes their **semantics machine-readable**, in other words explicit and unified, independent of natural languages. **Explicit** means having least hidden assumptions or ambiguity. **Unified** means bearing one or more standards of terminology, reaching a certain level of consensus of the semantics of domain knowledge, expressed in formal vocabularies or ontologies. These information features will enhance data quality assurance, data management, (semi-)automatic data integration, data comparison, analysis, mining, and, together with probability theory, enable decision support.
[Towards Machine-interpretable Semantics](https://www.dropbox.com/s/3ts8woxxvkwm2i0/Towards%20Machine-interpretable%20Semantics.png?dl=0)
## Semantic Web technology:
The [World Wide Web Consortium (W3C)](https://www.w3.org/) is an international organization occupied with standardization of the technology driving the Web, e.g. HTML and XML. In 2001 W3C started the Semantic Web initiative aka Web 3.0. The basic idea, already envisioned by Tim Berners-Lee in 1990, is to enhance the interoperability of computer systems through the introduction of machine interpretable or formal semantics of natural language. Basic elements of the Semantic Web technology are 3 languages with increasing expressiveness: Resource Description Framework (RDF), RDF Schema (RDFS) and Web Ontology Language (OWL). They are based on logic and math (First Order Logic, model theory and set theory). The languages have their own vocabularies or ontologies wherein their semantic elements are declared. Data of any kind, of every knowledge domain, can be expressed in these languages, requiring extension of the very basic semantics by declaring domain-specific ontologies.
## Knora Ontologies for the Humanities:
The Knora-SALSAH platform of the Digital Humanities Lab (DHL) of the Basel University provides a set of ontologies, based on the W3C standard ontologies, to enable machine interpretability of expressions about scientific publications in Humanities.
The representation of these ontologies in tabularly form is intended as an addition to their documentation on the DHL Knora GitHub, and their representation in Turtle-syntax. Links to these resources are mentioned on the respective ontology pages.
The tables provide a quick overview of the content of the ontologies concerning types of semantic elements (classes, instances and properties) and different structural Levels (subclasses and sub-properties). They can be used as a reference in creating Project-specific ontologies. Together with the ontologies and their documentation they can be used at instructing about the usage of the formal semantics.
- [Knora Base Ontology](https://github.com/nie-ine/Knora/wiki/Knora-Base-Ontology)
- [Knora Admin Ontology](https://github.com/nie-ine/Knora/wiki/Knora-Admin-Ontology)
- [Knora Standoff Ontology](https://github.com/nie-ine/Knora/wiki/Knora-Standoff-Ontology)
- [Knora Bibliography Ontology](https://github.com/nie-ine/Knora/wiki/Knora-Bibliography-Ontology)

## NIE-INE Ontologies for the Humanities:
[NIE-INE Ontologies](https://github.com/nie-ine/Ontologies)

## Other Ontologies used in Humanities and Publishing:
- General Ontologies:
	- [Friend of a Friend (FOAF)](http://xmlns.com/foaf/0.1/)
	- [Countries](http://eulersharp.sourceforge.net/2003/03swap/countries#)
	- [Place (coordinated)](http://www.w3.org/2003/01/geo/wgs84_pos#)
	- [Languages](http://eulersharp.sourceforge.net/2003/03swap/languages#)
- Domain Ontologies:
	- Dublin Core (DC)
		- [DC Elements](http://dublincore.org/documents/2012/06/14/dces/)
		- [DC Terms](http://purl.org/dc/terms/)
	- [CIDOC Conceptual Reference Model (CRF)](http://www.cidoc-crm.org/)
	- [Functional Requirements for Bibliographic Records (FRBR)](http://iflastandards.info/ns/fr/frbr/frbroo/)
	- [Semantic Publishing and Referencing (SPAR)](http://www.sparontologies.net/)
		- [FRBR-aligned Bibliographic Ontology (FaBiO)](http://www.sparontologies.net/ontologies/fabio)
		- [Citation Typing Ontology (CiTO)](http://purl.org/spar/cito)
		- [Bibliographic Reference Ontology (BiRO)](http://www.sparontologies.net/ontologies/biro)
		- [Document Components Ontology (DoCO)](http://www.sparontologies.net/ontologies/doco)
		- [Essential FRBR in OWL2 DL Ontology (FRBR DL)](http://www.sparontologies.net/ontologies/frbr)
		- [Document Elements Ontology (DEO)](http://www.sparontologies.net/ontologies/deo)

## N3 Rules:
Examples of rules to be used with a machine reasoner that can consume [OWL Full](https://www.w3.org/TR/2004/REC-owl-features-20040210) in full [Notation3](http://www.w3.org/TeamSubmission/n3/) (N3) syntax.    
## Machine Reasoning:
### E.g. the EYE reasoner:
http://eulersharp.sourceforge.net/  
https://sourceforge.net/projects/eulersharp/files/eulersharp/  
https://github.com/josd/eye
### Basic command example for EYE:
    eye			  # call the machine reasoner  
    			  # one or more options can be used, e.g.  
    --nope		          # option for output without a proof
    --traditional	          # option for N3 syntax, e.g. @prefix instead of PREFIX  
    			  # data references can be added:  
    .../rdf-data.ttl	  # ref. to one or more RDF data sets expressed in Turtle syntax (.ttl, subset of N3); .ttl can be replaced by .n3  
    .../owl-ontology.ttl      # ref. to one or more OWL ontologies expressed in OWL Full or lesser sublanguage, using all possible elements of RDF/S-OWL ontologies  
    .../rule.n3		  # ref. to one or more N3-rules; EYE is a 'stateless' reasoner, meaning that all inferencing formalisms have to be fed to it  
    		          # output as a pass OR an N3-query:  
    --pass		          # output deductive closure: all the stated and inferred triples except the rules 
    --pass-all		  # output deductive closure plus rules  
    --query		          # output filtered with filter rules  
    >			  # output can be written to a file
    .../result.n3		  # result file