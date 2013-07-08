### _Rewrite rules for return of online file location_

In the ‘Redirect to’ field at http://resources.usgin.org/admin/, the root redirect URI http:/resources.usgin.org/uri-gin/ will replace the root of the online file location.  
_online file location example:_  
http://kgs.uky.edu/kgsweb/geothermal/ar/Logs/123.tiff  
file (also used as unique record identifier): 123.tiff  
for service: ARWellLogs

name authority: args  
resource type (token): logs_tiff  
pattern: (.+)/  
redirect: http://kgs.uky.edu/kgsweb/geothermal/ar/Logs/$1  
final URI in spreadsheet: http:/resources.usgin.org/uri-gin/args/logs_tiff/123.tiff/

where pattern (.+)/ and $1 in the ‘Redirect to’ field indicates the online file has a simple one-folder path. An example of redirecting to a file having more than one folder to redirect to is as follows:  
_online file location example:_  
http://kgs.uky.edu/kgsweb/geothermal/ar/Logs/OilandGas/documents/123.tiff  
file (or unique record identifier): 123.tiff  
for service: ARWellLogs

name authority: args  
resource type (token): logs_docs  
pattern: (.+)/(.+)/(.+)/  
redirect: http://kgs.uky.edu/kgsweb/geothermal/ar/Logs/$1/$2/$3  
final URI in spreadsheet: http:/resources.usgin.org/uri-gin/args/logs_docs/OilandGas/documents/123.tiff/



### _Example redirects, multiple service versions (media type of application/xml)_

#### Maryland Heat Flow, services versioned 1.15 and 1.23

service name: MDHeatFlow   
name authority: mdgs  
resource type (token): heatflow  
pattern: (?!1\.23)(.+)/  
redirect: http://kgs.uky.edu/arcgis/services/aasggeothermal/MDHeatFlow/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:HeatFlow&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:ObservationURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/mdgs/heatflow/$1/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E

service name: MDHeatFlow1_23  
name authority: mdgs  
resource type (token): heatflow  
pattern: 1.23/(.+)/  
redirect: http://kgs.uky.edu/arcgis/services/aasggeothermal/MDHeatFlow1_23/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:HeatFlow&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:ObservationURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/mdgs/heatflow/1.23/$1/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E


#### Indiana Chemistry services, versioned 1.9 and 1.10

service name: INaqWellChemistry  
name authority: ings  
resource type (token): aqchem  
pattern: (?!1\.10)(.+)/(.+)/  
redirect: http://geothermal.isgs.illinois.edu/arcgis/services/aasggeothermal/INaqWellChemistry/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:$1&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:AnalysisURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/ings/aqchem/$1/$2/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E

service name: INAqueousChemistry1_10  
name authority: ings  
resource type (token): aqchem  
pattern: 1.10/(.+)/(.+)/  
redirect: http://geothermal.isgs.illinois.edu/arcgis/services/aasggeothermal/INAqueousChemistry1_10/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:$1&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:AnalysisURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/ings/aqchem/1.10/$1/$2/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E




### _Example redirect for services with mulitple layers (media type of application/xml)_

service name: AZAqueousChemistry  
resource type (token): aqchem  
pattern: (.+)/(.+)/  
redirect: http://services.azgs.az.gov/arcgis/services/aasggeothermal/AZAqueousChemistry/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:$1&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:AnalysisURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/azgs/aqchem/$1/$2/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E

service name: OR AqueousChemistry1_10  
resource type (token): aqchem  
pattern: (.+)/(.+)/  
redirect: http://oregongeology.org/ArcGIS/services/ORAqueousChemistry1_10/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:$1&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:AnalysisURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/dogami/aqchem/$1/$2/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E




### _General examples of redirects (media type of application/xml)_ 

http://www.oregongeology.org/ArcGIS/services/ORPhysicalSamples/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:PhysicalSample&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:SpecimenURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/dogami/physicalsample/$1/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E

http://xml2.des.state.nh.us/arcgis/services/aasggeothermal/NHGSBoreholeTemperatures/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:BoreholeTemperature&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:ObservationURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/nhgs/bhtemp/$1/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E

http://atlas.wvgs.wvnet.edu/arcgis/services/aasg/WVBoreholeTemperatures/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:BoreholeTemperature&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:ObservationURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/wvges/bhtemp/$1/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E

http://ec2-50-18-49-187.us-west-1.compute.amazonaws.com/arcgis/services/Non-Cached/DNR_EarthquakeHypocenter/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:EarthquakeHypocenter&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:HypocenterURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/wadger/earthquakes/$1/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E

http://web2.nbmg.unr.edu/ArcGIS/services/NV_data/NVWellHeaders/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:Wellheader%20Vents&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:HeaderURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/nbmg/well/$1/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E

http://mgsweb2.mngs.umn.edu/ArcGIS/services/MNWellheaders/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:Wellheader&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:HeaderURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/mngs/well/$1/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E

http://emerald.kgs.ku.edu/arcgis/services/NGDS/CaWellHeaders/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:Wellheader&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:HeaderURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/ksgs/well/api:$1/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E

http://kgs.uky.edu/arcgis/services/aasggeothermal/ALBoreholeTemperatures/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:BoreholeTemperature&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:ObservationURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/algs/bhtemp/$1/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E
 
http://geothermal.isgs.illinois.edu/arcgis/services/aasggeothermal/MEaqWellChemistry/MapServer/WFSServer?request=GetFeature&service=WFS&TypeName=aasg:$1&FILTER=%3Cogc:Filter%3E%3Cogc:PropertyIsEqualTo%3E%3Cogc:PropertyName%3Eaasg:AnalysisURI%3C/ogc:PropertyName%3E%3Cogc:Literal%3Ehttp://resources.usgin.org/uri-gin/megs/chemistry/aqchem/$1/$2/%3C/ogc:Literal%3E%3C/ogc:PropertyIsEqualTo%3E%3C/ogc:Filter%3E




