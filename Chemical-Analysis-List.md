# Overview
* Comprehensive analysis of different chemicals present in samples
* Also stores collection information
* **GET** requests return JSON objects

# Available Fields
Specify which attributes of analyses are to be displayed in the returned JSON object. Use format `/api/chemical_analyses/?fields={...}`. Multiple fields may be specified. If no fields are specified, all attributes will be displayed. The options are the following:
* ID	
* Mineral	
* Owner
* Elements	
* Oxides	
* Version
* Public_Data	
* Reference_X	
* Reference_Y
* Stage_X	
* Stage_Y	
* Analysis_Method
* Where_Done	
* Analyst	
* Analysis_Date
* Date_Precision	
* Description	
* Total
* Spot_ID	
* Reference	
* Subsample

# Available Queries
Specify specific values of certain attributes to filter which analyses are to be displayed. Possible keys, values, and calls are shown below.

Key               | Value                                | Example (`/api/chemical_analyses{..}`)
----------------- |--------------------------------------| ----------------------
Elements	  | “name” attribute of element(s)	 | `/?&elements=Cerium`
Minerals   	  | “name” attribute of mineral(s)	 | `/?&minerals=Zircon`
Oxides	          | “species” attribute of oxide(s)	 | `/?&oxides=Al2O3`
Subsample_ids     | 	“id” attribute of subsample	 | `/?&subsample_ids=8bd6a54d-5297-4c41-8fe3-d104bca3aff3`


# Example Calls
`GET /api/chemical_analyses/?&subsample_ids=4efa8d7d-9274-4c0d-88c3-8195e2c00b8d`:
```json
{
    "count": 103,
    "next": "http://159.65.245.182/api/chemical_analyses/?page=2&subsample_ids=4efa8d7d-9274-4c0d-88c3-8195e2c00b8d",
    "previous": null,
    "results": [
        {
            "id": "0002651a-c506-469a-a6b1-c1421e550abd",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            },
            "owner": {
                "id": "20092950-5ea9-4761-b436-99e7ef2454fb",
                "name": "PUBLICATION",
                "email": "PUBLICATION",
                "address": "",
                "city": "",
                "province": "",
                "country": "",
                "postal_code": "",
                "institution": "",
                "professional_url": null,
                "research_interests": null
            },
            "elements": [
                {
                    "id": "8e09135e-3611-4525-aea4-36893594b260",
                    "name": "Cerium",
                    "alternate_name": null,
                    "symbol": "Ce",
                    "atomic_number": 58,
                    "weight": 140.116,
                    "order_id": 69,
                    "amount": 22.67,
                    "precision": 0.02,
                    "precision_type": "REL",
                    "measurement_unit": "PPM",
                    "min_amount": 0.000222166,
                    "max_amount": 0.000231234
                },
                {
                    "id": "b917765b-a430-4bfd-ab88-4982bb24af5d",
                    "name": "Dysprosium",
                    "alternate_name": null,
                    "symbol": "Dy",
                    "atomic_number": 66,
                    "weight": 162.5,
                    "order_id": 76,
                    "amount": 265.93,
                    "precision": 0.02,
                    "precision_type": "REL",
                    "measurement_unit": "PPM",
                    "min_amount": 0.002606114,
                    "max_amount": 0.002712486
                },
                {
                    "id": "77232415-4a75-43af-b2c7-d094f3e56b02",
                    "name": "Erbium",
                    "alternate_name": null,
                    "symbol": "Er",
                    "atomic_number": 68,
                    "weight": 167.26,
                    "order_id": 77,
                    "amount": 340.83,
                    "precision": 0.02,
                    "precision_type": "REL",
                    "measurement_unit": "PPM",
                    "min_amount": 0.003340134,
                    "max_amount": 0.003476466
                },
                {
                    "id": "d51d6f7f-b00b-4d0d-8036-3c6f9c4a3d59",
                    "name": "Europium",
                    "alternate_name": null,
                    "symbol": "Eu",
                    "atomic_number": 63,
                    "weight": 151.96,
                    "order_id": 79,
                    "amount": 0.969,
                    "precision": 0.02,
                    "precision_type": "REL",
                    "measurement_unit": "PPM",
                    "min_amount": 9.4962e-06,
                    "max_amount": 9.8838e-06
                },
                {
                    "id": "4a7935ab-6352-400a-910c-b04fe712f622",
                    "name": "Gadolinium",
                    "alternate_name": null,
                    "symbol": "Gd",
                    "atomic_number": 64,
                    "weight": 157.25,
                    "order_id": 84,
                    "amount": 82.75,
                    "precision": 0.02,
                    "precision_type": "REL",
                    "measurement_unit": "PPM",
                    "min_amount": 0.00081095,
                    "max_amount": 0.00084405
                },
                {
                    "id": "b8e443c5-18b2-4d53-bebe-8274cf365d57",
                    "name": "Holmium",
                    "alternate_name": null,
                    "symbol": "Ho",
                    "atomic_number": 67,
                    "weight": 164.93,
                    "order_id": 90,
                    "amount": 85.88,
                    "precision": 0.02,
                    "precision_type": "REL",
                    "measurement_unit": "PPM",
                    "min_amount": 0.000841624,
                    "max_amount": 0.000875976
                },
                {
                    "id": "e373420e-83f6-4bca-93a0-769556145b54",
                    "name": "Lanthanum",
                    "alternate_name": null,
                    "symbol": "La",
                    "atomic_number": 57,
                    "weight": 138.905,
                    "order_id": 96,
                    "amount": 1.73,
                    "precision": 0.02,
                    "precision_type": "REL",
                    "measurement_unit": "PPM",
                    "min_amount": 1.6954e-05,
                    "max_amount": 1.7646e-05
                },
                {
                    "id": "8253aa20-0cbf-48c0-bc3a-edd74fca24a1",
                    "name": "Lutetium",
                    "alternate_name": null,
                    "symbol": "Lu",
                    "atomic_number": 71,
                    "weight": 174.967,
                    "order_id": 99,
                    "amount": 86.81,
                    "precision": 0.02,
                    "precision_type": "REL",
                    "measurement_unit": "PPM",
                    "min_amount": 0.000850738,
                    "max_amount": 0.000885462
                },
                {
                    "id": "34ecd935-36a2-40c2-8812-57a502ef0db9",
                    "name": "Neodymium",
                    "alternate_name": null,
                    "symbol": "Nd",
                    "atomic_number": 60,
                    "weight": 144.24,
                    "order_id": 107,
                    "amount": 19.94,
                    "precision": 0.02,
                    "precision_type": "REL",
                    "measurement_unit": "PPM",
                    "min_amount": 0.000195412,
                    "max_amount": 0.000203388
                },
                {
                    "id": "a36a52d9-3fd1-4afa-b894-a9d78ab774fb",
                    "name": "Praseodymium",
                    "alternate_name": null,
                    "symbol": "Pr",
                    "atomic_number": 59,
                    "weight": 140.908,
                    "order_id": 120,
                    "amount": 1.82,
                    "precision": 0.02,
                    "precision_type": "REL",
                    "measurement_unit": "PPM",
                    "min_amount": 1.7836e-05,
                    "max_amount": 1.8564e-05
                },
                {
                    "id": "813a4ce0-f09f-4315-ae9f-0a96f46c445a",
                    "name": "Samarium",
                    "alternate_name": null,
                    "symbol": "Sm",
                    "atomic_number": 62,
                    "weight": 150.36,
                    "order_id": 133,
                    "amount": 23.31,
                    "precision": 0.02,
                    "precision_type": "REL",
                    "measurement_unit": "PPM",
                    "min_amount": 0.000228438,
                    "max_amount": 0.000237762
                },
                {
                    "id": "ef4a3ffa-0147-4901-84e0-f271eece7d09",
                    "name": "Ytterbium",
                    "alternate_name": null,
                    "symbol": "Yb",
                    "atomic_number": 70,
                    "weight": 173.04,
                    "order_id": 149,
                    "amount": 575.6,
                    "precision": 0.02,
                    "precision_type": "REL",
                    "measurement_unit": "PPM",
                    "min_amount": 0.00564088,
                    "max_amount": 0.00587112
                }
            ],
            "oxides": [],
            "version": 1,
            "public_data": true,
            "reference_x": 0.0,
            "reference_y": 0.0,
            "stage_x": 0.0,
            "stage_y": 0.0,
            "analysis_method": "ICPMS",
            "where_done": "GEMOC",
            "analyst": null,
            "analysis_date": null,
            "date_precision": null,
            "description": null,
            "total": 1508.239,
            "spot_id": 200,
            "reference": null,
            "subsample": {
                "id": "4efa8d7d-9274-4c0d-88c3-8195e2c00b8d",
                "name": "SS01",
                "version": 1,
                "public_data": true,
                "sample": "6a454537-df5a-4959-95d7-9d960e30a0f2",
                "owner": "20092950-5ea9-4761-b436-99e7ef2454fb",
                "subsample_type": "fee81f48-38db-4f72-baf2-d41205934eb4"
            }
        },
```
[This analysis is followed by 19 other chemical analyses for a total of 20 items per page]

