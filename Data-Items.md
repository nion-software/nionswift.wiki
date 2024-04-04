# Data Items Version 1

In the first version of data items, a data item contains scalar/complex/rgb/rgba values stored contiguously.

The data item can be organized into 1D or 2D datums. The datums can optionally be organized into collections, and the datums or collections optionally into a sequence. There must be exactly one datum dimension group, zero or one collection dimension group, and zero or one sequence dimension group.

The data item knows the size and data type of the data. It knows the description of the data (sequence-yes-no/collection-rank/datum-rank). It also knows the calibration for each dimension and the intensity calibration, both expressed in an offset/scale formula with string units, a timestamp, timezone, and timezone offset. Finally it knows about a metadata dictionary associated with the data.
