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

* `proj-1.0-SNAPSHOT.jar`
* `libproj-binding.so`
* `geoapi-3.0.1.jar` (a dependency)
* `unit-api-1.0.jar` (a dependency)
* `seshat-1.1.jar` (an optional dependency, can be replaced by other JSR 363 implementations)
