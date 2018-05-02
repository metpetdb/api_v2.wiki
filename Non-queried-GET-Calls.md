The following subsections are available for navigation through the API but do not have search/query capabilities. The possible fields to display are listed. These subsections do not allow **`POST`** calls.

Subsection            | Example                                  | Fields
----------------------|------------------------------------------|------------
Subsamples            | `GET /api/subsamples?fields=id`          | ID; Sample; Owner; Name; Version; Public_Data; Subsample_Type
Subsample Types       | `GET /api/subsample_types/?fields=id`    | ID; Name
Metamorphic Regions   | `GET /api/subsamples/?fields=id`         | ID; Name; Shape; Description; Label_Location; 
Minerals              | `GET /api/minerals/?fields=id`           | ID; Name; Real_mineral
Elements              | `GET /api/elements/?fields=id`           | ID; Name; Alternate_Name; Symbol; Atomic_Number; Weight; Order_ID
Oxides                | `GET /api/oxides/?fields=id`             | ID; Oxidation_State; Species; Weight; Cations_Per_Oxide; Conversion_Factor; Order_ID; Element; 
Georeferences         | `GET /api/georeferences/?fields=id`      | ID; Name; Title; First_Author; Second_Author; Journal_Name; Full_Text; Journal_Name_2; DOI; Publication_Year; 
Rock Types            | `GET /api/rock_types/?fields=id`         | ID; Name
Regions               | `GET /api/regions/?fields=id`            | ID; Name
References            | `GET /api/references/?fields=id`         | ID; Name
Collectors            | `GET /api/collectors/?fields=id`         | ID; Name