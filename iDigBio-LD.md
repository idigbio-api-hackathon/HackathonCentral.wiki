The goal of this project is prototype an automated workflow to enrich or link *all* existing iDigBio specimen records to external taxonomies, ontologies or vocabularies. 

The result allows to answer requests like:

Give me all iDigBio records that corresponds to a fungal taxon with MycoBank 123.

Give me all names that did not match (misspelling, typo) against either MycoBank or any of the global names data sources.

Give me all iDigBio records that contains outdates names.

Give me all records that might describe a species interaction.

## Sequence Diagram
[![sequence diagam](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgaURpZ0JpbyBMaW5raW5nIFdvcmtmbG93CgoAEwctPkFyY2hpdmUgUHJvY2Vzc29yOiBkYXJ3aW4gY29yZSBhABkGCgAWES0-TmFtZSBOb3JtYWxpemVyOiAKAA0ZR1VJRDoAChVHbG9iYWwgTmFtZXMADBZNeWNvQmFuawAqFgCBQAhMRDoKCldlYiBBcHAABw9Vc2VyLT4AFQc6IGdldCBmdW5nYWwgcmVjb3Jkczo&s=default)](http://www.websequencediagrams.com/?lz=dGl0bGUgaURpZ0JpbyBMaW5raW5nIFdvcmtmbG93CgoAEwctPkFyY2hpdmUgUHJvY2Vzc29yOiBkYXJ3aW4gY29yZSBhABkGCgAWES0-TmFtZSBOb3JtYWxpemVyOiAKAA0ZR1VJRDoAChVHbG9iYWwgTmFtZXMADBZNeWNvQmFuawAqFgCBQAhMRDoKCldlYiBBcHAABw9Vc2VyLT4AFQc6IGdldCBmdW5nYWwgcmVjb3Jkczo&s=default)

## Components
 Component | Name | Status 
 --- | --- | ---
 Archive Processor | Jorrit | 
 Name Normalizer | Dima |
 GUID Generator | Dima |
 Global Names Resolver | Dima | 
 MycoBank Resolver | Scott | 
 iDigBio LD | ? | 
 iDigBio LD Web App | John |  

## Technologies
Python, Node.js, Apache Spark or similar.

## Pseudo code for processors

Something like:

```python

def process(Dict: specimenRecord):  
  var enrichedRecord = specimenRecord.copy()
  
  # do something like
  var someName = specimenRcord.get("dwc:scientificName")
  enrichedRecord.update({"external:id": lookup(someName)})
  return enrichedDictionary;

```