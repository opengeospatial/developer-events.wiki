Please add here information about your proposed projects.

<img src="https://pygeoapi.io//img/pygeoapi-logo.png" width="100"/>

# Improve documentation for the MongoDB provider on pygeoapi

[pygeoapi](https://pygeoapi.io/) is a Python server implementation of the OGC API suite of standards. The project emerged as part of the next generation OGC API efforts in 2018 and provides the capability for organizations to deploy a RESTful OGC API endpoint using OpenAPI, GeoJSON, and HTML.

pygeoapi supports [publishing vector data as OGC API Features, using a series of providers](https://docs.pygeoapi.io/en/stable/data-publishing/ogcapi-features.html), one of them being the document database [MongoDB](https://en.wikipedia.org/wiki/MongoDB).

The [MongoDB section on the pygeoapi documentation](https://docs.pygeoapi.io/en/stable/data-publishing/ogcapi-features.html#mongodb) helps users to configure pygeoapi, in order to use this provider. Currently, this section is very minimal. Here are some suggestions to improve this section:

* Add one sentence description of MongoDB (see other providers like OGCR as an example).
* Add any other information you may think it is relevant for people attempting to use this driver - for instance, how they can convert a GeoJSON into a format that is digestible by MongoDB.

In order to gain an understanding of how to use MongoDB as a backend provider for features in pygeoapi, you may try to run it first. This is a [docker-composition](https://github.com/geopython/pygeoapi/tree/master/docker/examples/mongo) to help you with that. If something does not work as expected, please fill an issue on the [pygeoapi issue tracker](https://github.com/geopython/pygeoapi/issues)

If you want, [here](https://github.com/doublebyte1/features.byteroad.net) is another example of how-to use pygeoapi with a MongoDB provider. You can read more about it, in this [blog post](https://doublebyteblog.wordpress.com/2021/11/16/mapping-the-ivaucher/).

An issue for this project was created [here](https://github.com/geopython/pygeoapi/issues/1210). If you plan to work on it, please assign yourself to the issue, so that others know you're working on it.

When you're ready, you can [update the documentation](https://github.com/geopython/pygeoapi/blob/master/docs/source/data-publishing/ogcapi-features.rst) with a Pull Request. The pygeoapi project thanks for your contribution!

Mentors for this project: [@doublebyte1](https://github.com/doublebyte1/), [@pascallike](https://github.com/PascalLike) and other geopython mentors.

<img src="https://pygeoapi.io//img/pygeoapi-logo.png" width="100"/>

# Update to MongoDB 6 on docker examples of pygeoapi

[This](https://github.com/geopython/pygeoapi/tree/master/docker/examples/mongo) docker-composition provides an example of how-to use [pygeoapi](https://pygeoapi.io/) with the [MongoDB](https://en.wikipedia.org/wiki/MongoDB) provider, for publishing collections as OGC API Features. The example still uses MongoDB 5.03, although Mongo 6 was released more than one year ago.

It would be useful to test if the example still works with mongo 6. If it does, we should upgrade the [tag of the docker image](https://github.com/geopython/pygeoapi/blob/master/docker/examples/mongo/docker-compose.yml#L56). If it doesn't, then we should at least create an [issue](https://github.com/geopython/pygeoapi/issues) to investigate it further.

An issue for this project was created [here](https://github.com/geopython/pygeoapi/issues/1211). If you plan to work on it, please assign yourself to the issue, so that others know you're working on it.

When you're ready, you can [update the docker-composition](https://github.com/geopython/pygeoapi/tree/master/docker/examples/mongo) with a Pull Request. The pygeoapi project thanks for your contribution!

Mentors for this project: [@doublebyte1](https://github.com/doublebyte1/), [@pascallike](https://github.com/PascalLike) and other geopython mentors.

<img src="https://pygeoapi.io//img/pygeoapi-logo.png" width="100"/>


# GeoAPI Java-Python bridge using Panama

GeoAPI 3.0 is an [OGC standard](https://www.ogc.org/standard/geoapi/) published in 2011 and updated in 2017 and 2023.
GeoAPI defines Java interfaces in `org.opengis` packages
for performing tasks related to metadata and referencing services in an implementation independent way.
Known implementations are
[Apache Spatial Information System (SIS)](https://sis.apache.org/) and
[JNI binding for PROJ](https://github.com/osgeo/PROJ-JNI).
The GIGS test suite, described below, is an example of GeoAPI usage.

On the GeoAPI 4.0-SNAPSHOT development branch, GeoAPI contains experimental Python interfaces in `opengis` modules.
The [Python interfaces](http://www.geoapi.org/snapshot/python/index.html) cover approximately the same services than
[Java interfaces](http://www.geoapi.org/3.0/javadoc/org.opengis.geoapi/module-summary.html), namely metadata and referencing.
Those interfaces are implemented by a small proof of concept using GDAL.
This work is still in progress.

Having the same standard available in both Java and Python makes possible to expand GeoAPI interoperability across programming languages.
It is possible for a Python developer to invoke a GeoAPI method implemented in Java, and conversely.
This bidirectional interoperability is implemented by the `geoapi-java-python` module,
which provides a bridge between arbitrary GeoAPI implementations in both languages.
This bridge frees developers from the need to care themselves about the other language.
Developers of a Java library do not need to think about Python, and
Developers of a Python library do not need to think about Java.
The `geoapi-java-python` module will handle automatically the interoperability between those two programming languages
for the services covered by GeoAPI interfaces.

The `geoapi-java-python` module is currently implemented using Java Native Interfaces (JNI).
Consequently, this module contains C/C++ code which must be compiled and bundled together with the Java and Python code.
This is troublesome because while Java and Python and platform independent, C/C++ is not.
Distributing native code together with a Java application is difficult.
Fortunately latest Java versions provide a new mechanism which frees us from this constraint:
the [Panama project](https://openjdk.org/projects/panama/).
The Foreign Function & Memory API is available as a
[preview feature in Java versions 19, 20 and 21](https://openjdk.org/jeps/442).
Tutorials are available [here](https://www.baeldung.com/java-project-panama) and
[here](https://foojay.io/today/project-panama-for-newbies-part-1/) for examples.

The proposed mentored work is to replace JNI by Panama in the
[GeoAPI Java-Python module](http://www.geoapi.org/java-python/index.html),
even if Panama is still a preview feature on Java platforms.
If you would like to work on this task, please assign yourself or post a comment
on the [GitHub issue](https://github.com/opengeospatial/geoapi/issues/73).
The work would be done on a GeoAPI branch or clone, then merged by a pull request when completed.

Mentors for this project: [@desruisseaux](https://github.com/desruisseaux/)


# GIGS tests through GeoAPI

The [Geospatial Integrity of Geoscience Software](https://gigs.iogp.org/) (GIGS) tests are published by
the [International Association of Oil & Gas Producers](https://www.iogp.org/) (IOGP) Geomatics Committee.
This is the same committee that publishes the [EPSG geodetic dataset](https://epsg.org/).
The GIGS tests are available in a form that can be executed by Java software through
the [OGC GeoAPI 3.0.2](https://www.geoapi.org/) standard interfaces.
Known implementations capable to run GIGS tests are
[Apache Spatial Information System (SIS)](https://sis.apache.org/) and
[JNI binding for PROJ](https://github.com/OSGeo/PROJ-JNI/wiki/GIGS-tests).

GIGS tests data are [published as text files](https://github.com/IOGP-GIGS/GIGSTestDataset),
which are in turn parsed for producing
[JUnit tests](https://iogp-gigs.github.io/GIGSGeoAPI/org.iogp.gigs/org/iogp/gigs/package-summary.html).
Those JUnit tests can be executed directly by the build system of a Java library,
or can be executed by a graphical runner illustrated below:

<img src="https://user-images.githubusercontent.com/1324414/216836138-f19e24fc-b6f0-4694-b38f-157dbd067a95.png"/>

GIGS tests are organized in series, the main ones being 2000, 3000 and 5000.
Series 2000 is about creating geodetic objects from user definitions.
Series 3000 is about creating geodetic objects from EPSG codes.
Series 5000 is about performing coordinate operations.
Currently only series 2000 and 3000 have been converted to JUnit tests.
The most interesting series, namely 5000, needs to be implemented.
If you would like to work on this task, please assign yourself or post a comment
on the [GitHub issue](https://github.com/IOGP-GIGS/GIGSGeoAPI/issues/10).
The work would be done on a GIGSGeoAPI branch or clone,
then merged by a pull request when completed.

Mentors for this project: [@desruisseaux](https://github.com/desruisseaux/)


# Resolve GeoTools conflict with GeoAPI

Standard interfaces in the `org.opengis` packages were initiated at OGC in 2000.
GeoTools joined the effort 2 or 3 years later as one contributor among others,
then left the effort about 6 years later.
After their departure from the GeoAPI project,
GeoTools forked a milestone of GeoAPI in a state of work in progress,
then added their own developments on top of it.
The milestone forked by GeoTools was not an OGC release.
The only releases (as parts of larger standards before GeoAPI 3)
approved by OGC were 1.0, 2.0, 3.0.0, 3.0.1 and 3.0.2.
The GeoAPI history is explained in more details, with links to archives,
[here](https://desruisseaux.github.io/history/GeoAPI.html).

GeoAPI is open source. Consequently forks are allowed by the license.
But ethic requires that forks change their package names for avoiding conflicts with the original project.
GeoTools has not done such renaming and uses the `org.opengis` name in a way that conflict with OGC standard.
Given that OpenGIS® is a registered OGC trademark and can legally not be used without OGC authorization,
GeoTools must either comply with OGC standard or rename their fork.
There is three possible strategies:

1. Cut all links to GeoAPI: rename `org.opengis` packages with a search-and-replace.
2. Gradual transition: comply with standard, and keep untouched for now the `org.opengis` packages not yet in conflict with an approved OGC standard.
3. Immediate transition: comply with standard and rename the other `org.opengis` packages.

Option 1 is easiest.
Option 2 is the less disruptive one for users.
Option 3 is not significantly easier or more difficult than 2.
Any of those options can probably be completed during the code sprint by any volunteer.
The result can be put on a branch with all GeoTools JUnit tests passing.
At this point the conflict is technically resolved.
The GeoTools project may want to take this opportunity for adding some refactoring of their own,
but this would be an extra task not strictly part of the conflict resolution task.

If option 2 or 3 is selected and if GeoTools wants to participate to the definition of interfaces in `org.opengis` packages,
they are welcome to join the OGC GeoAPI Standard Working Group.

Mentors for this project: [@desruisseaux](https://github.com/desruisseaux/),
preferably together with a GeoTools volunteer if any.


# Vectorization of coordinate operations in Apache SIS

The internal design of map projection implementations in [Apache SIS](https://sis.apache.org/) makes them well suited to vectorization.
In particular, Apache SIS does an effort for separating the linear parts from the non-linear parts of map projection formulas.
The result is a larger fraction of map projection formulas handled by affine transform matrices,
which are one of the most typical targets for vectorization, and a smaller non-linear kernel.
We would welcome volunteer for experimenting the application of [Java new vector API](https://openjdk.org/jeps/438)
to coordinate operations in Apache SIS.
Because vector API is still an incubating feature on the Java platform,
that work would be done on an Apache SIS branch or clone.

Mentors for this project: [@desruisseaux](https://github.com/desruisseaux/)


# Use Apache SIS

Apache Spatial Information System (SIS) provides metadata,
referencing services and some raster support with a strong focus on OGC/ISO standards.
We propose mentoring for projects wanting to use (or try to use) Apache SIS
for their referencing services or for exploiting geospatial data from TIFF or netCDF files.
The [How to](https://sis.apache.org/howto.html) page can be used as a starting point,
and should be expanded with new use cases.

Mentors for this project: [@desruisseaux](https://github.com/desruisseaux/)

***

<img src="https://raw.githubusercontent.com/geostyler/geostyler/main/docs/Geo_Styler_Logo_300_RGB.jpg" alt="geostyler-logo" height="50">

# Improve parsing of mapbox-styles with GeoStyler

The GeoStyler is based on multiple parsers to translate between different style formats.

As mapbox-styles are officialy supported by the [OGC API – Styles](https://docs.ogc.org/DRAFTS/20-009.html) the [geostyler-mapbox-parser](https://github.com/geostyler/geostyler-mapbox-parser) will increase in importance. The difficulty is that the conceptual approach of the [geostyler-style](https://github.com/geostyler/geostyler-style) is layer based like in SLD, OpenLayers, QGIS, etc. The mapbox-style on the other hand is map based and so the geostyler-mapbox-parser lacks some essential features that are needed to realize a seemless translation.

The goal of this project is to reevaluate the currently used concepts and identify missing features and add them if possible.

Mentors for this project: [@kaivolland](https://github.com/kaivolland/), [@jansule](https://github.com/jansule).
