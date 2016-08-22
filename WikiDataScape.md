**WikiDataScape** is a Cytoscape app for interactive browsing of [WikiData](https://www.wikidata.org/). Wikidata is a free and open knowledge base that can be read and edited by both humans and machines, and acts as central storage for **structured data**. There are several active WikiProjects that are dedicated to annotating biological entities. 
See: [Gene Wiki](https://en.wikipedia.org/wiki/Portal:Gene_Wiki) or [ProteinBoxBot](https://www.wikidata.org/wiki/User:ProteinBoxBot).

The purpose of this app is for the query, navigation, and data discovery of linked data, with WikiData as the data source.

## Usage

### <a name="creating-nodes"></a>Creating Nodes

There are several ways new nodes can be added.

**WikiData Item Search**

Click `WikiData Item Search` in the Apps title menu. Type in an item to search for and hit *enter* (on your keyboard). 
Select a result and click `Use this item`.

[[images/search_item.png]]


**WikiData Multi-Item Lookup**

This is useful if you have a list of of identifiers and want to add all them at once. For example, you may have a list of [Entrez Gene IDs](http://www.ncbi.nlm.nih.gov/gene). 
To add a list of IDs, click `WikiData Multi-Item Lookup` in the Apps title menu. The text box under `Search for External ID Property`, can be used to search for the WikiData property defining the identifier used. For example, see the WikiData page for the [Entrez Gene ID Property](https://www.wikidata.org/wiki/Property:P351). To search for properties, press *enter*. Fill in your list of IDs, and click `Go!`.

[[images/search_list.png]]


**Manual Creation**

You can also make a node query-able using WikiDataScape by simply 
- add a new single string column to your node table called `wdid`
- create a new node, or click on an existing node and fill in the `wdid` field in the node table with a valid [WikiData entity ID](https://www.wikidata.org/wiki/Wikidata:Glossary#Entities.2C_items.2C_properties_and_queries)
- right click on the node, and click `Lookup` under the `WikiData` submenu

### Property Queries

Insert nice example


### What Links Here?

WikiData properties are directional. For example a statement about the item for Mount Everest (indicating it is a mountain):

>[Mount Everest](https://www.wikidata.org/wiki/Q513) (item) → [instance of](https://www.wikidata.org/wiki/P31) (property) → [mountain](https://www.wikidata.org/wiki/Q8502) (value)

indicates that `Mount Everest` is an `instance of` a `mountain`, and not the other way around. If we wanted to find all entities that are `instance of` a `mountain`, we would need to do a "Backlinks" query, AKA [What links here?](https://en.wikipedia.org/wiki/Help:What_links_here)

As an example:

>[diabetes mellitus](https://www.wikidata.org/wiki/Q12206) (item) → [subclass of](https://www.wikidata.org/wiki/P279) (property) → [glucose metabolism disease](https://www.wikidata.org/wiki/Q18556224) (value)

To find all items that are subclass of `glucose metabolism disease`, first we would create the `glucose metabolism disease` node (see the [[Creating Nodes|WikiDataScape#creating-nodes]] section). Then, highlight the node, right-click, and select `Perform "What links here?" query`. Then right-click on the node again, and sub-menu called `What links here?` will be present under the `WikiData` menu. Click `subclass of`. All diseases that are `subclass of` `glucose metabolism disease` will be drawn into the network.