-------------

`GET /api/chemical_analyses/?fields=id,mineral&minerals=Zircon`:
```json
{
    "count": 1225,
    "next": "http://159.65.245.182/api/chemical_analyses/?fields=id%2Cmineral&minerals=Zircon&page=2",
    "previous": null,
    "results": [
        {
            "id": "0002651a-c506-469a-a6b1-c1421e550abd",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "00051c28-0f24-4d86-a8a5-d2a228f063ef",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "0018ea65-235d-438d-a46e-7e3d389ba679",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "00318d6b-1d97-47fb-81bf-2bf1129fbe5e",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "00ccf35f-f0a9-4193-a4b2-d74a11a9ac1b",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "00dfe40d-668c-425e-acfc-d1d5d861c103",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "00f6102e-8b8c-468b-869c-033876b9a76a",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "014e5a0c-ca07-4dee-80a8-3df6e2391c40",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "01c43641-a507-4e2d-8121-a9886384d3af",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "01c49093-95d7-448f-9b40-f10d4c2ddc99",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "01ff06f8-6001-4307-a3f0-f8740d26a4df",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "0228ed99-20cb-423c-b4c0-f6ed89a67a9f",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "02a22270-4b4d-4cf4-81ed-2daf026ce128",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "02c32a62-53c5-4088-aba2-4f98d713a742",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "02efa36d-91f7-4df9-90a8-b27324ba3ac4",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "02fa1839-5569-42dc-b68e-8e179c0f42cd",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "030f5cb2-77e4-4858-8354-2a002fac57d7",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "030ffb3e-66cf-4454-a53b-1d2fbbc714c2",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "0313f3cd-6915-4bbb-b70d-ef106c33243f",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        },
        {
            "id": "0341af3f-e18c-44d6-b84e-0d32d7312f3e",
            "mineral": {
                "id": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629",
                "name": "Zircon",
                "real_mineral": "cc3b1602-5ff3-4c36-8ea2-2d63efe07629"
            }
        }
    ]
}```