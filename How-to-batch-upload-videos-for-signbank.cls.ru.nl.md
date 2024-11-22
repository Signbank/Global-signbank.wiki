The API offers to upload a zipped file folder containing videos with the contents of the folder as described below.

There is also a interactive page where you can upload a zip file and process the videos with preview, found under Manage Datasets -> Manage Media

This manual assumes you have a [Ponyland](http://ponyland.science.ru.nl) account. If you don't have one, please contact Onno, who will have Wessel create one for you.

### Step 1. Put the files on Ponyland

The easiest way to do this is probably [SFTP](http://ponyland.science.ru.nl/wiki:ponyland:sftp). If the instructions on that page are not sufficient, let [Wessel](http://ponyland.science.ru.nl/wiki:ponyland:admin) know, and he will add more details. For now, just remember:

* To use port 22 (the SSH-port, if that means anything to you).
* That you need to be in the wwwsignbank user group to get access to /www/signbank/ . Feel free to ask [Wessel](http://ponyland.science.ru.nl/wiki:ponyland:admin) . 

Base location to upload to: /var/www/signbank/writable/import_videos

Then:
1. If necessary, create a folder with a name equal to the dataset name you want video to be added to.
2. In this folder, create (if necessary) a folder equal to a three letter language code of the dataset at hand.
3. In the folders with a three letter language code as name all media file are imported.
    
E.g. view the following folder structure: ```<base location>/NGT/eng/HOUSE.mp4```
     
where 'NGT' is the name of a dataset and 'eng' is the three letter language code of English which is one of the dataset languages of the dataset 'NGT'.


### Step 2. Move the videos into Signbank 

Command: http://signbank.science.ru.nl/dictionary/import_videos/ (works from your browser)

If you get 'permission denied', the webserver doesn't have rights to move your files. You can change the permissions in your FTP tool.

Video files that already exist will be overwritten.

Uploading stops when a mismatch between file name and existing glosses is encountered. After this mismatch is resolved, uploading can be restarted to process the remaining files.

Video files that are correctly uploaded will be moved to ../glossvideo, where they are sorted in subdirectories by the first two characters of the gloss (../glossvideo/AA, ../glossvideo/AB, etc.). As with uploading in the Edit Sign page, videos are suffixed with the numerical ID of the lexical entry (e.g. AANKLEDEN-A-384.mp4).