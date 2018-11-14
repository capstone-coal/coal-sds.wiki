Based on the projection name found in `map info` (key of the Envi Header), the `EnviHeaderParser` of Apache Tika will process the metadata to extract `map info` accordingly:

<h2>UTM:</h2>
Envi Header with UTM projection name will produce a lat/lng coordinate based on the following algorithm:

![](https://i.imgur.com/pjkoHRW.png)

<h2>Others</h2>
Extraction of lat/lng metadata for other projection names is not currently supported