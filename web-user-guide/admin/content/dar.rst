Data Access Request
===================

Go to **Settings > Data access** to configure the data access requests (this entry is listed only when the data access section is enabled in the :doc:`../system/general` settings). The page has the following sections: the five forms, the notifications, the other settings and the permissions.

Forms
-----

The data access request is made of several forms:

* **Application form**: the main form of the data access request,
* **Preliminary form**: the form of a preliminary request (if enabled),
* **Feasibility form**: the form of a feasibility inquiry (if enabled),
* **Amendment form**: the form of an amendment to an approved request (if enabled),
* **End user agreement form**: the form to be filled in by the applicant and by each collaborator (if enabled).

Each form is defined by a JSON schema (the data structure), a UI schema (the display and validation of the fields) and its translations, edited with the form builder (see :doc:`document`). Save the draft of the form, then click on *Publish* to make it the form the portal uses for the new requests: the requests already submitted keep the revision of the form they were submitted with.

.. note::

  A form stored in the legacy *angular-schema-form* format (Mica 7 and before) is converted when it is opened in the form builder, its texts being brought in from the translations. Save it, then publish it, so that the portal uses the converted form.

Properties
~~~~~~~~~~

Some properties of the request (and of the amendment) are extracted from the form model according to their specified path (for example ``projectTitle``, or ``project.title`` for a nested field).

.. list-table::
  :widths: 25 75

  * - Title Field
    - Specifies the field which value will be used as the project's title.
  * - Summary Field
    - Specifies the field which value will be used as the project's summary.
  * - End Date Field
    - Specifies the field which value will be used to build the project timeline, with an effect on the intermediate and final report notifications.

PDF Download
~~~~~~~~~~~~

The data collected in the application form can be downloaded in the following formats:

* **PDF Template**, this option requires uploading a PDF form (one for each configured language) with field names matching the application form schema.
* **Printable Page**, this option renders the form as a printable page in the browser so the user can either save the form as a PDF or send it to a printer.

Notifications
-------------

Email notifications can be sent, if configured, to applicant and data access officers when an event happens on the data access request. Events can be: status changes, comment additions, or updates. Report notifications can also be configured.

These configurations apply to the data access request as a whole, the main application form, the feasibility forms and the amendments.

Other Settings
--------------

The data access request goes through several steps. Some minimum settings can be applied to control this workflow, i.e. enabling the *review* status and making the accepted and rejected status final. Also the pattern to generate identifiers for data access requests can be configured.

General
~~~~~~~

**Permissions**

By default the Data Access Officers (DAOs) do not have the permission to edit the application forms, only the applicant and the administrator can do it. It is possible to set the edit permission for DAOs.

**Other Forms**

Other forms within a data access request can be enabled (all are disabled by default):

* Preliminary requests, is the possibility to request a preliminary approval of a data access request. On preliminary approval, the content of the preliminary form can be merged into the main form.
* Feasibility inquiries, is the possibility, at any time of the request lifecycle, to ask for a quick evaluation of a project application or amendment.
* Amendments, is the capability of requesting amendments to an approved data access request.
* End user agreements, to be filled in by the applicant and by each collaborator, always or once the preliminary or the main form is approved.

**Collaborators**

Collaborators can be invited to a data access request: they have read-only access to it and receive the notification emails. The validity of an invitation (in days) can be set.

**Variables**

It is possible to attach a set of variables to a form (main, preliminary, feasibility or amendment forms). This set of variables can be defined by the data access request applicant while browsing the catalog of variables, or searching for variables: the variables of interest can be set in a cart which can then be associated to a data access request. Once the request is submitted, the set of variables cannot be modified.

Workflow
~~~~~~~~

The data access request lifecycle can be adjusted with different options:

* Under review intermediate state
* Conditionally approved intermediate state
* Approved final state
* Rejected final state

See :ref:`dar` documentation for details.

ID Generation
~~~~~~~~~~~~~

Rules for generating a data access request unique identifier can be defined:

* ID prefix
* ID length, including leading zeros or not
* random or incremental identifier

.. _dar-predefined-action-logs:

Predefined Action Names
~~~~~~~~~~~~~~~~~~~~~~~

*Predefined Action Names* are common actions that *data access officers* perform while processing the data access requests. These actions can then be logged in the data access request :ref:`history section <dar-history>`.

The action names defined here are in fact translation keys that must be created in :doc:`/web-user-guide/admin/system/translation`.

The following steps demonstrate how these names are added:

- type the action names (without any spaces or any of these invalid characters: ``. ~ !``) and press Enter to add each of them
- save the configuration
- add the action keys in :doc:`/web-user-guide/admin/system/translation`

.. note::

  An action key is the action name preceded by its translation path: ``data-access-request.action-log.config.label.<action-name>``.


.. _dar-permissions:

Permissions
-----------

.. list-table::
  :widths: 25 75
  :header-rows: 1

  * - Role
    - Description
  * - Reader
    - Can view all data access request and their amendments.

There are also two additional (sub) permissions that can be granted to a *Reader*:


.. list-table::
  :widths: 25 75

  * - **Apply the same permission to associated action logs**
    - This permission grants viewing the action logs.
  * - **Give access to the private comments section**
    - This permission grants viewing and editing of private comments.

Customizing Reports
-------------------

.. warning::
  This is an **experimental** functionality, make sure to backup your database beforehand.

Follow these steps to customize the data access request and amendment reports:

- stop Mica server
- get the current report configuration files as templates:

  .. code-block:: bash

    mongo mica --eval 'db.dataAccessForm.find({}, {csvExportFormat: 1, _id: 0})'
    mongo mica --eval 'db.dataAccessAmendmentForm.find({}, {csvExportFormat: 1, _id: 0})'

- make sure ``/etc/mica2/config/data-access-form/`` and ``/etc/mica2/config/data-access-amendment-form/``  directories exist
- copy your templates ``export-csv-schema.json`` under the previously created directories

- clear the `csvExportFormat` field in dataAccessForm and dataAccessAmendmentForm:

  .. code-block:: bash

    mongo mica --eval 'db.dataAccessForm.update({_id: "default"}, {$set: {csvExportFormat: ""}})'
    mongo mica --eval 'db.dataAccessAmendmentForm.update({_id: "default"}, {$set: {csvExportFormat: ""}})'

- edit your templates:

  - ``/etc/mica2/config/data-access-form/export-csv-schema.json``
  - ``/etc/mica2/config/data-access-amendment-form/export-csv-schema.json``

- to make sure that these files can be accessed by Mica server run the following shell command:

  .. code-block:: bash

    ``sudo chown -R mica:adm /etc/mica2``

- start Mica server

The snippet below shows a report configuration file:

.. code-block:: json

  {
    "headers": {
      "title": {
        "en": "<Organization> Access Office",
        "fr": "<Organisation> Bureau d'accès"
      },
      "subtitle": {
        "en": "Access Requests Report",
        "fr": "Rapport sur les demandes d'accès"
      },

    },
    "table": {
      "generic.accessRequestId": {
        "en": "ACCESS REQUEST ID",
        "fr": "ID DE LA DEMANDE D'ACCÈS"
      },
      "projectTitle": {
        "en": "TITLE",
        "fr": "TITRE"
      },

    }
  }


Where fields under ``headers`` are fixed (built-in) but their translations can
be modified. Fields under ``table`` can be fully customized (removed, re-ordered, added, etc).

The ``table`` properties can be inferred from the document's schema. They are
the fields found in the model.

.. note::

  Properties prefixed by *generic.* are internal and not part of the data access request or amendment form schemas and are considered `built-ins`.
  They can be removed, however.
