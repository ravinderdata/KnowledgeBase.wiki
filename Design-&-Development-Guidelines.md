Informatica Cloud

Design Guidelines and Development Standards

Table of Contents

Document Control	3

Revision History	3

References	4

Introduction	7

Integrations Design Considerations	8

1.	Batch Vs Near Real Time Vs APIs Integrations	8

2.	Use of iHUB Schemas	8

3.	Pub/Sub	10

4.	Exceptions Handling & Notifications	11

5.	Audit Trail	12

6.	Reference Data	12

7.	Archive / Purge	13

8.	File Transfers	13

9.	API Authorization	14

10.	Automated Process Monitoring	14

11.	Number of API calls	15

Development Standards	16

CDI (Cloud Data Integration) Standards	16

CAI (Cloud Application Integration / ICRT) Process Development	19

Naming Conventions	23

Tasks	23

Connections	24

Tags	24

Mapping Transformations	24

New Fields in Expression transformation	25

Parameter connections created within mappings	26

CAI Naming Standards	26

CAI Steps	27

Ports & Variables within steps	27

Version Control & Deployment Process	29

Sample Integration Strategy – Salesforce x Informatica for PSA and QTC ESR Projects	29

CAI DAS (Data Access Service) Connector.................................................................................................. 32

IICS Design Guidelines and Development Standards

# Document Control

## Revision History

## References

# Introduction

This document is an internal document of IT Shared Services Enterprise Application Integrations (EAI) team, intended for daily reference and periodic review / updates by Integrations team members.

The purpose of the document is to provide a single reference to design and development guidelines using Informatica Cloud. The objective of all these processes is to provide the best possible integrations solutions.

It is a responsibility of each Integrations team member –

a. To ensure that processes documented here are followed

b. Contribute to refinement of the processes and documentation

# Integrations Design Considerations

Below are the points to be considered while designing the Application Integrations. Some of this information should come from discussions on Non-Functional Requirements (NFR).

## Batch Vs Near Real Time Vs APIs Integrations

Assess the Integrations pattern based on -

a. Assess the data latency and volumes needs for integrations. Decide if Batch integration or Near Real Time / Transactional integrations are more appropriate.

Examples are – Batch integration of Invoices from Salesforce to Oracle. Transactional integrations from U Salesforce to Jira using platform events.

b. Assess if IICS process can be exposed as API, to be consumed by external applications. Assess use of IICS CDI (Cloud Data Integration) and CAI (Cloud Application Integration) or combination thereof.

c.  CDI (Cloud Data Integration) is mainly used for moving/transforming data from source to target using batch processing typically dealing with large sets of data at rest.

d.  CAI (Cloud Application Integration) allows for transactional processing of data from the source and writing to target via a transactional API call or direct update through a service connection. It is more applicable for integrating real-time data with smaller data sets between two or more applications. (See Informatica CAI White Paper here: )

See Sample Integration Strategy section for ESR Projects: PSA and QTC

## Use of iHUB Schemas

iHUB (Integrations Hub) should be leveraged for Application Integrations, as and when possible.

It is SQL Server database with a specific data model.  iHUB is meant to support Publisher-Subscriber integration pattern and provide a consistent way for exception handling, reference data, audit trail for the integrations processes. At a minimum, its used as an intermediate data store when there are significant data transformations. However, it’s not meant to be a system of record for any transactional data.

Below is the description for iHUB schemas.

SRCSTG

SRCSTG (Source Stage) will have publisher stage data having one to one mapping with each publisher entity/Table. It will have raw data stored in different normalized tables as per source structure.

The table name in this schema will have prefix (acronym) of the source application and source table name.

For example,

For Salesforce orders,  it will be SRCSTG.sf_order

For Salesforce Account, it will be SRCSTG.sf_account.

Fields/attributes on this table will have the same name and type from the source application.

TRGSTG

