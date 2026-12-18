Web Introduction
================

The Mica administration application is the web interface for managing the content and the settings of the Mica server. It is served at the ``/admin`` path of the Mica server (for instance ``https://mica.example.org/admin``). It is NOT the end-user web portal and therefore firewall policies can (or should) be applied to restrict access to administrators or content editors.

.. note::

  Starting from Mica 8.0, the administration application is a new application (built with `Vue <https://vuejs.org/>`_ and `Quasar <https://quasar.dev/>`_) that replaces the previous AngularJS one. It includes a visual form builder for designing the forms of the documents and of the data access requests.

See the :doc:`../documents` presentation page for a detailed description of the type of documents that can be edited through this web interface.

The application is organized as follows:

* **Dashboard**: the home page, that shows the identity and the roles of the signed-in user, and the status of the catalogue documents (counts by publication and revision status).
* **Networks**, **Individual** (studies and collected datasets), **Harmonization** (initiatives and protocols) and **Research Projects**: the lists of documents, depending on the sections enabled in the general settings.
* **Persons**: the persons that can be members of the studies, initiatives and networks.
* **Files**: the files associated with the documents.
* **Settings**: the server configuration, available to the users with the ``mica-administrator`` role.

The following manuals are available:

* :doc:`documents-management`: add, edit, publish documents and associated files
* :doc:`data-access-request`: approve/reject data access requests
* :doc:`admin/index`: configure the server settings, the document forms and the data access request forms

Requirements
------------

This web interface is a javascript application requiring a modern web browser.
There is no requirement regarding the operating system.
