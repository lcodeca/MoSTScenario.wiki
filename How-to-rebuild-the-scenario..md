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

## Mobility Generation
The mobility generation script is `tools/mobility/intermodal.mobilitygen.py` and uses a JOSM configuration file, `tools/mobility/most.intermodal.mobilitygen.json`. 