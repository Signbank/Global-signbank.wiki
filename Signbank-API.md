A. Read-only data retrieval
===========================

### `dictionary/package/`

This returns a zipfile of images and videos, to be used in sign language software (originally designed to be used with video annotation software ELAN). If you set the `since_timestamp` parameter, you will only get all glosses that have been created or updated after that particular second, so you don't have to download the whole collection each time you want an up to date set of Signbank videos. 

Example usage:
` [todo] `

Input
* `dataset_name=<acronym>`
* `extended_fields=true`
* `since_timestamp`: optional (Unix epoch format, 1 january 2024 will be 1704067200). Limits the glosses to everything created or updated after this second.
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

This provides the full sets of fields for a dataset. The fields are essentially those available in `Import CSV Update Glosses`

Input:
* `datasetid`: the dataset ID is required to provide the language based fields, Annotation, Lemma, Senses, which are available for the translation languages of the dataset. If the user does not have access to the dataset, it defaults to NGT (dataset ID 5).

Example usage:
`/dictionary/get_fields_data/5/`

Based on the request, the LANGUAGE_CODE set to 'nl' or one of the other interface languages yields results in that language.
Here it is shown for English ('en').

Example output:

```json
{
  "fields": [
    "Lemma ID Gloss: Dutch",
    "Lemma ID Gloss: English",
    "Annotation ID Gloss: Dutch",
    "Annotation ID Gloss: English",
    "Senses: Dutch",
    "Senses: English",
    "Link",
    "Video",
    "Annotation Instructions",
    "Word Class",
    "Handedness",
    "Strong Hand",
    "Weak Hand",
    "Handshape Change",
    "Relation Between Articulators",
    "Location",
    "Relative Orientation: Movement",
    "Relative Orientation: Location",
    "Orientation Change",
    "Contact Type",
    "Movement Shape",
    "Movement Direction",
    "Virtual Object",
    "Phonology Other",
    "Mouth Gesture",
    "Mouthing",
    "Phonetic Variation",
    "Repeated Movement",
    "Alternating Movement",
    "Strong Hand Letter",
    "Strong Hand Number",
    "Weak Hand Letter",
    "Weak Hand Number",
    "Weak Drop",
    "Weak Prop",
    "Semantic Field",
    "Derivation History",
    "Named Entity",
    "Valence",
    "Iconic Image",
    "Concepticon Concept Set",
    "In The Web Dictionary",
    "Is This A Proposed New Sign?",
    "Exclude From Ecv"
  ]
}
```

---

### `dictionary/get_gloss_data/<datasetid>/<glossid>/`

This gives you detailed information on particular gloss. It returns the non-empty fields for the available fields as described above. If the user is not logged in, or the requested gloss is not in the Web dictionary, fewer fields are returned.

Example usage: `/dictionary/get_gloss_data/5/4681/`

Based on the request, the LANGUAGE_CODE set to 'nl' or one of the other interface languages yields results in that language.
Here it is shown for English ('en').

Example output: 

```json
{
  "4681": {
    "Lemma ID Gloss: Dutch": "OLIFANT",
    "Annotation ID Gloss: Dutch": "OLIFANT",
    "Annotation ID Gloss: English": "ELEPHANT",
    "Senses: Dutch": {
      "1": "olifant"
    },
    "Handedness": "1",
    "Strong Hand": "C",
    "Location": "Nose",
    "In The Web Dictionary": "True",
    "Is This A Proposed New Sign?": "False",
    "Exclude From Ecv": "False",
    "Relative Orientation: Movement": "Ulnar",
    "Repeated Movement": "False",
    "Alternating Movement": "False",
    "Movement Shape": "Motivated shape",
    "Movement Direction": "Downwards",
    "Semantic Field": "Animal",
    "Link": "https://signbank.cls.ru.nl//dictionary/gloss/4681",
    "Video": "https://signbank.cls.ru.nl//dictionary/protected_media/glossvideo/NGT/OL/OLIFANT-4681.mp4"
  }
}
```


B. Updating data
================

### Update a gloss

Example usage:

`https://signbank.cls.ru.nl/dictionary/api_update_gloss/[datasetid]/[glossid]`

The request header should contain

`'Authorization': 'Bearer [API key]'`

The request body may contain (omit non-updated or empty fields):