TRGSTG will have subscriber stage data having one to one mapping with each subscriber entity. Data will be sourced from SRCSTG or IDS for this schema and all necessary business logic/transformations/look ups will be done here for data formatting. This formatted data will be directly mapped with subscriber request structure. The data would be retained as per retention policy.

The table name should contain prefix for the target application.

For example,

To send Person data to oracle, table name will be TRGSTG.OEBS.Person

Fields/attributes on this table will have the same name and type from the target application.

IDS

IDS (Integrated Data Store) tables will have structure of canonical data model for all transactional/non-transactional objects (e.g. Order, Invoice, Account, etc.). canonical model will consist of normalized tables for each canonical object.

IDS tables will be sourced from SRCSTG schema, they will not contain transformation required by subscriber e.g. IDS.SALES_ORDER, IDS.SALES_ORDER_LINES, etc.

PROCAUDIT

PROC AUDIT schema will contain various audit & control tables for following purposes:

Metadata of Published messages

Metadata of Subscribed messages with Subscriber details

Exception Definitions & Exception Notification

Data Retention Control

ETLXREF

ETLXREF will contain reference data, data mapping, configuration etc. required for the integrations. Business users or BA will own the data in the reference tables. Any modifications to the reference data (add, update, delete) will be implemented using standard change in ServiceNow. Long term plan is to have a UI (user Interface ) where business users or BA will have the ownership of the reference data, and without Integrations team involvement the data owners can perform the modifications.

No data hardcoding with in IIICS tasks, they should be in the reference table, or in the parameter file.

Look for existing reference/look up data that can be reused. Discuss this in DRM for all new integrations.

## Pub/Sub

Decide if Publish-Subscribe pattern can be used.

Variations of Pub-Sub -

With Messaging Broker – Evaluate need and use of CloudAMQP or Kafka.

With Canonical model in iHUB – A canonical model is a way to define a logical data model for a particular business object or entity. Model will have common definition for data elements and their formats. For example, canonical model exists for PERSON entity in iHUB, that’s published by UKG Pro and subscribed by Oracle EBS, Salesforce, Concur, EDW and Egencia.

## Exceptions Handling & Notifications

Ensure that this is covered as part of the Non-Functional Requirements (NFR). Identify exceptions to be raised, its business logic, recipients who will receive and resolve exceptions in Production. Ensure that exceptions are meaningful to the team who will receive them and are descriptive enough.

Use iHUB tables for logging exceptions –

[PROCAUDIT].[EXCEPTION_CONTROL]

[PROCAUDIT].[EXCEPTION_NOTIFICATION]

[PROCAUDIT].[EXCEPTION_EVENT]

[PROCAUDIT].[PROCESS]

IICS Taskflow TF_ExceptionHandling_Notification sends exceptions notifications in every 15 mins

APIs – Response sent as part of the API, no need to use exception_event

Also rejected records, along with errors, being sent as email attachments Using script (/infa1/infa_shared/Scripts/mailnotify.sh), in IICS Tasks post session commands

Use the following  template for adding the details for the project into the ProcAudit tables.

Job Suspension best practices

Do not suspend the job on fault if the job is stateless meaning there is no dependency on the previous run of the job

Make sure skip if running is checked for all the jobs unless there is an absolute necessity to have more than one instance of the job running at the same time

Always try to go for custom error handling

Do not leave all the default options checked without making sure that they make sense for your job

Suspend on fault should only be checked if you need the job to finish processing before the next run starts

Example: Let’s say there is a job that pulls data with status ‘To be sent to target’ from a source,

transforms the data, sends the data to a target system and then updates the source when the

data is successfully sent to the target with status ‘Sent to target’. The job is not supposed to

send duplicate data to the target.

In this 7then we shouldn’t

suspend the job as the state hasn’t changed. But if there is a failure after the data is successfully

sent to the target and before updating the status in the source then we should suspend the job

on fault to avoid duplicate processing.

## Audit Trail

Ensure to store transactional data in iHUB to keep an audit trail / traceability of data processed by Integrations.

In case of APIs based integrations where use of iHUB may not be needed, use iHUB to store transactional data history that can be referred to later to confirm successful integrations.

