# Gorgon DB
The goal of this tool is to gather technical information on the application under analysis in order to automate the review of the AIP analysis implementation. A full analysis and snapshot should be run once prior to running this tool on a specific application analysis configuration. The output of the tool is based on an extraction from MNGT, Central and Local schemas for any one or group of application ‘triples’. Scope of application analysis configuration review can be limited to: n CSS servers, 1 CSS server or 1 triplet. The output of the Gorgon Extension provides analysis configuration recommendations to obtain the best possible analysis results based on existing standard environment profiles as well as custom extensions.

## What is new in this kit?

Addition of a few controls:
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

### In what situation should you install this extension?
Only the CAST SME and CAST AI Administrators should install and run this kit.

### CAST AIP compatibility
This extension is compatible with:
CAST AIP 7.3.6 to CAST AIP 8.2.x
### Supported DBMS servers
Only on CSS 2.0

### Bug Fix List
* None so far

# Download and installation instructions
## Step 1: Restore the Gorgon database
Using ‘PGAdminIII’, select your Postgres database, and select ‘Restore’

![](https://raw.githubusercontent.com/PhilippeGuerin/GorgonDB/master/1.png)

![](https://raw.githubusercontent.com/PhilippeGuerin/GorgonDB/master/2.png)

Please ’Restore’ the schema under the name (gorgon). You should have a gorgon schema after that. 
If you don't want to import the schema there are Gorgon DB creation scripts (one to create the structure and the second one to populate the database).
 
## Step 2: Install the dblink package
In PGAdminIII, open a SQL and type:
set search_path=public;
Followed by:
Select Gorgon.install_dblink();

## Step 3: Configure Gorgon to scan a specific server or group of servers having a Postgres instances
## In the SQL window
Type:
set search_path=gorgon;
The ‘servers’ table contains one row for each server that is to be scanned by Gorgon.  Applications on a specific server will be scanned by setting the ‘active’ column to ‘true’.  As a first step, you can either delete all of the rows in the server table or you can disable the scan for all servers in the table by running the SQL:
Update servers set active = False;
To enable your Postgres server to be scanned by Gorgon, run the following SQL:
INSERT INTO servers (server_id, server_name, connection_string, active, last_computed) VALUES (<Server ID>, '<IP Address of Postgres Server>’, 
'hostaddr=<IP Address of Postgres Server> port=2280 dbname=postgres user=operator password=CastAIP', true, '2017-09-19 19:39:38.556');
Where:

<Server ID> is a unique integer that is given to the a server being scanned

<IP Address of Postgres Server> is the IP Address of the server running Postgres.  Do not use Hostname or ‘Localhost’.  Always use IP Adress.

For example, if Postgres is running on a server with an IP of 192.168.24.36 and you give the arbitrary unique server ID of 999, then the SQL would read:

INSERT INTO servers (server_id, server_name, connection_string, active, last_computed) VALUES (999, ‘192.168.24.36’, 'hostaddr=192.168.53.36 port=2280 dbname=postgres user=operator password=CastAIP', true, '2017-09-19 19:39:38.556');

Be sure to put 1 in the active column, in front of the server(s) that you want to run Gorgon against.  All of the other rows should be at 0.

## Step 4: Running Gorgon against a specific server / application(s)
Note: All of the following commands are run in the Postgres SQL window and assume that the search path is setup as follows:

set search_path=gorgon;

Setup (activate / deactivate) the metrics for the Gorgon scan
update metrics set active = false where metric_id not in (1000041); 

-- Run First
update metrics set active = false where (metric_id >287 and metric_id <307); 

select * from metrics where active = true;

-- Run Second to get the list of annotations
update metrics set active = true where metric_id > (99999); 

-- Run third to add 300 rules to get list of thechnologies
update metrics set active = true where metric_id < (287);

Prior to running Gorgon for any application, it is recommended to run a cleanup:
select cleanup();

--Run scan on all applications that are on the server:
Select process_servers();
-- Run the control on a dedicated server and dedicated set of schemas select 
process_server_schema(<Server ID>,'<schema prefix>%');
where 
<Server ID> is a unique integer that is given to the a server being scanned
<schema prefix> is the prefix for the schemas in the triple.  
For example, is the server ID was set to 999 and the application triple was ‘helloworld’, then the call would be:
select process_server_schema(999,'helloworld823%');


## Step 5: Reviewing the results
Then you have all the results in the table schema_metrics.
Execution of the gathering process

select * from schemas;

select * from applications;

set search_path=public;

Select Gorgon.install_dblink();

SELECT * FROM v_violation

select * from v_violation_java

select * from v_technology_used

select * from v_check_analysisconfig

select * from v_check_java_package_used ORDER BY 1

Other options

-- Activate a group of servers select activeServer ('%mainframe%');

-- Clean up the database select cleanup();

-- Deactivate all controls update metrics set active = false;

-- Activate only control against Local Bases and Management Bases update metrics set active = true where metric_scope in ( 'L', 'M');

-- Deactivate only control against Central Bases update metrics set active = false where metric_scope = 'C' ;

-- Activate a specific control update metrics set active = false where metric_id = 350;

-- Run the control on all servers select process_servers();

-- Optional Level: Run the control on a dedicated server select process_server(11);

Please see: Extension Link Installation (Note that this link does not work)
