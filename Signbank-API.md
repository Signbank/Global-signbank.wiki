**Read-only data retrieval**

1. `dictionary/package/`

This url returns a zipped archive of json files for a dataset:
* `glosses.json`
* `image_urls.json`
* `video_urls.json`

The url accepts the following arguments:
* `dataset_name`   (acronym)
* `extended_fields`  (Boolean)
* `since_timestamp`
* `small_videos`  (currently unavailable)


2. `dictionary/info/`

This url yields json. This url retrieves the names (acronyms) of available datasets.


3. `dictionary/get_fields_data/<datasetid>/`

This url yields json.
This has the dataset ID coded into the url. The url does not take parameters.
If the user is logged in, the full set of fields for a gloss is provided.
The dataset ID is needed to provide the language based fields, Annotation, Lemma, Senses, which are available for the translation languages of the dataset.
If the user does not have access to the dataset, it defaults to NGT (dataset ID 5).
The fields are essentially those available in `Import CSV Update Glosses`

4. `dictionary/get_gloss_data/<datasetid>/<glossid>/`

This url yields json.
As above, but the gloss ID is also provided.
This returns the non-empty fields for the available fields as described above.
Likewise, if the user is not logged in, or the requested gloss is not in the Web dictionary, the fewer fields are returned.



**Updating data**

* `/dictionary/upload_zipped_videos_folder_json/5/?file=file:///path/to/zipfile.zip`

This url uploads and unzips the file to the `imported_videos` folder

(not deployed yet)

(under construction)
