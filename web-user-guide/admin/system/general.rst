General
=======

Go to **Settings > General** to define the general Mica configuration.

.. _admin-general-properties:

Properties
----------

The properties are organized in sections, each one edited with its *Edit* button.

.. list-table::
  :widths: 20 25 55
  :header-rows: 1

  * - Section
    - Name
    - Description
  * - Server identification
    - Name
    - Name of the organization using this instance of Mica server. It will be used when sending notification emails.
  * -
    - Public URL
    - Public base URL of the server. It will be used when sending notification emails.
  * -
    - Portal URL
    - Public base URL of the organisation portal, used when sharing drafts.
  * -
    - Use the public URL to build the draft document shared links
    - Show the non-published version of a document in the Mica public pages instead of the portal pages.
  * - Data source
    - Primary Opal server public URL
    - The Opal server that is the source of variables and data summaries when no study-specific one is defined (see below).
  * -
    - Participant privacy threshold
    - No data summary will be returned if the number of participants is below this threshold.
  * - Content edition
    - Languages
    - The languages in which the content (studies, networks, datasets...) is captured. Language updates require re-indexing the content.
  * -
    - Default character set
    - The character set with which the data are entered in Mica, e.g. UTF-8.
  * - Content access
    - Open access
    - If checked, access to published documents is opened to everyone.
  * -
    - Access to variable summary statistics
    - Whether the user must be identified to access the variable summary statistics and the contingency tables.
  * -
    - Sign-up enabled, Sign-up with password, Sign-up groups
    - Whether new users can sign up, with a password (the user is then active without email validation), and the groups automatically applied to new users.
  * - Sections
    - Repository, single study, network, single network, collected datasets, harmonization protocols, project, data access sections enabled
    - The sections of the portal and of the administration application. The administration menus follow the enabled sections.
  * -
    - Import studies and initiatives feature enabled
    - Studies and initiatives can be imported from another Mica server.
  * -
    - Taxonomies for annotation by vocabulary
    - The list of variable taxonomies used in individual study annotation by vocabulary.
  * -
    - Comments required
    - Make adding a revision comment mandatory when saving a document.
  * - Lists
    - Carts, lists and their limits
    - The carts of variables, studies and networks, the lists of variables, their maximum number and size and their life span.
  * - Documents comparison and export
    - Studies and networks comparison and export
    - Enable comparing and exporting studies and networks from the carts or the search page, and the maximum number of documents to compare.
  * - Data analyses
    - Contingency table, variable set analysis
    - The availability of some advanced data analyses services (that may require proper permissions, see below).
  * - Content metrics summary
    - Variables, projects, data access requests metrics enabled
    - Show these counts in the administration application and the portal home page.

.. note::
  **Server Identification URLs**

  The initial values of the **Public URL** and the **Portal URL** can be provided by the ``mica.public-url`` and ``mica.portal-url`` properties (environment variables ``MICA_PUBLIC_URL`` and ``MICA_PORTAL_URL``). They are applied only when the corresponding setting is empty.

.. note::
  **Terminology**

  By the *primary* Opal server, we mean the Opal server on which Mica looks for data if no other Opal is specified in a study definition. Initially, the primary Opal server is set in the Mica configuration files, but that entry is overridden by what you enter in here.

.. note::
  **Notifications**

  Mica requires Agate to send email notifications, which should be configured in the Mica configuration files.

Membership Roles
----------------

Networks, initiatives and studies can have a list of members, which are grouped in roles. The list of available roles can be edited and ordered (the order applies to the members lists), by default the roles *investigator* and *contact* are present. To change the label of a role, add a translation with the ``contact.label.`` prefix (see :doc:`translation`).

.. note::
  Removing a role from the system removes the members with this role from all the documents (studies, networks): removing a role and recreating it again with the same identifier won't recover the list of members for that role. However you can still recover the list of members if you revert to an old revision where the role was defined in the system.

Permissions
-----------

.. list-table::
  :widths: 30 70

  * - **Opal views permissions**
    - Users or groups allowed to download Opal views from the lists of variables. These views can then be imported in Opal.
  * - **Contingency table permissions**
    - Users or groups allowed to perform contingency table analyses on any accessible dataset. When no permission is defined, any authenticated user is granted access to contingency tables.

Encryption keys
---------------

HTTPS connection requires to have a private key and a public key (certificate) defined. A self-signed key pair is available by default, you can provide your own.

.. note::
  In the instructions below, when you are told to cut and paste the content of the certificate, private key or of a \*.pem file, make sure that you copy **all** the content, that is **including** the lines containing "-----BEGIN XXXXXXXX-----" and "-----END XXXXXXXX-----".

Create Key Pair
~~~~~~~~~~~~~~~

In **Settings > General**, *Encryption keys* section:

* Click on the *Add keys* drop-down and select *Create key pair*.
* Fill in the form and click on *Save*.
* Click on the *Download certificate* button.

Your certificate (\*.pem file) should automatically be downloaded on your computer.

Import Key Pair
~~~~~~~~~~~~~~~

In **Settings > General**, *Encryption keys* section, click on the *Add keys* drop-down and select *Import key pair*.

