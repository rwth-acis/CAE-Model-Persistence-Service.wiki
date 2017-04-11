If you want to use the Community Application Editor to create your own applications based on [las2peer](https://github.com/rwth-acis/las2peer) using a near real-time collaborative modelling approach, with live preview  features and one-click deployment, here is how:

## CAE spaces
The CAE frontend consists of widgets in a [collaborative environment](https://github.com/rwth-acis/ROLE-SDK). Three separate spaces exist, one for modelling backend services, one for modelling frontend components (aka widgets), and one for combining these components to applications.
The spaces are of similar structure, they always contain a canvas were your modelling will take place on, together with a palette of tools, a window for editing properties and widgets for storing/loading models. Additionally there is a collaborative code editor in both the front- and backend spaces and a live preview of your evolving frontend in the respective space.

### Microservice Space
The backend space can be found [here](http://cloud10.dbis.rwth-aachen.de:8081/spaces/CAEMicroservice). Using this space, you can model and generate the code for a microservice consisting of a database schema, multiple http methods, calls to other services and more. The basic modelling workflow consists of selecting a tool in the palette and clicking into the canvas to create a _node_. Nodes can then be connected by selecting a tool for creating _edges_ and dragging a line between appropriate nodes, for example connecting a table node and a column node with the "Table to Column" tool.

Use the property browser to fill in the properties different nodes have, most of them are mandatory. If all necessary connections have been made and all required properties are set you can store your model by using the persistence widget. By doing so, the code for your service is being generated and stored in a GitHub repository at [this organization](https://github.com/CAE-Community-Application-Editor).
 
### Frontend Space
The frontend space can be found [here](http://cloud10.dbis.rwth-aachen.de:8081/spaces/CAEFrontend).
TBC

### Application Space
The application space can be found [here](http://cloud10.dbis.rwth-aachen.de:8081/spaces/CAEApplication).
TBC