## Reference Data

Use iHUB Generic DB structures for reference data. Do not create separate reference tables in ETLXREF unless absolutely required.

[ETLXREF].[REFERENCE_ENTITY_ATTRIBUTE] - parent/master table. Add record for the entity in this table

[ETLXREF].[REFERENCE_ATTRIBUTE_VALUE] - child/detail table. Add actual reference data for the entity in this table.

Refer to iHUB tables for table definitions and their usage.

## Archive / Purge

Automated process for purging records from iHUB tables exist. This is important to avoid unnecessary storage of historical data that will impact database size and impact to database / query performance.

Add a record to below table – [PROCAUDIT].[DataRetentionControl]

NOTE:- Make sure to add a Non-clustered Index on Date column (the column which is used for searching data retention range like DATE_CREATED). This index optimizes the purging process.

## File Transfers

Hermes is a file transfer server, available for use if needed. It does not store any files once transferred to the destination.

To simplify data flow designs, reduce dependencies on Hermes, and minimize potential points of failure, we propose leveraging IICS to directly connect to external SFTP servers.

IICS-Initiated SFTP: Files are pushed or pulled directly by IICS, with PGP encryption handled within IICS. This is the primary approach for most integrations.

If Hermes needs to be used for any valid reason, use generic unix script created for this purpose. Leverage this with appropriate parameters - /infa1/infa_shared/Scripts/FileTransfertoHermes.ksh

Externally-Initiated SFTP: When external applications initiate the connection, Hermes will be used for SFTP and PGP encryption. This pattern is less commonly used. For receiving files from external applications, external applications will push the file to Hermes. Once file transfer is complete, Hermes will push the file to designated IICS Server / directory.

For Hermes setup (prod & non-prod) a demand needs to be raised for core tech team.

Security standard for SFTP -

## API Authorization

Use OAuth where possible, as prescribed by IT Security team. Avoid using Basic auth.

While connecting to external API – OAuth (Basic if no other feasible option)

While exposing IICS API – OAuth, unless external party is not able to consume OAuth

## Automated Process Monitoring

Automated monitoring process is an IICS process created to monitor other data / application integrations IICS processes executed in IICS and to send an email alert when the integrations process does not complete per expected time. ICRT processes are not covered.

Below are the details –

Scheduled to execute every 2 hours in all environments

Uses IICS REST API to get session details as of the process execution time

For each IICS data / application process, ensure that below table has record  –

iHUB TABLE - [ihub].[ETLXREF].[REFERENCE_TBL_DETAIL], for REFERENCE_TABLE_ID = 14

FROM_VALUE_CODE – Mapping Configuration or Task Flow name

TO_VALUE_CODE - Threshold for process execution runtime (in minutes)

All other fields can be hard coded like existing records in the table

Reference –

4.    If IICS data / application integration process exceeds the threshold time, Monitoring process will send an email like the one below –

## Number of API calls

We should design our code in such a way that number of API calls are minimum.

Try to batch the multiple calls in to one if API supports it.

Avoid lookup on such system as lookup for each record might translate into one API call which would result in increased API calls if volume of transactions is higher.

If possible, run a one time load and get the data in ihub database and then lookup from database.

Example: For PSA integration we have Openair as target. We have built many integrations which are looking up and loading the data to Openair. Suddenly Openair says that the number of API calls allotted to us are on higher side and they reduced the API calls. They have limits on API call/minute and per day as well. Due to this, we observed lot of issues in PROD and we have been optimizing integrations to reduce calls wherever possible.

# Development Standards

## CDI (Cloud Data Integration) Standards

IICS offers Mapping task, Data sync task and Replication task for data integration. We should use Mapping task for all kinds data integration, with few exceptions like, if this IICS Integration should be triggered by an outbound message in salesforce then we should use Data sync task.

Mapping

The Mapping should not contain any unused Source/Target Definitions

The Tracing level value should be set to 'Normal' in all transformations across the mapping.

