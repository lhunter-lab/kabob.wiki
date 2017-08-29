```sparql
PREFIX ccp: <http://ccp.ucdenver.edu/obo/ext/>
PREFIX obo: <http://purl.obolibrary.org/obo/>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dc_terms: <http://purl.org/dc/terms/>

select ?rule_metadata ?rule_name ?run_date ?query_hit_count {
  ?rule_metadata rdf:type ccp:IAO_EXT_0000329 . # ccp:IAO_EXT_0000329 = IAO_EXT:data_about_a_forward_chaining_rule
  ?rule_metadata dc:title ?rule_name .
  ?rule_metadata dc:date ?run_date .
  ?rule_metadata ccp:IAO_EXT_0000328 ?query_hit_count . # ccp:IAO_EXT_0000328 = IAO_EXT:query_hit_count
}
order by ?run_date
```