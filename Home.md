# Overview

OsmSharp is a project that started with using OpenStreetMap data for some pretty awesome mapping projects. First of all there is routing but also rendering of maps and just processing geo data.

OsmSharp is written in C# and can be used anywhere where the language is supported. This means almost any device or environment including iOS and Android thanks to Xamarin.

# Project Structure

## Overview

As much code as possible in OsmSharp has been made portable but some parts have to remain platforms-specific. Think about rendering, image handling and memory mapping. This code can be found in small platform-specific modules and is used in some form of dependency injection depending on the usecase.

<img src="http://osmsharp.com/sites/default/files/docs/osmsharp-dependency-tree.png"/>

All platforms have similar features except for Windows Phone. On Windows Phone no rendering has been implemented yet.

## Related projects

OsmSharp is not just the core project alone there are some related project here on GitHub:

* [OsmSharp.Service.Tiles](https://github.com/OsmSharp/OsmSharp.Service.Tiles): A tile rendering webservice with self-hosting or as a dependency in a web application.
* [GTFS](https://github.com/OsmSharp/GTFS): A module for reading/writing [GTFS](https://developers.google.com/transit/gtfs/). This is a preparation for the upcoming release of a public transit routing module.
* [OsmSharpDataProcessor](https://github.com/OsmSharp/OsmSharpDataProcessor): A command-line utility to process OpenStreetMap-data or to generate files to use with OsmSharp. This tool can be used to create offline map files for mobile.
* [OsmSharp.Routing.Shape](https://github.com/OsmSharp/OsmSharp.Routing.Shape): A small module to read shapefiles for use in routing and rendering with OsmSharp. Just converts shapfiles to the internal OpenStreetMap data model.
* [OsmSharp.Service.Routing](https://github.com/OsmSharp/OsmSharp.Service.Routing): A routing webservice with self-hosting or as a dependency in an existing web application.

# Documentation

Documentation is sparse at the moment. Documentation can be written on-demand. There is a repository of samples to get you started, [OsmSharp.Samples](https://github.com/OsmSharp/OsmSharp.Samples), and a small amount of documentation:

1. [[Home]]
1. **Data Processing**
  - [[OpenStreetMap data model]]
  - [[Streaming]]
1. **Routing**
  - [[A getting started example]]
  - [[Loading a routing graph]]