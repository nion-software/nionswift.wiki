_This page describes a feature planned for a future version of Nion Swift._

# Data Items Version 1

In the first version of data items, a data item contains scalar/complex/rgb/rgba values stored contiguously.

The data item can be organized into 1D or 2D datums. The datums can optionally be organized into collections, and the datums or collections optionally into a sequence. There must be exactly one datum dimension group, zero or one collection dimension group, and zero or one sequence dimension group.

The data item knows the size and data type of the data. It knows the description of the data (sequence-yes-no/collection-rank/datum-rank). It also knows the calibration for each dimension and the intensity calibration, both expressed in an offset/scale formula with string units, a timestamp, timezone, and timezone offset. Finally it knows about a metadata dictionary associated with the data.

# Data Items Version 2

The second version of data items have expanded capabilities, incorporating ideas from HDF5, Pandas, HyperSpy, xarray, and other libraries.

As before, data items should be fully mappable to both HDF5 and a simpler JSON + Numpy directory structure or zip file.

The new data items can support more complex organization. Key features include:

- Numeric value structures: scalar, complex, rgb, rgba, vector, tensor.
- General value structures including strings and timestamps.
- Data dimensions 0d, 1d, 2d, and 3d.
- Data organized into dimension sets, 1d, 2d, or 3d each.
- Data stored contiguously or sparsely.
- Datum dimension set corresponds to the final enclosed dimension set.
- Collection/sequence dimension sets correspond to enclosing dimension sets. 
- Hierarchical organization into arrays, lists, structures and dictionaries.
- Sub-views of data within hierarchy.
- Intensity scales specified by formula.
- Dimension scales specified by formula or coordinates. Sharable.
- Arbitrary number of intensity scales attached to datum dimension set.
- Arbitrary number of dimensional scales attached to each dimension.
- Calibrations adhering to a unit standard.
- Reference frames as list of dimension scales attached to dimension sets. Shareable.
- Numeric data types, strings, timestamps, and references within data item.
- Efficient conversions to various Python structures: numpy, pandas, xarray.
- Optionally include schema at various levels of organization.
  - Schema can separately describe recommended displays and reductions.
- Attachable storage handler, ndata, hdf5, zarr, etc.
  - Supports partial paging to memory/disk
- Fully observable (data, properties, insert/remove, etc.)
- Data item is an interface with storage and memory drivers for implementation
- Storage and memory drivers should have the ability to:
  - Be local or remote with optimizations
  - Slice and reduce optimizations
  - Asynchronous access that may not occur instantly
  - Pipelined updates (partial data updates)
  - Use the GPU
  - Specify a primary in-memory storage mechanism (numpy array, pandas table, h5py memory mapped, gpu, etc.)
- Improved definition of formal vs informal attributes.
- Formal attributes:
  - Units (nm, ms, etc.), dimension scales, quantity type (length, time, etc.), reference frames
  - Domain (time or space vs frequency)
  - Provenance
  - Validity/timestamp of arbitrary data slices
    - Part of data from one scan, part from another.
  - Timestamps and timezone.
- API
  - Fall back to old API when possible.
  - Improved indexing (xarray data.loc\[calibrated\]) (TBD).

## Proposed Migration

- Merge data item and data and metadata objects
- Define better terminology and use it
- Deprecate old methods and eliminate use within Nion libraries

## HyperSpy

- How is calibration supported?
- Indexing is interesting
- Possible data ordering issue
- Not sure if it supports 5D data

## Pandas

- Only supports 1D Series and 2D DataFrame
- No support for calibration info.

## Tensorflow

- Ragged lists

## xarray

- DataArray is very close to DataAndMetadata
- Does not support data loading/unloading
- Does not support generated coordinates -- coordinates are explicit array
- Missing intensity calibration?
- DataSets have common dimensions.
- Includes dimension names, coordinates

## zarr

- Storage

# References

- [HyperSpy](https://hyperspy.org/)
- [Pandas](https://pandas.pydata.org/pandas-docs/stable/)
- [xarray](http://xarray.pydata.org/en/stable/)
- [zarr](https://zarr.readthedocs.io/en/stable/index.html)
- [NetCDF](https://www.unidata.ucar.edu/software/netcdf/)
- [Climate Metadata](http://cfconventions.org/cf-conventions/cf-conventions.html)
- [The Units Ontology](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3468815/)
- [HDF5 Units Proposal](https://forum.hdfgroup.org/t/machine-readable-units-format/5480)
- [HDF5 dimension scale critique](https://www.unidata.ucar.edu/blogs/developer/en/entry/dimensions_scales)
