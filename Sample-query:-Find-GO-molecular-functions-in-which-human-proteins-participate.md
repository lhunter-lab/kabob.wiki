``` sparql
# find GO molecular functions that human proteins participate in

PREFIX franzOption_chunkProcessingAllowed: <franz:yes>
PREFIX franzOption_clauseReorderer: <franz:identity>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX ccp: <http://ccp.ucdenver.edu/obo/ext/>
PREFIX kice: <http://ccp.ucdenver.edu/kabob/ice/>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT DISTINCT ?protein_name ?GOmf_name WHERE {
   values ?protein_id {
      kice:UNIPROT_O43699
      kice:UNIPROT_P15884
   }
  
   # each uniprot identifier denotes a protein, so get a reference to the protein here
   ?protein_id obo:IAO_0000219 ?protein . # IAO_0000219 = IAO:denotes
   ?protein rdfs:label ?protein_name .
   
   # restriction - the proteins must be human
   ?protein rdfs:subClassOf ?only_in_taxon_r .
   ?only_in_taxon_r owl:onProperty ?only_in_taxon .
   kice:RO_0002160 obo:IAO_0000219 ?only_in_taxon .
   filter (?only_in_taxon != obo:RO_0002160) . # RO:only_in_taxon
  
   # find all OWL restrictions using the only_in_taxon relation
   ?only_in_taxon_r owl:someValuesFrom ?taxon .

   # constrain the taxon to be human - don't have to subclass taxon bc the class is at the highest level
   kice:NCBITaxon_9606 obo:IAO_0000219 ?taxon .
  
   # create a subclass of the protein that will participate in a restriction
   ?bioentity_sc rdfs:subClassOf ?protein .

   # create a has_participant restriction 
   ?part_restriction owl:someValuesFrom ?bioentity_sc .
   ?part_restriction rdf:type owl:Restriction .
   ?part_restriction owl:onProperty ?has_participant .
   kice:RO_0000057 obo:IAO_0000219 ?has_participant . # RO_0000057 = RO:has_participant; IAO_0000219 = IAO:denotes

   # get the thing that in which the protein is participating and constrain it to be a GO molecular function
   ?mf_sc rdfs:subClassOf ?part_restriction .
   ?mf_sc rdfs:subClassOf ?GOmf .
   ?GOmf rdfs:subClassOf* ?mf .
   kice:GO_0003674 obo:IAO_0000219 ?mf . # GO_0003674 = GO:molecular function; IAO_0000219 = IAO:denotes
   #filter (?mf != obo:GO_0003674) # GO_0003674 = GO:molecular function
   ?GOmf rdfs:label ?GOmf_name .
                                                                                                                                                  
}

```