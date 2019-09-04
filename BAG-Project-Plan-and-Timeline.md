# Tasks

1. [Create BAG 2.0 Branch](https://github.com/OpenNavigationSurface/BAG/issues/19)
    * Review the existing (old) branch for BAG.
    * Create a new branch for the new work, bring over any useful work from the old branch
    * Get all work items entered into the issue tracker in the BAG github project.
    * Get latest copies of 3rd party libs (HDF5, ZLIB, libxml2) and get the building.
2. [Design: Raster API](https://github.com/OpenNavigationSurface/BAG/issues/20)
    * Complete the design of the raster interfaces for the 2.0 update. This is mostly complete, but some additional work is needed.
3. [Design: Metadata API](https://github.com/OpenNavigationSurface/BAG/issues/21)
    * Design the API extensions to BAG 2.0 to add the new Metadata layer capabilities defined in NOAA Proposal
4. [Design: C API](https://github.com/OpenNavigationSurface/BAG/issues/22)
    * Design the C API for the 2.0 interfaces.
5. [Implement: Raster API](https://github.com/OpenNavigationSurface/BAG/issues/23)
    * Implement and test the new BAG 2.0 raster interface
6. [Implement: Metadata API](https://github.com/OpenNavigationSurface/BAG/issues/24)
    * Implement the new Metadata layer interface
7. [Design: VR API](https://github.com/OpenNavigationSurface/BAG/issues/25)
    * Design the new VR interface for BAG 2.0. This will replace the existing 'vr' interface and data structures.
8. [Implement: VR API](https://github.com/OpenNavigationSurface/BAG/issues/26)
    * Implement and test the new VR interface for BAG 2.0
9. [Implement: Python bindings](https://github.com/OpenNavigationSurface/BAG/issues/27)
    * Add python bindings to BAG 2.0. This will include the implementation of the C API (which the Python bindings will wrap).
    * _NOTE_: Investigate the usage of SWIG to generate the C and Python APIs directly from C++.
10. [Documentation](https://github.com/OpenNavigationSurface/BAG/issues/28)
    * Complete the higher level documentation for the library, detailing how the library is build, and typical use cases. May also include writing 'sample' programs to illustrate library usage
11. [Testing](https://github.com/OpenNavigationSurface/BAG/issues/29)
    * Complete higher-level testing of the library. During the development, minimal unit tests will be written to ensure correct functionality of the library. This time will be allotted for higher-level tests, or to increase the unit test coverage (ie corner cases, error handling, etc)


# Timeline
1. [Implement Raster support](https://github.com/OpenNavigationSurface/BAG/milestone/2)
    * Tasks: 1, 2, 5
    * Due: Oct 1, 2019
1. [Implement the new Metadata layers](https://github.com/OpenNavigationSurface/BAG/milestone/3)
    * Tasks: 3, 6
    * Due: Nov 1, 2019
1. [Implement VR support](https://github.com/OpenNavigationSurface/BAG/milestone/4)
    * Tasks: 7, 8
    * Due: Dec 1, 2019
1. [Complete alternate API](https://github.com/OpenNavigationSurface/BAG/milestone/5)
    * Tasks: 4, 9
    * Due: Jan 15, 2020
1. [Complete testing and documentation](https://github.com/OpenNavigationSurface/BAG/milestone/6)
    * Tasks: 10, 11
    * Due: Feb 28, 2020