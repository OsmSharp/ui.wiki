The [[Streaming]] model is used to load OpenStreetMap data. Several stream targets exist processing Nodes, Ways and Relations and into a routing graph.

<img src="http://osmsharp.com/sites/default/files/docs/osmsharp-streaming-graphs.png"/>

A code sample loading data into a simple in-memory routing graph would like this:

```csharp
// build the source.
var source = new PBFOsmStreamSource(
     new FileInfo("your-region.osm.pbf").OpenRead());
var tagsIndex = new TagsTableCollectionIndex(); // creates a tagged index.

// read from the OSM-stream.
var graph = new DynamicGraphRouterDataSource<LiveEdge>(tagsIndex);
var target = new LiveGraphOsmStreamTarget(graph, new OsmRoutingInterpreter(), 
     tagsIndex);
target.RegisterSource(source);
target.Pull();

// the graph now contains all nodes and vertices needed for routing.
```

For most usecases however OsmSharp will do this behind the scenes. When you want to customize the routing graph, add new data or remove existing data, this above code can help you do this. If you want to create a router instance from the graph use the following code:

```csharp
var router = Router.CreateLiveFrom(graph, new DykstraRoutingLive(), 
     new OsmRoutingInterpreter());
```