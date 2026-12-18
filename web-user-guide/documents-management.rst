Documents Management
====================

View, Edit, Publish
-------------------

Summary
~~~~~~~
This guide provides a description of the web interface for viewing and managing documents.

Each document type has a list page, accessible from the application menu. The documents can be searched (in all fields or in the title only) and filtered by status: *All*, *Published*, *Not published*, *Published, draft ahead* (published, with unpublished changes), *Under review* and *Deleted*. A warning is shown when the search engine is not available: all the documents are then listed, without applying the search.

The document page is organized in tabs, depending on the document type and on the user permissions: *View*, *Studies* and *Networks* (networks), *Populations* (studies), *Tables* (datasets), *Annotations* (individual studies), *Members* (networks, studies and initiatives), *History*, *Files*, *Comments* and *Permissions*.


Operations
~~~~~~~~~~

*Edit*
******

Users with Editor or Reviewer permission can modify the properties of a document with status Draft. The document is edited in a dialog (that can be expanded to full page) using the form defined in the document type settings (see :doc:`admin/content/document`). A revision comment can be given, describing the change in the history of the document (it can be made mandatory in the :doc:`admin/system/general` settings). If someone else modified the document meanwhile, the save is refused and the document must be edited again. See :ref:`Permissions <documents-permissions>` and :doc:`../publication-flow` for
more information.

*Publish*
*********

Users with Reviewer permission can publish a document with status Under Review.

.. note::
  When a collected dataset is published, its associated study must also be published to update its inferred annotations. It is only during this process that list of variable annotations are collected.


*Unpublish*
***********
Users with Reviewer permission can unpublish an already published document.

*Delete*
********
Users with Reviewer permission can delete a document with status Deleted.

*Status Change*
***************
Users with Editor or Reviewer permission can change the status of a document. See :doc:`../publication-flow` for more information.

*Share*
*******
A link to the current draft of a document can be shared, with an optional expiration date. The link opens the draft in the portal pages (or in the Mica public pages, see the :doc:`admin/system/general` settings): a *Portal URL* must be set.

*Print and Export*
******************
The document can be printed and exported in CSV format.

Network Operations
~~~~~~~~~~~~~~~~~~

*Manage Members*
****************
Users with Editor or Reviewer permission can manage (add/remove/edit) the members of the network, by role (contacts, investigators, etc.). A member is a person that is searched by name, or created. The members can be reordered by drag and drop within their role. The *Associated people* are the members of the studies, initiatives and networks linked to this network.

*Manage Studies*
****************
Users with Editor or Reviewer permission can manage the list of studies.

*Manage Networks*
*****************
Users with Editor or Reviewer permission can manage the list of networks.


Individual Study Operations
~~~~~~~~~~~~~~~~~~~~~~~~~~~

*Manage Members*
****************
Users with Editor or Reviewer permission can manage (add/remove/edit) the members of the study, by role (contacts, investigators, etc.), and reorder them by drag and drop within their role.

*Manage Populations*
********************
Users with Editor or Reviewer permission can manage the list of populations, and move a population to another position.

*Manage Data Collection Events*
*******************************
Users with Editor or Reviewer permission can manage the list of data collection events of a population: add, edit, clone, delete them, and move them to another position. The study timeline shows the data collection events of each population, in their order.

.. note::
  When populations or data collection events are reordered, the associated datasets must be indexed again to update the order of their variables. This can be done from the study page.

*Publish Datasets*
******************
From the study page, the associated datasets (or protocols) can be published (when in draft) or indexed (when published without changes) at once.

*Manage Annotations*
*******************************
Users with Editor or Reviewer permission can manage the list of annotations. The list of annotations can be customized to include a subset of variable taxonomies. See the Content configurations in the :ref:`administration section <admin-general-properties>`

*Import Studies*
****************
When the import feature is enabled in the :doc:`admin/system/general` settings, individual studies (and harmonization initiatives) can be imported from a remote Mica server, provided that the remote study forms have the same configuration. This requires the ``mica-administrator``, ``mica-reviewer`` or ``mica-editor`` role. Contacts and investigators are not imported: add them to the imported studies afterwards.

Harmonization Initiative Operations
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*Manage Members*
****************
Users with Editor or Reviewer permission can manage (add/remove/edit) the members of the initiative, by role, and reorder them by drag and drop within their role.

Collected Dataset Operations
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*Manage Study Table*
********************
Users with Editor or Reviewer permission can manage (add/remove/edit) the associated study table. The study table defines which study data collection event it applies to, and from which source the variables and data summaries are extracted: an Opal table, a file (read by a tables plugin) or another source handled by a plugin.

Harmonization Protocol Operations
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

*Manage Study Tables*
*********************
Users with Editor or Reviewer permission can manage (add/remove/edit) the list of study tables. This operation only applies to harmonization
protocols having a collection of study tables.

Revisions
---------

Summary
~~~~~~~
Each time a document is edited a new history revision is added. The revisions are ordered from the most recent (current) to the oldest. If the
document is published, a star indicates which revision is currently online.

Operations
~~~~~~~~~~

*View*
******
Shows a read-only view of the document of the selected revision.

*Diff*
******
Compares the selected revision with the previous one, or with the current one, field by field.

*Restore*
*********
Restores the selected revision by replacing the current document. This operation is tracked as a new revision.

Persons
-------

Summary
~~~~~~~
The *Persons* page lists the persons that can be members of the individual studies, harmonization initiatives and networks. The persons can be searched by name, and by study, initiative or network membership.

Operations
~~~~~~~~~~

*Add/Edit*
**********
A person is described by its identification (title, names, academic level, email, phone) and its institution (an existing institution can be searched). The email must be unique. Saving a person named as another one asks for a confirmation, as it may be a duplicate.

