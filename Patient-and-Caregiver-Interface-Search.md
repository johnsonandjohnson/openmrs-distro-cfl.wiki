# Search

## Table of contents

* [Searching feature](#searching-feature)
	* [Changing search options](#changin- search-options)
	* [Other possibilities](#other-possibilities)

## Searching feature

Admin can customize searching options for patients and caregivers.

### Changing search options

By default, only system generated identifier and name search are supported in the implementation. To enable more search options, a few adjustments have to be done.

[[/uploads/int1.8.png]]

On managing global properties, two of them need to be found and edited:
* “person.attributeSearchMatchMode” needs to be set to “ANYWHERE”.
* “patient.listingAttributeTypes” should be set to values that are supposed to be available at patient and caregiver search, for example “Telephone Number”.

### Other possibilities

There are a few global properties that can make the search feature more customizable for every implementation:

| Global Property | Description | Exemplary value |
| --- | --- | --- |
| cfl.findPerson.filter.strategy | used to specify Spring bean name which points on strategy dedicated for filtering people displayed in the people overview (eg. to display only caregivers). If this value remains empty, results will not be filtered | cfl.findPersonWithoutRelationshipOrWithCaregiverRoleStrategy |
| cfl.lastViewedPatientSizeLimit | specifies the system wide number of people to store as last viewed for a single user, defaults to 50 if not specified | |
| cfl.person.attribute.identifie | used to specify the UUID of person attribute type which will be used to store the additional person identifier value | |
| cfl.person.attribute.location | specifies attribute name used to store information about person localization | LocationAttribute |
| cfl.person.identifier.source | used to specify the ID or UUID of idgen identifier source which will be used to generate person identifier | |
| cfl.possibleRelationshipTypes | comma separate list of relationship types UUIDs which can be use with the CFL person relationship fragment. If null then all possible types will be used | acec590b-825e-45d2-876a-0028f174903d |
| cfl.redirectToPersonDashboard | true/false flag that decides if CFL module can override the patient's coreapps dashboard by redirecting to CFLm person dashboard. Default value is true | |