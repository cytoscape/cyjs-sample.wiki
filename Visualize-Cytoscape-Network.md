## Visualize Network Created in Cytoscape
From version 3.1.0, Cytoscape can export network/table data and Visual Styles into Cytoscape.js JSON files.  In this section, I will discuss how to visualize the exported JSON files with this template web application project. 

### Sample Workflow
As a simple example to reproduce a network visualization created with Cytoscape, let's try to export KEGG pathway diagram from Cytoscape to Cytoscape.js.

#### Requirements
* Cytoscape v3.1.0 and later
* Latest version of [KEGGScape](), a Cytoscape app to import KEGG pathway files


### Create Network Visualization in Cytoscape
1. Download the source pathway data from KEGG database.  In this sample workflow, we use [TCA Cycle pathway diagram for human (hsa00020)](http://www.genome.jp/kegg-bin/show_pathway?hsa00020).
    ![](http://www.genome.jp/kegg/pathway/hsa/hsa00020.png)
1. Select __File &rarr; Import &rarr; Network__ and import the KGML file.
1. Cytoscape automatically reproduce the pathway diagram based on the graphics information in the KGML file.  This is done by creating custom Visual Style for KEGG pathways.

![](http://cl.ly/XjZU/kegg_tca_human_cytoscape.png)


### Export Data 
Now you have a Cytoscape version of network view.  You can export it to PDF or other static image files, but here, we export it as JSON for web-based interactive web visualization.

1. Select __File &rarr; Export &rarr; Network and View...__ and from the export file type selector, select __*Cytoscape.js JSON (.cyjs)*__.  This generates a Cytoscape.js-style JSON file including network and table data.
1. Select __File &rarr; Export &rarr; Style...__ and choose __*Style for cytoscape.js*__ for file format.  This generates Visual Styles converted into Cytoscape.js compatible JSON style objects.

### Visualize the Data with Template
1. Build the template by following [these steps](Build-Sample-Project).
1. Put network (.cyjs) and style (.json) files to _app/data_ directory.
1. Update file names in the source file: __*app/scripts/controllers/main.js*__.  
```javascript
var NETWORK_FILE = 'data/gal.cyjs';
var VISUAL_STYLE_FILE = 'data/galvs.json';
var DEFAULT_VISUAL_STYLE = 'default';
```

* NETWORK_FILE: Network JSON file name
* VISUAL_STYLE_FILE: Visual style JSON file name
* DEFAULT_VISUAL_STYLE: Name of the Visual Style used as the default

### Visualize the Files
```
grunt serve
```