```
data= {
   "Annotation Instructions": ,
   "Word Class": ,
   "Handedness": ,
   "Strong Hand": ,
   "Weak Hand": ,
   "Handshape Change": ,
   "Relation Between Articulators": ,
   "Location": ,
   "Contact Type": ,
   "Movement Shape": ,
   "Movement Direction": ,
   "Repeated Movement": ,
   "Alternating Movement": ,
   "Relative Orientation: Movement": ,
   "Relative Orientation: Location": ,
   "Orientation Change": ,
   "Virtual Object": ,
   "Phonology Other": ,
   "Mouth Gesture": ,
   "Mouthing": ,
   "Phonetic Variation": ,
   "Strong Hand Letter": ,
   "Strong Hand Number": ,
   "Weak Hand Letter": ,
   "Weak Hand Number": ,
   "Weak Drop": ,
   "Weak Prop": ,
   "Semantic Field": ,
   "Derivation History": ,
   "Named Entity": ,
   "Valence": ,
   "Iconic Image": ,
   "Concepticon Concept Set": ,
   "In The Web Dictionary": ,
   "Is This A Proposed New Sign?": ,
   "Exclude From Ecv": ,
   "senses": 
   '{
       "en": [["sense 1 word 1", "sense 1 word 2"],["sense 2 word 1"]], 
       "nl":[["sense 1 word 1"],["sense 2 word 1", "sense 2 word 1"]]
    }'
}
```
Between languages the number of senses given must be the same, but the number of words in a sense can differ

### Upload a zipped videos file

1. `/dictionary/upload_zipped_videos_folder_json/<datasetid>/?file=https://<domainip>/~<username>/path/to/zipfile.zip`

This url uploads and unzips the file to the `import_videos` folder. 

Input:
* `datasetid`: the dataset ID is required to provide the language based fields, Annotation, Lemma, Senses, which are available for the translation languages of the dataset. You must be in Group `DatasetManager` for the dataset. If the user does not have access to the dataset, it defaults to NGT (dataset ID 5).
* `file`: The file path needs to include an IP address from the other computer.

The zip file archive has the structure `<dataset_acronym>/<language_code_3char>/<annotation_text>.mp4`. For dataset NGT, this looks like `NGT/nld/OLIFANT.mp4`, and for an English language, this looks like: `ASL/eng/FINGERSPELLING.mp4`. The videos need to be in mp4 format. It is recommended to use the English gloss annotation for languages with UTF-8 characters or symbols because of file naming and storage. For example, right-to-left languages flip the order of the extension to the left. Because Signbank is multilingual, not using English in these cases may not work as expected because all the files are stored in the same file system, albeit in separate folders.

Example usage:

`/dictionary/upload_zipped_videos_folder_json/1/?file=https://websites.of.clst.users/~susanodd/tst_videos.zip`

Example output:

```json
{
  "filename": "tst_videos.zip",
  "unzippedvideos": {
    "nld": [
      "STOMP-B.mp4",
      "POMPOEN-A.mp4"
    ],
    "eng": []
  }
}
```

---

### Import the videos that are in the uploaded zip file

2. `/dictionary/upload_videos_to_glosses/<datasetid>`

This url imports the video files it finds for the dataset in the `import_videos` folder into the corresponding glosses.
If a video for the gloss already exists, it is overwritten.

Input: 
* `datasetid`: You must be in Group `DatasetManager` for the dataset.

Example usage: `dictionary/upload_videos_to_glosses/1`

Example output:
```json
{
  "import_videos_status": [
    {
      "import_videos/tstMH/nld/STOMP-B.mp4": {
        "gloss": "42090",
        "videofile": "STOMP-B.mp4",
        "Video": "https://signbank-dev.cls.ru.nl//dictionary/protected_media/glossvideo/tstMH/ST/STOMP-42090.mp4",
        "status": "Success",
        "errors": ""
      }
    },
    {
      "import_videos/tstMH/nld/POMPOEN-A.mp4": {
        "gloss": "42087",
        "videofile": "POMPOEN-A.mp4",
        "Video": "https://signbank-dev.cls.ru.nl//dictionary/protected_media/glossvideo/tstMH/PO/POMPOEN-42087.mp4",
        "status": "Success",
        "errors": ""
      }
    }
  ]
}
```


Here, the keys are the import pathnames from the previous url (the ones in the import_videos folder that were unzipped), plus details of the result, gloss ID, filename, link to new video, status. After executing this command, the video files have been deleted from `import_videos`.

---
# Creating a Gloss Entry via the api_create_gloss Endpoint
This guide demonstrates how to create a gloss entry in the Signbank database using the /dictionary/api_create_gloss/<datasetid> endpoint.

