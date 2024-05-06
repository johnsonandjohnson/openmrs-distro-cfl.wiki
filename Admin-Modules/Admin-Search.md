# Search

## Table of contents

* [Introduction](#introduction)
* [Changing search options](#changing-search-options)
* [Other possibilities](#other-possibilities)

## Introduction

Admin can customize searching options for patients and caregivers.

## Changing search options

By default, only system generated identifier and name search are supported in the implementation. To enable more search options, a few adjustments have to be done.

[[/uploads/int1.8.png]]

On managing global properties, two of them need to be found and edited:
* “person.attributeSearchMatchMode” needs to be set to “ANYWHERE”.
* “patient.listingAttributeTypes” should be set to values that are supposed to be available at patient and caregiver search, for example “Telephone Number”.

## Other possibilities

There are a few global properties that can make the search feature more customizable for every implementation:

* [cfl.findPerson.filter.strategy](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#cflfindPersonfilterstrategy)
* [cfl.lastViewedPatientSizeLimit](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#cfllastViewedPatientSizeLimit)	
* [cfl.person.attribute.identifier](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#cflpersonattributeidentifier)
* [cfl.person.attribute.location](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#cflpersonattributelocation)
* [cfl.person.identifier.source](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#cflpersonidentifiersource)
* [cfl.possibleRelationshipTypes](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#cflpossibleRelationshipTypes)
* [cfl.redirectToPersonDashboard](https://github.com/johnsonandjohnson/openmrs-distro-cfl/wiki/Admin-Global-Properties#cflredirectToPersonDashboard)