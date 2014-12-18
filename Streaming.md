OsmSharp uses a streaming model to handle OpenStreetMap data. The OpenStreetMap database is growing every day and an architecture that can handle larges amounts of data is no luxury. 

<img src="http://osmsharp.com/sites/default/files/docs/osmsharp-streaming-model.png"/>

### Rendering

Exactly the same model is used to load data for rendering. Nodes, Ways and Relations are processed and converted into scene-primitives that can be rendered.

<img src="http://osmsharp.com/sites/default/files/docs/osmsharp-streaming-rendering.png"/>