Do not hard code any values in the mapping, instead use mapping parameters or read data from iHUB reference table.

Any enhancements, add the code comments in the description section of the mapping.

With new Informatica Release, we can use subfolders with the parent connection. For e.g, FF_SrcFiles corresponds to /infa1/infa_shared_SrcFiles and we want to source the data from /infa1/infa_shared_SrcFiles/OpenAir then you can use subfolder as below.

Transformation

Description of all the transformations (including sources and targets) is to be filled appropriately

Aggregator

Aggregators will create a sum (COUNT, MIN, MAX etc.).  The result of this aggregation should be a port with the sum prefix (CNT_, MIN_, MAX_, etc.)

Filter

Don’t derive any logic in Filter rather derive that logic in an expression and call that in filter

Lookup

Always check the CACHE ENABLED selection on the Properties Tab

Lookup filters are not supported on some of the sources like Salesforce, D365. So avoid using the lookup transformation for Salesforce, D365 objects. Instead of lookup, you should use a source qualifier with SOQL filter or D365 filer and use joiner transformation.

Target

Do not use the UPSERT functionality to achieve Insert & Update by using single target instace. Instead use two separate Target instances, one for Insert and one for Update.

While writing the data into Salessforce Targets, from the Advanced properties, cchoose “Use SFDC Errot File” to Yes. This will write the salesforce errors, data rejections to the error file on iics agent server.

While writing the data into Salessforce Targets, from the Advanced properties, choose “Set To NULL” only when you want to override the target field with incoming NULL value. If not selected, iics will not override the target filed value with the incoming NULL value.

For Salesforce Targets, use Standard API, unless otherwise requested by Salesforce team to Bulk API.

Performance related

Try not to read a file over network

In places where an opportunity for code reuse is not present, consider output expressions in place of variables

Lookups and aggregators slow down the performance since they involve caching. It is advisable to calculate and check the Index and data cache size when using them

Try to filter data at the source level and try to include only fields that are relevant to the integration

Consider partitioning of files where ever necessary (this is applicable when reading from huge files)

Performance of an aggregator can be improved by presorting data, before passing it to aggregator

Number stored as string is slower than number stored as number.

For Data migration related projects, writing/updating to Salesforce using one time job, recommended approach is to use Bulk API on Salesforce connection with batch size 10000. If questions reach out to our team and bring it to DRM.

Mapping Configuration

For session log name, set Session Log File Name to $CurrentTaskName_$CurrentTime.log

When MCT fails, calling Unix script in post session command to send the error files to business.

While writing data to Target, any rejected data should be sent to business via email as file attachments. (ex: This is implemented for contact sync project)

In case a unix script is needed, check with EAI team if such script already exists, if not create a generic script that can be used for future needs.

Be default IICS stores log files for last 10 runs, if you have the integration running frequently (like 5 mins), consider keeping more logs.

Session logfile directory should be project/subject area specific. If no such directory, create a unix folder to store the logfiles. Please note, by default all the session logs will be created under the default directory /infa1/infaagent/apps/Data_Integration_Server/logs, irrespective of what you provided unless you follow this step (https://knowledge.informatica.com/s/article/How-To-Override-Session-Log-File-Directory-at-Mapping-Task-Level-in-Intelligent-Data-Management-Cloud-IDMC?language=en_US&type=external ).

Create In-Out PARAM in mapping, for example, $$ABC

Define it in the PARAM file

Pass PARAM file details in the mapping task

Use that parameter in Advanced Session Attributes

## CAI (Cloud Application Integration / ICRT) Process Development

CAI uses its own source and target connections separate from Informatica Admin connections used in Data Integration.  These connections are defined in the folder /Integrations/Connections I.e. Salesforce DI Connection = KRONOS_SFDC, Salesforce AI Connection = KronosSFConnection

Always have a master/wrapper process to call the subprocess and all the logic should be implemented in the subprocess.

Informatica KB Link:

Follow microservices architecture, ex: if your code is reading or writing data then have them in a separate process and call it in your subprocess.

You can also choose between iterating through your list data within a process or move iteration to a subprocess.

Informatica KB Link:

From the master/wrapper process, check the status of the sub process and if that failed send email notification to business users with the error message.

For Service Connector API calls which return response payloads in JSON/XML format as output, you can transform these payloads into process object lists for list processing in your CAI process

EAI KB Article here:  )

