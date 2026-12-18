Plugins
=======

Plugins extend Mica with a search engine, study tables sources and taxonomies providers (see :ref:`plugins`). Go to **Settings > Plugins** to manage them. The page has the following tabs:

.. list-table::
  :widths: 20 80
  :header-rows: 1

  * - Tab
    - Description
  * - **Installed**
    - The installed plugins. A plugin can be *configured* (its site properties, in Java properties format ``key=value``, that override the plugin default properties), *restarted* or *uninstalled*. An uninstallation can be cancelled until the server is restarted.
  * - **Updates**
    - The newer versions of the installed plugins, compatible with this server version.
  * - **Available**
    - The plugins that are not installed, compatible with this server version.
  * - **Update site**
    - The site from which the plugins are downloaded, see the server configuration to change it.

.. note::

  Installations and uninstallations are effective after the server is restarted. Restarting the search engine plugin makes the search unavailable meanwhile.
