# Introduction

For various fields in Signbank (where field is the property of a particular gloss), there is a limited set of options. For example, for the field 'Handedness', we can choose from:

* 1
* 2
* 2a
* 2s
* X

This article is about how you can extend lists of choices like this. 

Unfortunately, this can not be done in some intuitive admin control panel only. This is because Django options were not designed to be dynamic; in retrospect, we should have used something else for it. However, because this would lead to quite radical and time-consuming changes in both the database and code of the website, I decided it would be better to do it in this clumsy way. No coding knowledge needed.

# The steps

## Step 1: Go the right location.

Go the control panel > Field choices. Here you will see an overview of all Signbank's choices, grouped together in Choice Lists.

## Step 2: Pick your machine value.

Find the name of the list you want to extend (something like 'Handedness' or 'RelatArtic'). All choices have a number between brackets. Find the highest number, and add 1 to it. This is the 'machine value' (the value saved in the database) of your new choice.

## Step 3: Add the choice.

Now, add a new choice, using the machine value you just picked, and then verify that is has been added to your list. The important part is now done.

## Step 4: Erase the cache.

Unfortunately, our webserver Apache tries to cache as much of Signbank as possible, so it can deliver its webpages quickly. This means that Apache will remember the old choice lists, and won't show the new one until we tell it something has changed. We can do that by logging into a Pony (from our Ponyland webserver), and then running this command:

    touch /www/signbank/live/repo/signbank/signbank/wsgi.py

To be able to do this, you need to be in the 'wwwsignbank' group. You can check your groups with the command 'groups'.

If you need help with this step (for example, if you need to be added to wwwsignbank, or need access to Ponyland, contact [Wessel](http://ponyland.science.ru.nl/wiki:ponyland:admin).

## Step 5: Refresh two times

After an erased cache, for Signbank Apache needs at least one and often two requests before it functions normally. It is unclear to me why this is the case. In practice this means you have to refresh the page a few times, and don't get scared by the error messages. The third time everything should work as before, but with your new option now visible.