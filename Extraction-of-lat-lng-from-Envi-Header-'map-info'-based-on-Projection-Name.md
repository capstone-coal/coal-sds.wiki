Based on the Projection Name found in `map info` key of the Envi Header, the `EnviHeaderParser` of Apache Tika will process the metadata to extract `map info` accordingly:

<h2>UTM:</h2>
Envi Header with UTM projection name will produce a lat/lng coordinate based on the following [algorithm](https://en.wikipedia.org/wiki/Universal_Transverse_Mercator_coordinate_system#From_UTM_coordinates_(E,_N,_Zone,_Hemi)_to_latitude,_longitude_(%CF%86,_%CE%BB))

<h2>Others</h2>
lat/lng metadata extraction is not currently supported