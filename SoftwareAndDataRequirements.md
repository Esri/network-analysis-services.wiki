# Software and Data Requirements

In order to publish the routing services you need the following software and data

## Software

* ArcGIS Desktop 10.4 or later. ArcGIS Desktop can have Basic or later license level. A license for Network Analyst Extension is required.
* ArcGIS Server 10.4 or later (Windows or Linux) with an existing deployment of ArcGIS Server site. ArcGIS Server must have Network Analyst Extension license.

## Data
* StreetMap Premium for ArcGIS 2015 Release 1 or later. HERE and TomTom versions are supported.

> Older versions of Streetmap Premium network datasets (including the network datasets in SDC format) are not supported.

* Your own network dataset that should satisfy the following conditions

    - Must have at least one time based and one distance based cost attribute.
    - Must define at least one travel mode.
    - Must be stored in a file geodatabase.
    - Must support directions.


> If your own network dataset violates one of the above checks, the publishing process will return an error.

> Your own network dataset is not supported when publishing routing services to ArcGIS Server version 10.4 or 10.4.1

Once you have installed the required software and acquired the approriate StreetMap Premium for ArcGIS data or your own network dataset, you can proceed to [install the data](DataSetup).  