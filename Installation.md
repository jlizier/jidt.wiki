_How to install and start using the toolkit_

## Introduction

Here we describe how to install and start using the toolkit (it's pretty simple!)

## Download

Download the latest distribution; either (note: these distributions are suitable for all platforms):
 1. git repository -- by taking a `git clone` of this repo. This is the bleeding edge to stay right up to date. See [https://github.com/jlizier/jidt](https://github.com/jlizier/jidt) for repo details, and [AntScripts](AntScripts) for build instructions as you will have to build it yourself from the repo; or
 1. [v1.6.1 full distribution](https://lizier.me/joseph/software/jidt/download.php?file=infodynamics-dist-1.6.1.zip) -- this is recommended for users preferring not to use git (includes jar file, javadocs, demonstrations, unit tests and build scripts).

See all distributions and brief descriptions at [Downloads](Downloads).

## Dependencies

None! You don't need any other downloads to start using this code _in general_.

There are only dependencies if:
 1. You don't have java installed - [download the Java SE / JDK](http://www.oracle.com/technetwork/java/javase/overview/index.html). It's better to install the JDK (development kit) instead of [JRE](http://java.com/) (runtime environment), since this will allow you to make Java code changes instead of only running the java code. Also make sure to install 64-bit Java if you are on a 64-bit machine, and that you set the `JAVA_HOME` environment variable ([Google set JAVA_HOME](https://www.google.com/search?q=set+JAVA_HOME) if you're unsure how to do that);
 1. You wish to (re-)build the project (if you're changing the source files or using a git checkout instead of downloading the zip) using the `build.xml` script - this requires [ant](http://ant.apache.org/). See [AntScripts](AntScripts) for build instructions;
 1. You wish to run the JUnit test cases - this requires [JUnit](http://www.junit.org/) - for how to run JUnit with our ant script see [JUnitTestCases](JUnitTestCases) and [AntScripts](AntScripts);
 1. You wish to use the GPU estimators - this requires a CUDA-enabled GPU card, and CUDA toolkit installed; see the [GPU](GPU) page for details.
 1. Additional preparation may be required to use JIDT in GNU Octave or Python; see [UseInOctaveMatlab](UseInOctaveMatlab) or [UseInPython](UseInPython) respectively.

## Install

If you have one of the distributions:
1. Unzip the distribution to a location of your choice, and/or move the `infodynamics.jar` file to a relevant location. _Note_:
    1. try to ensure the location does not have a space in the full path name as I've had reports of this not functioning properly (but have not tracked the source of error yet).
    1. if you are on a Mac, try to avoid unzipping underneath the Downloads or Documents folders, this can cause problems for smooth running of the [AutoAnalyser](AutoAnalyser) (more details on that wiki page).
    1. ensure that `infodynamics.jar` is on the Java classpath when your code attempts to access it (see e.g. [SimpleJavaExamples](SimpleJavaExamples)). This is down automatically for you by code generated with the [AutoAnalyser](AutoAnalyser).
1. To update to a new version, simply copy the new distribution over the top of the previous one.

Otherwise, if you are running with the source code via git, see [AntScripts](AntScripts) regarding running `ant` to generate `infodynamics.jar`.

Also, if you wish to use the GPU estimators you will need to build these via `ant` - see the [GPU](GPU) page.

That's it.

## Usage

See [Documentation](Documentation) and [Demos](Demos) for some guided examples on getting started and using the code.