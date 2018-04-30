# Directions, Routing, and Logistics Services

> If you are using ArcGIS Enterprise 10.6 or later, these tools are included as part of [Publishing Routing Services](http://enterprise.arcgis.com/en/server/latest/administer/windows/publishing-routing-services.htm) utility that ships with ArcGIS Server. The tools mentioned at this site should only be used with ArcGIS Enterprise 10.5 and 10.5.1

Directions, routing, and logistics services can be used to perform route, closest facility, service area, location-allocation, origin destination cost matrix, or vehicle routing problem analyses on transportation networks. The services can be configured with your portal as utility services and can then be used with ArcGIS Desktop applications such as [ArcGIS Pro](http://links.esri.com/arcgis-online-network-analysis-services-arcgispro/) and [ArcMap](http://links.esri.com/arcgis-online-network-analysis-services-arcmap/), or in the Map Viewer to [get directions](http://doc.arcgis.com/en/arcgis-online/get-started/get-directions.htm) or [perform analysis](http://doc.arcgis.com/en/arcgis-online/analyze/perform-analysis.htm).  

The below pages explain how these routing services can be published to an ArcGIS Server site using the network dataset that is available as part of [StreetMap Premium for ArcGIS](http://server.arcgis.com/en/streetmap-premium/) or created from your own street data. The steps need to be completed in the given order.

1. [Software and Data Requirements](SoftwareAndDataRequirements)
2. [Data Setup](DataSetup)
3. [Publish Routing Services](PublishRoutingServices)
4. [Configuring Routing Services with Portal for ArcGIS](ConfiguringRoutingServicesWithPortalForArcGIS)

If you are upgrading to ArcGIS Enterprise 10.5 or 10.5.1, you need to first delete the existing routing services (by deleting the Routing folder in your ArcGIS Server Site) and then republish the directions and routing services using the same workflow that is described above. Refer to the [what's new page](WhatsNew10.5) to find out the new features specific to directions and routing services in ArcGIS Enterprise 10.5 and 10.5.1.
