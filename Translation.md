The translation of interface messages itself is handled by Translatewiki, if you'd like to help translating, please check [the translation page there](http://translatewiki.net/wiki/Translating:Waymarked_Trails).

Translatewiki is using MediaWiki with [the "Translate" extension](http://www.mediawiki.org/wiki/Extension:Translate). Configuration for Waymarked Trails is [kept together with OpenStreetMap configurations in the Wikimedia git repositories](https://gerrit.wikimedia.org/r/gitweb?p=translatewiki.git;a=tree;f=OpenStreetMap), sync scripts [here](https://gerrit.wikimedia.org/r/gitweb?p=translatewiki.git;a=tree;f=bin).

## Technical notes about internationalisation

Internationalisation in the software is handled by django, and translations for all interface messages are stored in gettext PO files found in `django/locale/<language code>/LC_MESSAGES`. There are some special cases in locale:

- The 'qot' locale is not a translation, but a translation template, in place of a normal .pot-file (PO Template). It is the only .po file that should have a '#, fuzzy' marker before the header entry.
- The 'qqq' locale is not a translation, but contains comments and message documentation from the translatewiki community.
- 'no' is a symbolic link to 'nb' because it is 'unspecified Norwegian', usually used in place of 'nb'.
- 'zh_CN' is a symbolic link to 'zh-hans' because browsers do not recognize the standard compliant 'zh-hans'. 

The help pages are stored in YAML files and are formatted with markdown. The template is in `django/locale/qot/helppages.yaml` and translations are in `django/locale/<language code>/helppages.yaml`

Amir, Siebrand and Nike of Translatewiki have commit access to Waymarked Trails and usually commit new translations every week. After committing a few steps need to be taken to finalize the integration of the translations:

### Adding new languages to Waymarked Trails

1. Add new languages to `LANGUAGES` in `django/src/routemap/common/settings.py`. Language codes and self-names are available [from Wikimedia](https://gerrit.wikimedia.org/r/gitweb?p=mediawiki/core.git;a=blob;f=languages/Names.php;hb=HEAD), and should be found in the header of the .po-file of the new language.
2. Commit and push changes.

### Making changes to code that impacts translation

If you make changes to the original English message strings, add new messages, or add notes for translators, these need to be included in the English gettext template catalog in `django/locale/qot/LC_MESSAGES/django.po`. From the django directory you issue the following command to update the template: `django-admin makemessages --no-wrap --all --no-obsolete`. When translations have been made, the message files will need to be compiled (this is part of the [[Installation]] post-hook receive script): `django-admin compilemessages`.