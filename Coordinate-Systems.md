_This page describes a feature planned for a future version._

_This page is a work in progress._

## Reference Frame

A reference frame describes a set of coordinate systems.

Applications need to have a variety of mechanisms for specifying coordinates and storing them persistently. In some cases, an application requires a physical coordinate, such as 0eV for a channel graphic highlighting the zero loss peak. In other cases, an application requires a pixel coordinate, such as this pixel on this detector is non-responsive. And in other cases, an application requires a fractional coordinate, such as this area represents 25% of an image.

Reference frames are composed of axes. The axes may be dependent (spatially related) or independent (angle + energy).

Reference frames may be common to multiple data arrays. For example, a scan may produce multiple channels of data that shares a reference frame. Axes within different reference frames may be related also. For example, a 2D image summed in one dimension will share the other dimension with the 2D image.

A reference frame may contain multiple coordinate systems. For example a scan may have a spatial coordinate system measured in nanometers, a temporal coordinate system measured in seconds, and angular coordinate system measured in radians associated with the geometry of the detector.

Reference frames may also be relative to another reference frame. A scan may have a sub-scan. The two will be related.

Reference frames may not align with image axes, i.e. a reference frame may be rotated.

## Coordinate System

* sample coordinate system
* scan context coordinate system
* scan sub-scan coordinate system
* line profile coordinate system
* energy coordinate system
* time

Data items can have separate coordinate systems for its sequence dimension, any set of collection dimensions, and the set of datum dimensions.

Multiple data items can share a single coordinate system.

Coordinate systems may be related to each other in simple or complex ways. A simple way might be a subarea of another coordinate system. A complex way might be a spatial coordinate system at a particular point of another angular coordinate system.

## Calibrations

Calibrations describe a mapping between a pixel coordinate and a coordinate system.

Calibrations may be used to display calibrated coordinates to users.

Coordinate systems may provide several equivalent mappings depending on available metadata. Examples include spatial, angular, and temporal. Each mapping may have additional options, e.g. origin, discreet vs continuous.

### Calibration Display Styles

* Pixel (integer)
* Pixel (floating point)
* Fractional
* Calibrated (default)
* Calibrated (spatial)
* Calibrated (angular)
* Calibrated (temporal)

### Origins

* Top-left origin
* Center origin

## Questions

What tools are available to build and link coordinate systems?

Which tools are affected by coordinate systems? For instance, does drawing a rectangle on data with a given coordinate system automatically draw that rectangle on other data with the same coordinate system? How would one draw a rectangle on just a single data item from the shared coordinate system set?

Andrew submits that coordinate systems may be really close (temporally) but not quite be the same. What tools exist to align and link those slightly departed coordinate systems?