Here you may use the certificate and the private key that you got from your institution's IT department. Note that:

* Both the certificate and the private key must be in PEM format, i.e. you can read them and the file starts with a ``-----BEGIN [...]``.
* You must copy the certificate (or the content of the \*.crt file) in the public key box and the private key (or the content of the \*.key file) in the private key box.

In either case, in order for the changes to be taken in account you need to restart Mica with

.. code-block:: bash

  sudo systemctl restart mica2

Opal Credentials
----------------

In order to establish a secured connection with an Opal server, you must create a user in Opal along with the proper permissions, tell Mica to communicate with that Opal using this user. To do so, there are various scenarios available: you may connect to Opal by means of an SSL certificate or via password/token authentication, these methods are explained in the following three sub-sections. Finally, the last section is about the permission of the user you created in Opal.

.. note::
  In any scenario and for security reasons, never let Mica connect to an Opal as Opal's administrator. You must configure a specific user
  with appropriate reading permissions.

In **Settings > General**, *Opal credentials* section, the *Add Opal credential* drop-down offers the choices *Create key pair*, *Import key pair*, *User name* and *Personal access token*, described in the next subsections.

Create Key Pair
~~~~~~~~~~~~~~~

With this first option, you can create a certificate directly in Mica with
which you can create a user in Opal. In order to proceed that way:

* Select *Create key pair* in the *Add Opal credential* drop-down.
* Fill in the necessary information to create the certificate and click on
   "Save".
* The Opal you described should now appear in the list of Opal credentials.
   At the end of the line for that Opal, click
   on the *Download certificate* button in the Actions column to download the \*.pem file
   which is the certificate created taking in account the information you
   entered for that Opal and which will be use to add a user with certificate
   below.

   .. note::
     The URL for that Opal must begin with https:// if we are about to use a certificate as the authentication method.
* Login Opal and go to **Administration > Data Access > Users and Groups**.
* Click on the drop-down menu Add a User and select the option "Add a user
   with certificate...".
* Fill in the info and paste in the content of the \*.pem file.
* Save the information.

The user should now be in the list. You'll be done after restarting Mica with

.. code-block:: bash

  sudo systemctl restart mica2

Import Key Pair
~~~~~~~~~~~~~~~

In the case that you have already have a pair of keys, you may import it here
to secure the communication with Opal. Select *Import key pair* and:

* Fill in the fields (Opal's URL, public and private keys) appropriately.

   .. note::
     Restrictions on how to fill the public key and private key fields using \*.pem , \*.crt and \*.key files are the same as in
     **Encryption keys > Import Key Pair** above.
* You can now proceed as in the instructions of *Create Key Pair* above, from
   the certificate download.

The user should now be in the list and you'll be done after restarting Mica server.

User Name
~~~~~~~~~

This option is probably the easiest:

In Opal:

* Go in **Opal Administration > Data Access > Users and Groups**
* Click on the drop-down menu *Add a User* and select the option "Add a user with password...".
* and you create a user filling the form.

In Mica:

With that user's credentials, i.e. username and password, you select the *User name* item in the *Add Opal credential* drop-down. You fill in the form using Opal's URL and the credentials of the user you created in Opal.

Personal Access Token
~~~~~~~~~~~~~~~~~~~~~

This is the recommended option as Personal Access Token are safer:

In Opal:

* Go in **Opal Administration > Data Access > Users and Groups**
* Click on the drop-down menu *Add a User* and select the option "Add a user with password...".
* and you create a user filling the form.
* Logout
* Login as the newly created user,
* Click on the user name in the top right corner and select *My Profile* menu OR from the Dashboard page click on the *My Profile* link,
* Select *Add Access Token* and *Add Custom Token...* menu
* In the form, give the token a name, provide which *Projects* can be accessed (optional) and in *Project data access* select *Read-only, without individual-level data*,
* Copy the token.

See also the `Opal documentation <https://opaldoc.obiba.org>`_ for making these operations using the `User command line <https://opaldoc.obiba.org/en/latest/python-user-guide/directory/user.html>`_ or the `opalr R package <https://www.obiba.org/opalr/>`_.

In Mica:

You select the *Personal access token* item in the *Add Opal credential* drop-down. You fill in the form using Opal's URL and the token of the user you created in Opal.

Give Permissions to Mica in Opal
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

You must now give the Mica user the proper permissions on tables in Opal so that the server can carry out his tasks. Here are the steps to do so:

In Opal:

* In **Project > <some specific project> > <some specific table of that project>**
* Click on the "Permissions" tab
* Click on the "Add Permission" button and on "Add user permission" in the drop-down menu
* In the pop-up window, add the name of the user to which you want to grant access and select "View dictionaries and summaries" permission
* Click on save
* Repeat steps for any other table you want the user to have access to

See also the `Opal documentation <https://opaldoc.obiba.org>`_ for applying these permissions in bulk using a `Table permissions command line <https://opaldoc.obiba.org/en/latest/python-user-guide/permission/perm-table.html>`_ or the `opalr R package <https://www.obiba.org/opalr/>`_.
