# Find drugs that interact with proteins encoded by genes with known associations to phenotypes
```sparql
prefix franzOption_chunkProcessingAllowed: <franz:yes>
prefix franzOption_clauseReorderer: <franz:identity>

PREFIX obo_pr: <http://purl.obolibrary.org/obo/pr#>
PREFIX ccp: <http://ccp.ucdenver.edu/obo/ext/>
PREFIX obo: <http://purl.obolibrary.org/obo/>

# Drug interacts with protein encoded by gene with association to disease.

select ?drug ?drug_label ?target ?target_label ?gene ?gene_label ?phenotype ?phenotype_label {
  # Start by finding the 'drug' class in bioworld, 
  # then get all potential drugs within bioworld (subclasses of the 'drug' class).
  ccp:CHEBI_23888 obo:IAO_0000219 ?drug_bioentity . # CHEBI_23888 = CHEBI:drug; IAO_0000219 = IAO:denotes
  filter (?drug_bioentity != obo:CHEBI_23888) # CHEBI_23888 = CHEBI:drug
  ?drug rdfs:subClassOf ?drug_bioentity .
  
  # Find drugs that are involved in has_participant restrictions 
  # as the object of owl:someValuesFrom relations.
  ?drug_sc rdfs:subClassOf ?drug .
  ?drug_participant_r owl:someValuesFrom ?drug_sc .
  ?drug_participant_r rdf:type owl:Restriction .
  ?drug_participant_r owl:onProperty ?has_participant .
  ccp:RO_0000057 obo:IAO_0000219 ?has_participant . # RO_0000057 = RO:has_participant; IAO_0000219 = IAO:denotes
  filter (?has_participant != obo:RO_0000057) #RO_0000057 = RO:has_participant
  
  # Ee are looking for drug-target interactions, so here we ensure the 
  # has_participant restriction is an attribute of a 'binding' event.
  ?binding_event rdfs:subClassOf ?drug_participant_r .
  ?binding_event rdfs:subClassOf ?binding .
  ccp:GO_0005488 obo:IAO_0000219 ?binding . # GO_0005488 = GO:binding; IAO_0000219 = IAO:denotes
  filter (?binding != obo:GO_0005488) # GO_0005488 = GO:binding
  
  # Now find other participants in the binding event (most likely target proteins).
  ?binding_event rdfs:subClassOf ?target_participant_r .
  ?target_participant_r rdf:type owl:Restriction .
  ?target_participant_r owl:onProperty ?has_participant .
  ?target_participant_r owl:someValuesFrom ?target_sc .
  ?target_sc rdfs:subClassOf ?target .
  
  # From the target, find any genes that are templates for the drug targets
  # by following has_gene_template restrictions. Note that the has_gene_template
  # restrictions work on the canonical bioentities themselves (and not subclasses
  # of the canonical bioentities).
  ?target rdfs:subClassOf ?has_gene_template_r .
  ?has_gene_template_r rdf:type owl:Restriction .
  ?has_gene_template_r owl:onProperty ?has_gene_template .
  <http://ccp.ucdenver.edu/obo/ext/pr#has_gene_template> obo:IAO_0000219 ?has_gene_template . # IAO_0000219 = IAO:denotes
  filter(?has_gene_template != <http://purl.obolibrary.org/obo/pr#has_gene_template>)
  ?has_gene_template_r owl:someValuesFrom ?gene .
  
  # Find things that the gene causes_or_contributes_to. Currently results will be 
  # limited to phenotypes b/c that is what is currently represented in kabob.
  ?gene_sc rdfs:subClassOf ?gene .
  ?gene_sc rdfs:subClassOf ?cause_r . 
  ?cause_r rdf:type owl:Restriction .
  ?cause_r owl:onProperty ?causes_or_contributes_to_condition .
  ccp:RO_0003302 obo:IAO_0000219 ?causes_or_contributes_to_condition . # RO_0003302 = RO:causes_or_contributes_to; IAO_0000219 = IAO:denotes
  filter (?causes_or_contributes_to_condition != obo:RO_0003302) # RO_0003302 = RO:causes_or_contributes_to
  ?cause_r owl:someValuesFrom ?phenotype_sc .
  ?phenotype_sc rdfs:subClassOf ?phenotype .
  
  # collect labels to return
  ?drug rdfs:label ?drug_label .
  ?target rdfs:label ?target_label .
  ?phenotype rdfs:label ?phenotype_label .
  ?gene rdfs:label ?gene_label .
  
  }
```