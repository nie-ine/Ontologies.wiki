The [Knora-Sipi platform of the Data and Service Center for the Humanities, Switzerland (DaSCH)](https://github.com/dasch-swiss/) provides a set of ontologies, which are specific to the [Knora server application](https://www.knora.org/), developed by the [DHLab at the Basel University (DHL)](https://dhlab.philhist.unibas.ch/en/home/). Knora provides storage, versioning, and permissioning of data in Humanities. Also temporal calculation with Julian Day Number, text annotation with standoff tags, and image annotation are supported. As an example the Knora base ontology in shown hereunder in tabularly form, intended as an addition to its [Knora documentation](https://docs.knora.org/paradox/02-knora-ontologies/index.html), and representation in Turtle-syntax. The table provides a quick overview of the content of the ontology concerning types of semantic elements (classes, instances and properties) and different structural levels (subclasses and subproperties). Together with the ontology and its documentation, the table can be used at instructing about the usage of the formal semantics. The Knora base ontology (and other Knora-specific ontologies) can be used as a reference in creating project-specific ontologies for data that have to be stored in the GraphDB triple store in Knora.

### Tabularly representation of the Knora base ontology: to be updated
### Content:
#### [Introduction](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#introduction-1)
#### [References](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#references-1)
#### [RDF and OWL elements in the Knora Base Ontology](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#rdf-and-owl-elements-in-the-knora-base-ontology-1)
#### [Basic Knora-application-specific classes and properties](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#basic-knora-application-specific-classes-and-properties-1)
#### [Formal description of a Knora resource](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#formal-description-of-a-knora-resource-1)
#### [Formal description of a Knora value as an object](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#formal-description-of-a-knora-value-as-an-object-1)
#### [Basic resource subclasses](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#basic-resource-subclasses-1)
#### [Formal description of a Knora external resource](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#formal-description-of-a-knora-external-resource-1)
#### [Formal description of a Knora resource representation](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#formal-description-of-a-knora-resource-representation-1)
#### [Formal description of a Knora annotation](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#formal-description-of-a-knora-annotation-1)
#### [Formal description of a Knora region](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#formal-description-of-a-knora-region-1)
#### [Formal description of a Knora link object](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#formal-description-of-a-knora-link-object-1)
#### [Basic value base subclasses](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#basic-value-base-subclasses-1)
#### [Formal description of value base subclasses](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#formal-description-of-value-base-subclasses-1)
#### [Formal description of a Knora list node](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#formal-description-of-a-knora-list-node-1)
#### [Formal description of text markup with standoff tag](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#formal-description-of-text-markup-with-standoff-tag-1)
#### [Intermediate standoff tag subclass](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#intermediate-standoff-tag-subclass-1)
#### [Instantiable standoff tag subclasses](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#instantiable-standoff-tag-subclasses-1)
#### [Instantiable representation subclasses](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#instantiable-representation-subclasses-1)
#### [Instantiable file value subclasses](https://github.com/nie-ine/Ontologies/wiki/Note:-DHL-Knora-ontologies#instantiable-file-value-subclasses-1)
### Introduction:
This representation is intended as an addition to the Knora Base Ontology (KBO) [documentation](http://www.knora.org/documentation/manual/rst/knora-ontologies/knora-base.html) and [ontology representation in Turtle](https://github.com/dhlab-basel/Knora/blob/develop/knora-ontologies/knora-base.ttl).
It provides a quick overview of the content of the ontology on different levels.
It can be used as a reference in creating project specific ontologies.
Together with the ontology and its documentation it can be used at instructing about the usage of the KBO.  
**The description of an ontological element (class, instance or property) pops up on hovering.**
### References:
In declaring an ontology about a (piece of) domain knowledge it is best practice to reuse as much as possible existing ontologies. Following prefixes refer to the respective namespaces where these ontologies are declared:    
rdf: Resource Description Framework: http://www.w3.org/1999/02/22-rdf-syntax-ns#  
rdfs: Resource Description Framework Schema: http://www.w3.org/2000/01/rdf-schema#  
owl: Web Ontology Language: http://www.w3.org/2002/07/owl#  
xsd: XML Schema Definition: http://www.w3.org/2001/XMLSchema#  
foaf: Friend Of A Friend: http://xmlns.com/foaf/0.1/  
kb: Knora Base Ontology: http://www.knora.org/ontology/knora-base#  
### RDF and OWL elements in the Knora Base Ontology:
RDF/OWL element|Number
---------------|------
owl:Class|60
rdf:Property|2
owl:ObjectProperty|45
owl:DatatypeProperty|59
Total|166
### Basic Knora-application-specific classes and properties:
owl:Class|Subclass|Note
---------|--------|----
[kb:Resource](https:// "Represents something in the world, or an abstract thing")|
[kb:ValueBase](https:// "")|[kb:Value](https:// "The base class of classes representing Knora values")
[kb:ListNode](https:// "Represents a flat or hierarchical list")|
[kb:StandoffTag](https:// "Represents a standoff tag in a TextValue")||for text markup; not instantiable (subclasses are)
##
rdf:Property|rdfs:subPropertyOf|kb:subjectClassConstraint|kb:objectClassConstraint
------------|------------------|-------------------------|------------------------
[kb:objectCannotBeMarkedAsDeleted](https:// "The base property of properties whose objects can't be marked as deleted")||-|-
[kb:valueHas](https:// "")|kb:objectCannotBeMarkedAsDeleted|kb:ValueBase|-
##
owl:ObjectProperty|rdfs:subPropertyOf|kb:subjectClassConstraint|kb:objectClassConstraint
------------------|------------------|-------------------------|------------------------
[kb:subjectClassConstraint](https:// "Specifies the OWL class that the subject of a property must belong to")||-|-
[kb:objectClassConstraint](https:// "Specifies the OWL class that the object of a property must belong to")||-|-
[kb:resourceProperty](https:// "The base property of properties that point from Knora resources to Knora resources or values. These properties are required to have cardinalities in the resource classes in which they are used")||kb:Resource|-
[kb:hasValue](https:// "")|kb:resourceProperty|kb:Resource|kb:Value
[kb:hasLinkTo](https:// "Represents a direct connection between two resources")|kb:resourceProperty|kb:Resource|kb:Resource
[kb:hasLinkToValue](https:// "Points to a LinkValue reification describing a link between two resources")|kb:hasValue|kb:Resource|[kb:LinkValue](https:// "A reification node that describes direct links between resources")
[kb:seqnum](https:// "Indicates the position of a resource within a sequence")|kb:hasValue|-|kb:IntValue[](https:// "")
[kb:isPartOf](https:// "Indicates that this resource is part of another resource")|kb:hasLinkTo|kb:Resource|kb:Resource
[kb:isPartOfValue](https:// "")|kb:hasLinkToValue|kb:Resource|kb:LinkValue
##
owl:DatatypeProperty|rdfs:subPropertyOf|kb:subjectClassConstraint|kb:objectDatatypeConstraint
--------------------|------------------|-------------------------|---------------------------
[kb:objectDatatypeConstraint](https:// "Specifies the type required as the object of a datatype property")||-|-
[kb:name](https:// "")|foaf:name, kb:objectCannotBeMarkedAsDeleted|-|-
[kb:description](https:// "A description of a resource class or a property class")|kb:objectCannotBeMarkedAsDeleted|-|xsd:string
## Formal description of a Knora resource:
owl:Class|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint (kb:) kb:objectDatatypeConstraint (xsd:)|rdfs:subPropertyOf
---------|----------|-----------|-------------------------|-----------------------------------------------------------------|------------------
[kb:Resource](https:// "Represents something in the world, or an abstract thing")|rdfs:label|1|NA|NA [rdfs:range rdfs:Literal]|rdf:Property
 | |[ka:attachedToUser](https:// "")|1|-|ka:User|kb:objectCannotBeMarkedAsDeleted
 | |[ka:attachedToProject](https:// "")|1|-|ka:knoraProject|kb:objectCannotBeMarkedAsDeleted
 | |[kb:hasPermissions](https:// "")|1|-|xsd:string|kb:objectCannotBeMarkedAsDeleted
 | |[kb:creationDate](https:// "Indicates when a resource was created")|1|kb:Resource|xsd:dateTimeStamp|kb:objectCannotBeMarkedAsDeleted
 | |[kb:lastModificationDate](https:// "")|0-1|kb:Resource|xsd:dateTimeStamp|kb:objectCannotBeMarkedAsDeleted
 | |[kb:isDeleted*](https:// "Exists and is true if the resource has been deleted")|1|-|xsd:boolean|kb:objectCannotBeMarkedAsDeleted
 | |[kb:deleteDate*](https:// "Indicates when a resource or value was deleted")|0-1|-|xsd:dateTimeStamp|kb:objectCannotBeMarkedAsDeleted
 | |[kb:deleteComment*](https:// "A comment explaining why a resource or value was marked as deleted")|0-1|-|xsd:string|kb:objectCannotBeMarkedAsDeleted
 | |[kb:hasStandoffLinkTo](https:// "Represents a link in standoff markup from one resource to another")|0-n|kb:Resource|kb:Resource|kb:hasLinkTo
 | |[kb:hasStandoffLinkToValue](https:// "")|0-n|kb:Resource|kb:LinkValue|kb:hasLinkToValue
 | |[kb:hasRepresentation](https:// "References an instance of a Representation. A Representation contains the metadata of a digital object (= file) which represents some physical entity such as an image, a sound, an encoded text etc.")|-|kb:Resource|kb:Representation|kb:hasLinkTo
 | |[kb:hasRepresentationValue](https:// "")|-|kb:Resource|kb:LinkValue|kb:hasLinkToValue

*No subjectClassConstraint, because this can be used with kb:Resource or kb:Value.
### Formal description of a Knora value as an object:
owl:Class|rdfs:subClassOf|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint (kb:) kb:objectDatatypeConstraint (xsd:)|rdfs:subPropertyOf
---------|---------------|----------|-----------|-------------------------|-----------------------------------------------------------------|------------------
[kb:Value](https:// "The base class of classes representing Knora values")|kb:ValueBase|[kb:valueHasString°](https:// "A string representation of a value, required for full-text searches and search results")|1|kb:Value|xsd:string|kb:valueHas
 | | |[ka:attachedToUser](https:// "")|1|-|ka:User|kb:objectCannotBeMarkedAsDeleted
 | | |[kb:hasPermissions](https:// "")|1|-|xsd:string|kb:objectCannotBeMarkedAsDeleted
 | | |[kb:valueCreationDate](https:// "")|1|kb:Value|xsd:dateTimeStamp|kb:valueHas
 | | |[kb:valueHasOrder](https:// "")|0-1|kb:Value|xsd:integer|kb:valueHas
 | | |[kb:valueHasComment](https:// "A comment on a value")|0-1|kb:Value|xsd:string|kb:valueHas
 | | |[kb:isDeleted*](https:// "Exists and is true if the resource has been deleted")|1|-|xsd:boolean|kb:objectCannotBeMarkedAsDeleted
 | | |[kb:deleteDate*](https:// "Indicates when a resource or value was deleted")|0-1|-|xsd:dateTimeStamp|kb:objectCannotBeMarkedAsDeleted
 | | |[kb:deleteComment*](https:// "A comment explaining why a resource or value was marked as deleted")|0-1|-|xsd:string|kb:objectCannotBeMarkedAsDeleted
 | | |[kb:previousValue](https:// "Points to the previous version of a value")|0-1|kb:Value|kb:Value|-

°Property relating a value to a human-readable string representation of the value's contents, which is available to Knora's full-text search index  
*No subjectClassConstraint, because this can be used with kb:Resource and kb:Value.
### Basic resource subclasses:
owl:Class|rdfs:subClassOf|Note
---------|---------------|----
[kb:ExternalResource](https:// "Represents a proxy for an object stored by an external provider")|kb:Resource
[kb:Representation](https:// "A resource that can store one or more FileValues")|kb:Resource|not instantiable (subclasses are)
[kb:Annotation](https:// "A generic class for representing annotations")|kb:Resource
[kb:Region](https:// "Represents a geometric region of a resource. The geometry is represented currently as JSON string.")|kb:Resource
[kb:LinkObj](https:// "Represents a generic link object")|kb:Resource
### Formal description of a Knora external resource:
owl:Class|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint|rdfs:subPropertyOf
---------|----------|-----------|-------------------------|------------------------|------------------
[kb:ExternalResource](https:// "Represents a proxy for an object stored by an external provider")|[kb:hasExtResValue](https:// "")|1|kb:ExternalResource|[kb:ExternalResValue](https:// "")|kb:hasValue
## Formal description of a Knora resource representation:
owl:Class|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint|rdfs:subPropertyOf|
---------|----------|-----------|-------------------------|------------------------|------------------
[kb:Representation](https:// "A resource that can store one or more FileValues")|kb:[hasFileValue](https:// "Connects a Representation to a file")|1-n|kb:Representation|kb:FileValue|kb:hasValue
### Formal description of a Knora annotation:
owl:Class|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint|rdfs:subPropertyOf
---------|----------|-----------|-------------------------|------------------------|------------------
kb:[Annotation](https:// "A generic class for representing annotations")|kb:[hasComment](https:// "Represents a comment on a resource as a knora-base:TextValue")|1-n|kb:Resource|kb:[TextValue](https:// "")|kb:hasValue
 | |kb:[isAnnotationOf](https:// "")|1-n|kb:Annotation|kb:Resource|kb:[hasLinkTo](https:// "Represents a direct connection between two resources")
 | |kb:[isAnnotationOfValue](https:// "")|1-n|kb:Annotation|kb:LinkValue|kb:[hasLinkToValue](https:// "Points to a LinkValue reification describing a link between two resources")
### Formal description of a Knora region:
owl:Class|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint|rdfs:subPropertyOf
---------|----------|-----------|-------------------------|------------------------|------------------
kb:[Region](https:// "Represents a geometric region of a resource. The geometry is represented currently as JSON string.")|kb:[hasColor](https:// "Represents a color.")|1|kb:Region|kb:[ColorValue](https:// "Represents a color in HTML format, e.g. \"#33eeff\")|kb:hasValue
 | |kb:[hasGeometry](https:// "Represents a geometrical shape.")|1-n|kb:Region|kb:[GeomValue](https:// "Represents a geometrical objects as JSON string")|kb:hasValue
 | |kb:[hasComment](https:// "Represents a comment on a resource as a knora-base:TextValue")|1-n|kb:Resource|Kb:TextValue|kb:hasValue
 | |kb:[isRegionOf](https:// "Region of interest within a digital object (e.g. an image)")|1|kb:Region|kb:Representation|kb:hasLinkTo
 | |kb:[isRegionOfValue](https:// "")|1|kb:Region|kb:LinkValue|kb:hasLinkToValue
 | | | |**kb:objectDatatypeConstraint**| |
 | |kb:[resourceIcon](https:// "")|-|owl:Class|xsd:string| |["region.gif"^^xsd:string](https:// "")
### Formal description of a Knora link object:
owl:Class|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint|rdfs:subPropertyOf
---------|----------|-----------|-------------------------|------------------------|------------------
kb:LinkObj[](https:// "")|kb:hasComment|0-n|-|Kb:TextValue|kb:hasValue
 | |kb:hasLinkTo[](https:// "")|1-n|kb:Resource|kb:Resource|kb:resourceProperty
 | |kb:hasLinkToValue[](https:// "")|1-n|kb:Resource|kb:LinkValue|kb:hasValue
 | | | ||**kb:objectDatatypeConstraint**| 
 | |kb:resourceIcon[](https:// "")|-|owl:Class|xsd:string| |"link.gif"^^xsd:string[](https:// "")
### Basic value base subclasses:
owl:Class|rdfs:subClassOf|rdfs:subClassOf|Note
---------|---------------|---------------|----
 | | |Values are instantiated from subclasses of kb:Value (e.g. kb:DateValue), not only from subclasses of ValueBase (e.g. kb:DateBase), to inherit also the properties from kb:Value
[kb:ExternalResValue](https:// "")|kb:Value|kb:ValueBase
[kb:TextValue](https:// "")|kb:Value|kb:ValueBase
[kb:DateValue](https:// "Represents a Knora date value")|kb:Value, kb:DateBase|kb:ValueBase
[kb:IntervalValue](https:// "")|kb:Value, kb:IntervalBase|kb:ValueBase
[kb:LinkValue](https:// "A reification node that describes direct links between resources")|kb:Value|kb:ValueBase
 | |rdf:Statement|rdfs:Resource|for triple reification
[kb:FileValue](https:// "")|kb:Value|kb:ValueBase|not instantiable (subclasses are)
[kb:ListValue](https:// "")|kb:Value|kb:ValueBase
[kb:GeonameValue](https:// "")|kb:Value|kb:ValueBase
[kb:ColorValue](https:// "Represents a color in HTML format, e.g. \"#33eeff\"")|kb:Value, kb:ColorBase|kb:ValueBase
[kb:UriValue](https:// "Represents a URI")|kb:Value, kb:UriBase|kb:ValueBase
[kb:DecimalValue](https:// "Represents an arbitrary-precision decimal value")|kb:Value, kb:DecimalBase|kb:ValueBase
[kb:IntValue](https:// "Represents an integer value")|kb:Value, kb:IntBase|kb:ValueBase
[kb:BooleanValue](https:// "Represents a boolean value")|kb:Value, kb:BooleanBase|kb:ValueBase
### Formal description of value base subclasses:
owl:Class|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint (kb:) kb:objectDatatypeConstraint (xsd:)|rdfs:subPropertyOf
---------|----------|-----------|-------------------------|-----------------------------------------------------------------|------------------
[kb:ExternalResValue](https:// "")|extResId[](https:// "")|1|kb:ExternalResValue|xsd:string|kb:valueHas
 | |extResProvider[](https:// "")|1|kb:ExternalResValue|xsd:string|kb:valueHas
 | |extResAccessInfo[](https:// "")|1|kb:ExternalResValue|xsd:string|kb:valueHas
[kb:TextValue](https:// "")|kb:valueHasStandoff[](https:// "")|0-n|kb:TextValue|kb:StandoffTag|kb:objectCannotBeMarkedAsDeleted, kb:valueHas
 | |kb:valueHasMapping[](https:// "")|0-1|kb:TextValue|kb:XMLToStandoffMapping|kb:objectCannotBeMarkedAsDeleted, kb:valueHas
[kb:DateBase](https:// "")|[kb:valueHasCalendar](https:// "Name of the calendar to be used, such as \"GREGORIAN\" or \"JULIAN\".")|1|kb:DateBase|xsd:string|kb:valueHas
 | |[kb:valueHasStartPrecision](https:// "Precision of the start of a date. Allowed values are \"DAY\", \"MONTH\", or \"YEAR\".")|1|kb:DateBase|xsd:string|kb:valueHas
 | |[kb:valueHasEndPrecision](https:// "Precision of the end of a date. Allowed are \"DAY\", \"MONTH\" or \"YEAR\".")|1|kb:DateBase|xsd:string|kb:valueHas
 | |[kb:valueHasStartJDN](https:// "Contains the start of a date as a Julian Day Number (JDN)")|1|kb:DateBase|xsd:integer|kb:valueHas
 | |[kb:valueHasEndJDN](https:// "Contains the end of a date as a Julian Day Number (JDN)")|1|kb:DateBase|xsd:integer|kb:valueHas
[kb:IntervalBase](https:// "")|kb:valueHasIntervalStart[](https:// "")|1|kb:IntervalBase|xsd:decimal|kb:valueHas
 | |kb:valueHasIntervalEnd[](https:// "")|1|kb:IntervalBase|xsd:decimal|kb:valueHas
[kb:LinkValue](https:// "")|rdf:subject, rdf:predicate, rdf:object|1|NA|NA|
 | |kb:valueHasRefCount[](https:// "")|1|kb:LinkValue|xsd:integer|kb:valueHas

owl:Class|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint (kb:) kb:objectDatatypeConstraint (xsd:)|rdfs:subPropertyOf
---------|----------|-----------|-------------------------|-----------------------------------------------------------------|------------------
[kb:FileValue](https:// "")|kb:internalFilename[](https:// "")|1|kb:FileValue|xsd:string|kb:valueHas
 | |[kb:originalFilename](https:// "")|0-1|kb:FileValue|xsd:string|kb:valueHas
 | |[kb:internalMimeType](https:// "")|1|kb:FileValue|xsd:string|kb:valueHas
 | |[kb:originalMimeType](https:// "")|0-1|kb:FileValue|xsd:string|kb:valueHas
 | |[kb:isPreview](https:// "")|1|kb:FileValue|xsd:boolean|kb:valueHas
[kb:ListValue](https:// "")|kb:valueHasListNode|1|kb:ListValue|kb:ListNode|kb:valueHas
[kb:GeonameValue](https:// "")|kb:valueHasGeonameCode|1|kb:GeonameValue|xsd:string|kb:valueHas
[kb:ColorBase](https:// "")|kb:valueHasColor|1|kb:ColorBase|xsd:string|kb:valueHas
[kb:UriBase](https:// "")|kb:valueHasUri|1|kb:UriBase|xsd:anyURI|kb:valueHas
[kb:DecimalBase](https:// "")|kb:valueHasDecimal|1|kb:DecimalBase|xsd:decimal|kb:valueHas
[kb:IntBase](https:// "")|kb:valueHasInteger|1|kb:IntBase|xsd:integer|kb:valueHas
[kb:BooleanBase](https:// "")|kb:valueHasBoolean|1|kb:BooleanBase|xsd:boolean|kb:valueHas
### Formal description of a Knora list node:
owl:Class|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint (kb:) kb:objectDatatypeConstraint (xsd:)|rdfs:subPropertyOf
---------|----------|-----------|-------------------------|-----------------------------------------------------------------|------------------
[kb:ListNode](https:// "")|[kb:listNodeName](https:// "")|0-1|kb:ListNode|xsd:string|kb:objectCannotBeMarkedAsDeleted
 | |[ka:attachedToProject](https:// "")|0-1|-|ka:knoraProject|kb:objectCannotBeMarkedAsDeleted
 | |[kb:listNodePosition](https:// "")|0-1|kb:ListNode|xsd:integer|kb:objectCannotBeMarkedAsDeleted
 | |[kb:isRootNode](https:// "")|0-1|kb:ListNode|xsd:boolean|kb:objectCannotBeMarkedAsDeleted
 | |[kb:hasSubListNode](https:// "")|0-n|kb:ListNode|kb:ListNode|kb:objectCannotBeMarkedAsDeleted
 | |[kb:hasRootNode](https:// "")|0-1|kb:ListNode|kb:ListNode|kb:objectCannotBeMarkedAsDeleted
### Formal description of text markup with standoff tag:
owl:Class|Properties|Cardinality|kb:subjectClassConstraint|kb:objectDatatypeConstraint|rdfs:subPropertyOf
---------|----------|-----------|-------------------------|---------------------------|------------------
[kb:StandoffTag](https:// "Represents a standoff tag in a TextValue")|[kb:standoffTagHasUUID](https:// "")|1|kb:StandoffTag|xsd:string|kb:objectCannotBeMarkedAsDeleted
 | |[kb:standoffTagHasOriginalXMLID](https:// "")|0-1|kb:StandoffTag|xsd:string|kb:objectCannotBeMarkedAsDeleted
 | |[kb:standoffTagHasStart](https:// "")|1|kb:StandoffTag|xsd:integer|kb:objectCannotBeMarkedAsDeleted
 | |[kb:standoffTagHasEnd](https:// "")|1|kb:StandoffTag|xsd:integer|kb:objectCannotBeMarkedAsDeleted
 | |[kb:standoffTagHasStartIndex](https:// "")|1|kb:StandoffTag|xsd:integer|kb:objectCannotBeMarkedAsDeleted
 | |[kb:standoffTagHasEndIndex](https:// "")|0-1|kb:StandoffTag|xsd:integer|kb:objectCannotBeMarkedAsDeleted
| | | | |**kb:objectClassConstraint**|
 | |[kb:standoffTagHasStartParent](https:// "")|0-1|kb:StandoffTag|kb:StandoffTag|kb:objectCannotBeMarkedAsDeleted
 | |[kb:standoffTagHasEndParent](https:// "")|0-1|kb:StandoffTag|kb:StandoffTag|kb:objectCannotBeMarkedAsDeleted
 | |[kb:standoffParentClassConstraint](https:// "")|0-1|||owl:ObjectProperty
### Intermediate standoff tag subclass:
owl:Class|rdfs:subClassOf
---------|---------------
[kb:StandoffDataTypeTag](https:// "Represents a knora-base value type in a TextValue")|kb:StandoffTag
### Instantiable standoff tag subclasses:
owl:Class|rdfs:subClassOf|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint (kb:) kb:objectDatatypeConstraint (xsd:)|rdfs:subPropertyOf
---------|---------------|----------|-----------|-------------------------|-----------------------------------------------------------------|------------------
[kb:StandoffLinkTag](https:// "Represents a reference to a Knora resource in a TextValue")|kb:StandoffTag|[kb:standoffTagHasLink](https:// "")|1|kb:StandoffLinkTag|kb:Resource|kb:objectCannotBeMarkedAsDeleted
[kb:StandoffUriTag](https:// "Represents an arbitrary URI in a TextValue")|kb:StandoffDataTypeTag|kb:standoffTagHasRef|-|kb:StandoffUriTag|xsd:anyURI|kb:objectCannotBeMarkedAsDeleted
 | |kb:UriBase||||
[kb:StandoffDateTag](https:// "Represents a date in a TextValue")|kb:StandoffDataTypeTag
 | |kb:DateBase||||
[kb:StandoffColorTag](https:// "Represents a color in a TextValue")|kb:StandoffDataTypeTag
 | |kb:ColorBase||||
[kb:StandoffIntegerTag](https:// "Represents an integer value in a TextValue")|kb:StandoffDataTypeTag
 | |kb:IntBase||||
[kb:StandoffDecimalTag](https:// "Represents a decimal (floating point) value in a TextValue")|kb:StandoffDataTypeTag
 | |kb:DecimalBase||||
[kb:StandoffIntervalTag](https:// "Represents an interval in a TextValue")|kb:StandoffDataTypeTag
 | |kb:IntervalBase||||
[kb:StandoffBooleanTag](https:// "Represents a boolean in a TextValue")|kb:StandoffDataTypeTag
 | |kb:BooleanBase||||
[kb:StandoffInternalReferenceTag](https:// "Represents an internal reference in a TextValue")|kb:StandoffDataTypeTag|[kb:standoffTagHasInternalReference](https:// "")|1|kb:StandoffInternalReferenceTag|kb:StandoffTag|kb:objectCannotBeMarkedAsDeleted
 | |kb:ValueBase
### Instantiable representation subclasses:
owl:Class|rdfs:subClassOf|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint|rdfs:subPropertyOf
---------|---------------|----------|-----------|-------------------------|------------------------|------------------
[kb:TextRepresentation](https:// "A resource containing text files.")|kb:Representation|[kb:hasTextFileValue](https:// "Connects a Representation to a text file")|1-n|kb:TextRepresentation|kb:TextFileValue|kb:hasFileValue
[kb:DocumentRepresentation](https:// "A representation containing documents (such as PDF files) that are not text files")|kb:Representation|[kb:hasDocumentFileValue](https:// "Connects a Representation to a document")|1-n|kb:DocumentRepresentation|kb:DocumentFileValue|kb:hasFileValue
[kb:AudioRepresentation](https:// "Represents a file containing audio data")|kb:Representation|[kb:hasAudioFileValue](https:// "Connects a Representation to an audio file")|1-n|kb:AudioRepresentation|kb:AudioFileValue|kb:hasFileValue
[kb:StillImageRepresentation](https:// "A resource that can contain two-dimensional still image files")|kb:Representation|[kb:hasStillImageFileValue](https:// "Connects a Representation to an image file")|1-n|kb:StillImageRepresentation|kb:StillImageFileValue|kb:hasFileValue
[kb:MovingImageRepresentation](https:// "A resource containing moving image data")|kb:Representation|[kb:hasMovingImageFileValue](https:// "Connects a Representation to a movie file")|1-n|kb:MovingImageRepresentation|kb:MovingImageFileValue|kb:hasFileValue
[kb:DDDRepresentation](https:// "Represents a file containg 3D data")|kb:Representation|[kb:hasDDDFileValue](https:// "Connects a Representation to a 3D-file")|1-n|kb:DDDRepresentation|kb:DDDFileValue|kb:hasFileValue
### Instantiable file value subclasses:
owl:Class|rdfs:subClassOf|Properties|Cardinality|kb:subjectClassConstraint|kb:objectClassConstraint (kb:) kb:objectDatatypeConstraint (xsd:)|rdfs:subPropertyOf
---------|---------------|----------|-----------|-------------------------|-----------------------------------------------------------------|------------------
[kb:TextFileValue](https:// "A text file such as plain Unicode text, LaTeX, TEI/XML, etc.")|kb:FileValue|kb:hasComment|0-n|-|kb:TextValue|kb:hasValue
[kb:DocumentFileValue](https:// "Contains metadata about a document (such as PDF) that is not a text file")|kb:FileValue|kb:hasComment|0-n|-|kb:TextValue|kb:hasValue
[kb:AudioFileValue](https:// "Represents an audio file")|kb:FileValue|kb:hasComment|0-n|-|kb:TextValue|kb:hasValue
 | | |[kb:duration](https:// "")|1|kb:FileValue|xsd:decimal|kb:valueHas
[kb:StillImageFileValue](https:// "A file containing a two-dimensional still image")|kb:FileValue|kb:hasComment|0-n|-|kb:TextValue|kb:hasValue
 | | |[kb:dimX](https:// "")|1|kb:FileValue|xsd:integer|kb:valueHas
 | | |[kb:dimY](https:// "")|1|kb:FileValue|xsd:integer|kb:valueHas
 | | |[kb:qualityLevel](https:// "")|1|kb:FileValue|xsd:integer|kb:valueHas
[kb:MovingImageFileValue](https:// "Represents a moving image file")|kb:FileValue|kb:hasComment|0-n|-|kb:TextValue|kb:hasValue
 | | |[kb:dimX](https:// "")|1|kb:FileValue|xsd:integer|kb:valueHas
 | | |[kb:dimY](https:// "")|1|kb:FileValue|xsd:integer|kb:valueHas
 | | |[kb:fps](https:// "Frames per second")|1|kb:MovingImageFileValue|xsd:decimal|kb:valueHas
 | | |[kb:duration](https:// "")|1|kb:FileValue|xsd:decimal|kb:valueHas
 | | |[kb:qualityLevel](https:// "")|0-1|kb:FileValue|xsd:integer|kb:valueHas
[kb:DDDFileValue](https:// "This represents some 3D-object with mesh data, point cloud, etc.")|kb:FileValue|kb:hasComment|0-n|-|kb:TextValue|kb:hasValue