### Data Preparation
First, you need to set up your data dictionary. This dictionary should include all the necessary information about the gloss you wish to add:
```
data = {
    'Dataset': 'NGT',
    'Lemma ID Gloss (Dutch)': 'glos',
    'Lemma ID Gloss (English)': 'glos_engels',
    'Annotation ID Gloss (Dutch)': 'glos',
    'Annotation ID Gloss (English)': 'glos_engels',
    'Senses (Dutch)': 'senses',
    'Senses (English)': 'senses_engels',
    'Handedness': 'Handeness',
    'Strong Hand': 'strongHand',
    'Weak Hand': 'weakHand',
    'Handshape Change': 'handshapeChange',
    'Relation Between Articulators': 'RelationArticulators',
    'Location': 'handLocation',
    'Relative Orientation: Movement': 'relativeOrienationMovement',
    'Relative Orientation: Location': 'relativeOrienationLocation',
    'Orientation Change': 'orientationChange',
    'Contact Type': 'contactType',
    'Movement Shape': 'MovementShape',
    'Movement Direction': 'MovementDirection',
    'Virtual Object': 'virtualObject',
    'Phonology Other': 'phonologyOther',
    'Mouth Gesture': 'mouthGesture',
    'Mouthing': 'mouthing',
    'Phonetic Variation': 'phoneticVariation',
    'Repeated Movement': 'repeatedMovement',
    'Alternating Movement': 'alternatingMovement',
    'Semantic Field': 'semanticField',
}
```

### Sending the POST Request
With the data dictionary prepared, send a POST request to the specified endpoint. You'll need to include your session and CSRF token for authentication:

```
url = "https://signbank.cls.ru.nl/dictionary/api_create_gloss/5/"
cookies = {
    'cookie_notification': 'functional',
    'cookies_consent': '-1',
    'sessionid': 'your_session_id',
    'csrftoken': 'your_csrf_token',
}

response = requests.post(url, cookies=cookies, data=data)
```

### Ajax call setup in javascript

Here is the setup of an AJAX call on signbank-dev in javascript, where you fill in the dataset ID, your token, and the data:

```javascript
     $.ajax({
        url : 'https://signbank-dev.cls.ru.nl//dictionary/api_create_gloss/<datasetid>/',
        type: 'POST',
        headers: { 'Authorization': 'Bearer <SignbankToken>',
                   'Content-Type': 'application/json',
                   'Accept-Language': 'en' },
        data: JSON.stringify(data),
        dataType: "json",
        success : show_creation_results
     });
```

Here is an example of the JSON data, observe that the Senses are per language, as a list of lists:

```
var data = {
    "Dataset":"tstMH",
    "Lemma ID Gloss (Dutch)":"ROOD-STAAN",
    "Annotation ID Gloss (Dutch)":"ROOD-STAAN",
    "Senses (Dutch)":"[['debit bij bankrekening']]",
    "Lemma ID Gloss (English)":"IN-THE-RED",
    "Annotation ID Gloss (English)":"IN-THE-RED",
    "Senses (English)":"[['negative bank balance']]"
};
```

Here is the above AJAX call for the test dataset using your token:

```javascript
     $.ajax({
        url : 'https://signbank-dev.cls.ru.nl//dictionary/api_create_gloss/1/',
        type: 'POST',
        headers: { 'Authorization': 'Bearer XXXXXXXXXXXXXXXX',
                   'Content-Type': 'application/json',
                   'Accept-Language': 'en' },
        data: JSON.stringify(data),
        dataType: "json",
        success : show_creation_results
     });
```

Here is the JSON output:

```json
{"glossid":"47962","errors":[],"createstatus":"Success"}
```

If we try to create the same gloss again, we get error messages:

```json
{"errors":[
     "Lemma translation for Nederlands already exists.",
     "Lemma translation for Engels already exists.",
     "This annotation already exists for language Nederlands: ROOD-STAAN",
     "This annotation already exists for language Engels: IN-THE-RED"
    ],
 "createstatus":"Failed",
 "glossid":""}
```

Here is an example of the JSON data for creating another gloss, this time in Dutch:

```
var data = {
    "Dataset":"tstMH",
    "Lemma-ID-Glos (Nederlands)":"ROZEMARIJN",
    "Annotatie-ID-Glos (Nederlands)":"ROZEMARIJN",
    "Lemma-ID-Glos (Engels)":"ROSEMARY",
    "Annotatie-ID-Glos (Engels)":"ROSEMARY"
};
```

Here is the above AJAX call for the test dataset using your token, setting the language to Dutch:

```javascript
     $.ajax({
        url : 'https://signbank-dev.cls.ru.nl//dictionary/api_create_gloss/1/',
        type: 'POST',
        headers: { 'Authorization': 'Bearer XXXXXXXXXXXXXXXX',
                   'Content-Type': 'application/json',
                   'Accept-Language': 'nl' },
        data: JSON.stringify(data),
        dataType: "json",
        success : show_creation_results
     });
```

Here is the JSON output:

```json
{"glossid":"47963","errors":[],"createstatus":"Success"}
```

Once again, if we try to create the same gloss again, now we get error messages in Dutch:

```json
{"errors":[
     "Lemma-ID-Glos (Nederlands) bestaat al.",
     "Lemma-ID-Glos (Engels) bestaat al.",
     "Annotatie-ID-Glos (Nederlands) bestaat al: ROZEMARIJN",
     "Annotatie-ID-Glos (Engels) bestaat al: ROSEMARY"
    ],
 "createstatus":"Failed",
 "glossid":""}
```
