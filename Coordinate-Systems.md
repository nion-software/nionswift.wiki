* Pixel (integer)
* Pixel (floating point)
* Fractional
* Calibrated

* Top-left origin
* Center origin

Each data item can have its own intrinsic coordinate system; but there can also be shared
coordinate systems independent of any data.

* sample coordinate system
* scan context coordinate system
* scan sub-scan coordinate system
* line profile coordinate system
* energy coordinate system

What tools are available to build and link coordinate systems?

Which tools are affected by coordinate systems? For instance, does drawing a rectangle on data with a given coordinate
system automatically draw that rectangle on other data with the same coordinate system? How would one draw a rectangle
on just a single data item from the shared coordinate system set?

Andrew submits that coordinate systems may be really close (temporally) but not quite be the same. What tools exist
to align and link those slightly departed coordinate systems?
