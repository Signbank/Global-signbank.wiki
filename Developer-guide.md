This is the developer guide for the Dutch fork of Signbank. It was forked from the original version for Australian sign language, developed by Steve Cassidy on Bitbucket. Because other sign language researchers might be interested in making their own fork, either based on our version or on some other, we've created this overview of things that might be handy to know for new Signbank developers. We will assume that you are using an up-to-date fork of the Dutch version, but a lot of stuff here will carry over to other versions.

Getting started
---------------

### With Django
If you know Python, but are new to Django, we highly encourage you to go through the Django tutorial https://docs.djangoproject.com/en/1.8/intro/tutorial01/ . It's really well written, you'll love it.

### With Signbank
Signbank differs in a few ways from typical Django projects:
* Signbank uses multiple settings files: a base.py settings file for Django related settings, and a develop.py settings file for Signbank related settings. Other files, like production.py, do not seem to be used (and are not needed either, because at the time of writing we are still in the development phase).
* There is no manage.py file in the bin folder. Instead, we use develop.py.
* Most of the important work is being done in the dictionary folder. This is where all signs and sign operations are defined.
* For the layout, Bootstrap is used. In some places, there is both a _templates_ and a _bootstrap_templates_ folder (same with css); pick the bootstrap one.
* Various field choices (https://docs.djangoproject.com/en/1.8/ref/models/fields/#django.db.models.Field.choices) are not static, but dynamically read from a Django database, and editable in the Django admin. See https://github.com/Woseseltops/signbank/wiki/How-to-add-new-field-choices-to-Signbank .

Adjusting models
----------------

When creating a fork, chances are the first thing you'll change is the gloss model; every research community will have a different take on the description of signs. However, changing models with an existing database is not the easiest thing to do in Django, in particular in the older version of Django that Signbank is still using. These are the steps:

1. Make a local copy of Signbank
2. bin/development.py migrate --fake
3. bin/development.py schemamigration dictionary --auto
4. bin/development.py migrate dictionary

This assumes you do have all migration files. If not, see https://github.com/Woseseltops/signbank/wiki/What-to-do-with-missing-migration-files .

Locales
-------

Signbank uses the regular Django locale system. A few remarks:
* If logged in, the user preference is saved in the user profile. For example, if a user picks Dutch while logged in, and then logs in on another machine that is using English, Signbank will automatically switch to Dutch. However, these user profiles sometimes only seem to work after they've been added manually in the Django admin at least once.
* Django does not seem to actually change the language when running Signbank locally with runserver. 

Also see https://github.com/Woseseltops/signbank/wiki/How-to-translate-texts-for-Signbank .

Apache and caching
------------------

Signbank is used and developed together with Apache. Apache caches all Python scripts and modules, and thus will not be aware of chances to the code until it is restarted. This is problematic, because on the machine where Signbank is running we do not have enough rights to restart Apache. The solution is to 'touch' the wsgi.py file, which updates its modification date, and this way apparently makes Apache realize it should reload all Python scripts and modules. We even made a view to do this: http://signbank.science.ru.nl/reload_signbank/

Code tidiness
--------------

The Dutch Signbank project (and probably most other forks as well) has two unfortunate properties:
* When we forked it from the Australian version, we didn't use all of its features. However, various parts of these features are still present in the code, because we either (1) are not sure if removing them is completely harmless to the parts of Signbank that we do use, or (2) don't want to remove, in case we later realize we need them.
* We constantly expand it with new features we initially did not know we wanted.

Most programmers will know that these two properties are a recipe for untidy code. We are constantly refactoring to fix this, but at the time of writing there are still areas in the code base that could be done better.