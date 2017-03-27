# Gorgon DB
This tool aims to gather technical information in order to automate AIP implementation review.
The is based on an extraction from MNGT, Central and Local schemas.
Scope of extraction can be filtered : n CSS servers, 1 CSS server or 1 triplet.
Once extracted, the technical content is used to provide *analysis configuration recommendations* in order obtain the best possible analysis results, based on existing standard environment profiles as well as custom extensions.

## What is new in this kit? 

Addition of few controls:
* List of annotation
* Analysis Configuration: You should use the Extension JAX RS
* Analysis Configuration: You should use the Extension Spring MVC
* Analysis Configuration: You should use the Extension for iBatis and Mybatis
* Analysis Configuration: You should use the Extension for HTML5
* Analysis Configuration: You should use the Extension for Entity Framework
* Analysis Configuration: You should use the Extension for WPF or Silverlight
* Analysis Configuration: You should check the version of the hibernate
* Analysis Configuration: Be sure to deploy Custom Environment Profile for XStream
* Analysis Configuration: Be sure to deploy Custom Environment Profile for TestNG
* Analysis Configuration: Be sure to deploy Custom Environment Profile for Mockito
* Analysis Configuration: Be sure to deploy Custom Environment Profile for JUnit
* Analysis Configuration: Be sure to deploy Custom Environment Profile for JSE org.w3c.dom
* Analysis Configuration: Be sure to deploy Custom Environment Profile for JBoss Seam
* Analysis Configuration: Be sure to deploy Custom Environment Profile for JAXB
* Analysis Configuration: Be sure to deploy Custom Environment Profile for JEE bean Validator (JSR 303)
* Analysis Configuration: Be sure to deploy Custom Environment Profile for EasyMock
* Analysis Configuration: Be sure to deploy Custom Environment Profile for SLF4J
* Analysis Configuration: Be sure to select the option yes for hibernate
* Analysis Configuration: Be sure to select the option yes for spring
* Analysis Configuration: Be sure to select the option yes for JSF - Presence of XHTML
* Analysis Configuration: Be sure to select the option yes for JSF - Presence of faces-config file
* Analysis Configuration: Be sure to select the option yes for JSF - Presence of JSF annotations
* Analysis Configuration: Be sure to select the option yes for CDI - Presence of CDI annotations
* Analysis Configuration: Be sure to select the option yes for struts
* Analysis Configuration: Be sure to select the option yes for Log4J
* Analysis Configuration: Be sure to select the option yes for Mx4J
* Analysis Configuration: Be sure to select the options for EJB
* Analysis Configuration: Be sure to select the option yes for Dom4J
* Analysis Configuration: Be sure to select the option yes for Common.logging
* Analysis Configuration: Method to consider as part of a parametrization with a no link option (Logger)
* Analysis Configuration: Spring Bean not resolved in the method
* Analysis Configuration: Java class which call object via DLL - Please investigate
* Analysis Configuration: Oracle Tables used for logs on materialized views or explain plan should not be analyzed 
* Analysis Configuration: Oracle Tables NOT used by the application, be sure those are part of the scope


## What this extension contains?

## In what situation should you install this extension?
Only SME should install this kit for now

## CAST AIP compatibility

### This extension is compatible with:
CAST AIP 7.3.6 to CAST AIP 8.2.x

### Supported DBMS servers
Only on CSS 2.0

## Bug Fix List
* None so far

## Download and installation instructions

Please **import the schema** under the name (gorgon). You should have a gorgon schema after that.
If you don't want to import the schema you have creation scripts (one to create the structure and the second one to populate the database).
 
Then open a SQL query window from pgAdmin and type:
 
**Select Gorgon.install_dblink();** -- do not do a set search_path, the dblink package should be installed first. 

**set search_path=gorgon;**

Then select the servers table and select the option view data / view all rows
Then edit in order to have the IP address of one or several server you have on site.
Update the table with your IP address or create a new line like below: 

INSERT INTO servers (server_id, server_name, connection_string, active, last_computed) VALUES (999, 'YOURSERVER', 'hostaddr=<IP ADDRESS>	 port=2280 dbname=postgres user=operator password=CastAIP', false, '2017-03-11 19:39:38.556');

INSERT INTO servers (server_id, server_name, connection_string, active, last_computed) VALUES (998, 'YOURSERVER', 'host=<DNS NAME>	 port=2280 dbname=postgres user=operator password=CastAIP', false, '2017-03-11 19:39:38.556');

Be sure to put 1 in the active column, in front of the one you want to run against and the others should be at 0. 
 
Then go to the sql page and type:
 
**Select process_servers();**
 
Then you have all the results in the table schema_metrics. 


Execution of the gathering process

-- Run the control on a dedicated server and dedicated set of schemas
select process_server_schema(11,'myApplication_%');

### Other options
-- Activate a group of servers
**select activeServer ('%mainframe%');**

-- Clean up the database
**select cleanup();**

-- Deactivate all controls
**update metrics set active = false;**

-- Activate only control against Local Bases and Management Bases
**update metrics set active = true where metric_scope in ( 'L', 'M');**

-- Deactivate only control against Central Bases
**update metrics set active = false where metric_scope = 'C' ;**

-- Activate a specific control
**update metrics set active = false where metric_id = 350;**

-- Run the control on all servers
**select process_servers();**

-- Optional Level: Run the control on a dedicated server
**select process_server(11);**


Please see:  [Extension Link Installation](http://doc.castsoftware.com/display/DOCEXT/Extension+download+and+installation)

