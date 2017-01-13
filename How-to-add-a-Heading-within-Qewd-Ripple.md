Exposing data in Qewd-Ripple
Headings

Central to Rippleis the concept of Headings. Headings are data models that collect together data into logical groupings. Ripple exposes a set of Headings covering a number of concepts that are useful in many healthcare settings. For example amongst others Ripple defines an Appointment model which is known as the Appointment Heading in the Ripple vernacular.
All Headings follow a pattern of having a summary and a detail component. These components each relate to the same heading record but they vary in the amount of data from that record that they contain. 

As might be expected a summary contains less data than a detail instance. As an example consider an Appointment which contains many different elements. The summary only displays the key data needed to gain an overview of an appointment such as the date and time of the appointment. The corresponding detail typically contains the same data as the summary but adds more such as who the appointment is with and where the appointment will be held.

Datasources

One of the principles on which Ripple is built is the ability to plug-in different data sources. Ripple provides extension points into which a data source can be added. The data held within a given data source are abstracted using the heading concept. In this way Ripple can draw data from multiple sources and present them to the user under the unified model of a Heading such as an appointment.

Ripple comes bundled with support for data sources that comply to the openEHR standard. In particular it relies on a set of templates which are expected to be deployed on any openEHR instance that it is connected to. These templates have been tested against both Marand and EtherCIS.

Serving requests

Qewd-Ripple exposes is functionality as RESTful endpoints. Each heading is exposed as a single RESTful endpoint. Clients can read and or write data to Ripple which is then routed onwards to the appropriate data source. For both reads and writes the client interacts with the heading data models. When reading data Ripple will return headings models(summary or detail model instances). When writing data the client will post a model instance.

Implementing a heading

We will be breaking down the implementation of an existing heading in order to understand the key elements. In particular we’ll be focussing on openEHR as a datasource.
Before beginning you should have a copy of the Qewd-Ripple source code available from GitHub (https://github.com/RippleOSI/Qewd-Ripple).
Navigate to the directory holding the ripple source (RIPPLE_HOME). From there move to the lib/headings subdirectory. This is where you will be working.
You will notice that the majority of files in there come in pairs; a [heading].js file and a companion [heading].aql file. The files are named after the heading that they relate to. For example you’ll see an appointments.js and appointments.aql file.

[heading].aql
The appointments.aql file contains the AQL query that is used to retrieve a record set holding appointment data. Note that it is key that the data returned is enough to populate both the summary and detail views of an appointment. The framework caches the retrieved data and uses it to build a summary or detail view on demand. Once the data has been retrieved from the datasource then typically it is not asked for again. 
[heading].js
Each heading needs a .js file. This Javascript module is the place to encapsulate read and or write functionality related to a particular heading.

Reads
In terms of reading data two of the key elements of the module are the headingTableFields array and the fieldMap map. 
The fieldMap defines the model for the heading that the client interacts with i.e. this is what Ripple will return in response to a query.
fieldMap: {
serviceTeam: 'service_team',
dateOfAppointment: function(data, host) {
returndateTime.msAtMidnight(data.appointment_date, host, true);
    },
timeOfAppointment: function(data, host) {
console.log('*** appointmentDate: ' + data.appointment_date);
var d = new Date(data.appointment_date).getTime() - 3600000;
returndateTime.msSinceMidnight(d, host, true);
    },
location: 'location',
status: 'status',
author: 'author',
dateCreated: function(data, host) {
console.log('*** date created: ' + data.date_created);
returndateTime.getRippleTime(data.date_created, host);
    }
  }

The key names from the fieldMap correspond to the keys that make up the model and the values correspond to values returned in the associated AQL.
The fieldMap is essentially a place to define a mapping between the AQL result set and the heading model used by a client of Ripple. 

Note that dates are treated slightly differently to other fields in that there is not a direct mapping from what is returned by the AQL and what is added to the heading model.Qewd-Ripple provides various utility functions in the dateTime module that can be used to adapt dates into the correct format.
The headingTableFields array references elements in the heading model. These elements will be used to create a response to a request for summary data. Think of the fieldMap as containing all fields that are related to a heading i.e. the detail view of a heading. The headingTableFields defines the subset of those fields that will make up the summary view of a heading.

Writes

It is possible to leave the heading as read-only however if you need to be able to add new records then additional functionality will need to be added to the [heading].js module. 
Create a new map in [heading].js that is named “post”.  There aretwo mandatory keys that need to be added to this map. Firstly“tempateId” whose value is the identifier of the openEHR template used to perform the update. The second  keyand fieldMap which is a nested map. The mapdescribes the paths to the template elements that are to be updated along with the data binding onto the model instance that the client has posted to. Finally you can specify an optional default value. 
Think of the fieldMap in the post section as the inverse of the fieldMap discussed earlier to do with reads. The latter maps values from openEHR data structures to a heading model. The former maps values from a heading model onto openEHR data structures.

fieldMap: {
      'ctx/composer_name': {
field: 'author',
default: 'Dr Tony Shannon'
      },
      'ctx/health_care_facility|id': {
field: 'healthcareFacilityId',
default: '999999-345'
      },
      'ctx/health_care_facility|name':  {
field: 'healthcareFacilityName',
default: 'Rippleburgh GP Practice'
      }
}

As well as the “templateId” and “fieldMap” elements an optional top level value under the “post” data structure is the “destination” key. This is used tospecify the name of the openEHRinstance that will be written to. The destination key’s value maps to the RIPPLE_HOME/lib/openEHR/servers.js module. In this module all openEHR instances that Ripple is aware of are recorded. Configuration for each one is defined in a named map. The name of this map corresponds to the name of the openEHRinstance that will be written to. Note that the destination is optional. If it is not specified then the default openEHR instance will be written to.

headings.js

At this point we can read and write heading models. However for a client to make use of this functionality it is necessary to expose it as a RESTful endpoint. To do this add an entry to the headings data structure from the headings.js file. The key is the name of the heading and the value is a require statement that references the [heading].js module. Following this pattern the functionality will be exposed at /[heading].
