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