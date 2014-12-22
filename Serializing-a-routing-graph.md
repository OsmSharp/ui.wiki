A routing graph in OsmSharp can be loaded directly from a [shapefile](https://github.com/OsmSharp/OsmSharp.Routing.Shape) or a raw [[Loading-a-routing-graph|OpenStreetMap-data]] file but when reusing the same data over and over again it's best to let OsmSharp write the routing graph to disk. This will greatly reduces startup time and can enable routing on mobile devices.

A small codesample to load and write a graph to disk:

```csharp
using (var inputStream = new FileInfo(@"D:\OSM\bin\kempen-big.osm.pbf").OpenRead())
{
   using (var outputStream = new FileInfo(@"D:\OSM\bin\kempen-big.osm.pbf.routing").OpenWrite())
   {
      // build graph.
      var source = new PBFOsmStreamSource(inputStream);
      var tagsIndex = new TagsTableCollectionIndex();
      var memoryData = new DynamicGraphRouterDataSource<LiveEdge>(tagsIndex);
      var targetData = new LiveGraphOsmStreamTarget(memoryData, new OsmRoutingInterpreter(), tagsIndex);
      targetData.RegisterSource(source);
      targetData.Pull();

      // serialize.
      var routingSerializer = new LiveEdgeFlatfileSerializer();
      var metaData = new TagsCollection();
      metaData.Add("some_key", "some_value");
      routingSerializer.Serialize(outputStream, memoryData, metaData);
   }
}
```

