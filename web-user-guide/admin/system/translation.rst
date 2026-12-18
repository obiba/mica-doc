Translations
============

The texts of the public site can be customized per language, in any of the languages defined in the :doc:`general` settings. Go to **Settings > Translations** to manage them.

Mica is already translated in English and French by built-in translations. A translation is a key-value pair: a customized value is highlighted and can be reset to its default. Custom keys, without a default, can be added (*Add key*, using the dotted path of the key, for instance ``global.my-text``) and removed. The translations can be filtered by key or text, and restricted to the customized ones.

.. note::

  To change a text of the administration application, add its key with the ``admin.`` prefix, for example ``admin.dataset.harmonized_tables`` for the "Study-specific tables" title of a harmonization protocol. The keys of the administration texts can be found in the `English bundle <https://github.com/obiba/mica2/blob/master/mica-ui/src/i18n/en/index.js>`_ (the key is the path to the text, joined with dots).

Export and Import
-----------------

The translations can be exported:

* in JSON format (all languages): the custom translations, to be imported back,
* in Gettext format (one language): the complete translations, default and custom.

A JSON file of custom translations can be imported. When the import is not merged, the current custom translations are replaced.

.. note::

  After a language has been added and the translations done in the different documents, the content of the site needs to be re-indexed.
