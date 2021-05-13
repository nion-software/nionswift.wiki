_This page describes a feature planned for a future version._

_This page is a work in progress._

## Reference Frame

A reference frame describes a set of coordinate systems.

Reference frames are composed of axes. The axes may be dependent (spatially related) or independent (angle + energy).

Reference frames may be common to multiple data arrays. For example, a scan may produce multiple channels of data that shares a reference frame. Axes within different reference frames may be related also. For example, a 2D image summed in one dimension will share the other dimension with the 2D image.

A reference frame may contain multiple coordinate systems. For example a scan may have a spatial coordinate system measured in nanometers, a temporal coordinate system measured in seconds, and angular coordinate system measured in radians associated with the geometry of the detector.

A complex reference frame, such as temporal or angular, may need another parameter (pixel time or camera length). Should the extra parameter be implicit in the data (i.e. grabbed from metadata) or explicitly stored in the reference frame?

Reference frames may also be relative to another reference frame. A scan may have a sub-scan. The two will be related.

Reference frames may not align with image axes, i.e. a reference frame may be rotated.

## Coordinate System

A coordinate system is a component of a reference frame that can describe how coordinates are used. (?)

A coordinate system can be calibrated, discrete or continuous, or fractional / normalized.

Are coordinate systems separate from calibrations? Are they separate from reference frames?

Applications may not know required coordinate systems ahead of time; so adding adding / removing coordinate systems should be possible.

## Calibrations

Calibrations describe a mapping between a pixel coordinate and a coordinate system. They are typically comprised of an offset, scale, and units and transform values according to `x' = x * scale + offset`.

Calibrations may be used to display calibrated coordinates to users.

## Coordinates and Metrics

Coordinate is a point within a coordinate system. Metric is a distance within a coordinate system.

Applications need to have a variety of mechanisms for specifying coordinates and storing them persistently. In some cases, an application requires a physical coordinate, such as 0eV for a channel graphic highlighting the zero loss peak. In other cases, an application requires a pixel coordinate, such as this pixel on this detector is non-responsive. And in other cases, an application requires a fractional coordinate, such as this area represents 25% of an image.

Coordinates need to be associated with a coordinate system and, in turn, a reference frame.

Shapes, such as points or rectangles, use multiple coordinates - so what is the best way to represent coordinates sharing a common reference frame? Shapes may have multiple natural representations: a pixel rectangle should be specified as width/height from a reference point and have zero rotation; whereas a rotatable mask rectangle may be specified as a continuous point center, size, and rotation.

Discrete pixel coordinates may represent top-left (for a sub-area of a 2D image) or centers of pixels (for a line on a 2D image).

## Other Comments

Andrew submits that coordinate systems may be really close (temporally) but not quite be the same. What tools exist to align and link those slightly departed coordinate systems?
