# Developer Guide

This part of the wiki talks about daily developer guidelines to work on MapLibre-Java.

## Setting up the workspace
Open MapLibre-Java as it is on IntelliJ Idea. If you want to use Visual Studio Code or any other editor, use an appropriate Gradle Plugin to get you started.

## How to build
The following utility libraries are hosted here:
1. services-geojson
2. services-turf

This repository has one root gradle projects. All the libraries are configured to be gradle sub-projects.

To see all the sub-projects, run the following:

```bash
./gradlew projects
```

To see all the sub-projects from gradle

To build both of the libraries, run:

```bash
./gradlew clean build
```

To build a specific library such as `services-geojson`, run

```bash
./gradlew :services-geojson:build
```
## How to test
To run unit test of the libraries, run:

```bash
./gradlew test
```

To build a specific library such as `services-geojson`, run

```bash
./gradlew :services-geojson:test
```
