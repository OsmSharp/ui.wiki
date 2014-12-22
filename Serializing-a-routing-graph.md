A routing graph in OsmSharp can be loaded directly from a [shapefile](https://github.com/OsmSharp/OsmSharp.Routing.Shape) or a raw [[OpenStreetMap-data|Loading-a-routing-graph]] file but when reusing the same data over and over again it's best to let OsmSharp write the routing graph to disk. This will greatly reduces startup time and can enable routing on mobile devices.

You can use the [OsmSharp data processing tool](https://github.com/OsmSharp/OsmSharpDataProcessor) to create routing files without writing a single line of code. Check the [documentation](https://github.com/OsmSharp/OsmSharpDataProcessor/wiki).

Doing this using OsmSharp in your own projects is also possible. A small codesample write a graph to disk:

```csharp
using (var inputStream = 
   new FileInfo(@"path\to\yourfile.osm.pbf").OpenRead())
{
   using (var outputStream = 
      new FileInfo(@"path\to\youroutputfile.routing").OpenWrite())
   {
      // build graph.
      var source = new PBFOsmStreamSource(inputStream);
      var tagsIndex = new TagsTableCollectionIndex();
      var memoryData = new DynamicGraphRouterDataSource<LiveEdge>(tagsIndex);
      var targetData = new LiveGraphOsmStreamTarget(memoryData, 
          new OsmRoutingInterpreter(), tagsIndex);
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

To read the graph again use this code:

```csharp
// read graph from disk and create a router instance.
var routingSerializer = new LiveEdgeFlatfileSerializer();
using (var inputStream = 
   new FileInfo(@"path\to\youroutputfile.routing").OpenRead())
{
   var deserializedGraph = routingSerializer.Deserialize(inputStream, false);

   var router = Router.CreateLiveFrom(deserializedGraph, new OsmRoutingInterpreter());
}

// .. even shorter
using (var inputStream = 
   new FileInfo(@"path\to\youroutputfile.routing").OpenRead())
{
   var router = Router.CreateLiveFrom(inputStream, new OsmRoutingInterpreter());
}
```
