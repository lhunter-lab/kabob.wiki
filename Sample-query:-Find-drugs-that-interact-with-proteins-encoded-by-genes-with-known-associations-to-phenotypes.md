```sparql
# Find drugs that interact with proteins encoded by genes with known associations to phenotypes
PREFIX obo_pr: <http://purl.obolibrary.org/obo/pr#>
PREFIX ccp: <http://ccp.ucdenver.edu/obo/ext/>
PREFIX kice: <http://ccp.ucdenver.edu/kabob/ice/>
PREFIX obo: <http://purl.obolibrary.org/obo/>

select distinct ?drug ?drug_label ?protein ?protein_label ?gene ?gene_label ?phenotype ?phenotype_label {
  
    # start by finding interactions (binding events) that realize the drug role that inheres in a drug
    
    # get binding classes that are constrained by a realizes restriction
    kice:GO_0005488 obo:IAO_0000219 ?binding .
    ?binding_event rdfs:subClassOf ?binding .
    ?binding_event rdfs:subClassOf ?realizes_r .  
    ?realizes_r rdf:type owl:Restriction .
    ?realizes_r owl:onProperty ?realizes .
    kice:BFO_0000055 obo:IAO_0000219 ?realizes .
  
    # the realizes restriction is over drug_role and inheres_in the drug
    ?realizes_r owl:someValuesFrom ?inheres .
    ?inheres rdfs:subClassOf ?drug_role .
    kice:CHEBI_23888 obo:IAO_0000219 ?drug_role .
    ?inheres rdfs:subClassOf ?inheres_in_r .
    ?inheres_in_r rdf:type owl:Restriction .
    ?inheres_in_r owl:onProperty ?inheres_in .
    kice:RO_0000052 obo:IAO_0000219 ?inheres_in .
    ?inheres_in_r owl:someValuesFrom ?drug_sc .
    ?drug_sc rdfs:subClassOf ?drug .
    ?drug_id obo:IAO_0000219 ?drug .
    
    # now return to the binding event and get a has_participant constraint with the participant not being the drug
    ?binding_event rdfs:subClassOf ?has_participant_r .
    ?has_participant_r rdf:type owl:Restriction .
    ?has_participant_r owl:onProperty ?has_participant .
    kice:RO_0000057 obo:IAO_0000219 ?has_participant .
    ?has_participant_r owl:someValuesFrom ?protein_sc .
    filter (?protein_sc != ?drug_sc)
    
    # because the participant is not a drug, it is likely a gene product so follow the has_gene_template constraint to get the gene
    ?protein_sc rdfs:subClassOf ?protein .
    ?protein rdfs:subClassOf ?has_gene_template_r .
    ?has_gene_template_r rdf:type owl:Restriction .
    ?has_gene_template_r owl:onProperty ?has_gene_template .
    <http://ccp.ucdenver.edu/kabob/ice/pr#has_gene_template> obo:IAO_0000219 ?has_gene_template . # IAO_0000219 = IAO:denotes
    ?has_gene_template_r owl:someValuesFrom ?gene .
    
    # now look for genes associated with phenotypes
    ?gene_sc rdfs:subClassOf ?gene .
    ?gene_sc rdfs:subClassOf ?cause_r . 
    ?cause_r rdf:type owl:Restriction .
    ?cause_r owl:onProperty ?causes_or_contributes_to_condition .
    kice:RO_0003302 obo:IAO_0000219 ?causes_or_contributes_to_condition . # RO_0003302 = RO:causes_or_contributes_to; IAO_0000219 = IAO:denotes
    ?cause_r owl:someValuesFrom ?phenotype_sc .
    ?phenotype_sc rdfs:subClassOf ?phenotype .
    ?pheno_id obo:IAO_0000219 ?phenotype .
    
    # get labels to return
    ?drug rdfs:label ?drug_label .
    ?protein rdfs:label ?protein_label .
    ?phenotype rdfs:label ?phenotype_label .
    ?gene rdfs:label ?gene_label .
   
}
```