Vimo takes a simple motif sketch to create a graph query for finding motif instances in a massive connectomics database. Vimo supports two ways of sketching a motif such as sketching from scratch and importing from JSON. 

## Sketch from scratch 
You can draw a motif sketch with sketch tools. You can use the *draw node* tool to add nodes and connect them with the *draw edge* tool. You can change the position of nodes with the *move* tool.

![sketch](https://user-images.githubusercontent.com/3071179/203495177-5854207b-6962-4766-b165-1f9793e0cc12.gif)

### Sketch Tools
| Tool name       | Icon | Description                 |
| :---------------|:---  | :-------------               | 
| Draw Node       | <img src="https://github.com/google/material-design-icons/blob/master/symbols/web/circle/materialsymbolssharp/circle_fill1_24px.svg" height=25> | Add a node to the sketch    | 
| Draw Edge       | <img src="https://github.com/google/material-design-icons/blob/master/symbols/web/arrow_right_alt/materialsymbolsrounded/arrow_right_alt_24px.svg" height=25> | Add an edge to indicate a connection between nodes      | 
| Edit Properties | <img src="https://github.com/google/material-design-icons/blob/master/symbols/web/edit/materialsymbolsrounded/edit_fill1_24px.svg" height=25> | Click node or edge to add properties that become constraints, such as weight and type, or delete the selected node or edge  | 
| Move            | <img src="https://raw.githubusercontent.com/FortAwesome/Font-Awesome/6.x/svgs/solid/hand.svg" height=25> | Move the position of the selected node    |
| Node Info       | <img src="https://github.com/google/material-design-icons/blob/master/symbols/web/info/materialsymbolsrounded/info_fill1_24px.svg" height=25> | Shows the properties assigned to the node |
| Clear Sketch    | <img src="https://github.com/google/material-design-icons/blob/master/symbols/web/delete/materialsymbolsoutlined/delete_fill1_24px.svg" height=25> | Delete all the nodes and edges            | 
| Import Motif    | <img src="https://raw.githubusercontent.com/FortAwesome/Font-Awesome/6.x/svgs/solid/file-import.svg" height=25> | Import previously exported sketch         |
| Export Motif    | <img src="https://raw.githubusercontent.com/FortAwesome/Font-Awesome/6.x/svgs/solid/file-export.svg" height=25> | Export the sketch to JSON file            |

### Edit Properties 
#### Add Property
If you want to search by adding more specific constraints, you can use the *edit properties* tool to specify specific node types or specific neurons. You can also provide a weight of the connection between two nodes.

Node and edge each have a group of properties that can be added.

<table>
<thead>
<tr>
<th align="left">Element</th>
<th align="left">Property Group</th>
<th align="left">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="3">Node</td>
<td>Brain Region</td>
<td>Neuron locations</td>
</tr>
<tr>
<td>Type</td>
<td>Neuron types</td>
</tr>
<tr>
<td>bodyID</td>
<td>Particular neuron's ID</td>
</tr>
<tr>
<td rowspan="2">Edge</td>
<td>Brain Region</td>
<td>Synapse locations</td>
</tr>
<tr>
<td>Weight</td>
<td>Connectivity strengths</td>
</tr>
</tbody>
</table>


![edit](https://user-images.githubusercontent.com/3071179/203495237-87f117ec-71e7-4834-8529-3050b1dbe1a3.gif)


#### Delete Node or Edge
If you want to delete an only node or edge, you can do so in the *edit properties* tool. Deleting a node also deletes all adjacent edges.

![delete](https://user-images.githubusercontent.com/3071179/203495260-9605f2ef-0131-4ff6-9f33-fb6c8c5e172b.gif)

## Import from JSON 
You can import JSON file that was previously exported from the interface with *import motif* tool. It fits responsively regardless of the size of the previous sketch panel. 

You can find examples of motifs [here](https://github.com/jakobtroidl/neuronal-motifs/blob/main/example_motifs) that were sketched while interviewing a neurobiologist.

![import](https://user-images.githubusercontent.com/3071179/203495209-5d4660ad-1f3e-43a7-aac3-cdaa1d04053f.gif)




