This is the developer guide for the Dutch fork of Signbank. It was forked from the original version for Australian sign language, developed by Steve Cassidy on Bitbucket. Because other sign language researchers might be interested in making their own fork, either based on our version or on some other, we've created this overview of things that might be handy to know for new Signbank developers. We will assume that you are using an up-to-date fork of the Dutch version, but a lot of stuff here will carry over to other versions.

Getting started
---------------

### With Django
If you know Python, but are new to Django, we highly encourage you to go through the Django tutorial https://docs.djangoproject.com/en/1.8/intro/tutorial01/ . It's really well written, you'll love it.

### With Signbank
Signbank differs in a few ways from typical Django projects:
* There is no manage.py file in the bin folder. Instead, we use develop.py.
* Most of the important work is being done in the dictionary folder. This is where all signs and sign operations are defined.
* For the layout, Bootstrap is used.
* Various field choices (https://docs.djangoproject.com/en/1.8/ref/models/fields/#django.db.models.Field.choices) are not static, but dynamically read from a Django database, and editable in the Django admin. See https://github.com/Woseseltops/signbank/wiki/How-to-add-new-field-choices-to-Signbank .
* We have one basic settings file, and then in the folder settings/server_specific a number of files with settings for specific installations. You can configure which one is used in the settings/server_specific/__init__.py file. You will need to create your own new file here by copying the empty template.

Running it locally
------------------

To run things locally, you need to make sure you:
* Adjust the settings in the settings folder
  * Add your own ngt_local.py or asl_local.py
     * Adjust the values for ROOT and BASE_DIR to reflect your local file system
     * Set URL to '' (empty) to make sure Django serves on your localhost
  * Change __init__.py to load your ngt_local.py or asl_local.py
* Get the right versions:
  * Python 3 (we are using 3.4, but will probably also work with later versions)
  * django 1.11
  * django-tagging 0.4.5
  * django-reversion 2.0.8
  * django-summernote 0.8.6
  * django-bootstrap3 8.2.1
  * djang-modeltranslation 12.1
  * django-guardian 1.4.9


In case you're using an older Signbank. Before the upgrade in #154, these were our versions:

  * django 1.6.1
  * django-tagging 0.3.4
  * django-reversion 1.8.5
  * django-summernote 0.5.15
  * django-bootstrap3 4.11.0

For more installation instruction, see also this installation report: https://github.com/Signbank/NGT-signbank/wiki/Installation-report:-RHEL7,-new-VM,-July-2017 . 

Adjusting models
----------------

When creating a fork, chances are the first thing you'll change is the gloss model; every research community will have a different take on the description of signs. However, changing models with an existing database is not the easiest thing to do in Django, in particular in the older version of Django that Signbank is still using. These are the steps:

1. Make a back-up of the database you will migrate
2. Enter the Signbank virtuelenv `source /www/signbank/live/virtualenv/signbank/bin/activate`
3. Do the migration `python bin/develop.py schemamigration dictionary --auto`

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

Serving media files
-------------------

As recommended, Django is not used for serving media files. However, this turned out to be problematic when it comes to serving videos and images, as they should only be accessible when the user is logged in... and to know whether a user has access we need Django. We solved this with a solution with X-sendfile inspired by this Stack Overflow post: http://stackoverflow.com/questions/1156246/having-django-serve-downloadable-files#answer-1158750 . When using Apache to serve, this requires the following installation:

    https://raw.githubusercontent.com/nmaier/mod_xsendfile/master/mod_xsendfile.c
    apxs -cia mod_xsendfile.c

This is a recent version of X-sendfile; a (possibly more) stable variant can be found at ``https://tn123.org/mod_xsendfile/mod_xsendfile.c``. And the following Apache configuration

    XSendFile on
    XSendFilePath <INSERT WRITABLE_FOLDER_LOCATION HERE>

At the Django side, we use the so-called 'protected_media' view which can found under the dictionary views.

HTTPS and Java 1.6 
------------------
If you are using software that is bound to Java 1.6 (or lower) and that connects to Signbank (e.g. Elan on Mac OSX, https://tla.mpi.nl/tools/tla-tools/elan/) you run into problems concerning the certificate of the HTTPS connection (using SSL/TLS). 

So far attempts to solve this on the client side have been to no avail. Therefore a workaround is carried out for NGT Signbank. This involves installing a smaller prime key in the Signbank HTTPS certificate. This is described on http://httpd.apache.org/docs/current/ssl/ssl_faq.html#javadh. When using Apache, it comes down to the following:

1. running the command `openssl dhparam 1024`
2. and adding the part of the output of this command between and including the lines "BEGIN DH PARAMETERS" and "END
DH PARAMETERS" to the end of the first certificate file that the Apache conf file for Signbank refers to.
