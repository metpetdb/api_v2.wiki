## Getting images

### `/api/images`

Returns all images availible to the user.

Images are provided in the folowing format:
```
{
    "id": "0afc8f35-3670-47af-94cd-9ec92f669b49",
    "image": {
        "thumbnail": "http://127.0.0.1:8000/images/__sized__/c2/23/d1/7a/a4/0d/4a/d1/be/71/46/3e/65/52/96/1a/71-90A-thumbnail-100x100-70.jpg",
        "full_size": "http://127.0.0.1:8000/images/c2/23/d1/7a/a4/0d/4a/d1/be/71/46/3e/65/52/96/1a/71-90A.jpg"
    },
    "version": 0,
    "image_type": {
        "id": 5,
        "image_type": "Thin Section Scan",
        "abbreviation": "TSS",
        "comments": "Special image of entire thin section"
    },
    "collector": "Gneiss Guy",
    "owner": null,
    "public_data": true,
    "scale": 26,
    "description": null,
    "comments": [
        {
            "comment_id": "f37ee8bb-cd18-46ea-b843-b0fa6da5f7d3",
            "comment_text": "Circles show analysis spots for Hodges&Spear, 1982",
            "version": 0
        }
    ]
}
```

Images of multiple sizes `thumbnail` and `fullsize` are created
using [VersatileImageField](http://django-versatileimagefield.readthedocs.io/en/latest/overview.html).

### `/api/images/<image_id>`

A single image object can be retrieved by specifying the image id. 

```
   GET http://127.0.0.1:8000/api/images/0afc8f35-3670-47af-94cd-9ec92f669b49/
```

An image file can be retrieved through a GET to the specific image size given in `thumbnail`, `full_size`.

```
   GET http://127.0.0.1:8000/images/__sized__/c2/23/d1/7a/a4/0d/4a/d1/be/71/46/3e/65/52/96/1a/71-90A-thumbnail-100x100-70.jpg
```

```
   GET http://127.0.0.1:8000/images/c2/23/d1/7a/a4/0d/4a/d1/be/71/46/3e/65/52/96/1a/71-90A.jpg
```

Images are also returned as sub-objects to the following endpoints:
* `/api/samples`
* `/api/subsamples`
* `/api/chemical_analyses`

## Creating Multiple Images

### `/api/image_sets`

Images can be uploaded in bulk to the API via image_sets. Send a POST request to the endpoint along with the body 
```
{
    "description": "",
    "url": ""
}
```
where `description` is a meaning description of the set of images being uploaded and `url` is the location of a publicly availible zip file containing:
* the images for uploading 
* a `.xls` file conforming to [this template](http://wiki.cs.rpi.edu/trac/metpetdb/attachment/wiki/HowToUploadData/ImageTemplate.xls). Documentation for each header is [outlined here](http://wiki.cs.rpi.edu/trac/metpetdb/wiki/ImageObject).



From each image provided, images of multiple sizes are created 
using [VersatileImageField](http://django-versatileimagefield.readthedocs.io/en/latest/overview.html); one for thumbnail and another for full-size.

```
{
    "id": "a700ed8c-7c23-4e0e-8c15-93d6f7a3b85b",
    "description": "test moosilauke 95",
    "url": "https://www.dropbox.com/sh/notarealurlthiswontwork?dl=0",
    "images": [
        {
            "id": "063d439f-0cb2-4044-99ab-d2dcc3dd1768",
            "image": {
                "thumbnail": "http://127.0.0.1:8000/images/__sized__/42/55/7e/3d/d5/57/43/fa/95/cb/c5/a5/7d/9f/83/72/71-90A-thumbnail-100x100-70.jpg",
                "full_size": "http://127.0.0.1:8000/images/42/55/7e/3d/d5/57/43/fa/95/cb/c5/a5/7d/9f/83/72/71-90A.jpg"
            },
            "version": 0,
            "image_type": {
                "id": 5,
                "image_type": "Thin Section Scan",
                "abbreviation": "TSS",
                "comments": "Special image of entire thin section"
            },
            "collector": "Gneiss Guy",
            "owner": null,
            "public_data": true,
            "scale": 26,
            "description": null,
            "comments": [
                {
                    "comment_id": "a44c8ef6-5438-45ec-88f6-3e17e1e62175",
                    "comment_text": "Circles show analysis spots for Hodges&Spear, 1982",
                    "version": 0
                }
            ]
        },
        {
            "id": "4243302e-c890-4962-a0cb-971b4fb38953",
            "image": {
                "thumbnail": "http://127.0.0.1:8000/images/__sized__/cb/47/37/9d/a9/07/4a/f1/b6/0e/ea/21/ef/de/c5/5f/71-80D_img1-thumbnail-100x100-70.JPG",
                "full_size": "http://127.0.0.1:8000/images/cb/47/37/9d/a9/07/4a/f1/b6/0e/ea/21/ef/de/c5/5f/71-80D_img1.JPG"
            },
            "version": 0,
            "image_type": {
                "id": 6,
                "image_type": "Photomicrograph-Transmitted Plane Polarized",
                "abbreviation": "TPPL",
                "comments": null
            },
            "collector": "Gneiss Guy",
            "owner": null,
            "public_data": true,
            "scale": null,
            "description": null,
            "comments": []
        },
        {
            "id": "6f6ca610-a5ef-4ece-8a1a-39d4c9d83b88",
            "image": {
                "thumbnail": "http://127.0.0.1:8000/images/__sized__/ea/37/06/62/6e/a7/45/22/94/5d/87/da/45/95/b6/a9/71-92D-thumbnail-100x100-70.jpg",
                "full_size": "http://127.0.0.1:8000/images/ea/37/06/62/6e/a7/45/22/94/5d/87/da/45/95/b6/a9/71-92D.jpg"
            },
            "version": 0,
            "image_type": {
                "id": 5,
                "image_type": "Thin Section Scan",
                "abbreviation": "TSS",
                "comments": "Special image of entire thin section"
            },
            "collector": "Gneiss Guy",
            "owner": null,
            "public_data": true,
            "scale": 26,
            "description": null,
            "comments": [
                {
                    "comment_id": "b894514b-909b-495a-9f46-9e237d03966b",
                    "comment_text": "Circles show analysis spots for Hodges&Spear, 1982",
                    "version": 0
                }
            ]
        },
        {
            "id": "76f1e118-dcbb-4067-a76f-9fb146234eaa",
            "image": {
                "thumbnail": "http://127.0.0.1:8000/images/__sized__/35/2c/7f/a8/6a/d4/47/6d/99/1d/e7/a7/05/9c/a9/3c/71-78B_img1-thumbnail-100x100-70.JPG",
                "full_size": "http://127.0.0.1:8000/images/35/2c/7f/a8/6a/d4/47/6d/99/1d/e7/a7/05/9c/a9/3c/71-78B_img1.JPG"
            },
            "version": 0,
            "image_type": {
                "id": 6,
                "image_type": "Photomicrograph-Transmitted Plane Polarized",
                "abbreviation": "TPPL",
                "comments": null
            },
            "collector": "",
            "owner": null,
            "public_data": true,
            "scale": null,
            "description": null,
            "comments": []
        }
    ]
}
```
 
# Customizations

 Image files are stored locally in the media_root directory. The media_root and image sizes are configurable in settings.py in the MEDIA_ROOT and VERSATILEIMAGEFIELD_RENDITION_KEY_SETS respectively.