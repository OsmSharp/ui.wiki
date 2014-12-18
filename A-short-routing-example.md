Routing is native to OsmSharp and one of the core features. We recommend using OpenStreetMap-data and most of the examples are based on this but you can also use [any shapefile as a source](https://github.com/OsmSharp/OsmSharp.Routing.Shape/wiki). This sample just loads an OpenStreetMap PBF file straight from disk:

```csharp
// THIS SAMPLE NEEDS THE OsmSharp Nuget PACKAGE.

// create a router instance from a pbf-source.
var router = Router.CreateLiveFrom(
    new PBFOsmStreamSource(new FileInfo("your-region.osm.pbf").OpenRead()),
        new OsmRoutingInterpreter());

// hook points to the route-network.
var resolved1 = router.Resolve(Vehicle.Car, 
    new Math.Geo.GeoCoordinate(51.26731, 4.80143));
var resolved2 = router.Resolve(Vehicle.Car,
    new Math.Geo.GeoCoordinate(51.25806, 4.77980));

// calculate route.
var route = router.Calculate(Vehicle.Car, resolved1, resolved2);

// do something with the route.
// 1: display: there is a LayerRoute that can be used.
// 2: export: save to GPX for example.
// 3: ...
route.SaveAsGpx(new FileInfo("route.gpx").OpenWrite());
```

Do not use this routing flavour on mobile, for this you will need to pre-process and create an optimized routing graph. This sample also processes the OpenStreetMap-data from scratch. There is also the option to create a memory-dump of the routing graph in the form of an OsmSharp-routing file. You can use the [OsmSharpDataProcessor](https://github.com/OsmSharp/OsmSharpDataProcessor/wiki) for this.