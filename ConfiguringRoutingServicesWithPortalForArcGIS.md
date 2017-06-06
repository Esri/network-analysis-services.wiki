# Configure Routing Services with Portal For ArcGIS

In order to perform different types of analyses on transportation network using applications such as ArcGIS Pro and analysis tools in the Map Viewer, the routing services must be configured as utility services in your portal.

If the GIS Server to which you published the routing services using the `Publish Routing Services` tool is federated with Portal for ArcGIS, the tool will share the routing services with all members of your portal and configure the routing services as utility services in your portal. You **do not** need to follow the below steps and can start using the routing services. 

If the GIS Server to which you published the routing services is not federated with Portal for ArcGIS or the `Publish Routing Services` tool fails to configure the routing services as utility services, you need to manually [configure](http://server.arcgis.com/en/portal/latest/administer/windows/configure-services.htm) the routing services as utility services in your portal.

In order to correctly construct URLs to the various routing utility services, use the following examples. In these examples, it is assumed that 
 - `machine` is the name of the GIS Server machine
 - `domain.com` is the name of the domain to which your GIS Server machine belongs to such as example.com
 - `webadaptor` is the name of the ArcGIS Web Adaptor configured with your GIS Server. 

Routing Utility Service | Example URL
------------------------|----------------------------------------------
Route | `https://machine.domain.com/webadaptor/rest/services/Routing/NetworkAnalysis/NAServer/Route`
Route (Asynchronous) | `https://machine.domain.com/webadaptor/rest/services/Routing/NetworkAnalysis/GPServer`
Closest Facility | `https://machine.domain.com/webadaptor/rest/services/Routing/NetworkAnalysis/NAServer/ClosestFacility`
Closest Facility (Asynchronous) | `https://machine.domain.com/webadaptor/rest/services/Routing/NetworkAnalysis/GPServer/FindClosestFacilities`
Service Area | `https://machine.domain.com/webadaptor/rest/services/Routing/NetworkAnalysis/NAServer/ServiceArea`
Service Area (Asynchronous) | `https://machine.domain.com/webadaptor/rest/services/Routing/NetworkAnalysis/GPServer/GenerateServiceAreas`
Vehicle Routing Problem | `https://machine.domain.com/webadaptor/rest/services/Routing/NetworkAnalysisSync/GPServer/EditVehicleRoutingProblem`
Vehicle Routing Problem (Asynchronous) | `https://machine.domain.com/webadaptor/rest/services/Routing/NetworkAnalysis/GPServer/SolveVehicleRoutingProblem`
Location Allocation (Asynchronous) | `https://machine.domain.com/webadaptor/rest/services/Routing/NetworkAnalysis/GPServer`
Routing Utilities | `https://machine.domain.com/webadaptor/rest/services/Routing/NetworkAnalysisUtilities/GPServer`
Traffic | `https://machine.domain.com/webadaptor/rest/services/Routing/NetworkAnalysis/MapServer`
Origin Destination Cost Matrix (Asynchronous) | `https://machine.domain.com/webadaptor/rest/services/Routing/NetworkAnalysis/GPServer`
