[Geospatial Integrity of Geoscience Software](https://gigs.iogp.org/) (GIGS) is a test suite published
by the [International Association of Oil & Gas Producers](https://www.iogp.org/) (IOGP) Geomatics Committee.
This is the same committee that produces the [EPSG geodetic dataset](https://epsg.org).
The GIGS tests can be executed (among other forms) through the [OGC GeoAPI](https://www.geoapi.org/) standard interfaces.
This page describes how to run the tests.

# Installation and execution

1. [Install PROJ-JNI](Install) if not already done.
2. [Install GIGS runner through GeoAPI](https://github.com/IOGP-GIGS/GIGSGeoAPI) if not already done.
3. Execute `mvn exec:java` in the `GIGSGeoAPI` directory.
4. In the file chooser, browse to the `PROJ-JNI/target` directory and select the two following files (ignoring version number):
   * `proj.jar` — the PROJ-JNI main code.
   * `seshat.jar` — optional, but GIGS tests require a JSR-385 implementation. Any other JSR-385 implementation should work.

Result should be like below:

![GIGS on PROJ](https://user-images.githubusercontent.com/1324414/216836138-f19e24fc-b6f0-4694-b38f-157dbd067a95.png)


# Disabled tests

Some aspects of the tests are disabled.
For example sometime the name of a CRS according PROJ is slightly different than what GIGS expected.
We have not yet identified if this is caused by differences in the EPSG database version used by PROJ and GIGS,
or if this is for another reason.
Disabled aspects are listed there:

* [GIGS.properties](https://github.com/OSGeo/PROJ-JNI/blob/main/src/main/resources/META-INF/GIGS.properties)

When some aspects of a test are disabled,
the green line in above image appears shorter.
When a test is fully skipped, the line appears in gray.


# Test failures

A few test failures are reported.
We have not yet identified if this is a PROJ issue, a PROJ-JNI issue, or an error in GIGS tests.