Do not hardcode the values, consider using iHUB framework for storing business users email address, reference data, storing error transaction etc.

Use iHUB to for a PUB and SUB model.

For any source or target related connectivity errors retry 3 times and if it fails 4th time send the email notification.

All CAI Process should log the transaction details in iHUB databases.

Every Application integration processes title should reflect transaction number which is being processed (where applicable). Once the process execution is completed, it should be suffixed with transaction number and the status. CAI syntax: ipd:setProcessTitle(<What you want to see>)

Ex: Here is the LMS process Process_Salesforce_LMS, where the process tile is suffixed with the Transaction ID and status. This will allow us to provide better support when trouble shooting any failed transactions.

For ex.  if submitting data for receipt to third party is done in subprocess with appropriate title of subprocess then Log of process will be like below :-

With this approach it is easy to identify below parameters:-

1.  Data submitted for a particular receipt.

2.  If a receipt is failed to be processed then it is easy to identify reason for failure for a particular receipt.

If you are creating any reusable process which can utilized across multiple projects, use the folder “Integrations\Shared Library” to store those processes.

If you are calling a CDI mapping task from a CAI process, and CDI mapping task runs for more than 5 minutes then CAI process will not wait for its completion. When next instance of CAI process runs and previous mapping task is still running then CAI process would fail. To avoid the failure, add max wait time of 2 hours.

Run Time Environment

CAI process can be configured to run on Informatica Cloud runtime environment or on prem secure agent or agent group. If required to run the process on local secure agent, then it’s highly recommended to run it on cluster rather at individual server.  Cluster will manage the load and balance.

# Naming Conventions

## Tasks

## Connections

## Tags

## Mapping Transformations

## New Fields in Expression transformation

## Parameter connections created within mappings

## CAI Naming Standards

## CAI Steps

## Ports & Variables within steps

# Version Control & Deployment Process

# Sample Integration Strategy – Salesforce x Informatica for PSA and QTC ESR Projects

sssssssssssssssssssssssssss

# CAI DAS (Data Access Service) Connector

DAS connector is used to execute dynamic SQL queries (Select, Insert, Update, Delete, Stored Procedures etc) from within CAI processes. It can also be used to query data from database in xml format. It works with databases like Oracle, MySQL, SQL Server, PostgreSQL, IBM DB2, and Databricks.

Whenever we need to configure a DAS connector, please make sure to set these properties to keep the connection always alive otherwise the connection will fail intermittently after being ideal for some time.

Note: Make sure to set these properties both on Service connector as well as App connector.

Initial Connection Pool Size: 15

Max Active Connections: -1

Min Idle Connections: 1

Max Idle Connections: -1

Max Wait: -1

Test on Borrow:	Yes

Test on Return:	Yes

Test while Idle: Yes

SQL Validation Query : select 1 from dual (for Oracle)

SQL Validation Query : select 1  (for SQL server)

Reference:

Note: Feel free to update these properties as per the usage

# Guideline for task-flow advanced property parameterization. (added v1.14)

Objective: Parameterize the email subject, body, and recipient addresses used in task-flow suspension notifications via dynamic assignment, eliminating hardcoded values in advanced properties.

The design enables email notifications to be driven by parameters by leveraging Mapping Task in-out parameters and task-flow variable assignments. Rather than hardcoding the email subject, body, and recipients in the task-flow’s advanced properties, these values are now populated from mapping task parameters. An assignment step transfers these parameters to task-flow variables, and the environment value (e.g., Env) is computed using the util:getOrganizationId() function. These variables are then utilized in the advanced property fields to support dynamic configuration.