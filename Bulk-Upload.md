# Usage

* Bulk upload endpoint for chemical analyses and samples. /api/bulkupload

* Data is provided in a CSV stored on DropBox or in the form of JSON (used to resolve errors in the provided CSV).

* The endpoint returns a JSON response. 
  * Case 1: All entries are created successfully in the DB. The 'errors' field is each object is empty. The returned JSON is the serialization of the newly created entries.
  * Case 2: Some fields in the CSV are invalid (missing required, invalid tye, etc.). No entries are created in the DB. The client receives a JSON response with an 'errors' field. The JSON returned contains object representations prior to serialization.
  * Case 3: An entry violates a DB constraint. No entries are created in the DB. The client receives a JSON response with the corresponding db error in the 'errors' field. The JSON returned contains object representations prior to serialization.
* The last object included in the response is a 'meta_header'. This describes the data stored in the CSV and the corresponding response. E.g ['latitude', 'longitude'] in the provided header correspond to 'locations_coords' in the serialized response.

* Possible parameters:
    * url: \<dropbox url of CSV\>  OR  json: \<fixed JSON\>
    * template: "ChemicalAnalysesTemplate"  OR template: "SampleTemplate" 
    * owner: \<id of owner\>

Example usage with curl:
``curl -H "Authorization: Token 1aa59d71d97a92586dbad1393568de08d06b089f" -H "Content-Type: application/json" -X POST -d '{"url": "https://www.dropbox.com/s/2w7tav2bmdag72t/sample.csv?dl=0", "template": "SampleTemplate", "owner": "999999999-c4ae-46f4-a9e4-d1f91c0b7447"}' http://localhost:8000/api/bulk_upload/``

Reponse:
``[{"location_error":"7","metamorpic_grade":"Chlorite Zone","collector_name":"Brandon D.","country":"USA","location_coords":"SRID=4326;POINT (7.86210012 46.01432423)","owner":"999999999-c4ae-46f4-a9e4-d1f91c0b7447","comment":["Comment on the sample"],"minerals":[{"name":"Silica","id":"84b2c797-9999-4c1c-9999-abd9fa6e012f","amount":"0"},{"name":"Quartz","id":"8d55b7df-9999-47d4-9999-f03d86c7934c","amount":"0"},{"name":"Mica","id":"4c0a0a62-9999-9999-a864-ad412f7dc238","amount":"0"}],"region":"Troy","rock_type_name":"Slate","rock_type_id":"7350ae34-9999-4aed-9999-d5f76456dee6","alias":"2","reference":"2000-038151","description":"Uber Sample","collection_date":"1995-07-29T00:00:00.000Z","errors":{},"location_name":"The U S of A","number":"1"},{"meta_header":[["number","number"],["alias","alias"],["region","region"],["country","country"],[["latitude","longitude"],"location_coords"],["collector_name","collector_name"],["collection_date","collection_date"],["comment","comment"],["location_name","location_name"],["rock_type_name","rock_type_name"],["reference","reference"],["description","description"],["metamorpic_grade","metamorpic_grade"],["mineral","minerals"]]}]`` 

# Errors

**Note:** Bulk Upload is an atomic operation. If an error occurs during the process, no entries are written to the DB.

## Class 1 - Invalid request:

For invalid template requests received, the response is simply:
```python
{"error": "invalid template"}
```
## Class 2 (Errors that are checkable before a commit to the DB):

Errors provided are specific to each row-wise entry in the CSV.
        
For missing required fields the response in errors is of the form:

    > "<field_name>" : "missing"
    
where "<field_name>" corresponds to the name of the errorful field.
      
For incorrect types (e.g. invalid float) the response in errors is of the form:
    
    > "<field_name>" : "<class_name> expected"

 where "<field_name>" corresponds to the name of the errorful field, and "<class_name>" corresponds to the expected type.

One object in the CSV may contain multiple errors as shown in the examples below: 
     
```python {{"field_1" : "value_1", "field_2" : "value_2" ... "errors":{"field_3" : "missing"}},
 {"field_1" : "value_1", "field_2" : 2 ... "errors":{"field_2" : "str expected"}},
 {"field_1" : "value_1", "field_2" : 2 ... "errors":{"field_2" : "str expected", "field_3" : "missing"},
 {"field_1" : "value_1", "field_2" : "value_2" ... "errors":{}}  
 {"meta_header" : ["field_1", "field_a" ...]}}
```

## Class 3 (DB Errors):

Errors provided on serialization and insertion to the database.

    > "serialization": "<error_message>"  # serialization failed
    > "<field_name>": "invalid <"field">" # reference of id to object that doesn"t exist 
    > "<field_name>": "<database_error>"  # unable to create the object
    

These errors are returned to the client similar to Class 2, the notable difference
being that Class 3 errors will only be shown for one object as shown in the example below:

Example :
    First response:
```python
{{"field_1" : "value_1", "field_2" : "value_2" ... "errors":{"field_3" : "invalid id"}},
 {"field_1" : "value_1", "field_2" : 2 ... "errors":{}},
 {"field_1" : "value_1", "field_2" : 2 ... "errors":{},
 {"field_1" : "value_1", "field_2" : "value_2" ... "errors":{}}  
 {"meta_header" : ["field_1", "field_a" ...]}}
```
After fixing the first error and resending.
 
Second response:
```python     
{{"field_1" : "value_1", "field_2" : "value_2" ... "errors":{}},
 {"field_1" : "value_1", "field_2" : 2 ... "errors":{}},
 {"field_1" : "value_1", "field_2" : 2 ... "errors":{"field_2": "invalid name"},
 {"field_1" : "value_1", "field_2" : "value_2" ... "errors":{}}  
 {"meta_header" : ["field_1", "field_a" ...]}}
```