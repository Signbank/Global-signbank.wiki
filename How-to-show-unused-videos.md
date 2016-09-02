Over time, because of the changes in the code, changes in ways of uploading video files, manual corrections, etc. videos might become orphans that eat up disk space for no good reason. We've created a script that uses three methods to detect these orphans. This script can be activated via the view available at https://signbank.science.ru.nl/dictionary/get_unused_videos/ . The results will be ordered per method:

1. The pk does not match the idgloss.
The filename of a video contains both a reference to the video and to the idgloss, which should come from the same database entry. If not, they cannot be used by Signbank, and thus are unused for sure. This method verifies for each video filename whether it indeed comes from the same entry and lists it if not. 

2. Unusual file names.
All filenames must have the same structure, so that they can be parsed by scripts automatically. When there are problems during parsing, this must mean the filename has a non-supported format, and is added to this list.

3. Unused pks.
Glosses get deleted sometimes, but for some reason the accompanying videos have not always been removed automatically too. When a video filename contains a pk of a gloss that no longer exists, it ends up on this list.

Note: videos with non-ASCII chars also tend to show-up on the list.