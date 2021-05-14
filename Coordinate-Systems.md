_This page describes a feature planned for a future version._

_This page is a work in progress._

Defining a coordinate system for data facilitates display of useful physical information about the data and also facilitates conversion between coordinates within the coordinate system and indexes into the data.

As an example, an interval graphic may be specified to be positioned at 284eV to 294eV. To convert this to an index into 1D data requires a coordinate system describing the conversion from data indexes to eV.

## Reference Frame

A reference frame describes a set of coordinate systems.

Reference frames are composed of axes. The axes may be dependent (spatially related) or independent (angle + energy).

Reference frames may be common to multiple data arrays. For example, a scan may produce multiple channels of data that shares a reference frame. Axes within different reference frames may be related also. For example, a 2D image summed in one dimension will share the other dimension with the 2D image.

A reference frame may be represented by multiple coordinate systems. For example a scan may have a spatial coordinate system measured in nanometers, a temporal coordinate system measured in seconds, and angular coordinate system measured in radians associated with the geometry of the detector.

A complex reference frame, such as temporal or angular, may need another parameter (pixel time or camera length). Should the extra parameter be implicit in the data (i.e. grabbed from metadata) or explicitly stored in the reference frame?

Reference frames may also be relative to another reference frame. A scan may have a sub-scan. The two will be related.

Reference frames may not align with image axes, i.e. a reference frame may be rotated.

## Coordinate System

A coordinate system is a specific reference frame describing the mapping of data indexes to the coordinate system values.

A coordinate system can represent physical units, data indexes, or fractional / normalized values.

Applications may not know all coordinate systems of a reference frame ahead of time; so adding adding / removing coordinate systems to reference frames should be possible.

The calibration for a particular coordinate system axis describes a mapping between a data index and a coordinate value. They are typically comprised of an offset, scale, and units and transform values according to `x' = x * scale + offset`.

Coordinate systems may be used to display calibrated coordinates to users.

## Coordinates and Metrics

Coordinate is a point within a coordinate system. Metric is a distance within a coordinate system.

Applications need to have a variety of mechanisms for specifying coordinates and storing them persistently. In some cases, an application requires a physical coordinate, such as 0eV for a channel graphic highlighting the zero loss peak. In other cases, an application requires a pixel coordinate, such as this pixel on this detector is non-responsive. And in other cases, an application requires a fractional coordinate, such as this area represents 25% of an image.

Coordinates need to be associated with a coordinate system and, in turn, a reference frame.

Shapes, such as points or rectangles, use multiple coordinates - so what is the best way to represent coordinates sharing a common reference frame? Shapes may have multiple natural representations: a pixel rectangle should be specified as width/height from a reference point and have zero rotation; whereas a rotatable mask rectangle may be specified as a continuous point center, size, and rotation.

Discrete pixel coordinates may represent top-left (for a sub-area of a 2D image) or centers of pixels (for a line on a 2D image).

## Other Comments

Andrew submits that coordinate systems may be really close (temporally) but not quite be the same. What tools exist to align and link those slightly departed coordinate systems?
