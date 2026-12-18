Caching
=======

Various caches help Mica to be more responsive. After a cache was cleared, it is rebuilt during the flow of queries. Go to **Settings > Caching** to manage them.

.. list-table::
  :widths: 30 70
  :header-rows: 1

  * - Cache
    - Description
  * - **Mica configuration**
    - Mica system various settings. Cache is automatically cleared each time the configuration is updated.
  * - **Variable taxonomies**
    - Taxonomies from the primary Opal server (if enabled) and other sources (plugins). To be cleared after taxonomies have been updated.
  * - **Aggregations metadata**
    - Acronyms and names of published studies, networks etc. that are used to decorate search results. Cache is automatically cleared each time a new publication is made.
  * - **Dataset variables statistics**
    - For each dataset, variable summaries are extracted from remote Opal servers. Cache is automatically cleared after a dataset is published.
  * - **Authorizations**
    - Anything accessed in Mica requires authorization. Cache is automatically cleared after a permission is updated.

Each cache can be cleared with its *Clear* action, and all of them at once with *Clear all caches*.

The *Dataset variables statistics* cache can also be built explicitly with its *Build* action. This specific cache is, by far, the biggest of those used by Mica and may take seconds to hours to build depending on the size of the datasets. Having a control over the build is convenient: for instance, before disconnecting Opal from Mica, the cache has to be built so that the variable summaries remain available.
