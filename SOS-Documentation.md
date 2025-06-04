# SOS Specification Documentation

> :warning: **This documentation might be outdated. Please refer to the official specifications for official reference**

- - -

Page contents

*   [Introduction](#Introduction)
    *   [Some Words on OGC SOS](#Some-Words-on-OGC-SOS)
        *   [Specification v1.0.0](#Specification-v100)
        *   [Specification v2.0](#Specification-v20)
    *   [Operations](#Operations)
        *   [DescribeSensor](#DescribeSensor)
        *   [GetObservation](#GetObservation)
        *   [GetResult](#GetResult)
        *   [GetDataAvailability](#GetDataAvailability)
    *   [Features](#Features)
        *   [Date and Time handling](#Date-and-Time-handling)
        *   [Supported ProcedureDescriptionFormats](#Supported-ProcedureDescriptionFormats)
        *   [Profiling](#Profiling)
        *   [Features](#Features-AN1)
        *   [Procedures](#Procedures)
        *   [Procedure Descriptions](#Procedure-Descriptions)
        *   [Hierarchical Procedure](#Hierarchical-Procedure)
        *   [Procedure type support](#Procedure-type-support)
        *   [Request Extensions](#Request-Extensions)
        *   [Spatial Filtering Profile](#Spatial-Filtering-Profile)
        *   [Transactional Security](#Transactional-Security)
        *   [Streaming](#Streaming)
        *   [Multilingualism support](#Multilingualism-support)
        *   [CRS support](#CRS-support)
        *   [External cache reload](#External-cache-reload)
        *   [INSPIRE Specialised Observations](#INSPIRE-Specialised-Observations)
        *   [Register binding](#Register-binding)
        *   [OGC WaterML 2.0 enhancements](#OGC-WaterML-20-enhancements)
        *   [OGC TimeseriesML 1.0 enhancements](#OGC-TimeseriesML-10-enhancements)
        *   [UVF format encoding](#UVF-format-encoding)
        *   [WaterML qualifier and censoredReason](#WaterML-qualifier-and-censoredReason)
        *    Aquatic Informatics Aquarius Time-Series proxy](#A-Aquatic-Informatics-Aquarius-Time-45Series-proxy)
    *   [Extensions](#Extensions)
        *   [INSPIRE Download Service extension](#INSPIRE-Download-Service-extension)
        *   [Air Quality Data e-Reporting extension](#Air-Quality-Data-e-Reporting-extension)
        *   [Flexible identifier extension](#Flexible-identifier-extension)

# Introduction

This page documents the features and functionality since SOS 4.x and all features and functionality are also supported in sos 5.x.

## Some Words on OGC SOS

The SOS aggregates readings from live, in-situ and remote sensors. The service provides an interface to make sensors and sensor data archives accessible via an interoperable web based interface. This 52°North SOS implementation supports the OGC SOS versions 1.0.0 and 2.0.

### Specification v1.0.0

Four profiles are defined within the SOS [OGC Sensor Observation Service version 1.0.0 specification](http://portal.opengeospatial.org/files/?artifact_id=26667) (Na & Priest 2007): core, transactional, enhanced, and entire. The current release implements the core profile comprising of the mandatory operations:

*   **GetCapabilities**, for requesting a self-description of the service .
*   **GetObservation**, for requesting the pure sensor data encoded in Observation&Measurements (O&M).
*   **DescribeSensor**, for requesting information about the sensor itself, encoded in a Sensor Model Language ([SensorML](/SensorWeb/SensorML)) instance document.

The recent development snapshot implements also the following optional operations:

*   **GetFeatureOfInterest**, for requesting the GML encoded representation of the feature that is the target of the observation.

For the future it is planned to support the followin optional operations:

*   **RegisterSensor**, for registering new sensors.
*   **InsertObservation**, for inserting new observations.

### Specification v2.0

The OGC SOS 2.0 specification was adopted in 2012 and four extension are defined within the specification: Core, Enhanced, Transactional, and Result Handling.

#### Core Extension

*   **GetCapabilities**, for requesting a self-description of the service.

*   **GetObservation**, for requesting the pure sensor data encoded in [Observations & Measurements 2.0 (O&M)](http://www.opengeospatial.org/standards/om)

*   **DescribeSensor** for requesting information about a certain sensor, encoded in a [Sensor Model Language 1.0.1 (SensorML 1.0.1)](http://www.opengeospatial.org/standards/sensorml) instance document. ">http://www.ogcnetwork.net/SensorML-->

#### Enhanced Extension

*   **GetFeatureOfInterest**, for requesting the [GML 3.2.1](http://www.opengeospatial.org/standards/gml) encoded representation of the feature that is the target of the observation. ">http://www.ogcnetwork.net/GML-->

*   **GetObservaitonById**, for requesting the pure sensor data for a specific observation identifier

#### Transactional Extension

*   **InsertSensor**, for publishing new sensors.

*   **UpdateSensorDescription**, for updating the description of a sensor

*   **DeleteSensor**, for deleting a sensor

*   **InsertObservation**, for publishing observations for registered sensors.

#### Result Handling Extension

*   **InsertResultTemplate**, for inserting a result template into a SOS server that describes the structure of the values of a InsertResult of GetResult request.

*   **InsertResult**, for uploading raw values accordingly to the structure and encoding defined in the InsertResultTemplate request

*   **GetResultTemplate**, for getting the result structure and encoding for specific parameter constellations

*   **GetResult**, for getting the raw data for specific parameter constellations

For more information about the SOS 2.0 specification, see the [official OGC SOS 2.0 tutorial](http://www.ogcnetwork.net/SOS_2_0/tutorial) is **currently not available**, see [http://www.ogcnetwork.net](http://www.ogcnetwork.net)

## Operations

### DescribeSensor

The [DescribeSensor](/SensorWeb/DescribeSensor) operation is defined in subclause 11 of the [SWE Service Model Implementation Standard (OGC 09-001)](http://portal.opengeospatial.org/files/?artifact_id=38476) and describes two mandatory parameter ( _procedure_, _procedureDescriptionFormat_) and the optional _validTime_ parameter which is now supported by the 52°North SOS 4.o.o. This parameter allows to query all sensor descriptions for a procedure in the requested format which are valid at the requested time (TimeInstant) or in the requested period of time (TimePeriod). The response contains all valid sensor descriptions with the respective validity period or no sensor description if the requested validTime do not match. Here are some examples for the supported validTime.

For more details about the temporal relationships between validTime and exiting sensor descriptions read the subclause 11.1 of the [SWE Service Model Implementation Standard (OGC 09-001)](http://portal.opengeospatial.org/files/?artifact_id=38476). All possible cases, such as a query interval overlapping the valid time interval, or merely touching the valid time interval of a sensors, are covered in the specification.

_How can you create sensor descriptions for a specific period of time?_

The SWE service model defines quite complex rules how to handle sensor description updates with respect to the validTime contained in the updated sensor descriptions (see requirements 38 to 42). For the sake of simplicity we implemented only the behaviour of requirement 43 so far: if a sensor description is updated at point in time t1 then the validTime interval of the existing sensor description is updated to end at t1, and the new sensor description is valid from t1 on.

If an update sensor operation does contain a validTime element then the service currently throws and exception.

#### TimeInstant

The first example returns all sensor descriptions that match the specific date.

```xml
<swes:validTime>
    <gml:TimeInstant gml:id="validTime">
        <gml:timePosition>2013-08-14T15:02:43.219</gml:timePosition>
    </gml:TimeInstant>
</swes:validTime>
```

The second example returns all sensor descriptions that are valid after the specific date, but several relative operators are possible. Valid indeterminatePosition values are:

*   after
*   before
*   now
*   unknow

```xml
<swes:validTime>
    <gml:TimeInstant gml:id="validTime">
        <gml:timePosition indeterminatePosition="after">2013-08-14T15:00:00</gml:timePosition>
    </gml:TimeInstant>
</swes:validTime>
```

#### TimePeriod

This example returns all sensor descrptions that match the specific period of time.

```xml
<swes:validTime>
    <gml:TimePeriod gml:id="validTime">
        <gml:beginPosition>2013-08-14T15:02:43.219</gml:beginPosition>
        <gml:endPosition>2013-08-14t15:02:47</gml:endPosition>
    </gml:TimePeriod>
</swes:validTime>
```

### GetObservation

The GetObservation operations supports the [Spatial Filtering Profile](#Spatial_Filtering_Profile)

#### TemporalFilter

An O&M observation contains different time information like the phenomenonTime and the resultTime. To limit the time range of the returned observations, you can define temporalt filters in the GetObservation request. The SOS 2.0 specification defines as minimum requirement the support of the following two filters:

*   During with a time period
*   TEquals with a time instant

With the temporal filter valueReference you define the time information the filter should be apply to. But you can define more than one filter and in a request and how are they applied?

In the following matrix it is described how the filters are combined:

| [valueReference](/SensorWeb/SensorObservationServiceDocumentation;sortcol=0;table=1;up=0#sorted_table "Sort by this column") | [phenomenonTime](/SensorWeb/SensorObservationServiceDocumentation;sortcol=1;table=1;up=0#sorted_table "Sort by this column") | [resultTime](/SensorWeb/SensorObservationServiceDocumentation;sortcol=2;table=1;up=0#sorted_table "Sort by this column") |
| --- | --- | --- |
| phenomenonTime | OR  | AND |
| resultTime | AND | OR  |

### GetResult

The GetResult operations supports the [Spatial Filtering Profile](#Spatial_Filtering_Profile)

### GetDataAvailability

The GetDataAvailability operation is defined in the OGC Discussion Paper: [OGC Sensor Observation Service 2.0 Hydrology Profile](https://portal.opengeospatial.org/files/?artifact_id=57327)

The current XML schema of this operation can be found here: [http://waterml2.org/schemas/gda/1.0/gda.xsd](http://waterml2.org/schemas/gda/1.0/gda.xsd)

#### Optional count value

The optional count value in the response can be activated in two ways:

*   default activation via settings
    *   You can find the "Should the SOS include value count in [GetDataAvailability](/bin/edit/SensorWeb/GetDataAvailability?topicparent=SensorWeb.SensorObservationServiceDocumentation "Create this topic") response?" in the Miscellaneous tab.
*   activation via the request in the swes:extension section:

```xml
<swes:extension>
    <swe:Boolean definition="ShowCount">
        <swe:value>true</swe:value>
    </swe:Boolean>
</swes:extension>
```

#### Extended ResultTimes

The SOS supports the inclusion of the valid result times for each timeseries in the GetDataAvailability response. The result times are inlcuded in the gda:extension section as shown below:

```xml
<gda:extension>
        <swe:DataRecord definition="resultTime">
                <swe:field name="resultTime14">
                        <swe:Time>
                                <swe:value>2010-03-25T00:00:00.000Z</swe:value>
                                <swe:uom xlink:href="http://www.opengis.net/def/uom/ISO-8601/0/Gregorian"/>
                        </swe:Time>
                </swe:field>
                <swe:field name="resultTime15">
                        <swe:Time>
                                <swe:value>2010-03-25T06:00:00.000Z</swe:value>
                                <swe:uom xlink:href="http://www.opengis.net/def/uom/ISO-8601/0/Gregorian"/>
                        </swe:Time>
                </swe:field>
                <swe:field name="resultTime16">
                        <swe:Time>
                                <swe:value>2010-03-25T12:00:00.000Z</swe:value>
                                <swe:uom xlink:href="http://www.opengis.net/def/uom/ISO-8601/0/Gregorian"/>
                        </swe:Time>
                </swe:field>
                <swe:field name="resultTime17">
                        <swe:Time>
                                <swe:value>2010-03-25T18:00:00.000Z</swe:value>
                                <swe:uom xlink:href="http://www.opengis.net/def/uom/ISO-8601/0/Gregorian"/>
                        </swe:Time>
                </swe:field>
                <swe:field name="resultTime18">
                        <swe:Time>
                                <swe:value>2010-03-26T00:00:00.000Z</swe:value>
                                <swe:uom xlink:href="http://www.opengis.net/def/uom/ISO-8601/0/Gregorian"/>
                        </swe:Time>
                </swe:field>
        </swe:DataRecord>
</gda:extension>
```

To activate the addition of the result times you can add the following to options to the swes:extension of the request:

*   add the flag

```xml
<swes:extension>
        <swe:Boolean definition="IncludeResultTimes">
            <swe:value>true</swe:value>
    </swe:Boolean>
</swes:extension>
```

*   add a temporal filter for valueReference phenomenonTime to get the valid result times that match this filer

```xml
<swes:extension>
        <fes:During>
                <fes:ValueReference>resultTime</fes:ValueReference>
                <gml:TimePeriod gml:id="tp_1">
                        <gml:beginPosition>2010-03-25T00:00:00.000Z</gml:beginPosition>
                        <gml:endPosition>2010-03-27T00:00:00.000Z</gml:endPosition>
                </gml:TimePeriod>
        </fes:During>
</swes:extension>
```

## Features

### Date and Time handling

#### Database

We have implemented the [UtcTimestampType and UtcTimestampTypeDescriptor](https://github.com/52North/SOS/tree/master/hibernate/session-factory/src/main/java/org/n52/sos/ds/hibernate/type) which forces all Timestamps queried from/inserted to the database to use UTC instead of the JVM's timezone.

#### Insert requests

Timestamps in insertion requests without a timezone are processed by the 52°North SOS as UTC times. This is not conform to ISO 8601 which defines that timestamps without timezone are in the local/system time.

Therefore, we recommend to use only timestamps with timezone to avoid problems.

### Supported ProcedureDescriptionFormats

This sections describes the supported ProcedureDescriptionFormats for insertion and requesting.

#### Insertion

The supported ProcedureDescriptionFormats for InsertSensor and UpdateSensorDescription are:

| [URL](/SensorWeb/SensorObservationServiceDocumentation;sortcol=0;table=2;up=0#sorted_table "Sort by this column") | [MimeType](/SensorWeb/SensorObservationServiceDocumentation;sortcol=1;table=2;up=0#sorted_table "Sort by this column") |
| --- | --- |
| [http://www.opengis.net/sensorML/1.0.1](http://www.opengis.net/sensorML/1.0.1) | text/xml;subtype="sensorML/1.0.1" |
| [http://www.opengis.net/sensorml/2.0](http://www.opengis.net/sensorml/2.0) | text/xml;subtype="sensorml/2.0" |

#### Requesting

Requesting means that the procedure description is stored as XML string in the database, as XML file or will be generated.

| [URL](/SensorWeb/SensorObservationServiceDocumentation;sortcol=0;table=3;up=0#sorted_table "Sort by this column") | [MimeType](/SensorWeb/SensorObservationServiceDocumentation;sortcol=1;table=3;up=0#sorted_table "Sort by this column") |
| --- | --- |
| [http://www.opengis.net/sensorML/1.0.1](http://www.opengis.net/sensorML/1.0.1) | text/xml;subtype="sensorML/1.0.1" |
| [http://www.opengis.net/sensorml/2.0](http://www.opengis.net/sensorml/2.0) | text/xml;subtype="sensorml/2.0" |
| [http://www.opengis.net/waterml/2.0/observationProcess](http://www.opengis.net/waterml/2.0/observationProcess) | \-  |

#### Converting

The converting allows to convert a procedure description from one format to another format. This feature is used if the requested procedure is stored in another format as the requested format. If no converter is available, an exception will be thrown.

In the followin table you can find a list of the supported conversions.

|     |     |     |     |
| --- | --- | --- | --- |
| from\\to | [http://www.opengis.net/sensorML/1.0.1](http://www.opengis.net/sensorML/1.0.1) | [http://www.opengis.net/sensorml/2.0](http://www.opengis.net/sensorml/2.0) | [http://www.opengis.net/waterml/2.0/observationProcess](http://www.opengis.net/waterml/2.0/observationProcess) |
| [http://www.opengis.net/sensorML/1.0.1](http://www.opengis.net/sensorML/1.0.1) | \-  | ![led-green](/pub/System/DocumentGraphics/led-green.png) | ![led-green](/pub/System/DocumentGraphics/led-green.png) |
| [http://www.opengis.net/sensorml/2.0](http://www.opengis.net/sensorml/2.0) | ![led-green](/pub/System/DocumentGraphics/led-green.png) | \-  | ![led-red](/pub/System/DocumentGraphics/led-red.png) |
| [http://www.opengis.net/waterml/2.0/observationProcess](http://www.opengis.net/waterml/2.0/observationProcess) | ![led-red](/pub/System/DocumentGraphics/led-red.png) | ![led-red](/pub/System/DocumentGraphics/led-red.png) | \-  |

![led-green](/pub/System/DocumentGraphics/led-green.png) = supported ![led-red](/pub/System/DocumentGraphics/led-red.png) = not yet supported

### Profiling

Profiling means that you can define the default behaviour of the SOS. For example, the default responseFormat if it is not requested or if the featureOfInterests should be encoded in the observations or only referenced.

A detailed description of this feature can be found [here](/SensorWeb/SosProfiling).

### Features

The feature can be handled in different ways in the SOS. They can be

*   **A contained** _hosted on the same service_
*   **B linked/referenced**
    *   **B.1 internal** _hosted on the same service_
    *   **B.2 external** _hosted by another service_

You can register a feature only indirect using an InsertObservation request. Depending on the option you choose, the feature needs to be encoded in different ways in the request.

An example for option **A**:

```xml
<sos:InsertObservation service="SOS" version="2.0.0"
            xmlns:sos="http://www.opengis.net/sos/2.0"
            xmlns:swe="http://www.opengis.net/swe/2.0"
            xmlns:sml="http://www.opengis.net/sensorML/1.0.1"
            xmlns:gml="http://www.opengis.net/gml/3.2"
            xmlns:xlink="http://www.w3.org/1999/xlink"
            xmlns:om="http://www.opengis.net/om/2.0"
            xmlns:sams="http://www.opengis.net/samplingSpatial/2.0"
            xmlns:sf="http://www.opengis.net/sampling/2.0">
 <sos:offering>http://www.52north.org/test/offering/9</sos:offering>
 <sos:observation>
 <om:OM_Observation gml:id="o1">
 [...]
 <om:featureOfInterest>
 <sams:SF_SpatialSamplingFeature gml:id="ssf_test_feature_9">
 <gml:identifier codeSpace="">http://www.52north.org/test/featureOfInterest/9</gml:identifier>
 <gml:name>52&#176;North</gml:name>
 <sf:type xlink:href="http://www.opengis.net/def/samplingFeatureType/OGC-OM/2.0/SF_SamplingPoint"/>
 <sf:sampledFeature xlink:href="http://www.52north.org/test/featureOfInterest/1"/>
 <sams:shape>
 <gml:Point gml:id="test_feature_9">
 <gml:pos srsName="http://www.opengis.net/def/crs/EPSG/0/4326">51.9 7.6</gml:pos>
 </gml:Point>
 </sams:shape>
 </sams:SF_SpatialSamplingFeature>
 </om:featureOfInterest>
 [...]
 </om:OM_Observation>
 </sos:observation>
</sos:InsertObservation>
```

Already hosted features can be easily referenced (![IDEA!](/pub/System/DocumentGraphics/tip.png "IDEA!") This reduces the amount of data being transmitted). See the next example showing how to reference an feature ( **B.1 internal** _hosted on the same service_) using the feature id from an previous InsertObservation request:

```xml
<sos:InsertObservation service="SOS" version="2.0.0" [...]>
 <sos:offering>http://www.52north.org/test/offering/9</sos:offering>
 <sos:observation>
 <om:OM_Observation gml:id="o1">
 [...]
 <om:featureOfInterest xlink:href="http://www.52north.org/test/featureOfInterest/9" />
 [...]
 </om:OM_Observation>
 </sos:observation>
</sos:InsertObservation>
```


Example showing **B.2 external** _hosted by another service_:

```xml
<sos:InsertObservation service="SOS" version="2.0.0" [...]>
 <sos:offering>http://www.52north.org/test/offering/9</sos:offering>
 <sos:observation>
 <om:OM_Observation gml:id="o1">
 [...]
 <om:featureOfInterest xlink:href="http://example.com/wfs?service=WFS&amp;version=1.1.0
                                                                             &amp;request=GetFeature&amp;typename=ns:Lakes
                                                                             &amp;NAMESPACE=xmlns%28ns=http://dict.example.com/features%29&amp;featureid=9" />
 [...]
 </om:OM_Observation>
 </sos:observation>
</sos:InsertObservation>
```


The `href` for the referenced feature must be [URL encoded](http://www.ietf.org/rfc/rfc1738.txt).

#### Related Features

A related feature is _"\[a\] feature that is directly or indirectly observed/observable by the procedure; can be any feature which the requestor thinks the procedure can make valuable observations for"_ (Source: [OGC#09-001](https://portal.opengeospatial.org/files/?artifact_id=38476)).

The current implementation supports related features as references or instances. A related feature can be used in the context of the following operations:

*   InsertSensor with relatedFeature as href or instance
*   InsertObservation with relatedFeature as sampledFeature in featureOfInterest
*   GetObservation with relatedFeature as featureOfInterest filter value returning all observations that have relatedFeature as sampledFeature
*   GetFeatureOfInterest with relatedFeature as featureOfInterst filter value returning all feature that have relatedFeature as sampledFeature and the instance ← if used in InsertSensor

The request sequence could be the following:

1.  InsertSensor - _Insert the procedure at the SOS with a list of related features._
2.  InsertObservation - _Insert observations sampling one of the related features._
3.  GetObservation - _Request all observations that are sampling one of the related features but having different features of interest._
4.  GetFeatureOfInterest - _Request all features that sample one of the related features._

The following request exampled are reduced in length and therefore not directly working. They highlight the currently supported encoding of related features.

**InsertSensor**

```xml
<swes:InsertSensor service="SOS" version="2.0.0"
    xmlns:swes="http://www.opengis.net/swes/2.0"
    xmlns:sos="http://www.opengis.net/sos/2.0"
    xmlns:swe="http://www.opengis.net/swe/1.0.1"
    xmlns:sml="http://www.opengis.net/sensorML/1.0.1"
    xmlns:gml="http://www.opengis.net/gml"
    xmlns:xlink="http://www.w3.org/1999/xlink"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xsi:schemaLocation="http://www.opengis.net/sos/2.0 http://schemas.opengis.net/sos/2.0/sosInsertSensor.xsd   http://www.opengis.net/swes/2.0 http://schemas.opengis.net/swes/2.0/swes.xsd">
    <swes:procedureDescriptionFormat>http://www.opengis.net/sensorML/1.0.1</swes:procedureDescriptionFormat>
[...]
<swes:observableProperty>[...]
<!-- This FeatureRelationship shows how to encode the related feature as reference setting the sampledFeature to unknown -->
<swes:relatedFeature>
   <swes:FeatureRelationship>
      <swes:role>http://example.com/relationships/observedArea</swes:role>
      <swes:target xlink:href="http://www.52north.org/test/features/companies/52north"/>
   </swes:FeatureRelationship>
</swes:relatedFeature>
<swes:metadata>
[...]
</swes:InsertSensor>
```

**InsertObservation**

```xml
<sos:InsertObservation service="SOS" version="2.0.0"
    xmlns:sos="http://www.opengis.net/sos/2.0"
    xmlns:swes="http://www.opengis.net/swes/2.0"
    xmlns:swe="http://www.opengis.net/swe/2.0"
    xmlns:sml="http://www.opengis.net/sensorML/1.0.1"
    xmlns:gml="http://www.opengis.net/gml/3.2"
    xmlns:xlink="http://www.w3.org/1999/xlink"
    xmlns:om="http://www.opengis.net/om/2.0"
    xmlns:sams="http://www.opengis.net/samplingSpatial/2.0"
    xmlns:sf="http://www.opengis.net/sampling/2.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xsi:schemaLocation="http://www.opengis.net/sos/2.0 http://schemas.opengis.net/sos/2.0/sos.xsd          http://www.opengis.net/samplingSpatial/2.0 http://schemas.opengis.net/samplingSpatial/2.0/spatialSamplingFeature.xsd">
    <sos:offering>http://www.52north.org/test/offering/9</sos:offering>
    <sos:observation>
        <om:OM_Observation gml:id="o1">
            <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
            <om:phenomenonTime>
                <gml:TimeInstant gml:id="phenomenonTime">
                    <gml:timePosition>2012-07-31T17:45:15.000+00:00</gml:timePosition>
                </gml:TimeInstant>
            </om:phenomenonTime>
            <om:resultTime xlink:href="#phenomenonTime"/>
            <om:procedure xlink:href="http://www.52north.org/test/procedure/9"/>
            <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/9_3"/>
            <om:featureOfInterest>
                <sams:SF_SpatialSamplingFeature gml:id="ssf_test_feature_9">
                    <gml:identifier codeSpace="">http://www.52north.org/test/featureOfInterest/9</gml:identifier>
                    <gml:name>52°North</gml:name>
                    <sf:type xlink:href="http://www.opengis.net/def/samplingFeatureType/OGC-OM/2.0/SF_SamplingPoint"/>
                    <!-- this one references the related feature reference -->
                    <sf:sampledFeature xlink:href="http://www.52north.org/test/features/companies/52north"/>
                    <sams:shape>
                        <gml:Point gml:id="test_feature_9">
                            <gml:pos srsName="http://www.opengis.net/def/crs/EPSG/0/4326">51.935101100104916 7.651968812254194</gml:pos>
                        </gml:Point>
                    </sams:shape>
                </sams:SF_SpatialSamplingFeature>
            </om:featureOfInterest>
            <om:result xsi:type="gml:MeasureType" uom="test_unit_9_3">0.28</om:result>
        </om:OM_Observation>
    </sos:observation>
</sos:InsertObservation>
```

**GetObservation**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sos:GetObservation service="SOS" version="2.0.0"
    xmlns:sos="http://www.opengis.net/sos/2.0"
    xmlns:fes="http://www.opengis.net/fes/2.0"
    xmlns:gml="http://www.opengis.net/gml/3.2"
    xmlns:swe="http://www.opengis.net/swe/2.0"
    xmlns:xlink="http://www.w3.org/1999/xlink"
    xmlns:swes="http://www.opengis.net/swes/2.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.opengis.net/sos/2.0 http://schemas.opengis.net/sos/2.0/sos.xsd">
    <sos:featureOfInterest>http://www.52north.org/test/features/companies/52north</sos:featureOfInterest>
</sos:GetObservation>
```

**GetFeatureOfInterest**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<sos:GetFeatureOfInterest service="SOS" version="2.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:sos="http://www.opengis.net/sos/2.0"
    xmlns:fes="http://www.opengis.net/fes/2.0"
    xmlns:gml="http://www.opengis.net/gml/3.2"
    xmlns:swe="http://www.opengis.net/swe/2.0"
    xmlns:xlink="http://www.w3.org/1999/xlink"
    xmlns:swes="http://www.opengis.net/swes/2.0"
    xsi:schemaLocation="http://www.opengis.net/sos/2.0 http://schemas.opengis.net/sos/2.0/sos.xsd">
    <sos:featureOfInterest>http://www.52north.org/test/featureOfInterest/1</sos:featureOfInterest>
</sos:GetFeatureOfInterest>
```

### Procedures

The SOS supports several reserved elements within the procedure description. With theses elements it is possible to provide faster and better access to observations and procedures. Some of the elements are used during procedure insertion, procedure retrieval, or both.

For more information about [Procedure elements](/SensorWeb/ProcedureElements).

### Procedure Descriptions

Since version 4.0, the SensorObservationService contains a feature to generate a generic but valid and usable procedure description and to enrich procedure descriptions with information used for sensor discovery.

For more information about [Procedure descriptions](/SensorWeb/ProcedureDescriptions).

### Hierarchical Procedure

The hierarchical procedure feature offers the possibility to register and query not just individual single sensors but sensor networks.

For more information about [Hierarchical Procedure](/SensorWeb/HierarchicalProcedure4x).

### Procedure type support

_Available since version_: 4.4.0

The SOS supports the insertion and querying of procedure types. By 'type' a procedure is meant for which no observation can be inserted and which provides general information for procedure instances, procedures with observations.

For more information about [Procedure type and instance](/SensorWeb/ProcedureTypeInstance).

### Request Extensions

#### GetObservation

##### MergeObservationsIntoDataArray

The extension `MergeObservationsIntoDataArray` forces the SOS to merge all observations resulting from a GetObservation call. In detail, only observations which share the same constellation (having the same procedure, feature of interest, and observable property) are merged into a SweArrayObservation. This request extension can be used via the `POX`, `SOAP`, and `KVP` binding using specification version 2.0.0. The following examples show the difference of using the extension, or not.

**Example KVP request**  
![HELP](/pub/System/DocumentGraphics/help.png "HELP") **Not** URL encoded!  

http://localhost:8080/sos-4.0/sos/kvp?service=SOS&version=2.0.0&request=GetObservation&MergeObservationsIntoDataArray=true&procedure=http://www.52north.org/test/procedure/8

**Example Result**  

```xml
<sos:GetObservationResponse [...]>
  <sos:observationData>
    <om:OM_Observation gml:id="o_1373376363586">
      <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_SWEArrayObservation"/>
      <om:phenomenonTime>
        <gml:TimePeriod gml:id="phenomenonTime_1">
          <gml:beginPosition>2012-11-19T14:00:00.000Z</gml:beginPosition>
          <gml:endPosition>2012-11-19T14:09:00.000Z</gml:endPosition>
        </gml:TimePeriod>
      </om:phenomenonTime>
      <om:resultTime>
        <gml:TimeInstant gml:id="ti_F01129631ED34CE9FFAD3BA90C90F31AC11A8C99">
          <gml:timePosition>2012-11-19T14:08:00.000Z</gml:timePosition>
        </gml:TimeInstant>
      </om:resultTime>
      <om:procedure xlink:href="http://www.52north.org/test/procedure/8"/>
      <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/8"/>
      <om:featureOfInterest>
        <sams:SFSpatialSamplingFeature xmlns:sams="http://www.opengis.net/samplingSpatial/2.0" xmlns:sf="http://www.opengis.net/sampling/2.0" gml:id="ssf_4778EDB2FC47A8593A5903CD1D2126B3C306E39B">
          <gml:identifier codeSpace="">http://www.52north.org/test/featureOfInterest/8</gml:identifier>
          <gml:name>DLZ-IT</gml:name>
          <sf:type xlink:href="http://www.opengis.net/def/samplingFeatureType/OGC-OM/2.0/SF_SamplingPoint"/>
          <sf:sampledFeature xlink:href="http://www.opengis.net/def/nil/OGC/0/unknown"/>
          <sams:shape>
            <gml:Point gml:id="pSsf_test_8">
              <gml:pos srsName="http://www.opengis.net/def/crs/EPSG/0/4326">50.68606 10.94306000000006</gml:pos>
            </gml:Point>
          </sams:shape>
        </sams:SFSpatialSamplingFeature>
      </om:featureOfInterest>
      <om:result xmlns:ns="http://www.opengis.net/swe/2.0" xsi:type="ns:DataArrayPropertyType">
        <ns:DataArray>
          <ns:elementCount>
            <ns:Count>
              <ns:value>10</ns:value>
            </ns:Count>
          </ns:elementCount>
          <ns:elementType name="Components">
            <ns:DataRecord>
              <ns:field name="phenomenonTime">
                <ns:Time definition="http://www.opengis.net/def/property/OGC/0/PhenomenonTime">
                  <ns:uom xlink:href="http://www.opengis.net/def/uom/ISO-8601/0/Gregorian"/>
                </ns:Time>
              </ns:field>
              <ns:field name="http___www.52north.org_test_observableProperty_8">
                <ns:Quantity definition="http://www.52north.org/test/observableProperty/8">
                  <ns:uom code="test_unit_8"/>
                </ns:Quantity>
              </ns:field>
            </ns:DataRecord>
          </ns:elementType>
          <ns:encoding>
            <ns:TextEncoding blockSeparator=";" tokenSeparator=","/>
          </ns:encoding>
          <ns:values>
            2012-11-19T14:00:00.000Z,1.20;2012-11-19T14:01:00.000Z,1.30;
            2012-11-19T14:02:00.000Z,1.40;2012-11-19T14:03:00.000Z,1.50;
            2012-11-19T14:04:00.000Z,1.60;2012-11-19T14:05:00.000Z,1.70;
            2012-11-19T14:06:00.000Z,1.80;2012-11-19T14:07:00.000Z,1.90;
            2012-11-19T14:08:00.000Z,2.00;2012-11-19T14:09:00.000Z,2.10
           </ns:values>
        </ns:DataArray>
      </om:result>
    </om:OM_Observation>
  </sos:observationData>
</sos:GetObservationResponse>
```


**Example Result without merging**  

```xml
<sos:GetObservationResponse [...]>
  <sos:observationData>
    <om:OM_Observation gml:id="o_1373376475717">
      <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
      <om:phenomenonTime>
        <gml:TimeInstant gml:id="phenomenonTime_706">
          <gml:timePosition>2012-11-19T14:05:00.000Z</gml:timePosition>
        </gml:TimeInstant>
      </om:phenomenonTime>
      <om:resultTime xlink:href="#phenomenonTime_706"/>
      <om:procedure xlink:href="http://www.52north.org/test/procedure/8"/>
      <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/8"/>
      <om:featureOfInterest>
        <sams:SFSpatialSamplingFeature xmlns:sams="http://www.opengis.net/samplingSpatial/2.0" xmlns:sf="http://www.opengis.net/sampling/2.0" gml:id="ssf_14726DD6A045EC84DDB7C4041FE9FFD839C16472">
          <gml:identifier codeSpace="">http://www.52north.org/test/featureOfInterest/8</gml:identifier>
          <gml:name>DLZ-IT</gml:name>
          <sf:type xlink:href="http://www.opengis.net/def/samplingFeatureType/OGC-OM/2.0/SF_SamplingPoint"/>
          <sf:sampledFeature xlink:href="http://www.opengis.net/def/nil/OGC/0/unknown"/>
          <sams:shape>
            <gml:Point gml:id="pSsf_test_8">
              <gml:pos srsName="http://www.opengis.net/def/crs/EPSG/0/4326">50.68606 10.94306000000006</gml:pos>
            </gml:Point>
          </sams:shape>
        </sams:SFSpatialSamplingFeature>
      </om:featureOfInterest>
      <om:result xmlns:ns="http://www.opengis.net/gml/3.2" uom="test_unit_8" xsi:type="ns:MeasureType">1.7</om:result>
    </om:OM_Observation>
  </sos:observationData>
  <sos:observationData>
    <om:OM_Observation gml:id="o_1373376475736">
      <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
      <om:phenomenonTime>
        <gml:TimeInstant gml:id="phenomenonTime_708">
          <gml:timePosition>2012-11-19T14:07:00.000Z</gml:timePosition>
        </gml:TimeInstant>
      </om:phenomenonTime>
      <om:resultTime xlink:href="#phenomenonTime_708"/>
      <om:procedure xlink:href="http://www.52north.org/test/procedure/8"/>
      <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/8"/>
      <om:featureOfInterest xlink:href="#ssf_14726DD6A045EC84DDB7C4041FE9FFD839C16472"/>
      <om:result xmlns:ns="http://www.opengis.net/gml/3.2" uom="test_unit_8" xsi:type="ns:MeasureType">1.9</om:result>
    </om:OM_Observation>
  </sos:observationData>
  <sos:observationData>
    <om:OM_Observation gml:id="o_1373376475748">
      <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
      <om:phenomenonTime>
        <gml:TimeInstant gml:id="phenomenonTime_701">
          <gml:timePosition>2012-11-19T14:00:00.000Z</gml:timePosition>
        </gml:TimeInstant>
      </om:phenomenonTime>
      <om:resultTime xlink:href="#phenomenonTime_701"/>
      <om:procedure xlink:href="http://www.52north.org/test/procedure/8"/>
      <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/8"/>
      <om:featureOfInterest xlink:href="#ssf_14726DD6A045EC84DDB7C4041FE9FFD839C16472"/>
      <om:result xmlns:ns="http://www.opengis.net/gml/3.2" uom="test_unit_8" xsi:type="ns:MeasureType">1.2</om:result>
    </om:OM_Observation>
  </sos:observationData>
  <sos:observationData>
    <om:OM_Observation gml:id="o_1373376475750">
      <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
      <om:phenomenonTime>
        <gml:TimeInstant gml:id="phenomenonTime_707">
          <gml:timePosition>2012-11-19T14:06:00.000Z</gml:timePosition>
        </gml:TimeInstant>
      </om:phenomenonTime>
      <om:resultTime xlink:href="#phenomenonTime_707"/>
      <om:procedure xlink:href="http://www.52north.org/test/procedure/8"/>
      <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/8"/>
      <om:featureOfInterest xlink:href="#ssf_14726DD6A045EC84DDB7C4041FE9FFD839C16472"/>
      <om:result xmlns:ns="http://www.opengis.net/gml/3.2" uom="test_unit_8" xsi:type="ns:MeasureType">1.8</om:result>
    </om:OM_Observation>
  </sos:observationData>
  <sos:observationData>
    <om:OM_Observation gml:id="o_1373376475752">
      <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
      <om:phenomenonTime>
        <gml:TimeInstant gml:id="phenomenonTime_705">
          <gml:timePosition>2012-11-19T14:04:00.000Z</gml:timePosition>
        </gml:TimeInstant>
      </om:phenomenonTime>
      <om:resultTime xlink:href="#phenomenonTime_705"/>
      <om:procedure xlink:href="http://www.52north.org/test/procedure/8"/>
      <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/8"/>
      <om:featureOfInterest xlink:href="#ssf_14726DD6A045EC84DDB7C4041FE9FFD839C16472"/>
      <om:result xmlns:ns="http://www.opengis.net/gml/3.2" uom="test_unit_8" xsi:type="ns:MeasureType">1.6</om:result>
    </om:OM_Observation>
  </sos:observationData>
  <sos:observationData>
    <om:OM_Observation gml:id="o_1373376475753">
      <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
      <om:phenomenonTime>
        <gml:TimeInstant gml:id="phenomenonTime_709">
          <gml:timePosition>2012-11-19T14:08:00.000Z</gml:timePosition>
        </gml:TimeInstant>
      </om:phenomenonTime>
      <om:resultTime xlink:href="#phenomenonTime_709"/>
      <om:procedure xlink:href="http://www.52north.org/test/procedure/8"/>
      <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/8"/>
      <om:featureOfInterest xlink:href="#ssf_14726DD6A045EC84DDB7C4041FE9FFD839C16472"/>
      <om:result xmlns:ns="http://www.opengis.net/gml/3.2" uom="test_unit_8" xsi:type="ns:MeasureType">2.0</om:result>
    </om:OM_Observation>
  </sos:observationData>
  <sos:observationData>
    <om:OM_Observation gml:id="o_1373376475755">
      <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
      <om:phenomenonTime>
        <gml:TimeInstant gml:id="phenomenonTime_704">
          <gml:timePosition>2012-11-19T14:03:00.000Z</gml:timePosition>
        </gml:TimeInstant>
      </om:phenomenonTime>
      <om:resultTime xlink:href="#phenomenonTime_704"/>
      <om:procedure xlink:href="http://www.52north.org/test/procedure/8"/>
      <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/8"/>
      <om:featureOfInterest xlink:href="#ssf_14726DD6A045EC84DDB7C4041FE9FFD839C16472"/>
      <om:result xmlns:ns="http://www.opengis.net/gml/3.2" uom="test_unit_8" xsi:type="ns:MeasureType">1.5</om:result>
    </om:OM_Observation>
  </sos:observationData>
  <sos:observationData>
    <om:OM_Observation gml:id="o_1373376475756">
      <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
      <om:phenomenonTime>
        <gml:TimeInstant gml:id="phenomenonTime_702">
          <gml:timePosition>2012-11-19T14:01:00.000Z</gml:timePosition>
        </gml:TimeInstant>
      </om:phenomenonTime>
      <om:resultTime xlink:href="#phenomenonTime_702"/>
      <om:procedure xlink:href="http://www.52north.org/test/procedure/8"/>
      <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/8"/>
      <om:featureOfInterest xlink:href="#ssf_14726DD6A045EC84DDB7C4041FE9FFD839C16472"/>
      <om:result xmlns:ns="http://www.opengis.net/gml/3.2" uom="test_unit_8" xsi:type="ns:MeasureType">1.3</om:result>
    </om:OM_Observation>
  </sos:observationData>
  <sos:observationData>
    <om:OM_Observation gml:id="o_1373376475758">
      <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
      <om:phenomenonTime>
        <gml:TimeInstant gml:id="phenomenonTime_703">
          <gml:timePosition>2012-11-19T14:02:00.000Z</gml:timePosition>
        </gml:TimeInstant>
      </om:phenomenonTime>
      <om:resultTime xlink:href="#phenomenonTime_703"/>
      <om:procedure xlink:href="http://www.52north.org/test/procedure/8"/>
      <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/8"/>
      <om:featureOfInterest xlink:href="#ssf_14726DD6A045EC84DDB7C4041FE9FFD839C16472"/>
      <om:result xmlns:ns="http://www.opengis.net/gml/3.2" uom="test_unit_8" xsi:type="ns:MeasureType">1.4</om:result>
    </om:OM_Observation>
  </sos:observationData>
  <sos:observationData>
    <om:OM_Observation gml:id="o_1373376475759">
      <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
      <om:phenomenonTime>
        <gml:TimeInstant gml:id="phenomenonTime_710">
          <gml:timePosition>2012-11-19T14:09:00.000Z</gml:timePosition>
        </gml:TimeInstant>
      </om:phenomenonTime>
      <om:resultTime xlink:href="#phenomenonTime_710"/>
      <om:procedure xlink:href="http://www.52north.org/test/procedure/8"/>
      <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/8"/>
      <om:featureOfInterest xlink:href="#ssf_14726DD6A045EC84DDB7C4041FE9FFD839C16472"/>
      <om:result xmlns:ns="http://www.opengis.net/gml/3.2" uom="test_unit_8" xsi:type="ns:MeasureType">2.1</om:result>
    </om:OM_Observation>
  </sos:observationData>
</sos:GetObservationResponse></sos:GetObservationResponse>
```


#### InsertObservation

##### SplitDataArrayIntoObservations

The extension `SplitDataArrayIntoObservations` forces the SOS to split the incoming [SweArrayObservation](/bin/edit/SensorWeb/SweArrayObservation?topicparent=SensorWeb.SensorObservationServiceDocumentation "Create this topic") into single observations. One for each block in the data array. This request extension can be used via SOAP and POX binding using specification version 2.0.0. The following examples show how to use the extension. It requires an transactional instance of the SOS. In addition, a procedure must be inserted before having the observation type allowed that results from the interpretation of the `elementType`. The table shows how the current implementation matches swe types to observation types:

| [Swe Type](/SensorWeb/SensorObservationServiceDocumentation;sortcol=0;table=5;up=0#sorted_table "Sort by this column") | [Resulting observation type](/SensorWeb/SensorObservationServiceDocumentation;sortcol=1;table=5;up=0#sorted_table "Sort by this column") |
| --- | --- |
| Category | Category observation |
| Count | Count Observation |
| Boolean | Truth Observation |
| Quantity | Measurement |
| Text | Text Observation |

**Example InsertObservation request**
```xml
<sos:InsertObservation service="SOS" version="2.0.0" [...]>
    <swes:extension>
      <swe:Boolean definition="SplitDataArrayIntoObservations">
        <swe:value>true</swe:value>
      </swe:Boolean>
    </swes:extension>
    <sos:offering>http://www.52north.org/test/offering/6</sos:offering>
    <sos:observation>
        <om:OM_Observation gml:id="o1">
            <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_SWEArrayObservation"/>
            <om:phenomenonTime>
                <gml:TimePeriod gml:id="phenomenonTime">
                    <gml:beginPosition>2012-11-19T13:30:00+02:00</gml:beginPosition>
                    <gml:endPosition>2012-11-19T13:44:00+02:00</gml:endPosition>
                </gml:TimePeriod>
            </om:phenomenonTime>
            <om:resultTime>
                <gml:TimeInstant gml:id="resultTime">
                    <gml:timePosition>2012-11-19T13:50:00+02:00</gml:timePosition>
                </gml:TimeInstant>
            </om:resultTime>
            <om:procedure xlink:href="http://www.52north.org/test/procedure/6"/>
            <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/6"/>
            <om:featureOfInterest>
                <sams:SF_SpatialSamplingFeature gml:id="ssf_test_feature_6">
                    <gml:identifier codeSpace="">http://www.52north.org/test/featureOfInterest/6</gml:identifier>
                    <gml:name>52&#176;North</gml:name>
                    <sf:type xlink:href="http://www.opengis.net/def/samplingFeatureType/OGC-OM/2.0/SF_SamplingPoint"/>
                    <sf:sampledFeature xlink:href="http://www.52north.org/test/featureOfInterest/1"/>
                    <sams:shape>
                        <gml:Point gml:id="test_feature_6">
                            <gml:pos srsName="http://www.opengis.net/def/crs/EPSG/0/4326">51.935101100104916 7.651968812254194</gml:pos>
                        </gml:Point>
                    </sams:shape>
                </sams:SF_SpatialSamplingFeature>
            </om:featureOfInterest>
            <om:result xsi:type="swe:DataArrayPropertyType">
                <swe:DataArray>
                    <swe:elementCount>
                        <swe:Count>
                            <swe:value>15</swe:value>
                        </swe:Count>
                    </swe:elementCount>
                    <swe:elementType name="defs">
                        <swe:DataRecord>
                            <swe:field name="phenomenonTime">
                                <swe:Time definition="http://www.opengis.net/def/property/OGC/0/PhenomenonTime">
                                    <swe:uom xlink:href="http://www.opengis.net/def/uom/ISO-8601/0/Gregorian"/>
                                </swe:Time>
                            </swe:field>
                            <swe:field name="test_observable_property_6">
                                <swe:Quantity definition="http://www.52north.org/test/observableProperty/6">
                                    <swe:uom code="test_unit_6"/>
                                </swe:Quantity>
                            </swe:field>
                        </swe:DataRecord>
                    </swe:elementType>
                    <swe:encoding>
                        <swe:TextEncoding tokenSeparator="#" blockSeparator="@"/>
                    </swe:encoding>
                    <swe:values>
                      2012-11-19T13:30:00+02:00#159.15@2012-11-19T13:31:00+02:00#159.15@2012-11-19T13:32:00+02:00#159.85@
                      2012-11-19T13:33:00+02:00#160.5@2012-11-19T13:34:00+02:00#160.9@2012-11-19T13:35:00+02:00#160.7@
                      2012-11-19T13:36:00+02:00#160.5@2012-11-19T13:37:00+02:00#160.6@2012-11-19T13:38:00+02:00#160.5@
                      2012-11-19T13:39:00+02:00#160.4@2012-11-19T13:40:00+02:00#160.34@2012-11-19T13:41:00+02:00#160.25@
                      2012-11-19T13:42:00+02:00#159.79@2012-11-19T13:43:00+02:00#159.56@2012-11-19T13:44:00+02:00#159.25
                    </swe:values>
                </swe:DataArray>
            </om:result>
        </om:OM_Observation>
    </sos:observation>
</sos:InsertObservation>
```

**Example GetObservation request for the inserted observations**

```xml
<sos:GetObservation service="SOS" version="2.0.0" [...]>
  <sos:procedure>http://www.52north.org/test/procedure/9</sos:procedure>
  <sos:offering>http://www.52north.org/test/offering/9</sos:offering>
  <sos:observedProperty>http://www.52north.org/test/observableProperty/9_1</sos:observedProperty>
  <sos:temporalFilter>
    <fes:During>
      <fes:ValueReference>phenomenonTime</fes:ValueReference>
        <gml:TimePeriod gml:id="tp_1">
          <gml:beginPosition>2012-11-19T13:29:00.000+02:00</gml:beginPosition>
          <gml:endPosition>2012-11-19T13:45:00.000+02:00</gml:endPosition>
        </gml:TimePeriod>
      </fes:During>
    </sos:temporalFilter>
</sos:GetObservation>
```

**Example response**

```xml
<?xml version="1.0" encoding="UTF-8"?>
    <sos:GetObservationResponse [...]>
      <sos:observationData>
        <om:OM_Observation gml:id="o_1373381823207">
          <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
          <om:phenomenonTime>
            <gml:TimeInstant gml:id="phenomenonTime_712">
              <gml:timePosition>2012-11-19T11:43:00.000Z</gml:timePosition>
            </gml:TimeInstant>
          </om:phenomenonTime>
          <om:resultTime>
            <gml:TimeInstant gml:id="ti_9DF0600081E2BBB722ABD17B90C44ABAC62A70DA">
              <gml:timePosition>2012-11-19T11:50:00.000Z</gml:timePosition>
            </gml:TimeInstant>
          </om:resultTime>
          <om:procedure xlink:href="http://www.52north.org/test/procedure/9"/>
          <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/9_1"/>
          <om:featureOfInterest>
            <sams:SF_SpatialSamplingFeature gml:id="ssf_C6320596900E2831298BB21FADCA4C7298CCA7D9">
              <gml:identifier codeSpace="">http://www.52north.org/test/featureOfInterest/6</gml:identifier>
              <gml:name>52&#176;North</gml:name>
              <sf:type xlink:href="http://www.opengis.net/def/samplingFeatureType/OGC-OM/2.0/SF_SamplingPoint"/>
              <sf:sampledFeature xlink:href="http://www.52north.org/test/featureOfInterest/1"/>
              <sams:shape>
                <gml:Point gml:id="test_feature_6">
                  <gml:pos srsName="http://www.opengis.net/def/crs/EPSG/0/4326">51.935101100104916 7.651968812254194</gml:pos>
                </gml:Point>
              </sams:shape>
            </sams:SF_SpatialSamplingFeature>
          </om:featureOfInterest>
          <om:result uom="test_unit_6" xsi:type="ns:MeasureType">159.56</om:result>
        </om:OM_Observation>
      </sos:observationData>
      <sos:observationData>
        <om:OM_Observation gml:id="o_1373381823216">
          <om:type xlink:href="http://www.opengis.net/def/observationType/OGC-OM/2.0/OM_Measurement"/>
          <om:phenomenonTime>
            <gml:TimeInstant gml:id="phenomenonTime_724">
              <gml:timePosition>2012-11-19T11:41:00.000Z</gml:timePosition>
            </gml:TimeInstant>
          </om:phenomenonTime>
          <om:resultTime>
            <gml:TimeInstant gml:id="ti_1670BAE4EE79C4C207A368F3BFA245289F61D448">
              <gml:timePosition>2012-11-19T11:50:00.000Z</gml:timePosition>
            </gml:TimeInstant>
          </om:resultTime>
          <om:procedure xlink:href="http://www.52north.org/test/procedure/9"/>
          <om:observedProperty xlink:href="http://www.52north.org/test/observableProperty/9_1"/>
          <om:featureOfInterest xlink:href="#ssf_C6320596900E2831298BB21FADCA4C7298CCA7D9"/>
          <om:result uom="test_unit_6" xsi:type="ns:MeasureType">160.25</om:result>
        </om:OM_Observation>
      </sos:observationData>
      [...]
      </sos:observationData>
    </sos:GetObservationResponse>
  </soap:Body>
</soap:Envelope>
```

### Spatial Filtering Profile

The Spatial Filtering Profile is specified in clause 12 of the [SOS 2.0 specification (OGC 12-006)](https://portal.opengeospatial.org/files/?artifact_id=47599). This profile restricts observations to spatial observations which provide a well-defined parameter for the observation location. This parameter carries the sampling geometry of the observation which represents the spatial extent where the observation result applies to and can be targeted by spatial filters. The “Spatial Observation” is defined in the [Observation & Measurement 2.0 specification (OGC 10-025)](http://portal.opengeospatial.org/files/?artifact_id=41510) subclause 7.13 and can contain any gml:AbstractGeometry types, such as points, lines or polygons.

If the SOS supports the Spatial Filtering Profile, the _observedArea_ of _ObservationOfferings_ provided in the _Contents_ section of the _Capabilities_ represents the minimum bounding box of the sampling geometries, not the bounding box of the features of interests. So client can detect whether the SOS supports the Spatial Filtering Profile by checking if the Profile _http://www.opengis.net/spec/SOS/2.0/conf/spatialFilteringProfile_ appears in the [ServiceIdentification](/bin/edit/SensorWeb/ServiceIdentification?topicparent=SensorWeb.SensorObservationServiceDocumentation "Create this topic") section of the Capabilities.

The Spatial Filtering Profile restricts the observations to OM\_SpatialObservation. This means that all observations _must_ contain the well-defined parameter which carries the sampling geometry. Since this is not always wanted, the 52°North SOS 4.0.0 provides the ability to use the Spatial Filtering Profile less restrictive. In this case an observation must not contain a sampling geometry. This behaviour can be activated via a property (Service-Settings -> _Should this SOS support strict Spatial Filtering Profile?_) in the admin backend.

##### Configure/Administrate

Additional property in "Service" settings:

*   Should this SOS support strict Spatial Filtering Profile?

If this setting is activated, the SOS uses the FeatureOfInterest geometry as samplingGeometry inthe observation if no separate samplingGeometry is defined.

#### OM\_SpatialObservation parameter definition for sampling geometry

The OM\_SpatialObservation, defined in subclause 7.13 of [Observation & Measurement 2.0 specification (OGC 10-025)](http://portal.opengeospatial.org/files/?artifact_id=41510), can contain any gml:AbstractGeometry types, such as points, lines or polygons. To identify that the om:parameter carries a sampling geometry, the _xlink:href_ attribute should contian the value _http://www.opengis.net/def/param-name/OGC-OM/2.0/samplingGeometry_ in the _om:name_.

```xml
<om:parameter>
    <om:NamedValue>
        <om:name xlink:href="http://www.opengis.net/def/param-name/OGC-OM/2.0/samplingGeometry" />
        <om:value>
            <gml:Point gml:id="SamplingPoint1">
                <gml:pos srsName="http://www.opengis.net/def/crs/EPSG/0/4326">52.9 7.52</gml:pos>
            </gml:Point>
        </om:value>
    </om:NamedValue>
</om:parameter>
```

If the Spatial Filtering Profile is not supported and the om:Observsation contains a sampling geometry in the om:parameter element, an exception is thrown.

#### Spatial filter definition

For filtering the sampling geometry in the _GetObservation_ and _GetResult_, the _valueReference_ element should contain the value _http://www.opengis.net/req/omxml/2.0/data/samplingGeometry_. If this value is set, the spatial filter is targeted to the sampling geometries of the observations instead of the featureOfInterest geometries. Here is an exmaple for the spatial filter with sampling geometry valueRefernce

```xml
<sos:spatialFilter>
    <fes:BBOX>
        <fes:ValueReference>http://www.opengis.net/req/omxml/2.0/data/samplingGeometry</fes:ValueReference>
        <gml:Envelope srsName="http://www.opengis.net/def/crs/EPSG/0/4326">
            <gml:lowerCorner>0 0</gml:lowerCorner>
            <gml:upperCorner>60 60</gml:upperCorner>
        </gml:Envelope>
    </fes:BBOX>
</sos:spatialFilter>
```

If the Spatial Filtering Profile is not supported and the spatial filter contains this URL in the valueReference, an exception is thrown.

### Transactional Security
For ensuring that only known parties are able to

*   insert new data (e.g. observations, sensors),
*   update existing (e.g. sensor descriptions),
*   and delete data (e.g. observations, sensors)

the SOS brings a build-in feature called **Transactional Security**. For enabling, just log-in to the administrator web application **Admin** → **Settings** → select tab **Transactional Security** ( `../admin/settings#transactional_security`). Ensure to check the **Transactional security active** setting and enter the IPs that should be allowed to execute transactional operations:

*   InsertSensor,
*   InsertObservation,
*   UpdateSensorDescription,
*   DeleteSensor,
*   DeleteObservation.

If you are running your service instance behind a proxy, be sure to add the IP of the proxy, too. In addition, the proxy should provide the following HTTP headers:

*   `X-Forwarded-Host`
*   `X-Forwarded-Server`
*   `X-Forwarded-For`

Another option is to use the HTTP header `Authorization` with a specified token.

A simple solution to secure the SOS via HTTP Basic Authentication can be found [here](#How_to_apply_Tomcat_HTTP_basic_a).

### Streaming

_Available since version_: 4.1.0

#### XML response streaming

XML response streaming means that no full XML DOM tree is built up. This feature uses JAVA `XMLStreamWriter` or `XMLEventWriter` to write the parts of the response directly to the OutputStream and used for some elements the already existing encoder. For example

*   the SOAP elements are created with a `XMLStreamWriter` implementation and the SOAPBody content is created with a default encoder, e.g. `GetCapabilitiesResponseEncoderv2`.
*   the SOS response envelope is created written with a `XMLStreamWriter` implementation and for the child elements, e.g. `OM_Observation` of a GetObservationResponse, the OMEncoder is used.

This feature can be activate in the Admin GUI under the tab Streaming if you check "Should this service stream the XML responses?".

Currently, XML writer exits for the following:

*   SOAP 1.2
*   SOS 2.0 response envelopes
*   O&M 2.0 observations
*   WaterML 2.0 TVP/TDR

The advantages of this feature:

*   the reponses can contain more data
*   less memory usage

The disadvantages of this feature:

*   no XML validation on server side
*   If an error occurs, the stream is broken and the exception handling does not meet the SOS 2.0 specification

#### Database streaming

Database streaming is currently only implemented for GetObservation responses. If this feature is activated, the observation metadata are queried from the datasource and the individual measured values are queried at the encoder level. There are two implementations how the measured values are queried from the database which can be selected in the Admin GUI.

##### Chunk

In this case definable number of measured values are queried, processed and the the next chunk is queried from the database.

##### Scrollable

In this case is iterated over a `Hibernate [ScrollbaleResult](https://docs.jboss.org/hibernate/core/4.3/javadocs/org/hibernate/ScrollableResults.html)`.

This feature can be activate in the Admin GUI under the tab Streaming if you check "Should this service stream datasource values (currently only GetObservation) to encoder?".

And with this setting "Should this service query the streaming datasource values (currently only GetObservation) as chunk of x (true) ora as scrollable values?" you can switch between the chunk and scrollable implementation. With "Number of chunk size" you can define the size of the chunks.

The advantages of this feature:

*   less memory usage
*   very low latency with XML response streaming

The disadvantages of this feature:

*   slower if XML response streaming is not activated
*   If an error occurs, the stream is broken and the exception handling does not meet the SOS 2.0 specification

`![TODO](/pub/System/DocumentGraphics/todo.png)` Add table to show the differences between the settings.

### Multilingualism support

_Available since version_: 4.2.0

Multilingualism support means that you can send a request with the additional parameter `language` and in the response appropriate values are returned in the queried language. The language value should be of type [`ISO 639-2/B alpha 3 code`](http://www.loc.gov/standards/iso639-2/php/code_list.php) or [IETF RFC 5646 short/long](http://www.ietf.org/rfc/rfc5646.txt), e.g. eng/en/en-GB for English, ger/de/de-DE for German, or ita/it/it-IT for Italian.

If the language parameter is absent in the request or the language parameter value is not supported, the default language is used.

This feature requires four additional tables to store the language related information for procedures, offerings, observedProperties, and featureOfInterest. The multilingualism data for the Capabilities are stored in the file database which is used for the settings

This feature is specified in the proposed update of the Technical Guidelines for INSPIRE Download Services which was [developed in collaboration with the JRC](http://blog.52north.org/2014/01/30/52north-supports-the-jrc-in-developing-an-inspire-download-service-based-on-sos/).

The next subsection lists the operations and elements which are affected by the language parameter.

##### Capabilities

*   Titles
*   Abstracts
*   Descriptions
*   Offering names (ObservationOffering in the contents section)

##### Other operations

Other operations whose responses are affected by the requestes language parameter are currently:

*   `DescribeSensor`
*   `GetObservation`
*   `GetFeatureOfInterest`
*   `GetObservationById`.

All of the listed fields may apply to all mentioned SOS operations.

*   Descriptions
*   Titles
*   Abstracts
*   Observed Property names
*   Procedure names
*   Feature of Interest names
*   Textual quality descriptions

It may be that in the furture further operation responses and elements/fields are affected by the language parameter.

#### Installation

It is necessary to check the `Multi language support` checkbox in the _Advanced Database Configuration_ of _Datasource configuration_ installation page to support this feature.

#### Configure/Administrate

The SOS administration interface provides an easy way to add the multilingual information for each object which may be affected by the language parameter.

The default language (default = eng), which is used if no language parameter is requested, can be set in _Admin -> Settings : I18N tab  
_

##### Service Identification

In the _Service Identification_ settings ( _Admin -> Settings : Service Identification tab_) the administrator can add and modify the multilingual information for the Capabilities. The currently affected elements of the Capabilities document are _Title_ and _Abstract_. Here is a screenshot of the settings:

![Multilingual_Capabilities_settings.png](https://wiki.52north.org/pub/SensorWeb/SensorObservationServiceDocumentation/Multilingual_Capabilities_settings.png)

##### I18N Settings

The mutlilingual relevant information for procedure, offering, observableProperty and featureOfInterest can be modified in the I18N Settings ( _Admin -> Settings -> I18N settings)_. The administrator selects first a source and then the concrete object in the drop-down menue. Now he can add new entries by clicking `plus`, change entries or remove existing entries by clicking `minus`. Here is an example screenshot of the I18N settings for the offerings:

![Multilingual_I18N_settings_Offering.png](https://wiki.52north.org/pub/SensorWeb/SensorObservationServiceDocumentation/Multilingual_I18N_settings_Offering.png)

You can add multilingual `names` and `descriptions` for _offering_, o_bservableProperty_ and _featueOfInterest_.

For the _procedure_ you can additionally add multilingual `short name` and `long name` valies.

### CRS support

_Available since version_: 4.2.0

CRS support means that you can send a request with the additional parameter `crs` and in the response appropriate values are returned in the queried CRS.

The 52°North SOS supports the EPSG CRS and allows the following definitions as CRS request values:

*   4326
*   EPSG:4326
*   EPSG::4326
*   urn:ogc:def:crs:EPSG::4258
*   [http://www.opengis.net/def/crs/EPSG/0/4258](http://www.opengis.net/def/crs/EPSG/0/4258)

If the CRS parameter is absent in the request, the default CRS (configurable via settings), is used in the response. In the case of a not supported CRS in the request, a corresponding exception is thrown.

This feature is specified in the proposed update of the Technical Guidelines for INSPIRE Download Services which was [developed in collaboration with the JRC](http://blog.52north.org/2014/01/30/52north-supports-the-jrc-in-developing-an-inspire-download-service-based-on-sos/).

In the next subsections the elements are listed which are affected by the CRS parameter.

#### ObservationOffering in the contents of the Capabilities

*   observedArea

#### Sensor description

*   sensor position/location
*   observedBBOX (Discovery Profile)

#### FeatureOfInterest

*   geometry

#### SamplingGeomentry in the observation (Spatial Filtering Profile)

*   samplingGeometry
    

#### Addtional CRS features

Additionalla the 52°North SOS provides the following CRS dependent features.

##### Spatial filter

The 52°North SOS supports to define a spatial filter geometry in any supported CRS. Internally the requested geometry is transformed into the stored CRS and applied to the data.

##### Transactional operation

The 52°North SOS supports to insert a geometry (of a featureOfInterest or the samplingGeometry of an observation) in any supported CRS. Internally the requested geometry is transformed into the stored CRS and inserted into the datastore.

#### Installation

During the installation process you can finde some settings in the CRS settings tab. If you use the 52°North SOS database model it is not necessary to make changes.

*   **Datasource settings**
    *   _Are the geometries stored in datasource with northing first_: Indicator for the axis order of stored geomentries
    *   _Is datasource spatial enabled_: Idicator if the underlying datasource supports spatial queries and geometry types. If not the SOS supports single column for longitude and latitude.
    *   _Storage EPSG Code_: The EPSG code in which the geometries are stored or will be stored.
*   **Query/Response settings**
    *   _CRS authority_: The CRS authority, currently is only EPSG supported
    *   _Default response EPSG Code_: The default response EPSG code
    *   _Supported crs_: Reduce the number of supported CRS
    *   _EPSG Codes with Switched Coordinates_: EPSG codes for which the axis order should be switched. Some datasources supports only a certain axis order but the registry, e.g. [EPSG registry](http://www.epsg-registry.org/), defines another axis order for the geometries CRS.

#### Configure/Administrate

The settings described in the previous Installation section can be changed via the administration interface.

### External cache reload

The 52°North SOS provides an automatic cache reloading which can be configured via the admin interface. But in some cases the automatic cache reload is performed at a bad time. In this case you can disable the automatic cache reload and trigger the cache reload externaly via curl request:

`curl -X POST -u 'user:pass' 'http://[HOST]:[PORT]/[SOS_WEBAPP]/admin/cache/reload'`

*   **user**: 52N SOS admin interface user name, e.g. admin
*   **pass**: 52N SOS admin interface password, e.g. password
*   **\[HOST\]**: Servlet container host name e.g. localhost
*   **\[PORT\]**: Servlet container port, e.g. 8080
*   **\[SOS\_WEBAPP\]**: Name of the 52N SOS webapp, e.g. 52n-sos-webapp

### INSPIRE Specialised Observations

_Available since version_: 4.4.0

For more information see [INSPIRE Specialised Observations](/SensorWeb/InspireSpecialisedObservations)

### Register binding

_Available since version_: 4.4.0

The `register` binding allows to register a new sensor directly with the sensor description.

For more information see [Register Binding](/SensorWeb/RegisterBinding)

### OGC WaterML 2.0 enhancements

_Available since version_: 4.4.0

### OGC TimeseriesML 1.0 enhancements

_Available since version_: 5.0.0

For more information see [WaterML 2.0 enhancements](/SensorWeb/WaterML)

### UVF format encoding

_Available since version_: 4.4.0

For more information see [UVF encoding](/SensorWeb/UvfEncoding)

### WaterML qualifier and censoredReason

_Available since version_: 6.0.0

Supports the OGC WaterML 2.0 qualifier and censoredReason output.

In the settings you can define the _qualifier_ definitions and descriptions for below/above the threshold as well as the _censoredReasons_ href and title. The settings are defined in the **Detection Limit** tab of the settings.

### Aquatic Informatics Aquarius Time-Series proxy

_Available since version_: 6.0.0(docker: 6.0.0-PR.7)

The SOS supports the provision of [Aquatic Informatics Aquarius Time-Series](https://aquaticinformatics.com/products/aquarius/aquarius-time-series/) data via the SOS interface. In this case the SOS server operates as a proxy. During the installation you can choose the _AQUARIUS Proxy_ in the _Datasource configuration_. You can choose from

*   in-memory: metadata are stored in the memory
*   file base: metadata are stored in a file on the file system
*   [PostgreSQL](/bin/edit/SensorWeb/PostgreSQL?topicparent=SensorWeb.SensorObservationServiceDocumentation "Create this topic"): the metadata are stored in a [PostgreSQL](/bin/edit/SensorWeb/PostgreSQL?topicparent=SensorWeb.SensorObservationServiceDocumentation "Create this topic") database

During the installation you define the username, password and the URL of the AQUARIUS service. In the settings you find the _AQUARIUS_ tab where you can defined _Extended Attributes_ to filter the provided data when querying the Aquarius service. Filter values are supported for the _Locations_ and _Timeseries_ and you can define if only _Published_ data should be provided. Furthermore you can defined the qualifier identifier for below/above a detections limit.

For initial information see [Setup documentation from Aquatid Informatics](https://github.com/AquaticInformatics/examples/tree/master/TimeSeries/PublicApis/SdkExamples/SosExporter/docker-proxy#sos-proxy-for-aquarius-time-series)

#### Proxy tab (settings)

In the _Proxy_ tab of the settings you can define the at which time a full metadata harvesting should be scheduled (default is 3:00 in the night) and how often a temporal update should be scheduled (default is every 5 minutes). The notation for the definition is [Quartz cron expresssion](http://www.quartz-scheduler.org/documentation/quartz-2.3.0/tutorials/tutorial-lesson-06.html).

#### Additional _AQUARIUS_ settings

There are two additional settings that are not decribed in the setup from Aquatic Informatics.

Both, the qualifiers and the grades would be encoded as wml:qualifier in the WaterML 2.0 response of a GetObservation request.

##### Additional Qualifier

Define additional _quailfier_ that should be considered as a CSV string.

*   Name: Definition of additional qualifier identifiers! (CSV list)
*   Type: String (CSV)
*   Default: Recreational,Recreational Repeats

##### Grades definition

Flag to set if the _grades_ definition should be loaded from a local file or should be requested from the _AQUARIUS service_.

*   **Name**: Should the grades definitions from file be used?
*   **Type**: bbolean
*   **Default**: false

The grades definition file

*   **Location**: {TOMCAT\_HOME}\\webapps\\{SOS\_NAME}\\WEB-INF\\classes\\aquarius\\grades.json
*   **Schema**: Same as the response from the service as JSON

## Extensions

*   Different types of extensions:
    *   Decoder/Encoder: [SosEncodings](/SensorWeb/SosEncodings)
    *   Operation: Adding new functionality to the SOS like DeleteObservation operation
    *   Binding: Providing different HTTP based protocols/ways to communicate with the SOS like SOAP, KVP, RESTful
*   Ideas for extensions: [SensorObservationServiceExtensionIdeas](/SensorWeb/SensorObservationServiceExtensionIdeas)

### INSPIRE Download Service extension

_Available in version_: 4.2.0

52°North supports the JRC in developing an INSPIRE Download Service based on SOS which was announced in this [blog post](http://blog.52north.org/2014/01/30/52north-supports-the-jrc-in-developing-an-inspire-download-service-based-on-sos/).

The INSPIRE Download Service based on SOS draft builds on the OGC SOS 2.0 specification and the development of the specification and implementation has not been completed.

This section of the 52°North SOS 4.x documentation already describes the necessary extensions for the INSPIRE Download Service. If the development process is finished, this extension will be added to the default 52°North SOS 4.x line.

This extension requires the [Multilingual feature](#Multilingualism_support) and the [CRS feature](#CRS_support)

#### Configure/Administrate

##### Installation

Addtitional installation instructions to the default [instructions](#2_Installing_the_Webapp).

*   **Required**:
    *   Activate the [Multilingual support](#Multilingual_support): Check the Multi language support checkbox in the _Advanced Database Configuration_ of _Datasource configuration._
    *   Activate [strict Spatial Filtering Profile](#Spatial_Filtering_Profile): Check `Should this SOS support strict Spatial Filtering Profile?` in _Service_ setting.
*   **Optional**:
    *   _CRS settings_: Change the default CRS and limit the supported CRS. dy definition, the default response EPSG code should be 4258 (ETRS89).
    *   _I18N_ settings: Set the default language as ISO 639-2/B alpha 3 code, default = eng.
    *   _INSPIRE_ settings: edit the information, see [INSPIRE settings](#INSPIRE_settings).

##### Administration

You can change the _Optional_ settings from the previous _Installation_ section, the multilingual relevant information as described in the [feature section](#Multilingual_support) or the CRS settings as described in the [CRS feature section](#CRS_support).

##### INSPIRE settings

With the INSPIRE settings you can define some values which are used in the[!ExtendedCapabilities](#ExtendedCapabilities) or en-/disable this extension.

*   _Enable INSPIRE extension_: en-/disable the INSPIRE extension ( _default_ = disabled)
*   ExtendedCapabilities settings
    *   _Show full INSPIRE ExtendedCapabilities_: Should the Capabilities contain the minimal or the full INSPIRE ExtendedCapabilities
    *   _INSPIRE MetadataUrl:_ The Metadata URL
    *   _INSPIRE MetadataUrl MediaType_: The Metadat MediaType
    *   _INSPIRE Conformity title_: The Conformity title
    *   _INSPIRE Conformity date of creation_: The date of creation for the Conformity
    *   _INSPIRE Metadata date_: The Metadata date
    *   _Use authority as CRS prefix_: Which CRS prefix should be use, authority (EPSG::) or OGC CRS URL ([http://www.opengis.net/def/crs/EPSG/0/](http://www.opengis.net/def/crs/EPSG/0/))?
    

#### Supported Operations and Bindings

The current draft of the INSPIRE Download Service based on SOS specification affects only the `KVP` binding and the following SOS 2.0 operations:

*   GetCapabilities
*   DescribeSensor
*   GetObservation
*   GetFeatureOfInterest
*   GetObservationById

#### Language support

See [Multilingualism support](#Multilingualism_support).

For the INSPIRE Download Service based on SOS the language value should be of type [`ISO 639-2/B alpha 3 code`](http://www.loc.gov/standards/iso639-2/php/code_list.php) , e.g. eng for English, ger for German, or ita for Italian.

#### CRS support

See [CRS support](#CRS_support).

By definition, the default CRS of responses should be ETRS89 (EPSG::4258) which can be set by the _Default response EPSG Code_ CRS setting.

#### ExtendedCapabilities

The ExtendedCapabilities contains INSPIRE related metadata about the service. In addition to information about the service type, resource location, or PointOfContact, it provides information about the default response language and all supported languages by this service. Furthermore it shows the default response CRS and all supported CRSes.

The language and CRS metadata elements are also used in the offering extension, described in the next section.

Here is an example of the ExtendedCapabilities:

```xml
<ows:ExtendedCapabilities>
  <inspire_dls:ExtendedCapabilities xmlns:inspire_common="http://inspire.ec.europa.eu/schemas/common/1.0" xmlns:inspire_dls="http://inspire.ec.europa.eu/schemas/inspire_dls/1.0">
    <inspire_common:ResourceLocator>
      <inspire_common:URL>http://localhost:8080/52n-sos-webapp/service/kvp?request=GetCapabilities&amp;service=SOS</inspire_common:URL>
      <inspire_common:MediaType>application/xml</inspire_common:MediaType>
    </inspire_common:ResourceLocator>
    <inspire_common:ResourceType>service</inspire_common:ResourceType>
    <inspire_common:TemporalReference/>
    <inspire_common:Conformity>
      <inspire_common:Specification>
        <inspire_common:Title>OGC SOS 2.0 for Inspire</inspire_common:Title>
        <inspire_common:DateOfCreation>2008-06-01T00:00:00.000Z</inspire_common:DateOfCreation>
      </inspire_common:Specification>
      <inspire_common:Degree>notEvaluated</inspire_common:Degree>
    </inspire_common:Conformity>
    <inspire_common:MetadataPointOfContact>
      <inspire_common:OrganisationName>52North</inspire_common:OrganisationName>
      <inspire_common:EmailAddress>info@52north.org</inspire_common:EmailAddress>
    </inspire_common:MetadataPointOfContact>
    <inspire_common:MetadataDate>2008-06-01T00:00:00.000Z</inspire_common:MetadataDate>
    <inspire_common:SpatialDataServiceType>download</inspire_common:SpatialDataServiceType>
    <inspire_common:MandatoryKeyword>
      <inspire_common:KeywordValue>infoFeatureAccessService</inspire_common:KeywordValue>
    </inspire_common:MandatoryKeyword>
    <inspire_common:SupportedLanguages>
      <inspire_common:DefaultLanguage>
        <inspire_common:Language>eng</inspire_common:Language>
      </inspire_common:DefaultLanguage>
      <inspire_common:SupportedLanguage>
        <inspire_common:Language>ger</inspire_common:Language>
      </inspire_common:SupportedLanguage>
      <inspire_common:SupportedLanguage>
        <inspire_common:Language>ita</inspire_common:Language>
      </inspire_common:SupportedLanguage>
      <inspire_common:SupportedLanguage>
        <inspire_common:Language>eng</inspire_common:Language>
      </inspire_common:SupportedLanguage>
    </inspire_common:SupportedLanguages>
    <inspire_common:ResponseLanguage>
      <inspire_common:Language>eng</inspire_common:Language>
    </inspire_common:ResponseLanguage>
    <inspire_common:MetadataUrl>
      <inspire_common:URL>http://myserver.org/</inspire_common:URL>
      <inspire_common:MediaType>application/xml</inspire_common:MediaType>
    </inspire_common:MetadataUrl>
    <inspire_dls:SpatialDataSetIdentifier>
      <inspire_common:Code>http://gdi.inspire.jrc.eu.net/stations/jrc-ws-0815</inspire_common:Code>
    </inspire_dls:SpatialDataSetIdentifier>
    <inspire_dls:SupportedCRS>
      <inspire_dls:DefaultCRS>http://www.opengis.net/def/crs/EPSG/0/4258</inspire_dls:DefaultCRS>
      <inspire_dls:OtherCRS>http://www.opengis.net/def/crs/EPSG/0/4326</inspire_dls:OtherCRS>
      <inspire_dls:OtherCRS>http://www.opengis.net/def/crs/EPSG/0/4979</inspire_dls:OtherCRS>
      <inspire_dls:OtherCRS>http://www.opengis.net/def/crs/EPSG/0/31466</inspire_dls:OtherCRS>
      <inspire_dls:OtherCRS>http://www.opengis.net/def/crs/EPSG/0/31467</inspire_dls:OtherCRS>
    </inspire_dls:SupportedCRS>
  </inspire_dls:ExtendedCapabilities>
</ows:ExtendedCapabilities>
```

#### Offering extension

The extension elements in the ObservationOfferings contains the supported languages and the CRSes for this specific offering. The element content is of type `inspire_common:SupportedLanguages` for the languages and `inspire_dls:SupportedCRS` for the CRSes. See [ExtendedCapabilities](#ExtendedCapabilities)

#### Spatial Filtering Profile

The INSPIRE Download Service based on SOS specification demands the support of the OGC SOS 2.0 Spatial Filtering Profile. For detailed information about the OGC SOS 2.0 Spatial Filtering Profile read chapter 12 of the [OGC SOS 2.0 specification](https://portal.opengeospatial.org/files/?artifact_id=47599) or read this [documentation](#Spatial_Filtering_Profile).

### Air Quality Data e-Reporting extension

_Available since version_: 4.3.0

For more information see [Air Quality Data e-Reporting extension](/SensorWeb/AqdEReporting)

### Flexible identifier extension

_Available since version_: 4.3.0

For more information see [flexible identifier extension](/SensorWeb/FlexibleIdentifier)