_This page describes a feature planned for a future version._

## Coordinate Systems

Coordinate systems describe a physical space in which data resides. Some examples:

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
