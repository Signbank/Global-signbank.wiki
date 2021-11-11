# Background

When multiple interface languages were introduced to this codebase, we did not foresee that there would ever be interest in expanding the interface languages. As a result, the interface languages (English, Dutch and Chinese) at the moment are not configurable, but hardcoded in several places:

* Pages, which currently have a hardcoded title and page content for every interface language.
* Field choices, which currently have a hardcoded 'human value' for every interface language.
* Handshapes, which currently have a hardcoded name for every interface language.

This lack of flexibility has lead to 2 problems:
1. We cannot easily expand the interface languages ourselves. As an example, we added support Hebrew and Arabic a few months back... but to also make pages, field choices and handshapes translatable we would need to adjust the code in several places.
2. Other installations of Signbank might have other audience and thus require other interface languages, which again is not possible without adjusting the code.

Obviously, the best solution to fix this situation would be to actually make interface languages configurable. One of our colleagues had indeed made a start with this, combining this refactor with another related refactor of field choices themselves. Unfortunately, this colleague has become temporarily unavailable, and since we do not have the capacity to replace him, this project is now on hold. 

# Goal: repurpose existing database columns

As long as the big refactor leading to configurable interface languages is not available, we need a solution to be able to use other interface languages. There are two possible approaches:

* **Manually adding the extra languages**, which would require (1) expanding all pages, field choices and handshapes, (2) creating and running database migrations, (3) expanding all places in the code base that refer to the interface languages.

* **Repurposing existing database columns**, i.e. using the Dutch and Chinese columns for 2 other interface languages. This still requires expanding all places in the code base that refer to these interface languages, but other than that is a relatively easy workaround.

This document describes that second option. If in the future it becomes clear that the first option is unavoidable, this document will be expanded.

# Example situation we will use

The current hardcoded interface languages are English, Dutch and Chinese. Let's say we want to replace the latter two with Spanish and Catalan:

| Current language | Current language code | New language | New language code |
|------------------|-----------------------|--------------|-------------------|
| English | en | English | en |
| Dutch | nl | Spanish | es |
| Chinese | zh-hans | Catalan | ca |

# The process

Currently, in several places in the code, a web request language code like 'nl' is linked to a database field like 'page.title_dutch'. We want to rewire this like so:

Current situation

```html
{% if WEBSITE_LANGUAGE == "nl" %}
    {{item.title_dutch}}
{% elif WEBSITE_LANGUAGE == "zh-hans" %}
    {{item.title_chinese}}
{% else %}
    {{item.title}}
{% endif %}
```

Rewired situation

```html
{% if WEBSITE_LANGUAGE == "es" %}
    {{item.title_dutch}}
{% elif WEBSITE_LANGUAGE == "ca" %}
    {{item.title_chinese}}
{% else %}
    {{item.title}}
{% endif %}
```

Current situation

```py
    if request.LANGUAGE_CODE == 'nl':
        f.title = mark_safe(f.title_dutch)
        f.content = mark_safe(f.content_dutch)
    elif request.LANGUAGE_CODE == 'zh-hans':
        f.title = mark_safe(f.title_chinese)
        f.content = mark_safe(f.content_chinese)
    else:
        f.title = mark_safe(f.title)
        f.content = mark_safe(f.content)
```

Rewired situation

```py
    if request.LANGUAGE_CODE == 'es':
        f.title = mark_safe(f.title_dutch)
        f.content = mark_safe(f.content_dutch)
    elif request.LANGUAGE_CODE == 'ca':
        f.title = mark_safe(f.title_chinese)
        f.content = mark_safe(f.content_chinese)
    else:
        f.title = mark_safe(f.title)
        f.content = mark_safe(f.content)
```

# Keep in mind

After changing the code, the Django process (which running in a screen session under the signbank user) needs restarting.