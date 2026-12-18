Logs
====

Go to **Settings > Logs** to change the level of the server loggers, for instance to get more details in the log file (typically located in ``/var/log/mica2``) while investigating an issue.

The loggers can be filtered by name or by level. For each logger, the level can be set to ``ALL``, ``TRACE``, ``DEBUG``, ``INFO``, ``WARN``, ``ERROR`` or ``OFF``, each level being more informative than the next one. The level shown is the effective one, inherited from the parent logger when not set explicitly.

.. note::

  The level changes apply on the fly, until the server restarts. To make them permanent, edit the ``logback.xml`` file of the Mica configuration folder.
