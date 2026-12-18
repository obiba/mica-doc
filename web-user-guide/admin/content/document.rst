Document Types
==============

Each document type (network, individual study, harmonization initiative, collected dataset, harmonization protocol, research project) has its own settings page, listed in the *Content* group of **Settings** (only the types whose section is enabled in the :doc:`../system/general` settings are listed). A document type page has two parts: the form(s) and the permissions.

Form
----

The form of a document type is defined with `JSON Forms <https://jsonforms.io/>`_:

* a **JSON schema**, that specifies the name and the data type of the fields to be collected,
* a **UI schema**, that specifies how the fields are displayed (layout, sections, help texts) and validated (rules),
* the **translations** of the texts of the form, in each language of the content.

The form is designed with the visual **form builder**, that has the following tabs:

.. list-table::
  :widths: 20 80
  :header-rows: 1

  * - Tab
    - Description
  * - **Form**
    - The outline of the form, with a palette of elements (controls and layouts) to be added and reordered by drag and drop. Selecting an element shows its properties: key, required, texts, choices, the settings of its renderer, the validation constraints and rules.
  * - **Preview**
    - The rendered form, with a language switch.
  * - **Translations**
    - The texts of the form in each language. The translations can be downloaded as a CSV file for the translators, and uploaded back.
  * - **Source**
    - The JSON source of the form, with import and export (a form, a schema alone, or a legacy angular-schema-form pair).

Click on *Save* to apply the changes.

.. note::

  Due to the structure of the study document type, the individual study settings have several forms:

  * study: general definition of the study,
  * population: each study can have one or more populations, this form applies to these only,
  * data collection event: each population can have one or more data collection events, this form applies to these only.

Not all fields of a document type are configurable: there are some built-in fields such as name, acronym, description... that are necessary for Mica to operate, they are added by the server and are listed at the top of the form page. In addition to that other built-in fields are not handled by the form, such as the list of studies of a network, the Opal table(s) associated to a dataset, the persons that are members of a study or a network...

.. note::

  A form stored in the legacy *angular-schema-form* format (Mica 7 and before) is converted when it is opened in the form builder. Save it so that the converted form is used. See the `Mica upgrade notes <https://github.com/obiba/mica2/blob/master/UPGRADE.md>`_ for the new checks and messages of the default forms that can be added to existing forms.

Search
------

Once the fields have been defined, the document search can be configured so that documents can be found by field value. This is done by editing the *taxonomy* specific to the considered document type, in **Settings > Taxonomies** (see :doc:`../search/taxonomies`).

Permissions
-----------

The permissions that apply to all the documents of the considered type can be specified in this section. See :ref:`Permissions <documents-permissions>` for more information.