*Memberships*
*************
The memberships of a person (the studies, initiatives and networks it is member of, with its roles in each) can be added, edited and removed from the person page.

*Duplicates*
************
The persons list can be filtered to show the persons *Without memberships*, the *Identical duplicates* (same fields and memberships), that can be safely removed with *Remove duplicates* (the oldest copy is kept), and the persons with the *Same names*, to be reviewed and merged or removed by hand.

*Download*
**********
The list of persons can be downloaded.

Files
-----

Summary
~~~~~~~
Mica File System is a repository of files associated with all Mica domain documents . Similar to their associated documents, files have a
publication flow and history revisions. The publication flow can apply to one or a group of files. Folders can be used to organize and group files
into logical hierarchies but do not represent real data and therefore some operations such as searching do not apply to them.

Operations
~~~~~~~~~~

*Status Change*
***************
Refer to :doc:`../publication-flow` page for details.

*Rename*
********

Users with Editor or Reviewer permission on the containing document can rename a File and Folder. Names cannot contain the following
characters: ``$ / % #``.

*Copy*
******
Selected files and folders can be copied and pasted in other folders.

*Move*
******
Selected files and folders can cut and pasted in other folders.

File Specific Operations
~~~~~~~~~~~~~~~~~~~~~~~~

*Upload*
********
A file from the local file system can be uploaded into the selected folder in the Mica file system.

*Download*
**********
A file from Mica file system can be download into the local file system.

*Search*
********
Files can be searched in two ways:

- free-text where the keyword is matched against the file name , type or description .
- predefined searches listed in the search panel.

The predefined searches are all recursive in that the search query matches all files in all folder hierarchies. By toggling the Recursive button
a free-text search can be recursive or applied to the current folder.

*Type Edition*
**************
File types can be considered as tags and are a comma separated list of keywords associated with a file. They can be edited in the file detailpanel.

*Description Edition*
*********************
File description is localized and can be edited in the file detail panel.

Folder Specific Operations
~~~~~~~~~~~~~~~~~~~~~~~~~~

*Folder Creation*
*****************
Folders can added as a single folder ( baseline ) or in form of a path ( baseline/temp ).

Batch Operations
~~~~~~~~~~~~~~~~

Operations such as copy, move and publication flow can be performed in batch mode when they are applied to a group of selected files and/or
folders.

.. _files-permissions:

Draft Permissions
~~~~~~~~~~~~~~~~~
The following tables describe file and folder draft permissions:

*File Permissions*

.. list-table::
  :widths: 25 75
  :header-rows: 1

  * - Role
    - Description
  * - Reader
    - Can only view and download a file.
  * - Editor
    - Can only edit, download and change the status of a file.
  * - Reviewer
    - All operations are permitted.

*Folder Permissions*

.. list-table::
  :widths: 25 75
  :header-rows: 1

  * - Role
    - Description
  * - Reader
    - Can only view and download a folder.
  * - Editor
    - Can only edit, download, change the status and upload files into a folder.
  * - Reviewer
    - All operations are permitted.

.. note::

  File permissions are inherited from their parent folder unless specified.

Publication Access
~~~~~~~~~~~~~~~~~~

Publication access makes folders and files available to everyone.

.. note::

  Publication access is only available if Mica content is not configured for :ref:`open access <admin-general-properties>`.

Comments
--------

Summary
~~~~~~~
All Mica domain :doc:`documents <../documents>` can be commented on by all users with the proper permissions. The content can be pure text or in `Markdown <https://guides.github.com/features/mastering-markdown/>`_ format.

Operations
~~~~~~~~~~

*Comment*
*********
The entered text (markdown) will be associated with the current document.

*Preview*
*********
A preview of the rendered markdown text is presented.

*Edit*
******
The comment text can be updated and previewed.

*Delete*
********
Deletes the selected comment.

Permissions
~~~~~~~~~~~
.. list-table::
  :widths: 25 75
  :header-rows: 1

  * - Role
    - Description
  * - Reader
    - Can add, edit and delete own comment. Can view comments of others.
  * - Editor
    - Can add, edit and delete own comment. Can view comments of others.
  * - Reviewer
    - Can add, edit and delete own comment. Can view comments of others.
  * - Administrator
    - Can view, add, edit and delete all comments.

Permissions
-----------

Summary
~~~~~~~

Access to each publishable :doc:`documents <../documents>` can be controlled. There are actually two sets of privileges:

- **permissions** that apply to **draft** documents: only users having a permission on the draft document can see it,
- **accesses** that apply to **published** documents: by default published documents are open access, i.e. anyone (even a anonymous web
  portal visitor) can see the publications. This setting ``Open access`` can be changed in the :doc:`admin/system/general`.

Operations
~~~~~~~~~~

*Add Permission*
****************

Adding a permission gives a role to a named user or group of users on the draft document. The available roles are:

.. list-table::
  :widths: 25 75
  :header-rows: 1

  * - Role
    - Description
  * - Reader
    - Read-only access to the document in draft mode with its revisions and its associated files.
  * - Editor
    - Edit access to the document in draft mode with its revisions and its associated files. Publication or permanent deletion are not permitted.
  * - Reviewer
    - Full access to the document, including its publication, permanent deletion and permissions.

*Edit Permission*
*****************
selected permission role can be modified.

*Delete Permission*
*******************
Delete selected permission.

*Add Access*
************
This operation is only available if the ``Open access`` general setting has been disabled. Adding an access gives the right to see the published
document to a named user or group of users. As the :ref:`Files permissions <files-permissions>` on the associated files can be managed independently, when adding an access there is an option for applying same access to all the files (selected by default). Note that user (or group) name * (star) is an alias for *Anyone* (or *Any group* ).

*Delete Access*
***************
Delete selected access.
