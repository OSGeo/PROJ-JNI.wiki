# Project layout proposal
This page proposes a Maven project layout for adressing issue #40.
The current project is organized as a single Maven module
(all artifacts in this page are in the `org.osgeo` group):

```
proj
```

The project could be reorganized as a modular Maven project as below.
Most users would import only `proj` (as today) and ignore the rest:

```
proj-platform
├─ proj
├─ proj-bin
└─ proj-wasm
```

`proj-platform` would be the place where to declare things that are common to all modules,
such as license and link to the project. The most important thing regarding issue #40 is
the `<profiles>` declaration as shown in
[this comment](https://github.com/OSGeo/PROJ-JNI/issues/40#issuecomment-1078933533).
This is the place where we detect the platform (Windows, Linux, MacOS…)
and put the information in a property to be used in `<classifier>` element.
All sub-modules inherit this information.

`proj` is as today, except that the directory is moved as a sub-directory of `proj-platform`.

`proj-bin` would contains a link to PROJ source code using
[GitHub sub-modules](https://github.blog/2016-02-01-working-with-submodules/),
i.e. we do not copy PROJ source code, we only link to a specific commit.
This module would also contains all necessary `pom.xml` stuff for compiling
PROJ and PROJ-JNI for the current platform.
The build is configured for producing a JAR file with the classifier detectedd by `proj-platform`.

`proj-wasm` (or other name) would be optional module where other binding experiments can be done.
Those modules should be optional.
