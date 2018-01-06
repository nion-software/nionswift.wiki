The programming interface (API) allows users and developers to extend the functionality using Python.

The application may evolve and the API needs to be designed with that evolution in mind.

As much as possible the API should use standard Python practices.

The API may be split into modules representing different types of functionality.

   * Library API for manipulating library items and relationships between library items.
   * User Interface API for presenting user interfaces.
   * Interactive API for presenting interactive or procedural scripts.
   * Data API for manipulating data and calibrations (based on NumPy/SciPy).

In addition to the API provided by the application itself, extensions and plug-ins may themselves provide additional
APIs.
