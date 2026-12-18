Taxonomies
==========

The taxonomies describe the search criteria of each document type (variables, datasets, studies and networks). Go to **Settings > Taxonomies** to browse them, to order and show or hide the variable taxonomies, and to edit the Mica taxonomies.

Browse
------

The taxonomies are listed by document type, with their vocabularies (the search criteria) and their terms. Selecting a taxonomy, a vocabulary or a term shows its properties and its translations. The tree can be filtered by name.

Variable Taxonomies
-------------------

The variable taxonomies come from the primary Opal server, from the taxonomies plugins and from the taxonomy files (``.yml``) added to the ``/taxonomies/variable`` folder of the Mica files (see the *Files* page). Their order is the one of the search, it can be changed with the *Move up* and *Move down* actions. A variable taxonomy can also be hidden in (or shown again to) the search.

Mica Taxonomies
---------------

The search criteria of the Mica taxonomies (study, dataset, network and variable properties) can be edited:

* **Add criterion**: a criterion is described by a unique ``Name``, a ``Title`` and a ``Description`` (in each language). Under **Definition**, the ``Field`` is the path of the document property (for instance ``model.methods.design`` for a study form field), the ``Type`` tells how the field is indexed (a keyword is matched exactly, a text is analysed, numbers can be searched by ranges), ``Localized`` if the field has one value per language, ``Range terms`` if the terms are intervals. A criterion can also apply to one class of documents only (for instance collected datasets or harmonization protocols). Under **Display**, one can choose whether the criterion is hidden from the search, shown as a facet (with its position and whether it is expanded) and how its terms are sorted.
* **Add term**: a term is a value of the field (or a range ``from:to`` for a range criterion), with a ``Title``, a ``Description`` and ``Keywords`` useful when building search requests. The matching value must also be in the form schema of the field (see :doc:`../content/document`), otherwise no document can be found with it.

Built-in criteria cannot have their definition changed, only their texts and display. The changes are applied once the taxonomy is saved.

.. note::

  A change of the criteria definition (field, type, localized, range) applies to the search once the documents index is rebuilt (see :doc:`indexing`).

.. note::

  Despite the fact that collected datasets and harmonization protocols can have different fields, there is only one taxonomy that applies to both document types. See the ``className`` search criterion that allows to discriminate datasets by their specific type. The variable model cannot be configured as it lives in Opal, but the variable properties taxonomy can be adjusted.
