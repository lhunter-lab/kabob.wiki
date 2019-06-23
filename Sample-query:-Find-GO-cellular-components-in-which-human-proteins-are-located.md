``` sparql
# find GO cellular components that human proteins participate in

PREFIX franzOption_chunkProcessingAllowed: <franz:yes>
PREFIX franzOption_clauseReorderer: <franz:identity>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX ccp: <http://ccp.ucdenver.edu/obo/ext/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?protein_name ?GOcc_name WHERE {
  
values ?protein_id {
ccp:UNIPROT_O43699
ccp:UNIPROT_P15884
}

# get uniprot identifier dentoes a kabob protein
?protein_id obo:IAO_0000219 ?protein . # IAO_0000219 = IAO:denotes
?protein rdfs:label ?protein_name .

# restriction - the proteins must be human
?protein rdfs:subClassOf ?only_in_taxon_r .
?only_in_taxon_r owl:onProperty ?only_in_taxon .
ccp:RO_0002160 obo:IAO_0000219 ?only_in_taxon .
filter (?only_in_taxon != obo:RO_0002160) . # RO:only_in_taxon
  
# find all OWL restrictions using the only_in_taxon relation
?only_in_taxon_r owl:someValuesFrom ?taxon .

# constrain the taxon to be human - don't have to subclass taxon bc the class is at the highest level
ccp:NCBITaxon_9606 obo:IAO_0000219 ?taxon .
filter (?only_in_taxon != obo:NCBITaxon_9606) . # NCBITaxon:human
  
# create a subclass of the protein that will particpate in a restriction
?bioentity_sc rdfs:subClassOf ?protein .

# create a transports or maintains localization of restriction
?trans_restriction owl:someValuesFrom ?bioentity_sc .
?trans_restriction rdf:type owl:Restriction .
?trans_restriction owl:onProperty ?transports .
ccp:RO_0002313 obo:IAO_0000219 ?transports . # RO_0000057 = RO:transports; IAO_0000219 = IAO:denotes
filter (?transports != obo:RO_0002313) #RO_0002313 = RO:transports

# create a localization restriction
?localization_sc rdfs:subClassOf ?trans_restriction .
?localization_sc rdfs:subClassOf ?localization .
ccp:GO_0051179 obo:IAO_0000219 ?localization . # GO_0051179 = GO:localization; IAO_0000219 = IAO:denotes
filter (?localization != obo:GO_0051179) # GO_0051179 = GO:localization
#?localization rdfs:label ?localization_name .
  
# create a has target end location restriction
?localization_sc rdfs:subClassOf ?target_restriction .
?target_restriction owl:someValuesFrom ?specCC .
?target_restriction rdf:type owl:Restriction .
?target_restriction owl:onProperty ?targets .
ccp:RO_0002339 obo:IAO_0000219 ?targets . # RO_0000057 = RO:transports; IAO_0000219 = IAO:denotes
filter (?targets != obo:RO_0002339) #RO_0002313 = RO:has target end location

# get GO cellular components
?specCC rdfs:subClassOf ?GOcc .
?GOcc rdfs:subClassOf* ?cc .
ccp:GO_0005575 obo:IAO_0000219 ?cc . # GO_0005575 = GO:cellular component; IAO_0000219 = IAO:denotes
filter (?cc != obo:GO_0005575) # GO_0005575 = GO:cellular component
?GOcc rdfs:label ?GOcc_name .
                                                                         
}

```