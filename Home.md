# Overview

OsmSharp is a project that started with using OpenStreetMap data for some pretty awesome mapping projects. First of all there is routing but also rendering of maps and just processing geo data.

OsmSharp is written in C# and can be used anywhere where the language is supported. This means almost any device or environment including iOS and Android thanks to Xamarin.

# Project Structure

As much code as possible in OsmSharp has been made portable but some parts have to remain platforms-specific. Think about rendering, image handling and memory mapping. This code can be found in small platform-specific modules and is used in some form of dependency injection depending on the usecase.

<img src="http://osmsharp.com/sites/default/files/docs/osmsharp-dependency-tree.png"/>

All platforms have similar features except for Windows Phone. On Windows Phone no rendering has been implemented.

