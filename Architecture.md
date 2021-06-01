# Namespaces and Packages

The `nionswift` project is split into various packages and namespaces.

The [Developer Installation](Developer-Installation) is useful to read before reading this page to get an overview of the various packages and to understand how Nion Swift is launched.

The `nion.utils` namespace in the [`nionutils`](https://github.com/nion-software/nionutils/) package contains utility functions and classes used by the other packages.

The `nion.ui` namespace in the [`nionui`](https://github.com/nion-software/nionui/) package contains a general Pythonic user interface API.

The `nion.data` namespace in the [`niondata`](https://github.com/nion-software/niondata/) package contains data processing algorithms and works in conjunctions with NumPy and Scipy.

The `nion.swift.model` namespace in [`nionswift`](https://github.com/nion-software/nionswift/) package contains the non-UI portion of Nion Swift. Classes in this namespace do not utilize UI widgets or canvas items, although they may utilize a drawing context. They also do not reference anything in the `nion.swift` namespace.

The `nion.swift` namespace in [`nionswift`](https://github.com/nion-software/nionswift/) package contains the UI portion of Nion Swift. Classes in this namespace may reference anything in any other namespace.
