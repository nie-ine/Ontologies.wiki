	@prefix owl: <http://www.w3.org/2002/07/owl#>.
	@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>.
	@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.
	@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.
	@prefix log: <http://www.w3.org/2000/10/swap/log#>.
	@prefix math: <http://www.w3.org/2000/10/swap/math#>.
	@prefix e: <http://eulersharp.sourceforge.net/2003/03swap/log-rules#>.
	@prefix dce: <http://purl.org/dc/elements/1.1/>.

	<http://>
		dce:title """OWL cardinality rules"""@en;
		dce:creator """Hans Cools"""@en;
		dce:publisher """NIE-INE"""@en;
		dce:description """Notation3 rules to check on the OWL cardinality model theory."""@en;
		rdfs:seeAlso <http://www.w3.org/TR/owl-semantics/rdfs.html#owl_cardinality_rdf>.
##
	## CHECK owl:cardinality 1:
		# IF A SUBJECT-PREDICATE DOES NOT HAVE EXACTLY 1 OBJECT THE TRIPLES ARE STATED TO BE FALSE
		# IF A SUBJECT-PREDICATE DOES HAVE EXACTLY 1 OBJECT THE TRIPLE HOLDS

	{
		?s a [owl:onProperty ?p; owl:cardinality "1"^^xsd:nonNegativeInteger].	# detect an instance of a class with a property restricted to have exactly 1 occurence OR an instance can have only one value for this property; 'a' is syntactic sugar for rdf:type
		?s ?p ?o1, ?o2.								# detect if there are more than one object for the same subject-predicate
		?o1 log:notEqualTo ?o2}							# if so the objects have to be the same (owl:sameAs), if not the conclusion is that the cardinality restriction is not fulfilled, i.e. false
		
	=> false.									# '=>' is syntactic sugar for log:implies representing a logical implicator as the relation between the antecedent (subject) and conclusion (object) of a rule


	{
		?s a [owl:onProperty ?p; owl:cardinality "1"^^xsd:nonNegativeInteger].
		?SCOPE e:findall (?o {?s ?p ?o} ?list).					# find all triples with a certain subject-predicate with the restriction and return a list with the respective objects
		?list math:memberCount ?memberCount.					# count the number of objects in the list
		?memberCount math:equalTo 0.}						# if there is no object, the conclusion is that the cardinality restriction is not fulfilled, i.e. false

	=> false.
##
	## CHECK owl:maxCardinality 1:
	{
		?s a [owl:onProperty ?p; owl:maxCardinality "1"^^xsd:nonNegativeInteger].
		?s ?p ?o1, ?o2.
		?o1 log:notEqualTo ?o2.}
		
	=> false.
##
	## CHECK owl:minCardinality 1:
	{
		?s a [owl:onProperty ?p; owl:minCardinality "1"^^xsd:nonNegativeInteger].
		?SCOPE e:findall (?o {?s ?p ?o} ?list).
		?list math:memberCount ?memberCount.
		?memberCount math:equalTo 0.}

	=> false.
### Command for the EYE machine reasoner for a cardinality consistency check on a demo data set:
    eye --nope --traditional  
    .../images-demo-data.ttl  # RDF data set about images expressed in Knora Base Ontology and Images Ontology semantics  
    .../knora-base.ttl        # Knora Base Ontology [1] for its class restrictions on properties  
    .../images.ttl	          # Images Ontology [2] for its class restrictions on properties  
    .../rdfs-subClassOf       # N3 rules expressing the RDFS sub-class model theory [3], for restriction check on different levels  
    .../rdfs-subPropertyOf    # N3 rules expressing the RDFS sub-property model theory [4], for restriction check on different levels
    .../cardinality.n3        # N3 rules expressing the OWL cardinality model theory   
    --query
    cardinality-query.n3	  # The cardinality N3 rules have a boolean as conclusion, thus no need for a query or pass, but added here as example
    > .../cardinality-result.n3
[1] [Knora Base Ontology](https://github.com/dhlab-basel/Knora/blob/develop/knora-ontologies/knora-base.ttl), [2] [Images Ontology](https://github.com/dhlab-basel/Knora/blob/develop/webapi/_test_data/ontologies/images-onto.ttl), [3] [rdfs-subClassOf](http://eulersharp.sourceforge.net/2003/03swap/rdfs-subClassOf), [4] [rdfs-subPropertyOf](http://eulersharp.sourceforge.net/2003/03swap/rdfs-subPropertyOf)