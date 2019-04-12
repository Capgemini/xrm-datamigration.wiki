# Capgemini.xrm-datamigration

## Table of Contents

* [Home](https://github.com/Capgemini/xrm-datamigration/wiki/Home)
    * [Description](#Description)
* [Setup](https://github.com/Capgemini/xrm-datamigration/wiki/Setup)
    * [Dependencies](https://github.com/Capgemini/xrm-datamigration/wiki/Setup#Dependencies)
    * [Setup Steps](https://github.com/Capgemini/xrm-datamigration/wiki/Setup#Setup-Steps)
    * [Usage](https://github.com/Capgemini/xrm-datamigration/wiki/Setup#Usage)
* [Configuration](https://github.com/Capgemini/xrm-datamigration/wiki/Config)
    * [Schema File](https://github.com/Capgemini/xrm-datamigration/wiki/Config#Schema)
    * [Export Config](https://github.com/Capgemini/xrm-datamigration/wiki/Config#Export)
    * [Import Config](https://github.com/Capgemini/xrm-datamigration/wiki/Config#Import)
* [Examples](https://github.com/Capgemini/xrm-datamigration/wiki/Examples)
    * [Example 1 Active Contacts](https://github.com/Capgemini/xrm-datamigration/wiki/Examples#Contacts)
    * [Example 2 Teams and Queues](https://github.com/Capgemini/xrm-datamigration/wiki/Examples#Teams-and-Queues)
    * [Example 3 Teams and Team Roles](https://github.com/Capgemini/xrm-datamigration/wiki/Examples#Teams-and-Team-Roles)
    * [Example 4 User Setup](https://github.com/Capgemini/xrm-datamigration/wiki/Examples#User-Setup)
    * [Example 5 Calendars](https://github.com/Capgemini/xrm-datamigration/wiki/Examples#Calendars)
    * [Example 6 Many to Many](https://github.com/Capgemini/xrm-datamigration/wiki/Examples#Many-To-Many)
    * [Example 7 Organisation Hierarchy](https://github.com/Capgemini/xrm-datamigration/wiki/Examples#Organisation-Hierarchy)

## Description

This Data Migration project provides a flexible powerful engine based on the XRM SDK which allows CRM Dynamics Configuration, Reference and Seed data to be extracted, stored in version control and loaded to target instances.  The engine supports two file formats JSON and CSV and supports the migration of simple reference data entities (e.g. Titles, Countries) to more complex scenarios around Security Roles and Teams. This allows data to be managed in the same way as code and a release can be created that can load the required data to support the released functionality.
