A. Read-only data retrieval
===========================

### `dictionary/package/`

This returns a zipfile of images and videos, to be used in sign language software (originally designed to be used with video annotation software ELAN).

Example usage:
` [todo] `

Input
* `dataset_name=<acronym>`
* `extended_fields=true`
* `since_timestamp` (Unix epoch format, 1 january 2024 will be 1704067200)
* `small_videos`  (currently ignored)

Output: a downloadable zip, containing:
* `glosses.json`
* `image_urls.json`
* `video_urls.json`

---

### `dictionary/info/`

[todo: description] This url yields json. This url retrieves the names (acronyms) of available datasets.

Example usage `[todo]`

Input
* [todo]

Output:
* [todo]

Example output:
``[todo]``

---

### `dictionary/get_fields_data/<datasetid>/`

This url yields json.
This has the dataset ID coded into the url. The url does not take parameters.
If the user is logged in, the full set of fields for a gloss is provided.
The dataset ID is needed to provide the language based fields, Annotation, Lemma, Senses, which are available for the translation languages of the dataset.
If the user does not have access to the dataset, it defaults to NGT (dataset ID 5).
The fields are essentially those available in `Import CSV Update Glosses`

Example:
`/dictionary/get_fields_data/5/`

For a logged in user, this yields json:

`{`
  `"fields": [`
    `"Lemma ID Gloss: Dutch",`
    `"Lemma ID Gloss: English",`
    `"Annotation ID Gloss: Dutch",`
    `"Annotation ID Gloss: English",`
    `"Senses: Dutch",`
    `"Senses: English",`
    `"Link",`
    `"Video",`
    `"Annotation Instructions",`
    `"Word Class",`
    `"Handedness",`
    `"Strong Hand",`
    `"Weak Hand",`
    `"Handshape Change",`
    `"Relation Between Articulators",`
    `"Location",`
    `"Relative Orientation: Movement",`
    `"Relative Orientation: Location",`
    `"Orientation Change",`
    `"Contact Type",`
    `"Movement Shape",`
    `"Movement Direction",`
    `"Virtual Object",`
    `"Phonology Other",`
    `"Mouth Gesture",`
    `"Mouthing",`
    `"Phonetic Variation",`
    `"Repeated Movement",`
    `"Alternating Movement",`
    `"Strong Hand Letter",`
    `"Strong Hand Number",`
    `"Weak Hand Letter",`
    `"Weak Hand Number",`
    `"Weak Drop",`
    `"Weak Prop",`
    `"Semantic Field",`
    `"Derivation History",`
    `"Named Entity",`
    `"Valence",`
    `"Iconic Image",`
    `"Concepticon Concept Set",`
    `"In The Web Dictionary",`
    `"Is This A Proposed New Sign?",`
    `"Exclude From Ecv"`
  `]`
`}`

---

### `dictionary/get_gloss_data/<datasetid>/<glossid>/`

This gives you detailed information on particular gloss.

Example usage: `/dictionary/get_gloss_data/5/4681/`

This url yields json.
As above, but the gloss ID is also provided.
This returns the non-empty fields for the available fields as described above.
Likewise, if the user is not logged in, or the requested gloss is not in the Web dictionary, the fewer fields are returned.

Example output: 

``{`
  `"4681": {`
    `"Lemma ID Gloss: Dutch": "OLIFANT",`
    `"Annotation ID Gloss: Dutch": "OLIFANT",`
    `"Annotation ID Gloss: English": "ELEPHANT",`
    `"Senses: Dutch": {`
      `"1": "olifant"`
    `},`
    `"Handedness": "1",`
    `"Strong Hand": "C",`
    `"Location": "Nose",`
    `"In The Web Dictionary": "True",`
    `"Is This A Proposed New Sign?": "False",`
    `"Exclude From Ecv": "False",`
    `"Relative Orientation: Movement": "Ulnar",`
    `"Repeated Movement": "False",`
    `"Alternating Movement": "False",`
    `"Movement Shape": "Motivated shape",`
    `"Movement Direction": "Downwards",`
    `"Semantic Field": "Animal",`
    `"Link": "https://signbank.cls.ru.nl//dictionary/gloss/4681",`
    `"Video": "https://signbank.cls.ru.nl//dictionary/protected_media/glossvideo/NGT/OL/OLIFANT-4681.mp4"`
  `}`
`}`


B. Updating data
================

For the two zip archive import commands, you must be in Group `DatasetManager` for the dataset.

* `/dictionary/upload_zipped_videos_folder_json/<datasetid>/?file=https://<domainip>/~<username>/path/to/zipfile.zip`

This url uploads and unzips the file to the `import_videos` folder.
The file path needs to include an IP address from the other computer.

The zip file archive has the structure:
`<dataset_acronym>/<language_code_3char>/<annotation_text>.mp4`

For dataset NGT, this looks like:
`NGT/nld/OLIFANT.mp4`

For an English language, this looks like:
`ASL/eng/FINGERSPELLING.mp4`

The videos need to be in mp4 format.

It is recommended to use the English gloss annotation for languages with UTF-8 characters or symbols because of file naming and storage. For example, right-to-left languages flip the order of the extension to the left. Because Signbank is multilingual, not using English in these cases may not work as expected because all the files are stored in the same file system, albeit in separate folders.

After the url command (with a fake last bit):

`/dictionary/upload_zipped_videos_folder_json/1/?file=https://websites.of.clst.users/~susanodd/tst_videos.zip`

The resulting json looks like this:

`{`
  `"filename": "tst_videos.zip",`
  `"unzippedvideos": {`
    `"nld": [`
      `"STOMP-B.mp4",`
      `"POMPOEN-A.mp4"`
    `],`
    `"eng": []`
  `}`
`}`

* `/dictionary/upload_videos_to_glosses/<datasetid>`

This url imports the video files it finds for the dataset in the `import_videos` folder into the corresponding glosses.
If a video for the gloss already exists, it is overwritten.

For uploading to glosses for test dataset tstMH on the development server, the resulting json looks like this:

`dictionary/upload_videos_to_glosses/1`

`{`
  `"import_videos_status": [`
    `{`
      `"import_videos/tstMH/nld/STOMP-B.mp4": {`
        `"gloss": "42090",`
        `"videofile": "STOMP-B.mp4",`
        `"Video": "https://signbank-dev.cls.ru.nl//dictionary/protected_media/glossvideo/tstMH/ST/STOMP-42090.mp4",`
        `"status": "Success",`
        `"errors": ""`
      `}`
    `},`
    `{`
      `"import_videos/tstMH/nld/POMPOEN-A.mp4": {`
        `"gloss": "42087",`
        `"videofile": "POMPOEN-A.mp4",`
        `"Video": "https://signbank-dev.cls.ru.nl//dictionary/protected_media/glossvideo/tstMH/PO/POMPOEN-42087.mp4",`
        `"status": "Success",`
        `"errors": ""`
      `}`
    `}`
  `]`
`}`


Here, the keys are the import pathnames from the previous url (the ones in the import_videos folder that were unzipped), plus details of the result, gloss ID, filename, link to new video, status.
After executing this command, the video files have been deleted from `import_videos`.

