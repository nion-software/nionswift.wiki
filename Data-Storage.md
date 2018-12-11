_This page describes a feature planned for Nion Swift 0.15._

Organization
------------
The application provides user profiles. Each profile has a list of library items. Each library item is represented by a file or an embedded section of a container such as HDF5. Library items can be designated as application-wide and they will appear in all user profiles. Read only library items can also be provided by a package.

Items within a library can be organized into collections. Collections can be a regular collection or a smart collection. The user can add/remove items from a regular collection. A smart collection uses a filter to control its contents. Collections can be associated with the application, in which case they will be available to all profiles, or with a profile, in which case they will be specific to the profile.

User Interface
--------------
The user is presented with panels for libraries, collections, filter, and data.

The libraries panel shows all library items in the profile. The libraries panel includes an All entry which is the aggregate of all included libraries. The user can add and remove libraries at any time.

The libraries panel will display badges for library items for the following conditions: needs update, missing items, duplicate items, incomplete (references to items outside of itself).

A special _Working_ library item is always present to put acquisition and other results that don't get stored directly in another library item. The Working library item can either be configured to be an application-wide library item or specific to a profile. The user is allowed to specify a location (so as to put in on an SSD drive, for instance) by using a menu item such as `Use as Working Library`.

The collections panel shows the collections for the selected libraries. It includes two special entries: All and Current Session. The user can create and delete collections. Deleting a collection will not delete the items within the collection. The user can add and remove items from a regular collection. The user can delete underlying items from both regular and smart collections.

A special _All_ collection and a special _Current Session_ are predefined smart collections.

A future extension may allow a hierarchy of collections.

When libraries or collections are selected and have focus, the inspector provides the ability to change attributes about the library.

The filter panel allows the user to specify a filter. A filter can be saved as a smart collection. The filter panel includes an interface for text search, rating and flag search, and can be expanded with additional criteria.

The data panel shows the items in the selected library(s) or collection(s), filtered by the filter described in the filter section. Items may include data items, connections, data structures, and computations.

The user can move or items between libraries by selecting a library and dragging the desired items to a separate library. The user can copy items by snapshot or duplicate and then dragging the new item to the desired location.

The user can add items to a regular collection by selecting the desired items and dragging them to a regular collection. Dragging items from a collection to a library is not allowed.

The user should be able to determine where an item is stored, whether it be an individual file or as part of an aggregate library. A menu item to show in library; and show in Finder/Explorer is provided.

- Libraries
  - Working
  - Library 1
  - Library 2

- Collections
  - Current Session
  - ... per library file selected

- Filter
  - By text

- Data
  - Spectrum 32
  - Image 16

Library Items
-------------
A library item provides a list of data items and associated workspaces, display items, collections, connections, data structures, and computations.

A library file is a library item stored in a file. Data items are stored in folders tracked by the library item or generated upon use.

A library aggregate is a library item stored within a single file containing both the description of the library item and the data items referenced by the library item.

A library file may be configured to recursively or non-recursively load all files matching its data item file criteria starting from its directory or from an explicitly listed directory, or may explicitly list specific absolute or relative files.

A library file may contain additional metadata about individual data items if the data item file format is read-only or otherwise cannot store the required information. In this case, a UUID will be assigned and associated with a file path.

HDF5 Libraries
--------------
There are several ways in which HDF5 files may be used.

A library file may place HDF5 files representing data items within its directory.

A library file may reference HDF5 read-only files. In this case metadata about individual items within the HDF5 file are stored in the library file.

A library package itself may be stored in an HDF5 file with the library item data and the data items together.

Importing
---------
A user may import a directory, recursively or non-recursively. They can decide which file types are valid input types and also decide the output types for each data class.

Data files can be imported by converting to a native format and copying into a read/write library. The file becomes managed.

Data files can be also be imported by copying the original file into the library as read-only or read-write depending on file format and user preference. The file becomes managed.

Data files can be also be imported by referencing the original file as read-only or read-write, depending on file format and user preference. The file becomes referenced.

Data files have associated data item info (data description, metadata) that is stored separately for non-native formats that don't already contain it. The data item info is always managed.

Data files may have multiple data items associated with the single file (HDF5 x multiple data sets).

Data can be exported to various formats, but to retain all info such as data description, metadata, computations,
relationships, displays and provenance, only the native HDF5-based library item will suffice.

Exporting data can be a copy or a move operation.

When importing a HDF5-based library item, user has the option of importing a read-only frozen reference, or importing by recreating the data in native format and become managed, severing ties to the original library item.

Importing folders; exporting folders. Watched folders.

Library Properties
------------------
A library file has properties:
  - Folder location (absolute or the library file containing directory if None)
  - Read file types
  - Write file types (per data class: 1D, 2D, SI, 4d, EELS spectra, etc.)
  - Locked (no data can be overwritten)
  - Writeable (metadata can be written)

Data Item Discovery
-------------------
Data item discovery is specific to the library type.

For a library directory, data item discovery is performed by scanning through the library directory and looking for files matching the library criteria for being a data item.

Ideally, this can happen asynchronously so that the UI is available almost immediately.

To happen asynchronously, a requirement is that libraries need to be able to gracefully connect dependent and source objects as they become available.

Duplicated items are noted, but only the first one encountered is active. The ordering is arbitrary. The only way to resolve duplicated item issues is to ensure only one item is loaded.

Sanity Checks
-------------
The loader should have sanity checks to avoid trying to load huge files that were improperly written.

The loader should also have other sanity checks to avoid cases where the application cannot launch due to a corrupt library.

Library Versioning
------------------
Library items on disk are versioned and informally split into folders by version.

The version folders are loaded starting with the latest version directory and working backwards.

For any version directory, if the version is newer than latest version, it is ignored and log message is printed.

For any version directory, if the library item has already been loaded (determined by uuid), it is ignored and log message is printed.

For the latest version directory, if the file version is older than the latest version, it is migrated to the latest version and rewritten to disk and a log message is printed.

For any version directory except the latest, if the version is older than the latest version, it is migrated to the latest version and rewritten to disk in the latest version directory and a log message is printed.

Danger: Modifying an older version after migration (using old software) will mask future migrations.

Question: Is allowing old versions in as read-only an acceptable thing?

The user is provided a clean-up command to delete older versions and older version folders. This could be automatic after a release is stable.

Exporting
---------
The user can create a new library item based and move or copy items into it.

The user can also export selected items to a new library item. When exporting rather than just rearranging into a new library item, items are not given a new UUID. It is up to the user to manage the duplication.

New Items
---------
New items that are created as a result of processing are placed into the same library from which their first data item is located. The user must move the item to a new library if desired. If the same library is read-only, then the new item is placed into the _Working_ library.

Acquisition always places items into the _Working_ library.

If the user specifies a target library, then new items that would otherwise go into the _Working_ library will go into the target library.
