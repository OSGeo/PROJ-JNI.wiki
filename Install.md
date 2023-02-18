# Installation instruction

The project has not yet been deployed on Maven Central,
because we have not yet resolved how to include native libraries
(see [issue #40](https://github.com/OSGeo/PROJ-JNI/issues/40)).
For now it has to be built from sources.
The steps are:

* Install Java 11 or later.
* [Install PROJ](https://proj.org/install.html)
* [Install Apache Maven](https://maven.apache.org/install.html)
* Clone PROJ-JNI and compile:

```shell
git clone https://github.com/OSGeo/PROJ-JNI
cd PROJ-JNI
mvn install
```

The results will be the following files in the `target` directory.
The `*.so` file may have a different name depending on the host operating system.

* `proj-2.0-SNAPSHOT.jar`
* `libproj-binding.so`
* `geoapi-3.0.2.jar` (a dependency)
* `unit-api-2.1.3.jar` (a dependency)
* `seshat-1.3.jar` (copied for convenience but can be ignored – see below)

Only the `*.jar` files need to be kept
(a copy of the `*.so` file is bundled inside the `proj-*.jar` file).
The JAR files should be kept together in the same directory for allowing automatic completion of class path
(e.g. for running the [example](https://github.com/OSGeo/PROJ-JNI/tree/main/example) without specifying the dependencies).
That directory can be anywhere.

It is recommended to add a JSR-385 (Units of Measurement) implementation on the class path.
PROJ-JNI accepts any implementation. Examples are
[Indriya](https://github.com/unitsofmeasurement/indriya/) and
[Seshat](https://github.com/unitsofmeasurement/seshat/). The latter supports
[some EPSG codes](https://unitsofmeasurement.github.io/seshat/api/tech.uom.seshat/tech/uom/seshat/Units.html#valueOfEPSG(int))
for Units of Measurement.
