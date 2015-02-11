This manual assumes you have a [Ponyland](http://ponyland.science.ru.nl) account. If you don't have one, please contact [Wessel](http://ponyland.science.ru.nl/wiki:ponyland:admin).

### Step 1. Put the files on Ponyland

Location: /www/signbank/live/writable/import_videos

The easiest way to do this is probably [SFTP](http://ponyland.science.ru.nl/wiki:ponyland:sftp). If the instructions on that page are not sufficient, let [Wessel](http://ponyland.science.ru.nl/wiki:ponyland:admin) know, and he will add more details. For now, just remember:

* To use port 22 (the SSH-port, if that means anything to you).
* That you need to be in the wwwsignbank user group to get access to /www/signbank/ . Feel free to ask [Wessel](http://ponyland.science.ru.nl/wiki:ponyland:admin) . 
* That the filenames, at least before the extension, need to be exactly the same as the glosses in Signbank.

### Step 2. Move the videos into Signbank 

Command: http://signbank.science.ru.nl/dictionary/import_videos/ (works from your browser)

If you get 'permission denied', the webserver doesn't have rights to move your files. You can change the permissions in your FTP tool.

Video files that already exist will be overwritten.

Uploading stops when a mismatch between file name and existing glosses is encountered. After this mismatch is resolved, uploading can be restarted to process the remaining files.

Video files that are correctly uploaded will be moved to ../glossvideo, where they are sorted in subdirectories by the first two characters of the gloss (../glossvideo/AA, ../glossvideo/AB, etc.). As with uploading in the Edit Sign page, videos are suffixed with the numerical ID of the lexical entry (e.g. AANKLEDEN-A-384.mp4).