# Exploring the OPC UA Metadata as a Graph (Neo4j)

InfluxDB answers *"what was the value of X at time T?"*. The questions that come
before that one are different: *what is X, which machine does it belong to, where
is that machine installed, and which standard defines its meaning?* Those are
questions about relationships, so the stack stores the answers in a graph
database, **Neo4j**, that runs in parallel to InfluxDB.

- [What is in the graph](#what-is-in-the-graph)
- [Visualizing the graph with Neo4j Browser](#visualizing-the-graph-with-neo4j-browser)
- [Queries to try](#queries-to-try)
- [From the graph to the time series](#from-the-graph-to-the-time-series)
- [Extending the graph](#extending-the-graph)
- [Operating Neo4j](#operating-neo4j)
- [Troubleshooting](#troubleshooting)

## What is in the graph

Three sources are combined. The two standards are loaded once; the metadata
messages keep arriving.

| Layer | Source | Loaded by |
|---|---|---|
| **OPC UA metadata** | The `ua-metadata` messages UA Cloud Publisher sends on the `metadata` topic | Telegraf, continuously |
| **OPC UA information model** | The `Station` NodeSet2 file of the simulated production line | `neo4j-seed` Job |
| **ISA-95 models** | The [ISA-95 ontology as W3C WoT Thing Models](https://github.com/digitaltwinconsortium/ManufacturingOntologies/tree/main/Ontologies/ISA95-WoT) (180 models) | `neo4j-seed` Job |

Only metadata goes into Neo4j. The measured values stay in InfluxDB.

### How the layers are linked

```mermaid
graph LR
  subgraph META["OPC UA metadata messages"]
	P(Publisher) -->|PUBLISHES| W(DataSetWriter)
	W -->|HAS_FIELD| F(DataSetField)
	W -->|FROM_SERVER| S(UAServer)
  end
  subgraph UA["OPC UA information model"]
	N(UANode) -->|IN_NAMESPACE| M(InformationModel)
	T("UANode: StationType") -->|IN_NAMESPACE| M
  end
  subgraph INST["ISA-95 instances (added)"]
	H("HierarchyScope: Enterprise ... WorkCell")
	E(Equipment) -->|hierarchyScopeRel| H
	E -->|hasValuesOf| EP(EquipmentProperty)
	E -->|definedBy| C(EquipmentClass)
  end
  subgraph TYPES["ISA-95 Thing Models"]
	TM(ThingModel) -->|HAS_PROPERTY| TP(ThingProperty)
  end
  W -->|DESCRIBES| N
  S -->|USES_MODEL| M
  S -->|REPRESENTS| E
  EP -->|SOURCED_FROM| F
  C -->|MAPS_TO| T
  E -->|INSTANCE_OF| TM
  H -->|INSTANCE_OF| TM
  EP -->|INSTANCE_OF| TM
  C -->|INSTANCE_OF| TM
```

A metadata message names its source as `<ApplicationUri>;<NodeId>`, for example:

```text
urn:assembly.line1.building1.munich.contoso;nsu=http://opcfoundation.org/UA/Station/;i=...
```

Both halves are used:

- **The NodeId links to the nodeset.** The nodeset is stored with the same
  namespace-URI form of the NodeId, so message and model meet in one `UANode`. A
  variable that is in no loaded nodeset (the MES, the Modbus asset, the
  Publisher's own diagnostics) gets a new `UANode` with `source = 'metadata'`.
- **The ApplicationUri links to ISA-95.** Read backwards it is the ISA-95 path:
  enterprise `contoso`, site `munich`, area `building1`, production line `line1`,
  work cell `assembly`. The ISA-95 Thing Models only describe *types*, so this is
  where nodes had to be added: the hierarchy levels, one `Equipment` per station
  and one `EquipmentProperty` per published field, each linked to its Thing Model
  with `INSTANCE_OF`. The [i3X server](./README.md#browsing-the-data-as-a-graph-i3x)
  reads the ApplicationUri the same way.

Some details that help when reading query results:

- **Relationship names tell you where they come from.** Names taken from a
  standard are kept as they are (`HasComponent` from OPC UA; `extends`,
  `workUnit`, `hasValuesOf` from ISA-95). Names in `UPPER_CASE` are links that
  this solution adds.
- **The three stations share their `UANode`s**, because they implement the same
  model. One `UANode` therefore has one `DataSetWriter` per station.
- **An `Equipment` and its `WorkCell` have the same name.** They are two nodes:
  the machine, and the place in the hierarchy where it is installed.
- **The hierarchy relationships exist twice**, between the Thing Models (types)
  and between the actual scopes (instances). Name the label in a query to say
  which one you mean.
- **The Publisher, Edge Translator and Commander have no ISA-95 place.** Their
  ApplicationUri is a single name, not a path.
- `UANode.source` is `nodeset`, `metadata`, or `reference` for a node of the OPC
  UA base namespace that the nodeset only points at. The base nodeset itself is
  not loaded.
- One link in the ISA-95 models points to a model that the ontology does not
  contain. The target is kept with `unresolved = true`.

## Visualizing the graph with Neo4j Browser

Neo4j ships with **Neo4j Browser**, a web UI that draws query results as an
interactive graph. Nothing needs to be installed, and it works without internet
access.

### 1. Connect

1. Open `http://<device-ip>:7474`.
2. In the **Connect to instance** dialog, leave the connection URL
   (`<device-ip>:7687`) and the user as they are.
   - **Database user:** `neo4j`. This is *not* your `IOT_USERNAME`: the Community
	 edition fixes the name of the initial user.
   - **Password:** your `IOT_PASSWORD`.
3. Press **Connect**. You can dismiss the hints that appear on the first visit.

> The page connects from *your* web browser straight to the database, so your
> computer must be able to reach **both** ports, 7474 and 7687.

### 2. Draw the plant

Paste this query into the editor at the top and press **Run** (or
<kbd>Ctrl</kbd>+<kbd>Enter</kbd>):

```cypher
MATCH path = (:Enterprise)-[:site|area|workCenter|workUnit*]->(:WorkCell)<-[:hierarchyScopeRel]-(:Equipment)
RETURN path
```

The result opens in the **Graph** tab: `contoso` → `munich` → `building1` →
`line1`, which fans out to the work cells and the equipment installed there.

> **A query is only drawn if it returns nodes, relationships or paths.** That is
> why the examples name a `path` and return it. A query that returns values, such
> as `RETURN n.name`, is shown as a **Table**.

### 3. Explore from there

| To do this | Do that |
|---|---|
| See the properties of a node or relationship | Click it; they appear in the panel on the right |
| See what is in the picture | Click the background; the panel then lists all labels and relationship types with their counts |
| **Follow the graph further** | Right-click a node → **Expand selected** |
| Remove a node from the picture (not from the database) | Right-click → **Dismiss selected** |
| Untangle the picture | Drag nodes, or use **Select layout** to switch between *Force-based* and *Hierarchical*. The latter suits the plant hierarchy |
| Get more space | **Enter full screen** |
| Use the picture in a document | **Download** → PNG or SVG |

Try it: right-click `assembly` → **Expand selected** on the equipment node. Its ten
properties, its equipment class, its OPC UA server and its ISA-95 type appear.
Expand one of the properties next, and you arrive at the field of the metadata
message it comes from.

### 4. Make it readable

- **Colours.** Open **Styling** in the left sidebar. It lists every node label and
  relationship type, and **Edit** next to an entry changes how it is drawn. Labels
  higher in the list take priority. `Enterprise`, `Site`, `Area`, `ProductionLine`
  and `WorkCell` nodes also carry the label `HierarchyScope`, so to give each
  level its own colour, drag those five above `HierarchyScope`. The same applies
  to `UAVariable`, `UAObject`, `UAObjectType` and `UAMethod` above `UANode`.
- **Extra lines.** The setting *Automatically connect result nodes* (**Settings** in
  the sidebar) also draws relationships between the displayed nodes that the
  query did not ask for. Switch it off to see exactly the query result.
- **Too many nodes.** Add `LIMIT 100` to the query, or start with one node and
  expand. The settings also contain a limit for the number of drawn nodes.

**Database overview** in the sidebar lists all labels and relationship types. That
is the quickest way to find out what can be queried.

## Queries to try

All of these only read, so they are safe to experiment with.

**One value through all layers**, from the machine to the definition of the value:

```cypher
MATCH path = (:Equipment {name: 'assembly'})-[:hasValuesOf]->(:EquipmentProperty {name: 'Pressure'})
			 -[:SOURCED_FROM]->(:DataSetField)<-[:HAS_FIELD]-(:DataSetWriter)
			 -[:DESCRIBES]->(:UANode)-[:IN_NAMESPACE]->(:InformationModel)
RETURN path
```

Remove `{name: 'Pressure'}` to see everything the station publishes.

**The OPC UA type behind the stations**, with its variables and methods from the
nodeset:

```cypher
MATCH path = (:Equipment)-[:definedBy]->(:EquipmentClass)-[:MAPS_TO]->(:UANode)-[:HasComponent*1..2]->(:UANode)
RETURN path
```

**The same variable in all stations.** One node of the model, three writers:

```cypher
MATCH path = (:UANode {name: 'EnergyConsumption', source: 'nodeset'})<-[:DESCRIBES]-(:DataSetWriter)-[:FROM_SERVER]->(:UAServer)
RETURN path
```

**The Modbus device**, which has no OPC UA server or nodeset of its own but still
has its place on the line:

```cypher
MATCH path = (:ProductionLine)-[:workUnit]->(:WorkCell)<-[:hierarchyScopeRel]-(:Equipment {name: 'modbus-simulator'})-[:hasValuesOf]->(:EquipmentProperty)
RETURN path
```

**What ISA-95 says about equipment.** The type, its properties and what it
inherits from:

```cypher
MATCH path = (:ThingModel {name: 'Equipment'})-[:extends*0..3]->(:ThingModel)-[:HAS_PROPERTY]->(:ThingProperty)
RETURN path
```

**All Thing Models around equipment.** This is a larger picture that shows how
densely the standard is connected:

```cypher
MATCH path = (:ThingModel {name: 'Equipment'})--(:ThingModel)
RETURN path
```

**The entire ISA-95 graph.** All 181 Thing Models and the 967 relationships
between them:

```cypher
MATCH path = (:ThingModel)-->(:ThingModel)
RETURN path
```

**Does the published data match the model?** The table compares the data type in
the message with the one in the nodeset:

```cypher
MATCH (writer:DataSetWriter)-[:DESCRIBES]->(node:UANode {source: 'nodeset'}),
	  (writer)-[:HAS_FIELD]->(field:DataSetField)
WHERE field.dataType <> node.dataType
RETURN node.name AS variable, node.dataType AS inModel, field.dataType AS published, count(*) AS writers
```

It finds `Status`, where the model says `Integer` and the stations send `Int32`.
That is correct: `Integer` is an abstract type and `Int32` is one of its concrete
types.

**What is published but not described by a loaded nodeset?**

```cypher
MATCH (writer:DataSetWriter)-[:DESCRIBES]->(node:UANode {source: 'metadata'})-[:IN_NAMESPACE]->(model:InformationModel)
RETURN model.modelUri AS namespace, collect(DISTINCT node.name) AS variables
```

**Which writers have gone quiet?** Metadata is repeated every 300 seconds, so a
writer that has not been heard of for an hour has stopped publishing or has been
removed:

```cypher
MATCH (writer:DataSetWriter)
WHERE writer.lastSeen < datetime() - duration('PT1H')
RETURN writer.dataSetName AS writer, writer.lastSeen AS lastSeen
ORDER BY lastSeen
```

Nothing is deleted automatically.

## From the graph to the time series

`DataSetWriter.dataSetWriterId` has the same value as the `datasetWriterId` tag in
InfluxDB. The graph finds the writer, InfluxDB has its values:

```cypher
MATCH (e:Equipment {name: 'assembly'})-[:hasValuesOf]->(p:EquipmentProperty {name: 'Pressure'})
	  -[:SOURCED_FROM]->(:DataSetField)<-[:HAS_FIELD]-(w:DataSetWriter)
RETURN w.dataSetWriterId AS datasetWriterId, 'Payload_' + p.name + '_Value' AS field
```

Use the result in the InfluxDB Data Explorer:

```flux
from(bucket: "mqtt")
  |> range(start: -1h)
  |> filter(fn: (r) => r._measurement == "opcua_pubsub")
  |> filter(fn: (r) => r.datasetWriterId == "<datasetWriterId>" and r._field == "<field>")
```

Applications can do the same over HTTP, without a Neo4j driver:

```bash
curl -s -u "neo4j:$IOT_PASSWORD" -H "Content-Type: application/json" \
  "http://<device-ip>:7474/db/neo4j/query/v2" \
  -d '{"statement": "MATCH (e:Equipment)-[:hasValuesOf]->(p) RETURN e.name, collect(p.name)"}'
```

## Asking questions with AI

UA Cloud AI gives AI applications access to this graph, so you can ask in plain
language instead of writing Cypher. It looks up a station in the graph and then
reads its values from InfluxDB, and it cannot change the graph. See
[Asking Questions with AI (MCP)](./README.md#asking-questions-with-ai-mcp).

## Extending the graph

### Your own OPC UA servers

There is nothing to configure. As soon as UA Cloud Publisher publishes a node, it
appears in the graph. If the server's ApplicationUri follows the pattern
`urn:<cell>.<line>.<area>.<site>.<enterprise>`, it is placed in the ISA-95
hierarchy as well. With fewer parts, the levels are filled from the enterprise
down. An ApplicationUri that contains dots for another reason, such as a DNS name,
is read as a path too; use `ASSET_PATHS` below to place such a server correctly.

### Assets behind the UA Edge Translator

These all publish under the Edge Translator's ApplicationUri, which says nothing
about where they are. Their namespace does identify them, so add it to
`ASSET_PATHS` in the `opcua_graph.star` section of [`cloud.yaml`](./cloud.yaml),
next to the entry for the Modbus simulator:

```python
ASSET_PATHS = {
	"http://opcfoundation.org/UA/modbus-simulator/": ["contoso", "munich", "building1", "line1", "modbus-simulator"],
	"http://opcfoundation.org/UA/my-pump/": ["contoso", "munich", "building1", "line1", "my-pump"],
}
```

`EQUIPMENT_TYPES` below it does the same for the OPC UA object type a machine
implements. Re-apply `cloud.yaml`, then restart Telegraf, because it only reads
its configuration at start-up:

```bash
kubectl rollout restart deployment/telegraf -n cloud
```

The graph is updated with the next metadata messages, within five minutes.

### Another nodeset

1. Add the NodeSet2 file to the `neo4j-seed-models` ConfigMap in `cloud.yaml`,
   next to `Station.NodeSet2.xml`.
2. Add a line for it at the end of `seed_graph.py`, for example
   `import_nodeset(os.path.join(MODELS, "MyMachine.NodeSet2.xml"))`.
3. [Run the seed Job again](#running-the-seed-job-again).

Nodes that the metadata messages have already created are completed, not
duplicated. `kubectl apply` refuses a ConfigMap of more than about 256 KB, of
which the existing one uses about 95 KB. Put a larger nodeset into a ConfigMap of
its own, create that with `kubectl create configmap` (up to 1 MB), and mount it in
the Job.

### Reading and regenerating the ISA-95 models

The 180 Thing Models are embedded in `cloud.yaml` as one compressed JSON file, so
that seeding works offline. To read them:

```bash
kubectl get configmap neo4j-seed-models -n cloud \
  -o go-template='{{index .binaryData "isa95-wot.json.gz"}}' | base64 -d | gunzip | python3 -m json.tool | less
```

To update them to a newer version of the ontology:

```bash
git clone --depth 1 https://github.com/digitaltwinconsortium/ManufacturingOntologies.git

python3 - ManufacturingOntologies/Ontologies/ISA95-WoT > isa95-wot.b64 <<'EOF'
import base64, gzip, json, pathlib, sys
root = pathlib.Path(sys.argv[1])
models = {p.relative_to(root).as_posix(): json.loads(p.read_text("utf-8-sig"))
		  for p in sorted(root.rglob("*.tm.json"))}
data = json.dumps(models, separators=(",", ":"), ensure_ascii=False).encode()
print(base64.b64encode(gzip.compress(data, 9, mtime=0)).decode())
EOF
```

Replace the value of `isa95-wot.json.gz` in `cloud.yaml` with the content of
`isa95-wot.b64`, then [run the seed Job again](#running-the-seed-job-again).

> The ISA-95 Thing Models are published by the Digital Twin Consortium under
> [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The embedded copy was
> taken from commit `22005829d2e69bf9a697ccaa69d08e86a62ad72d`. It is repackaged
> into a single file; the models themselves are unchanged.

## Operating Neo4j

### Adding it to an existing installation

Re-apply `cloud.yaml` as described in
[Apply the Stack Manifests](./README.md#apply-the-stack-manifests), and **read
`INFLUX_TOKEN` back from the cluster first**, as explained there. Telegraf restarts
by itself. The graph is complete after about five minutes, when every writer has
repeated its metadata.

Neo4j needs about 1 GB of memory. An air-gapped device also needs the image
`neo4j:5.26.35-community` side-loaded.

### Running the seed Job again

```bash
kubectl delete job neo4j-seed -n cloud --ignore-not-found
envsubst '${IOT_USERNAME} ${IOT_PASSWORD} ${INFLUX_TOKEN}' < cloud.yaml | kubectl apply -f -
kubectl logs -n cloud -f job/neo4j-seed
```

The log ends with `Graph seeded.` Existing nodes are updated in place, so this can
be repeated at any time. Models or links that have disappeared from the source are
not removed.

### Starting with an empty graph

Run this in Neo4j Browser, then run the seed Job again. The metadata returns by
itself within five minutes:

```text
MATCH (n) DETACH DELETE n
```

### Changing the password

The password in the Secret is only used when the database is created. To change it
later, first run this in Neo4j Browser:

```text
ALTER CURRENT USER SET PASSWORD FROM '<old password>' TO '<new password>'
```

Then give Telegraf and UA Cloud AI the new one:

```bash
kubectl patch secret neo4j-auth -n cloud -p '{"stringData":{"NEO4J_PASSWORD":"<new password>"}}'
kubectl rollout restart deployment/telegraf deployment/ua-cloudai -n cloud
```

> Applying `cloud.yaml` again sets the Secret back to `IOT_PASSWORD`, and Telegraf,
> UA Cloud AI and the seed Job can then no longer log in. To make the change permanent, replace
> `${IOT_PASSWORD}` in the `neo4j-auth` Secret with a variable of its own, such as
> `${GRAPH_PASSWORD}`, and add it to the variable list of the `envsubst` command.

### When Neo4j is down

InfluxDB is not affected: Telegraf reads the metadata topic twice, once per
database. Messages for the graph are kept until Neo4j is back.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Browser loads, but connecting fails | Port 7687 is not reachable from your computer, or the user is not `neo4j` |
| "The client is unauthorized due to authentication failure" | The database was created with an earlier `IOT_PASSWORD`; it keeps the password from its first start |
| Pod `neo4j` does not start and its log complains about the password | `IOT_PASSWORD` has fewer than 8 characters |
| Standards are there, but no `DataSetWriter` | No metadata arrives. Check `kubectl logs -n cloud deployment/telegraf`, and look for the `metadata` topic in [MQTT Explorer](./README.md#inspecting-the-broker-with-mqtt-explorer) |
| `DataSetWriter` nodes are there, but no nodeset | The seed Job failed: `kubectl logs -n cloud job/neo4j-seed`. It is removed one hour after it finished; re-applying `cloud.yaml` runs it again |
| An asset has no `Equipment` node | Its ApplicationUri is not a path; see [Assets behind the UA Edge Translator](#assets-behind-the-ua-edge-translator) |
| Query result is only shown as a table | The query returns values instead of nodes or paths |

---

[< Back to the main README](./README.md)
