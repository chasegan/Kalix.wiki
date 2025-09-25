# Overview

Kalix is a hydrologic modelling platform for catchment and river simulation. It aims to empower modellers:
* An open-source licence that ensures it will be available and free forever
* Blazing fast simulation performance
* Platform independence (Linux, Mac, Windows)
* Text-based model file format
* Kalix integrated development environment (GUI)
* Run management (archiving)
* Python bindings for integration into data science workflows
* Command line interface (CLI)
* AI friendly 
* Proven hydrology
* Calibration tools building on the best
* Australian water management rules

# A basic model

Kalix models conceptualise river systems as a network of node and links. Nodes are active elements that represent lumped river processes, modifying the flow of water through the network. Links are passive elements, defining the logical connection between nodes and passing water from one node to the next.

The model operates on a constant timestep (typically daily but configurable). The code block below shows an example model.

<img width="204" height="349" alt="image" src="https://github.com/user-attachments/assets/a6d5a5ca-1f51-4719-b624-514defe52ccc" />

```INI
[attributes]
ini_version = 0.0.1

[inputs]
/Users/chas/github/Kalix/src/tests/example_models/4/rex_mpot.csv
/Users/chas/github/Kalix/src/tests/example_models/4/rex_rain.csv

[node.my_gr4j_node]
type = gr4j
loc = -186.86, 316.11
area = 22.8
rain = data.rex_rain_csv.by_name.value
evap = data.rex_mpot_csv.by_name.value
params = 1999.99999999996, 5.99999999999991, 65.2245666006408, 0.380800595584489
ds_1 = reach2

[node.reach2]
type = routing_node
loc = -150.24, 469.70
lag = 2

[outputs]
node.my_gr4j_node.dsflow
node.reach2.storage
node.reach2.dsflow
```


