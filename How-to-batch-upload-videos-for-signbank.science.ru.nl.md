This manual assumes you have a [Ponyland](http://ponyland.science.ru.nl) account. If you don't have one, please contact [Wessel](http://ponyland.science.ru.nl/wiki:ponyland:admin).

### Step 1. Put the files somewhere on Ponyland.

The easiest way to do this is probably [SFTP](http://ponyland.science.ru.nl/wiki:ponyland:sftp). If the instructions on that page are not sufficient, let [Wessel](http://ponyland.science.ru.nl/wiki:ponyland:admin) know, and he will add more details. For now, just remember:

* To use port 22 (the SSH-port, if that means anything to you).
* That if you need a lot of space, /vol/tensusers and /sign2/ might be disks you want to use.
* That the filenames, at least before the extension, need to be exactly the same as the glosses in Signbank.
* That subfolders are not supported (yet?).

### Step 2. Move the videos into Signbank with the videofolder_to_signbank.py script.

For this you need to log in with [SSH](http://ponyland.science.ru.nl/wiki:ponyland:login). Again, if more instructions on how to do this are needed, contact [Wessel](http://ponyland.science.ru.nl/wiki:ponyland:admin). Once in, run this command:

`videofolder_to_signbank.py /path/to/videofolder`

Replace /path/to/video with the folder where you uploaded your videos. That's it! If you made no mistakes with filenames, your videos are now available online.

Note: this assumes the videofolder_to_signbank.py script has been added to your .bashrc file, so you can use it as a system-wide command. If not, the script currently lives at `/www/signbank/live/repo/signbank/tools`.