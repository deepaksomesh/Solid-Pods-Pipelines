## Refugee fills the data in UI:

```html
Name: Michael
Location: Spain
Status: Kidnapped
```

## Sensitive data -- status.ttl:
```html
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix schema: <https://schema.org/> .
@prefix ex: <https://example.org/ns#> .
@prefix dct: <http://purl.org/dc/terms/> .

<#me> a foaf:Person ;
  foaf:name "Michael" ;
  schema:address "Spain" ;
  ex:status "Kidnapped" ;
  dct:created "2025-11-02T12:34:00Z"^^<http://www.w3.org/2001/XMLSchema#dateTime> .
```

## Metadata - status.meta.ttl:
```html
@prefix dct: <http://purl.org/dc/terms/> .
@prefix ex: <https://example.org/ns#> .

<>
  dct:title "Refugee status summary" ;
  ex:location "Spain" ;
  ex:hasData <https://michael.solidcommunity.net/public/data/status.ttl> ;
  ex:datatype ex:RefugeeStatus ;
  ex:disclosureLevel "minimal" .
```

## Access Control List -- status.ttl.acl
```html
@prefix acl: <http://www.w3.org/ns/auth/acl#> .

<#owner>
  a acl:Authorization;
  acl:agent <https://michael.solidcommunity.net/profile/card#me>;
  acl:accessTo <./status.ttl>;
  acl:mode acl:Read, acl:Write, acl:Control.

<#ngo>
  a acl:Authorization;
  acl:agent <https://xyz-ngo.solidcommunity.net/profile/card#me>;
  acl:accessTo <./status.ttl>;
  acl:mode acl:Read.
```

## Refugee upload all the files to solid pod:
```html
https://michael.solidcommunity.net/public/data/
```

## NGO queries the metadata (only discoverable) across pods
```html
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX ex: <https://example.org/ns#>

SELECT ?meta ?location ?dataLink
WHERE {
  SERVICE <https://michael.solidcommunity.net/public/data/status.meta.ttl> {
    ?meta ex:location ?location ;
          ex:hasData ?dataLink .
    FILTER(?location = "Spain")
  }
  # Could include multiple other SERVICE endpoints here for other refugees
}
```

## Communica then fetchs the actual data using the data link in the metadata

```html
https://michael.solidcommunity.net/public/data/status.ttl
```

## CDM mapping file example

```html
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix cdm: <https://datarefuge.org/cdm#> .
@prefix ngo: <https://ngoexample.org/vocab#> .

ngo:place owl:equivalentProperty cdm:location .
ngo:condition owl:equivalentProperty cdm:status .
ngo:fullName owl:equivalentProperty cdm:name .
```