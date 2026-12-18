Notifications
=============

When a document or a file goes through the :doc:`publication flow <../../../publication-flow>`, relevant users and groups are notified by email of the status change, according to the permissions they have on the document or file. A reviewer is notified when the status changes to *Under review* or *Deleted*, since only a reviewer can publish or permanently delete it. When the status changes to *Draft*, the editors are notified in order to make the necessary changes. Editors and reviewers are also notified when the document or file is published or unpublished.

Go to **Settings > Notifications** to configure them. Each notification can be enabled and given an email subject; when the subject is not set, the default one is used. The subject can contain reserved terms (such as the organization name and the document identifier) that are listed in the form.

.. list-table::
  :widths: 35 65
  :header-rows: 1

  * - Notification
    - Description
  * - **Network status changes**
    - Send an email when a network is marked as Deleted, Under review or Draft, and when it is published or unpublished.
  * - **Individual study / harmonization initiative status changes**
    - Same for the individual studies and the harmonization initiatives.
  * - **Collected dataset status changes**
    - Same for the collected datasets.
  * - **Harmonization protocol status changes**
    - Same for the harmonization protocols.
  * - **Research project status changes**
    - Same for the research projects.
  * - **File status changes**
    - Same for the files. The recipients have at least the Editor permission (Draft status) or the Reviewer permission (Deleted or Under review status).
  * - **Comments**
    - Send an email when a comment is added or updated. The recipients have at least the Reader permission.
  * - **Contact requests**
    - Send an email when a user requests help from the portal contact form, to the members of the *Contact recipient groups*.

.. note::

  Mica requires Agate to send email notifications, see :doc:`../../../admin/configuration`.
