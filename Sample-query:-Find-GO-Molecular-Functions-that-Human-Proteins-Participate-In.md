``` sparql
# find GO molecular functions that human proteins participate in

PREFIX franzOption_chunkProcessingAllowed: <franz:yes>
PREFIX franzOption_clauseReorderer: <franz:identity>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX ccp: <http://ccp.ucdenver.edu/obo/ext/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?protein_name ?GOmf_name WHERE {
  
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
  
# create a has_participant restriction 
?part_restriction owl:someValuesFrom ?bioentity_sc .
?part_restriction rdf:type owl:Restriction .
?part_restriction owl:onProperty ?has_participant .
ccp:RO_0000057 obo:IAO_0000219 ?has_participant . # RO_0000057 = RO:has_participant; IAO_0000219 = IAO:denotes
filter (?has_participant != obo:RO_0000057) #RO_0000057 = RO:has_participant

# get GO molecular functions
?mf_sc rdfs:subClassOf ?part_restriction .
?mf_sc rdfs:subClassOf ?GOmf .
?GOmf rdfs:subClassOf* ?mf .
ccp:GO_0003674 obo:IAO_0000219 ?mf . # GO_0003674 = GO:molecular function; IAO_0000219 = IAO:denotes
filter (?mf != obo:GO_0003674) # GO_0003674 = GO:molecular function
?GOmf rdfs:label ?GOmf_name .
                                                                         
}

```