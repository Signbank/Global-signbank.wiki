**Read-only data retrieval**

`dictionary/package/`

The returns a zipped archive of json files for a dataset:
* `glosses.json`
* `image_urls.json`
* `video_urls.json`

`dictionary/get_fields_data/(?P<datasetid>.*)/`

This has the dataset ID coded into the url. The url does not take parameters.
If the user is logged in, the full set of fields for a gloss is provided.
The dataset ID is needed to provide the language based fields, Annotation, Lemma, Senses, which are available for the translation languages of the dataset.
If the user does not have access to the dataset, it defaults to NGT.


`dictionary/get_fields_data/(?P<datasetid>.*)/(?P<glossid>.*)/`

