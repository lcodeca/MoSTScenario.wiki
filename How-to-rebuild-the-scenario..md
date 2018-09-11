The starting point is `tools/complete.build.sh`, it uses scripts from the repository and scripts from the SUMO toolset.

Most of the scripts in the repository require the environmental variable $MOST_SCENARIO set to the absolute path of the MoSTScenario directory. In the Linux terminal that is going to be used for the generation, type `source setenv.sh`. 

All the paths in the configuration files are relative to $MOST_SCENARIO.

## Scenario Generation
`tools/static/most.raw.osm` is an OSM-like file with data merged from different sources and hand-fixed to obtain a complete source for the scenario generation.

The scenario can be regenerated using `tools/static/scenario.generator.sh`

### Tools:
* `static/scripts/parkings.osm2sumo.py` looks for the parking areas in the OSM-like file and produces the additional files required by SUMO and the activity generation.
* `static/scripts/pt.osm2sumo.py` looks for public transports in the OSM-like file and produces the additional files required by SUMO and the activity generation.
* `static/scripts/taz.from.net.osm.py` looks for administrative boundaries and buildings in the OSM-like file and produces the additional files required by SUMO and the activity generation.

### Additionals:
* `static/scripts/xml2pickle.py` loads an XML file and dumps a cPickle structure, used to speed-up processing.
* `static/scripts/parkings.in.aoi.py` uses the shape of an area of interest to filter the parking areas.

### OSM-Like file requirements:
In case you want to use these tools to generate a new scenario from a different OSM file, there are some things to keep in mind.
* Parking area: the script generates the parking areas looking for OSM nodes that match the [_PARKING_DICT](https://github.com/lcodeca/MoSTScenario/blob/01c1879ec913ae9219e363c9168b1912473ae2cc/tools/static/scripts/parkings.osm2sumo.py#L142) structure. The location is computed looking for the closest edge (keeping the shape into account) in the network. The capacity is read from the tag `<tag k="capacity" v="#number#"/>`. The length of the parking area is fixed (this is cosmetic and it does not affect the capacity).
* Public Transports: in theory, NETCONVERT should be able to extract the public transports using `--ptstop-files` and `--ptline-files` options. Given that the options were not working with `tools/static/most.raw.osm`, the script produces the same files, split between buses and trains, starting from [_is_pt_train](https://github.com/lcodeca/MoSTScenario/blob/01c1879ec913ae9219e363c9168b1912473ae2cc/tools/static/scripts/pt.osm2sumo.py#L197) and [_is_pt_bus](https://github.com/lcodeca/MoSTScenario/blob/01c1879ec913ae9219e363c9168b1912473ae2cc/tools/static/scripts/pt.osm2sumo.py#L209).
* TAZ: the TAZ are extracted from OSM administrative boundaries `<tag 'k'='boundary', 'v'='administrative'/>` and their relations. Using [JOSM](https://josm.openstreetmap.de/) is possible to create additional administrative boundaries ad-hoc based on different needs, and the script is going to use them.
* Buildings: buildings are OSM ways with the tag `building` set. In order to be used with the activity generation, the additional tags `centroid` and `approx_area` are required. The centroid is used to assign the building to a TAZ and an edge, and the approx_area is used to compute weight.

## Mobility Generation
The mobility generation script is `tools/mobility/intermodal.mobilitygen.py` and uses a JOSM configuration file, `tools/mobility/most.intermodal.mobilitygen.json`. 