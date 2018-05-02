# Return Structure
All **`GET`** calls in the API return a JSON object with the following attributes:

Name     | Type               | Description
---------|--------------------|------------------
Count    | Integer            | Total quantity of relevant elements
Next     | String             | Link to next page object with subsequent 20 elements
Previous | String             | Link to previous page object with previous 20 elements
Results  | JSON Object Array  | List of 20 elements (JSON objects with specified attributes)

# Available Subsections

The following subsections are available for navigation through the API but do not have search/query capabilities. The possible fields to display are listed. These subsections do not allow **`POST`** calls.

Subsection            | Example                                  | Fields
----------------------|------------------------------------------|------------
Subsamples            | `GET /api/subsamples?fields=id`          | ID; Sample; Owner; Name; Version; Public_Data; Subsample_Type
Subsample Types       | `GET /api/subsample_types/?fields=id`    | ID; Name
Metamorphic Regions   | `GET /api/subsamples/?fields=id`         | ID; Name; Shape; Description; Label_Location
Minerals              | `GET /api/minerals/?fields=id`           | ID; Name; Real_mineral
Elements              | `GET /api/elements/?fields=id`           | ID; Name; Alternate_Name; Symbol; Atomic_Number; Weight; Order_ID
Oxides                | `GET /api/oxides/?fields=id`             | ID; Oxidation_State; Species; Weight; Cations_Per_Oxide; Conversion_Factor; Order_ID; Element; 
Georeferences         | `GET /api/georeferences/?fields=id`      | ID; Name; Title; First_Author; Second_Author; Journal_Name; Full_Text; Journal_Name_2; DOI; Publication_Year; 
Rock Types            | `GET /api/rock_types/?fields=id`         | ID; Name
Regions               | `GET /api/regions/?fields=id`            | ID; Name
References            | `GET /api/references/?fields=id`         | ID; Name
Collectors            | `GET /api/collectors/?fields=id`         | ID; Name

# Example Output
`GET /api/subsample_types/`

```json
{
    "count": 4,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": "fee81f48-38db-4f72-baf2-d41205934eb4",
            "name": "Thin Section"
        },
        {
            "id": "d737979c-947b-4804-ab36-db2fe42c5818",
            "name": "Polished Thin Section"
        },
        {
            "id": "456d935c-cf5d-4525-a204-aa08f20937f0",
            "name": "Rock Chip"
        },
        {
            "id": "4744a9fa-b419-45ce-8c35-0ad49a6c3b5f",
            "name": "Mineral Separate"
        }
    ]
}
```
--------------------------------------
`GET /api/metamorphic_regions/?fields=id,name`

```json
{
    "count": 232,
    "next": "http://159.65.245.182/api/metamorphic_regions/?fields=id%2Cname&page=2",
    "previous": null,
    "results": [
        {
            "id": "12c3188d-d886-40a4-9fbd-58523bdb1b39",
            "name": "Arabian Shield"
        },
        {
            "id": "44708d91-63c2-4e60-b981-753f98b28da3",
            "name": "Central Anatolian Crystalline Complex"
        },
        {
            "id": "47a91747-7c1a-4048-a486-a2ff63c4b088",
            "name": "Anatolide-Tauride Block"
        },
        {
            "id": "f5963b23-026b-40f7-ac2d-c525cbeb517c",
            "name": "Sakarya Zone"
        },
        {
            "id": "f3779b0a-bcdb-4ca0-b7dd-d4bd478e232a",
            "name": "Western Pontides"
        },
        {
            "id": "580c0bc8-06a7-4b5a-aefe-99845118f790",
            "name": "Eastern Pontides"
        },
        {
            "id": "b4aa2537-5d50-4728-9e97-a66e5881f030",
            "name": "Menderes Massif"
        },
        {
            "id": "963facb7-b1ce-4b1b-8197-df18e03543cf",
            "name": "Zagros Fold Belt"
        },
        {
            "id": "28458d49-719f-47bd-830c-5743bbc93469",
            "name": "Saih Hatat Complex"
        },
        {
            "id": "550fe5ac-3c9b-4546-9a6b-57f50726955f",
            "name": "Rio de la Playa Craton"
        },
        {
            "id": "52b7bd1f-cc6b-44be-9de0-2bca0918158e",
            "name": "Sierras Pampeanas"
        },
        {
            "id": "e9d526f5-d6db-4294-9aaa-731ed629b9d3",
            "name": "Sao Francisco Craton"
        },
        {
            "id": "a179f444-2f8c-4cb6-8754-902c6a645b79",
            "name": "Parana Block"
        },
        {
            "id": "01d0892f-b175-48d9-8e19-e540d6e65e37",
            "name": "Argentine Precordillera"
        },
        {
            "id": "5290cb8b-4e57-4a07-b6b3-243d8ff02128",
            "name": "Rio Apa Craton"
        },
        {
            "id": "db15f111-61fa-4375-b0b7-54898155bf20",
            "name": "Arequipa Antofalla Craton"
        },
        {
            "id": "db318dd3-c43d-4685-9285-fc16da0ab89c",
            "name": "Shuswap Terrane"
        },
        {
            "id": "274f2d0c-2f75-4b08-a57d-c0fe4a1cb777",
            "name": "Amazon Craton"
        },
        {
            "id": "1389b51c-ec63-40b4-b719-49edee48aeb2",
            "name": "Brasiliano Mobile Belts"
        },
        {
            "id": "73206d69-e0f7-4a77-a40b-7ab6406ea90f",
            "name": "Northern Andes"
        }
    ]
}
```