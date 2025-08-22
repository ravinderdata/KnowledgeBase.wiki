# Cloud Data Integration

# In Pull window commit hash not listed

**Case Number:** 4874205

**Priority:** P2

**Environment:** QA

**Created Date:** 2025-08-20

**Description:**
Hi Team,

We're intermittently not seeing commit hash value in Pull section .Could you please check this is impacting our deployment .

Thanks,
Inderjeet Singh

**Closing Notes:**
(empty)

---

# Subtask not listed in Advanced task flow run in Monitor

**Case Number:** 4855563

**Priority:** P2

**Environment:** PROD

**Created Date:** 2025-07-10

**Description:**
Hi team ,

We noticed a issue today One Advanced task flow ran and subtask also ran but in monitor window no substask visible under this taskflow  .Could you please check .

taskflow run -id -TF_ukg_clarity_resources-1127841875305676800

Attaching log file .

**Closing Notes:**
(empty)

---

# Unable login on UI

**Case Number:** 4843490

**Priority:** P2

**Environment:** PROD

**Created Date:** 2025-06-16

**Description:**
Hi Team ,

We unable to login on IICS UI POD 4

Thanks,
Inderjeet Singh

**Closing Notes:**
<ul><li>The issue has been resolved and access to the UI has been restored. </li><li>It is advised to stop the secure agent services if they are down, ensure no services are running on the agent machine, and then restart the secure agent. </li><li>If issues persist, refer to the following Knowledge Base articles for a clean restart:<ul><li>Windows: <a href="https://knowledge.informatica.com/s/article/000190627?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/000190627?language=en_US</a></li><li>Linux: <a href="https://knowledge.informatica.com/s/article/HOW-TO-Do-a-clean-restart-of-the-secure-agent-in-the-linux-server?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/HOW-TO-Do-a-clean-restart-of-the-secure-agent-in-the-linux-server?language=en_US</a></li></ul>
</li></ul>
For further updates or details regarding this incident, please follow: <a href="https://status.informatica.com/incidents/b89f1xk3x12c" target="_blank">https://status.informatica.com/incidents/b89f1xk3x12c</a>
<h2>References:</h2>
<ul><li><a href="https://knowledge.informatica.com/s/article/000190627?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/000190627?language=en_US</a></li><li><a href="https://knowledge.informatica.com/s/article/RCA-for-Incident-on-AWS-US-pods-on-June-15?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/RCA-for-Incident-on-AWS-US-pods-on-June-15?language=en_US</a></li><li><a href="https://knowledge.informatica.com/s/article/HOW-TO-Do-a-clean-restart-of-the-secure-agent-in-the-linux-server?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/HOW-TO-Do-a-clean-restart-of-the-secure-agent-in-the-linux-server?language=en_US</a></li></ul>

---

# Operational insight alert

**Case Number:** 4831738

**Priority:** P2

**Environment:** PROD

**Created Date:** 2025-05-20

**Description:**
Hi Team,

We're not receiving Operational insights alert after 05/11 .Could you please check.

Thanks,
Inderjeet Singh

**Closing Notes:**
<ul><li>The issue was identified as a known problem and a bug was raised for the same.</li><li>The issue has been resolved, and the customer was requested to verify if the alerts are now being received.</li></ul>

---

# User access review

**Case Number:** 4825867

**Priority:** P3

**Environment:** PROD

**Created Date:** 2025-05-07

**Description:**
Hi Team,

We undertake yearly user access reviews, which are manually processed. 

Step 1: Export the User list with role from IICS.
Step 2: Send an email to the user manager requesting access approval. 

Step 3: Determine whether to remove or retain access based on response. 

We want to automate this process using an Access governance platform such as Saviynt or Fast Path. 

Please let us know whether Informatica supports any such interface with third-party tools, or if you have any other recommendations for access governance. 

Thanks,
Inderjeet Singh

**Closing Notes:**
<ul><li>It was advised that Informatica does not have direct integration for IDMC users with third-party access governance platforms like Saviynt or Fast Path.</li><li>Suggested alternatives for identity management include using OKTA or AZURE IDP.</li><li>Case is being soft closed since there has been no response from the customer.</li></ul>

---

# Best Practice for Git version control and deployment process

**Case Number:** 4820998

**Priority:** P3

**Environment:** PROD

**Created Date:** 2025-04-25

**Description:**
Hi Team,

We're enabling GIT version control on project level in IICS so we need documentation for best practice need to follow.

We are planning to configure 

1) Dev Org --> Dev branch
2) QA Org ---> QA branch
2) Prod Org --> Prod branch 

Thanks,
inderjeet Singh

**Closing Notes:**
<ul><li>It was advised to refer to the following resources for best practices on Git version/source control:<ul><li><a href="https://docs.informatica.com/integration-cloud/data-integration/current-version/asset-management/source-control/source-control-best-practices.html" target="_blank">Source Control Best Practices</a></li><li><a href="https://knowledge.informatica.com/s/article/Source-Control-in-IICS?language=en_US" target="_blank">Source Control in IICS</a></li><li><a href="https://success.informatica.com/success-accelerators/ci-cd--continuous-integration-and-continuous-deployment--in-idmc.html" target="_blank">CI/CD in IDMC</a></li></ul>
</li><li>Case is being soft closed since there has been no response from the customer. The case can be reopened within 30 days if further assistance is needed.</li></ul>
<h2>References:</h2>
<ul><li><a href="https://knowledge.informatica.com/s/article/Source-Control-in-IICS?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/Source-Control-in-IICS?language=en_US</a></li><li><a href="https://docs.informatica.com/integration-cloud/data-integration/current-version/asset-management/source-control/source-control-best-practices.html" target="_blank">https://docs.informatica.com/integration-cloud/data-integration/current-version/asset-management/source-control/source-control-best-practices.html</a></li><li><a href="https://knowledge.informatica.com/s/article/000222332?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/000222332?language=en_US</a></li><li><a href="https://knowledge.informatica.com/s/article/000079972?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/000079972?language=en_US</a></li></ul>

---

# Deleting an Asset using Source Control

**Case Number:** 4811620

**Priority:** P3

**Environment:** PROD

**Created Date:** 2025-04-06

**Description:**
We are currently conducting some POCs involving the use of IICS' built-in Source Control by integrating it with Azure DevOps Repos.

One of the scenarios we are testing involves deleting an asset from a project and then pulling the corresponding commit into another environment.

Observations:
When we select "Pull only modified assets", the source control correctly identifies the deleted object and displays the message "Delete an Object" next to it.
However, when we proceed with the pull operation, it fails with the following error message:

"Source control action is in an invalid state. Please try again with new request."

On the other hand, if we select "Pull all assets", the pull operation is successful, and the object gets deleted in the target environment as expected.

Query:
Why do we encounter the error in the first case?
Is there a requirement to always use the "Pull all assets" option when an asset is deleted from a project?
Where can we see the logs to identify the reason of failure?

We would appreciate more information or clarification regarding this behavior. 

Please try to connect during IST hours, in case needed.

**Closing Notes:**
<ul><li>Verify if permissions are correctly configured for the user in the source control repository.</li><li>Regenerate the Personal Access Token and ensure it has appropriate access scopes.</li><li>Clear cache or reset configurations in IICS for the project involved.</li><li>Consider using &#39;Pull all assets&#39; when there are deletions or modifications in the source control repository.</li><li>Review source control logs available from UI to identify reasons for failure.</li><li>Check whether the assets are checked out or checked in.</li><li>Need to unlink those assests before deleting.</li></ul>
Had a call with customer and explained the behaviour and upon agree for closure proceeding for closure.
Also we will do follow up and make progress on <span style="font-size: 14px;">04815159 as this is handling by Indrajeet your Platform team, our Engineer is on top of it. We will fix that issue as well asap.</span>
<h2>References:</h2><ul><li><a href="https://knowledge.informatica.com/s/article/628183?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/628183?language=en_US</a></li></ul>

---

# Reading data from d365 finance and operations

**Case Number:** 4808455

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2025-03-29

**Description:**
I have a mapping to extract data from d365 (d365 finance and operations)  composite entity VendorsV2. This entity has 320625 records. and it has 299 fields and writing the data to a flat file.

The job is running very slow, I have tried using a default batch size 100, 1000, 4000, 10000, but never had a successful run. It extracts around 250K in 3-5 hours and then stalls there. 

Out of these 299 fields, I really need 13 fields only, so I created another mapping to write only these 13 fields, Page Size is 1000 and the new job completed in 6 hours.

1) MC_D365_FFL_SIEVO_VendorsV2- MCT will all fields writing to flat file
2) MC_D365_FFL_SIEVO_VendorsV2_testing2-  MCT with writing 13 fields to flat file
3) MC_D365_FFL_SIEVO_VendorsV2_testing_lessfields-  MCT with source having 13 fields, I removed the fields that are needed from the source.   

From the log I can see informatica is using this ODATA call for mapping 1  (MC_D365_FFL_SIEVO_VendorsV2)
https://s-dev-ukg.sandbox.operations.dynamics.com//data/VendorsV2?%24top=1000&cross-company=true


From the log I can see informatica is using this ODATA call for mapping 2  (MC_D365_FFL_SIEVO_VendorsV2_testing2)
https://s-dev-ukg.sandbox.operations.dynamics.com//data/VendorsV2?%24top=1000&%24skip=241000&cross-company=true.

My question is, is informatica reading all the fields irrespective of what is being mapped or it reads only the fields mapped? 

Attached the log file job with all fields

**Closing Notes:**
<ul><li>The issue was resolved by changing the source from D365 to Datalake.</li></ul>

---

# Date time localization issue in CDI taskflow

**Case Number:** 4798649

**Priority:** P3

**Environment:** PROD

**Created Date:** 2025-03-11

**Description:**
I need to capture job start and end durations in a CDI taskflow. Since fn:current-dateTime() returns the date time in UTC, I was looking for functions to convert it to US Eastern Time (Daylight OR Standard as applicable during the year) by providing it a timezone reference.

I've currently used fn:adjust-dateTime-to-timezone, however this function  only takes xs:dayTimeDuration as an argument, which must be set to a value representing the number of hours difference from UTC, for example -PT5H0M

The problem with the above usage is that since daylight savings started this past weekend, 9th March 2025, the difference in hours between UTC and Eastern time is now 4 hours, so the function no longer returns the correct US Eastern time. 

Is there a date time conversion function that accepts America/New_York as input and is able to accurately account for the daylights savings time changes twice a year?

**Closing Notes:**
<ul><li>It was advised to use the <code>util:format($temp.temp_UTC_Time, &quot;YYYY-MM-dd HH:mm:ss&quot;, &quot;America/New_York&quot;, &quot;US&quot;)</code> function for accurate conversion of date and time considering daylight savings.</li><li>A Knowledge Base article [<a href="https://knowledge.informatica.com/s/article/000197935?language=en_US%5D" target="_blank">https://knowledge.informatica.com/s/article/000197935?language=en_US]</a> was provided for further details on this method.</li><li>Additional reference link [<a href="https://www.iplocate.com/en/resources/timezones/timezone-profile/timezone/101%5D" target="_blank">https://www.iplocate.com/en/resources/timezones/timezone-profile/timezone/101]</a> was shared for various timezone formats.</li></ul>
<h2>References:</h2>
<ul><li><a href="https://knowledge.informatica.com/s/article/000197935?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/000197935?language=en_US</a></li></ul>

---

# Please enable connector Microsoft Excel

**Case Number:** 4795353

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2025-03-04

**Description:**
Hi team,

We have IDMC subscription model but still we don't have access connector Microsoft Excel  .Could you please check .It shows expired 

Org id - kDoSzQdObwUf3aZWGFLyIC

Thanks,
Inderjeet Singh

**Closing Notes:**
The <span style="font-size: 14px;">Microsoft Excel is part of IDMC bundle ,so we are removing the Microsoft Excel trial license from the connector tab.</span>


---

# Informatica Intelligent Cloud Services organization expiry notice

**Case Number:** 4791709

**Priority:** P2

**Environment:** PEPM

**Created Date:** 2025-02-25

**Description:**
Hi Team , 

Please extend Org expire date : 31/Dec/2025

Thanks,
Inderjeet Singh

**Closing Notes:**
Regarding the extension, you will have to reach out to your Account manger.
Account Manager: <a href="https://infa.lightning.force.com/lightning/r/0053f0000015HQQAA2/view" target="_blank">Jason Stefani</a> &lt; jstefani@informatica.com &gt;

---

# Unable to download IPU report with jar file

**Case Number:** 4784881

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2025-02-11

**Description:**
Hi Team,

I'm using below KB for downloading IPU report but its failing with error . Could you please help on this .
 KB https://knowledge.informatica.com/s/article/How-to-Trigger-IPU-Reports-Downloader-Tool?language=en_US

Please wait, we logging in.
Exception in thread "main" org.springframework.http.converter.HttpMessageConversionException: Type definition error: [simple type, class org.example.Modals.LoginResponse$UserGroup]; nested exception is com.fasterxml.jackson.databind.exc.InvalidDefinitionException: Cannot construct instance of `org.example.Modals.LoginResponse$UserGroup`: non-static inner classes like this can only by instantiated using default, no-argument constructor
 at [Source: (org.springframework.util.StreamUtils$NonClosingInputStream); line: 1, column: 765] (through reference chain: org.example.Modals.LoginResponse["usergroups"]->java.util.ArrayList[0])
        at org.springframework.http.converter.json.AbstractJackson2HttpMessageConverter.readJavaType(AbstractJackson2HttpMessageConverter.java:388)
        at org.springframework.http.converter.json.AbstractJackson2HttpMessageConverter.read(AbstractJackson2HttpMessageConverter.java:343)
        at org.springframework.web.client.HttpMessageConverterExtractor.extractData(HttpMessageConverterExtractor.java:105)
        at org.springframework.web.client.RestTemplate$ResponseEntityResponseExtractor.extractData(RestTemplate.java:1037)
        at org.springframework.web.client.RestTemplate$ResponseEntityResponseExtractor.extractData(RestTemplate.java:1020)
        at org.springframework.web.client.RestTemplate.doExecute(RestTemplate.java:778)
        at org.springframework.web.client.RestTemplate.execute(RestTemplate.java:711)
        at org.springframework.web.client.RestTemplate.exchange(RestTemplate.java:602)
        at Services.LoginAPI.loginCall(LoginAPI.java:67)
        at Services.AppStart.startProject(AppStart.java:71)
        at Services.AppStart.startProject(AppStart.java:75)
        at org.example.App.main(App.java:23)
Caused by: com.fasterxml.jackson.databind.exc.InvalidDefinitionException: Cannot construct instance of `org.example.Modals.LoginResponse$UserGroup`: non-static inner classes like this can only by instantiated using default, no-argument constructor
 at [Source: (org.springframework.util.StreamUtils$NonClosingInputStream); line: 1, column: 765] (through reference chain: org.example.Modals.LoginResponse["usergroups"]->java.util.ArrayList[0])
        at com.fasterxml.jackson.databind.exc.InvalidDefinitionException.from(InvalidDefinitionException.java:67)
        at com.fasterxml.jackson.databind.DeserializationContext.reportBadDefinition(DeserializationContext.java:1904)
        at com.fasterxml.jackson.databind.DatabindContext.reportBadDefinition(DatabindContext.java:400)
        at com.fasterxml.jackson.databind.DeserializationContext.handleMissingInstantiator(DeserializationContext.java:1344)
        at com.fasterxml.jackson.databind.deser.BeanDeserializerBase.deserializeFromObjectUsingNonDefault(BeanDeserializerBase.java:1412)
        at com.fasterxml.jackson.databind.deser.BeanDeserializer.deserializeFromObject(BeanDeserializer.java:351)
        at com.fasterxml.jackson.databind.deser.BeanDeserializer.deserialize(BeanDeserializer.java:184)
        at com.fasterxml.jackson.databind.deser.std.CollectionDeserializer._deserializeFromArray(CollectionDeserializer.java:355)
        at com.fasterxml.jackson.databind.deser.std.CollectionDeserializer.deserialize(CollectionDeserializer.java:244)
        at com.fasterxml.jackson.databind.deser.std.CollectionDeserializer.deserialize(CollectionDeserializer.java:28)
        at com.fasterxml.jackson.databind.deser.impl.MethodProperty.deserializeAndSet(MethodProperty.java:129)
        at com.fasterxml.jackson.databind.deser.BeanDeserializer.deserializeFromObject(BeanDeserializer.java:391)
        at com.fasterxml.jackson.databind.deser.BeanDeserializer.deserialize(BeanDeserializer.java:184)
        at com.fasterxml.jackson.databind.deser.DefaultDeserializationContext.readRootValue(DefaultDeserializationContext.java:323)
        at com.fasterxml.jackson.databind.ObjectMapper._readMapAndClose(ObjectMapper.java:4674)
        at com.fasterxml.jackson.databind.ObjectMapper.readValue(ObjectMapper.java:3682)
        at org.springframework.http.converter.json.AbstractJackson2HttpMessageConverter.readJavaType(AbstractJackson2HttpMessageConverter.java:380)
        ... 11 more

**Closing Notes:**
<h2>Problem Statement:</h2>
The customer was unable to download the IPU report using a jar file, encountering an error: <code>org.springframework.http.converter.HttpMessageConversionException</code> with a nested exception <code>com.fasterxml.jackson.databind.exc.InvalidDefinitionException</code>. This was related to the inability to construct an instance of <code>org.example.Modals.LoginResponse$UserGroup</code> due to it being a non-static inner class.
<h2>Root Cause:</h2>
The issue was identified as being related to the user group configuration in the login response, specifically involving non-static inner classes that require default, no-argument constructors for instantiation.
<h2>Resolution:</h2>
<ul><li>A new user was created and assigned the Admin role.</li><li>The newly created user credentials were used to log into the IPU report script.</li><li>Successfully logged in and downloaded the report.</li></ul>
<h2>References:</h2>
<ul><li><a href="https://knowledge.informatica.com/s/article/How-to-Trigger-IPU-Reports-Downloader-Tool?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/How-to-Trigger-IPU-Reports-Downloader-Tool?language=en_US</a></li></ul>

---

# Compatibility Check & Installation Steps for Databricks JDBC 2.6.40+

**Case Number:** 4783093

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2025-02-07

**Description:**
We are currently using Databricks JDBC version 2.6.38 and need to confirm its compatibility with Informatica before upgrading to 2.6.40 or later.
We are configuring an Informatica-to-Databricks connection using OAuth authentication, and our Databricks workspace is behind a private network (PrivateLink). As per Databricks Support, upgrading to JDBC 2.6.40.1071 is recommended since it resolves the issue where M2M authentication was not supported for PrivateLink workspaces in older versions.
Could you confirm whether Informatica supports Databricks JDBC 2.6.40+, and if any specific configurations are needed? Additionally, please provide guidance on the proper steps to install and update the JDBC driver in Informatica.

**Closing Notes:**
<strong>Steps Taken:</strong>
<ul><li>It was confirmed that the upgrade of the Databricks Delta JDBC driver to version 2.6.40.1071 is planned for May 2025.</li><li>A feature request has been raised (<strong>CCON-103250)</strong> regarding this issue.</li><li>The customer was advised to track JIRA <strong>CCON-103676</strong> for more details on future updates.</li></ul><h2>References:</h2><ul><li><a href="https://knowledge.informatica.com/s/article/000237723" target="_blank">https://knowledge.informatica.com/s/article/000237723</a></li></ul>
========================================
Once your case is successfully closed, you will receive an email titled “Spare a minute to <strong>share your feedback on Case: </strong><strong style="font-size: 14px;">04783093</strong><strong>.</strong>” We kindly invite you to rate your experience and share any feedback you may have.
Your input is incredibly valuable to us and plays a significant role in helping us improve our service and enhance customer satisfaction.<strong>The survey consists of just 5 brief questions and will take approximately 2 minutes of your time.</strong><strong>We truly appreciate your time and consideration, and thank you in advance for sharing your thoughts and continued trust with us.</strong>
========================================

---

# FileIo Connector

**Case Number:** 4782819

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2025-02-06

**Description:**
Hi,
I am working on a POC to copy the attachments from Salesforce to Google cloud storage, can you please enable FileIO connector in our Dev org kDoSzQdObwUf3aZWGFLyIC.

Thank you,

**Closing Notes:**
<h2>Problem Statement:</h2>
The customer was working on a proof of concept to copy attachments from Salesforce to Google Cloud Storage and requested the FileIO connector to be enabled in their Dev org. After enabling, they faced an issue where the secure agent was not showing up in the &#39;Runtime Environment&#39; dropdown while creating a new connection.
<h2>Resolution:</h2>
<ul><li>The FileIO connector was enabled for the customer&#39;s Dev org.</li><li>The customer resolved the issue themselves after reviewing provided resources and confirmed that the connector is now working fine.</li></ul>

---

# Enable Advanced Task Flow in our ORG

**Case Number:** 4778788

**Priority:** P2

**Environment:** PROD

**Created Date:** 2025-01-29

**Description:**
Hi Support Team

Can you enable Advanced Task flow in the oRG?

Org Name:	Kronos Incorporated Dev
Org Id:	kDoSzQdObwUf3aZWGFLyIC

**Closing Notes:**
The Advanced Taskflow is already included via the Intelligent Data Management Cloud edition.

---

# Pre-release testing regrading Library upgrades of JDK and Spring Boot

**Case Number:** 4778273

**Priority:** P3

**Environment:** PROD

**Created Date:** 2025-01-29

**Description:**
Hi Team

As part of feb release , below changes are happening . WIth this change do we need to test some specific testing in pre-release org .

The February 2025 release of Administrator includes the following changed behavior.
Library upgrades of JDK and Spring Boot
The Secure Agent and other components of Informatica Data Management Cloud have been upgraded to new versions of JDK and Spring Boot.

Thanks,
Inderjeet SIngh

**Closing Notes:**
<h2>Problem Statement:</h2>
The customer inquired about the need for specific pre-release testing due to library upgrades of JDK and Spring Boot as part of the February 2025 release of Administrator.
<h2>Resolution:</h2>
<ul><li>It was advised to check if critical jobs are running as expected.</li><li>Test if the runAJobCli utility is functioning correctly within your organization.</li><li>Case is being soft closed since there has been no response from the customer.</li></ul>

---

# Inquiry on Project Creation Limits in IICS

**Case Number:** 4773080

**Priority:** P3

**Environment:** PROD

**Created Date:** 2025-01-17

**Description:**
We would like to understand if there are any limits on the number of projects that can be created within IICS. Specifically, since source control can be managed at the project level, we are considering creating and managing over 200 projects independently through Git.

Could you please advise if there are any technical or performance implications of creating this many projects in IICS? Additionally, are there any best practices or considerations we should keep in mind for this use case?

Also, is there any option to have separate source control on folder level?

Looking forward to your insights.

**Closing Notes:**
<h2>Problem Statement:</h2>
Inquiry on Project Creation Limits in IICS. The customer wanted to understand if there are any limits on the number of projects that can be created within IICS, and if there are any technical or performance implications of creating over 200 projects independently through Git. Additionally, they inquired about the possibility of having separate source control at the folder level.
<h2>Resolution:</h2>
<ul><li>There are no restrictions when creating projects using the IICS UI.</li><li>When using Informatica Intelligent Cloud Services REST API, a maximum of 500 projects can be created.</li><li>No performance impact due to multiple projects in an Org; multiple jobs from different projects can run simultaneously.</li><li>The number of jobs that can be triggered depends on the <code>maxDTMProcesses</code> setting. By default, a Secure Agent schedules only two mapping tasks for execution at a time; additional tasks are queued.</li><li>Adjust <code>maxDTMProcesses</code> based on requirements to avoid underutilization of Secure Agent machine&#39;s capacity.</li></ul>
The issue was resolved by providing relevant documentation and best practices:
<ol><li><a href="https://docs.informatica.com/cloud-common-services/administrator/current-version/rest-api-reference/platform-rest-api-version-3-resources/projects-and-folders/creating-a-project.html" target="_blank">Creating a Project</a></li><li><a href="https://knowledge.informatica.com/s/article/000222332?language=en_US" target="_blank">Configuring project-level source control</a></li><li><a href="https://knowledge.informatica.com/s/article/000203471?language=en_US" target="_blank">Secure Agent Best Practices and Tuning Guidelines</a></li><li><a href="https://docs.informatica.com/integration-cloud/data-integration/h2l/1515-secure-agent-best-practices-and-tuning-guidelines/secure-agent-best-practices-and-tuning-guidelines/tuning-the-data-integration-server/maxdtmprocesses-custom-property.html" target="_blank">Tuning maxDTMProcesses Custom Property</a></li></ol>
<h2>References:</h2>
<ul><li><a href="https://knowledge.informatica.com/s/article/000203471?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/000203471?language=en_US</a></li><li><a href="https://docs.informatica.com/integration-cloud/data-integration/h2l/1515-secure-agent-best-practices-and-tuning-guidelines/secure-agent-best-practices-and-tuning-guidelines/tuning-the-data-integration-server/maxdtmprocesses-custom-property.html" target="_blank">https://docs.informatica.com/integration-cloud/data-integration/h2l/1515-secure-agent-best-practices-and-tuning-guidelines/secure-agent-best-practices-and-tuning-guidelines/tuning-the-data-integration-server/maxdtmprocesses-custom-property.html</a></li><li><a href="https://knowledge.informatica.com/s/article/000222332?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/000222332?language=en_US</a></li><li><a href="https://docs.informatica.com/cloud-common-services/administrator/current-version/rest-api-reference/platform-rest-api-version-3-resources/projects-and-folders/creating-a-project.html" target="_blank">https://docs.informatica.com/cloud-common-services/administrator/current-version/rest-api-reference/platform-rest-api-version-3-resources/projects-and-folders/creating-a-project.html</a></li></ul>

---

# Hierarchy builder write to file option is not generating file

**Case Number:** 4769449

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2025-01-09

**Description:**
Hi Team,

We have a requirement where our integration can generate an XML file which can be greater than 100 MB. For such scenario, we are "write to file" option in Hierarchy builder to directly write the data to a file on server.

However, we have observed that sometimes it does not generate the file which cause the integration to fail. Requesting your help to look into this issue.

**Closing Notes:**
<h2>Problem Statement:</h2>The &#39;write to file&#39; option in Hierarchy Builder is not consistently generating the XML file, causing subsequent integration steps to fail with an error message indicating that the file does not exist.<h2>Root Cause:</h2>The issue appears to be intermittent and related to timing conflicts between the Hierarchy Builder task and the command task that renames the generated file. Specifically, if a new instance of Hierarchy Builder starts before the previous rename command completes, it can cause a failure.<h2>Resolution:</h2><ul><li>Implemented a retry logic in taskflow which retries mapping tasks upon failure.</li><li>Added a &#39;sleep 15&#39; seconds command in the script to ensure sufficient time for file operations.</li><li>Suggested enabling debug mode (set -x) in scripts for further analysis.</li><li>Recommended working with UNIX team to capture commands and identify delays or conflicts.</li><li>Also suggested renaming the hierarchyBuilder generated file to a different name in the post-session command or can we copy to some other directory and we can use the copied file to process in the command task.</li></ul>
<img src="/servlet/rtaImage?eid=500VM00000SMjO9&amp;feoid=00N3f000000Jhqg&amp;refid=0EMVM00000EpE0t"></img>
Note:We haven&#39;t heard from you since 20 Jan, 2025 on this case. Assuming the provided solution worked and due to Case inactivity, this case is now closed. You can re-open this case at any time to continue to verify the issue.

---

# Developer role user not able to see  blackout message under schedules

**Case Number:** 4768816

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2025-01-08

**Description:**
Hi Team ,

Developer role users are  not able to see blackout message under schedules  .Developer role has read permission on schedule blackout privilege . Could you please check this .

Attach screenshot for reference 

Thanks,
Inderjeet Singh

**Closing Notes:**
<h2>Problem Statement:</h2>
Developer role users are not able to see the blackout message under schedules despite having read permission on schedule blackout privilege.
<h2>Resolution:</h2>
<ul><li>The issue was replicated in-house and a bug was raised to address it.</li><li>Bug Number: POP-64783</li><li>The status of the bug can be tracked on the Network Portal: <a href="https://network.informatica.com" target="_blank">https://network.informatica.com/s/change-request</a></li><li>Case is being closed as per customer&#39;s request.</li></ul>

---

# IICS not parsing custom SOQL results properly resulting in duplicates

**Case Number:** 4747768

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-11-14

**Description:**
We have a SOQL query that was returning only 3 rows in worbench/inspector but iics is returning 6 rows for the same SOQL query.

**Closing Notes:**
<h2>Root Cause:</h2>The issue occurs when the SOQL source involves relationships (self-join). This has been identified as a design limitation of the current SOQL parser.<h2>
</h2><h2>Resolution:</h2><ul><li>It was advised to use a Multi-object source or filter/joiner transformations as a workaround.</li><li>The joiner transformation returns the expected set of results.</li><li>Informatica has decided not to proceed with fixing this issue due to potential regressions from redesigning the SOQL parser.</li><li>Case closed upon customer&#39;s request.</li></ul>

---

# Azure Synapse connector query failing

**Case Number:** 4747157

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-11-13

**Description:**
Hi Team,
We are using "Microsoft Azure Synapse SQL" and executing the query but mapping is failing due to error: 

[ERROR] Exception: The query references an object that is not supported in distributed processing mode.

**Closing Notes:**
Hi Team,
Thank you for confirming the case closure. Please feel free to reach out to us in case of any issues/queries.
<h2><strong>Problem Statement:</strong></h2>An issue with the Azure Synapse connector where the query failed due to an error: &#39;[ERROR] Exception: The query references an object that is not supported in distributed processing mode.&#39;
<h2>Root Cause:</h2>The issue was caused by the use of &#39;ORDER BY&#39; in a CETAS (CREATE EXTERNAL TABLE AS SELECT) query, which is not supported by the serverless Azure Synapse SQL.
<h2>Resolution:</h2>The issue was resolved after removing the &#39;ORDER BY&#39; from the CETAS query in the mapping.
Regards,Nithiesh Balasundaram.

---

# CDI mapping failing after upgrade

**Case Number:** 4734027

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-10-16

**Description:**
Hi team,
Process_Schoox_Qualtrix_Integration has been been failing since Monday. It is calling the mapping task mt_fl_Schoox_iHUB_ClassRoster which is failing due to below error. We tried to ran the same mapping in Dev and it is running fine. 

Operation failed: Object Class_Roster.txt is not valid: java.rmi.RemoteException: Maximum column length of 100,000 exceeded in column 0 in record 0. Set the SafetySwitch property to false if you're expecting column lengths greater than 100,000 characters to avoid this error.; nested exception is: com.informatica.saas.common.exception.SaasException: Maximum column length of 100,000 exceeded in column 0 in record 0. Set the SafetySwitch property to false if you're expecting column lengths greater than 100,000 characters to avoid this error...

**Closing Notes:**
<h2>Resolution:</h2><ul><li>As a workaround, tried running the mapping with only one file containing in the file list</li><li>After successfully processing this single file, all files were processed without errors.</li></ul>To find the RCA for this issue it is required to share the source files, since you have mentioned that the source files are sensitive. Unfortunately without the source files, we will not able to able to provide an RCA on this.


---

# Need license for Microsoft Azure Synapse SQL connector in all ORGs

**Case Number:** 4724049

**Priority:** P2

**Environment:** PROD

**Created Date:** 2024-09-24

**Description:**
Need to enable license for Microsoft Azure Synapse SQL connector in all ORGs. Please advise the process and the quote for the same.

**Closing Notes:**
The connector has been provisioned on the org <span style="font-size: 14px;">1PvDLigbbUMlt6GfKWsb4C.</span>

---

# Please add trial version for Microsoft Azure Synapse SQL connector in

**Case Number:** 4717053

**Priority:** P1

**Environment:** Unknown

**Created Date:** 2024-09-10

**Description:**
Please enable trial version for Microsoft Azure Synapse SQL connector in Dev Org.

We need to replicate some issue as per Informatica Support.

**Closing Notes:**
<span style="font-size: 13.3333px; font-family: Arial, sans-serif;">Thanks for your request. Shipping Support is not authorized to issue Trial/Temporary/POC license keys or extension or enablement via Customer request. Please contact your Sales Rep / CSM /to obtain any Trial/Temporary/POC license keys or extension or enablement.</span>

---

# Business service throws java.lang.NullPointerException while consuming WSConsumer connection

**Case Number:** 4716370

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-09-09

**Description:**
We have created a WSConsumer connection to connector OpenAir via web service call in Data Integration. While saving the Business service, it throws java.lang.NullPointerException when we are trying to perform the "Read" Operation. Please check on this issue. Attaching the supported screenshots.

**Closing Notes:**
<h2>Problem Statement:</h2>
Business service throws java.lang.NullPointerException while consuming WSConsumer connection. The issue occurs when performing the &#39;Read&#39; operation using a WSConsumer connection to OpenAir via web service call in Data Integration.
<h2>Root Cause:</h2>
For the provided WSDL, there is no schema defined for the SOAP encoding namespace (&quot;<a href="http://schemas.xmlsoap.org/soap/encoding/" target="_blank">http://schemas.xmlsoap.org/soap/encoding/</a>&quot;), which is causing a NullPointerException (NPE).
<h2>Resolution:</h2>
<ul><li>Define a schema for the SOAP encoding namespace.</li><li>Add this line to the WSDL: <code>schemaLocation=&quot;file:////root/sudhir/SRC/soapEncoding.xsd&quot;</code>.</li><li>Refer to attached files for reference: <a href="https://infajira.informatica.com/secure/attachment/2110589/2110589_soapEncoding.xsd" target="_blank">soapEncoding.xsd</a> and <a href="https://infajira.informatica.com/secure/attachment/2110588/2110588_Working_OpenAir_wsdl_file.xml" target="_blank">Working_OpenAir_wsdl_file.xml</a>.</li></ul>
Case is being soft closed since there has been no response from the customer.

---

# Connection test taking long time after ODBC driver upgrade

**Case Number:** 4713983

**Priority:** P3

**Environment:** PRE-RELEASE

**Created Date:** 2024-09-03

**Description:**
Hi Team,

We recently upgraded MS ODBC driver to 17.10 on secure agent after this test connection taking long time and mapping is in starting state only.

Same connection is working fine ODBC version 13.1 .We need to upgrade the drive because RHEL version 8.10 does not support ODBC version 13.1 

 Could you please check this .

Connection name - IICS_azure_datalake 

Tested connection from outside Informatica and working fine .

[infoadm@dap-iics ~]$ isql -v azure_dataverse  sql_svcIICSDev_User '*********'
+---------------------------------------+
| Connected!                            |
|                                       |
| sql-statement                         |
| help [tablename]                      |
| echo [string]                         |
| quit                                  |
|                                       |
+---------------------------------------+
SQL>


Thanks,
Inderjeet Singh

**Closing Notes:**
<h2>Root Cause:</h2>The issue appears to be related to the compatibility or performance of the upgraded ODBC driver when connecting to the Azure Synapse serverless pool.<h2>Resolution:</h2>It was advised to use a different driver manager and test with both DD and Unix ODBC 2.3.0 drivers for improved performance. Additionally, it was recommended to utilize the native SQL Server Synapse connector instead of ODBC for connecting to the Serverless SQL pool.<h2>References:</h2><ul><li><a href="https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/microsoft-azure-synapse-sql-connector/connections-for-microsoft-azure-synapse-sql/prerequisites/serverless-sql-pool.html" target="_blank">https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/microsoft-azure-synapse-sql-connector/connections-for-microsoft-azure-synapse-sql/prerequisites/serverless-sql-pool.html</a></li></ul>Regards,Santhoshini

---

# Advanced task flow run status data

**Case Number:** 4712204

**Priority:** P3

**Environment:** QA

**Created Date:** 2024-08-29

**Description:**
Hi Team,

We want to build report for capturing Advanced task flow run status and associated child mapping config run status .  Please let us know how can we read data parent child relation from data return from below API or nay other way we can associate this 

https://use4.dm-us.informaticacloud.com/active-bpel/services/tf/status

Thanks,
Inderjeet Singh

**Closing Notes:**
<h2>Problem Statement:</h2>
The customer is seeking guidance on how to extract parent and child information from the API response of the task flow run status data, specifically from the provided API link.
<h2>Root Cause:</h2>
NA
<h2>Resolution:</h2>
It was advised to use the CAI service connector with Xqueries configured in the output fields to extract field values from the API response. Additionally, for retrieving more than 50 records, it was suggested to implement pagination with offset values.
<h2>References:</h2>
<ul><li><a href="https://knowledge.informatica.com/s/articlepreview?c__number=000229442&amp;language=en_US" target="_blank">https://knowledge.informatica.com/s/articlepreview?c__number=000229442&amp;language=en_US</a></li><li><a href="https://docs.informatica.com/integration-cloud/cloud-data-integration/current-version/taskflows/taskflows/monitoring-taskflow-status-with-the-status-resource.html" target="_blank">https://docs.informatica.com/integration-cloud/cloud-data-integration/current-version/taskflows/taskflows/monitoring-taskflow-status-with-the-status-resource.html</a></li></ul>

---

# CDI mapping not reading data intermittently

**Case Number:** 4711373

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-08-28

**Description:**
Hi Team,

We have mapping config which pull the data from MS Dataverse via SQL server connection We observed that some time in mapping source qualifier is returning zero records but on re run  completed with records .
Mapping name -  MC_D365_ETLXREF_RELEASEDPRODUCTITEMGRP

Attached log in verbose mode .

Thanks,
Inderjeet Singh

**Closing Notes:**
<h2>Problem Statement:</h2>Our customer encountered a sporadic issue where their Cloud Data Integration (CDI) mapping was not consistently retrieving data. The mapping configuration involved pulling data from Microsoft Dataverse through a SQL Server connection. However, there were instances when the mapping source qualifier reported no records, yet upon retry, the process successfully returned data. This inconsistency occurred during the execution of the mapping named MC_D365_ETLXREF_RELEASEDPRODUCTITEMGRP.<h2>Resolution:</h2>A solution was proposed to switch from MySQL to ODBC for connecting to Dataverse. Additionally, it was suggested to transition from the current SQL Server connection to a dedicated instance running SQL Server instead. These recommendations aim to address the inconsistencies experienced while working with the CDI mapping.Also customer confirmed that the issue is not with the dataverse we are marking this case for closure.<h2>References:</h2>N/A

---

# IICS Hierarchy Builder transfer creating junk characters

**Case Number:** 4708115

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-08-21

**Description:**
We are generating an XML file using the Hierarchy Builder transformation. However, some fields contain special characters that are being converted into garbled text by the Hierarchy Builder.

By enabling verbose logs, we confirmed that the Hierarchy Builder transforms special characters into junk characters. To address this issue, we referred to the following Knowledge Base articles and implemented a custom configuration by setting the INFA_CODEPAGENAME to UTF-8:

https://knowledge.informatica.com/s/article/000210168?language=en_US
https://knowledge.informatica.com/s/article/How-to-set-INFACODEPAGENAME-in-IICS?language=en_US
https://knowledge.informatica.com/s/article/509499?language=en_US
With this adjustment, the data now appears correctly in the XML file. However, since this is a change at the agent level, we would like to understand the potential impacts of this modification.

**Closing Notes:**
The issue has been resolved by adding the INFA_CODEPAGENAME=UTF-8.Also the provided below information related to the customer query.Case closure confirmed.
Please find the below updates respect to the IICS server codepage that generally we see in the mapping task log.
<span style="font-size: 11pt; font-family: Calibri;">&quot;When we log in to our operating system, a specific locale is loaded for the session you&#39;ve just established.</span>
<span style="font-size: 11pt; font-family: Calibri;">This is especially true on a UNIX platform, where each process/terminal can set its own locale. The locale is defined by the LANG &amp; LC_ALL environment variables on Unix.</span>
<span style="font-size: 11pt; font-family: Calibri;">It&#39;s a little more complicated on Windows, though. The locale is by default set to the language settings set on the machine. Here you always have two types of code pages active at the same time, only for legacy applications that do not support Unicode:</span><ul><li style="text-align: justify;"><span style="font-size: 11pt; font-family: Calibri;">OEMCP (OEM Code Page): </span>This code page is primarily relevant for console applications running in a command prompt or terminal window<span style="font-size: 11pt; font-family: Calibri;"> (For Example, MS/DOS console applications)</span></li><li style="text-align: justify;"><span style="font-size: 11pt; font-family: Calibri;">ACP (ANSI Code Page): For GUI applications</span></li></ul><strong style="font-size: 11pt; font-family: Calibri;">NOTE 1</strong><span style="font-size: 11pt; font-family: Calibri;">ACP and OEMCP are determined by the legacy setting named &quot;language for non-Unicode programs&quot; (fka &quot;system locale&quot;).</span>
<span style="font-size: 11pt; font-family: Calibri;">Your OS session&#39;s locale settings determine the following aspects of the above mentioned - and others - Informatica clients:</span><ul><li style="text-align: justify;"><span style="font-size: 11pt; font-family: Calibri;">The language of the user interface (i.e. keyboard input, output to the screen)</span></li><li style="text-align: justify;"><span style="font-size: 11pt; font-family: Calibri;">The globalization behavior</span></li></ul><span style="font-size: 11pt; font-family: Calibri;">Since the</span><em style="font-size: 11pt; font-family: Calibri;"> </em><span style="font-size: 11pt; font-family: Calibri;">code page must be compatible respectively with the IICS Run time code pages, you may be in trouble if your session&#39;s locale is not compatible with the IICS code page and that is the reason for using INFA_CODEPAGE to make it compatible.</span>



---

# Job failing in UAT

**Case Number:** 4707536

**Priority:** P3

**Environment:** UAT

**Created Date:** 2024-08-20

**Description:**
Hi Team,

In UAT org , jobs are running longer and some jobs are starting state .

Could you please help us to trouble shoo this .

Thanks,
Inderjeet Singh

**Closing Notes:**
Customer confirmed the case is not required .

---

# Reopen  Case 04681011

**Case Number:** 4706357

**Priority:** P3

**Environment:** QA

**Created Date:** 2024-08-16

**Description:**
After adding multi subnet failover .we are still observing job is long running .

Attached logs

**Closing Notes:**
<h2>Problem Statement:</h2>The customer reported that after adding multi-subnet failover, jobs are still running long. The issue was accompanied by logs and an error message indicating ongoing performance concerns.<h2>Root Cause:</h2>This is a product limitation, as the current version does not support custom properties or workarounds for handling SQL server failover effectively.<h2>Resolution:</h2>It was advised to track the feature request (CCON-100645) for future updates regarding this limitation. For immediate concerns, it is recommended to monitor job 
Regards,Santhoshini

---

# Query invalid issue ODBC connection

**Case Number:** 4703921

**Priority:** P3

**Environment:** NA

**Created Date:** 2024-08-12

**Description:**
Hi Team,

For dataverse , Informatica team  (case 04698958) suggested to use ODBC connection . After using we are seeing different while creating mapping  SQL validate in Source transformation intermittently failing 
 
error message - ‘output does not contain any columns’  .Could you please help us to troubleshoot .




Thanks,
Inderjeet Singh

**Closing Notes:**
<h2>No Response from the customer.</h2><h2>Problem Statement:</h2>The customer faced intermittent failures while creating mappings using an ODBC connection for Dataverse, specifically receiving the error message &#39;output does not contain any columns&#39;. This issue was reported under case 04698958.<h2>Root Cause:</h2>The issue was related to the use of an unsupported SQL Server connector for Azure Synapse. The R&amp;D team confirmed that when connecting to a Synapse endpoint, the Microsoft Azure Synapse SQL connector should be used instead of the SQL Server connector.<h2>Resolution:</h2>Customer is connecting Dataverse SQL server, As we don&#39;t support with native connector suggested to install Microsoft drivers.Customer has created the ODBC connection and created the mapping Intermittently session is failing with below error READER_1_1_1&gt; CMN_1761 [2024-08-21 01:05:04.770] Timestamp Event: [Wed Aug 21 01:05:04 2024] READER_1_1_1&gt; RR_4035 [2024-08-21 01:05:04.770] SQL Error [ FnName: Fetch Optimize -- [Microsoft][ODBC Driver 13 for SQL Server]Communication link failure FnName: Fetch Optimize -- [Microsoft][ODBC Driver 13 for SQL Server]TCP Provider: Error code 0x2746 This issue is happening for the mapping which is running for more than 2 min ( this time is also randomn, sometimes its has failed around 2 min 50 sec, sometimes 3 min 5 sec). Requested customer to heck if there are any timeout set at the DB, they have confirmed that there are no timeouts. Two new client settings exposed as connection string keywords: ConnectRetryCount and ConnectRetryInterval are used to control the reconnect behavior.<span style="font-family: Symbol;">·</span><span style="font-size: 7pt;">      </span><strong>ConnectRetryCount</strong> controls the amount of reconnection attempts the client will try upon after identifying an idle connection failure. Its valid values range from 0 to 255. The maximum value is enforced to ensure that the client driver does not retry forever. It’s default is set to 1. It’s also important to note that a <strong>ConnectRetryCount</strong> of 0 (zero) means do not attempt to reconnect, giving the option to disable connection resiliency. In this case, ConnectRetryInterval is ignored;<span style="font-family: Symbol;">·</span><span style="font-size: 7pt;">      </span><strong>ConnectRetryInterval</strong> adds a wait time between each ConnectRetryCount attempt. Its range is from 1 (default) to 60 seconds and it’s applied <strong>after</strong> the first reconnection attempt:<span style="font-family: Symbol;">·</span><span style="font-size: 7pt;">      </span>When a broken connection is detected, the client immediately attempts to reconnect (this is the first reconnection attempt and only occurs if ConnectRetryCount &gt; 0);<span style="font-family: Symbol;">·</span><span style="font-size: 7pt;">      </span>If the first reconnection attempt fails, and ConnectRetryCount &gt; 1, then the client waits ConnectRetryInterval in order to try the second and subsequent reconnection attemptsAs per the document it is recommended to use the MS Azure Synapse SQL connector<a href="https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/microsoft-azure-synapse-sql-connector/connections-for-microsoft-azure-synapse-sql/prerequisites.html" target="_blank">https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/microsoft-azure-synapse-sql-connector/connections-for-microsoft-azure-synapse-sql/prerequisites.html</a>The issue is resolved after using the Microsoft Azure SQL synapse.
Also, <span style="font-size: 14px;">Below is the suggestion from the R&amp;D team on this</span><span style="font-size: 14px;">&quot;If the endpoint is Synpase then you need to use Azure Synapse connection, we can not use SQL Server connector for Synapse endpoint.&quot;</span>
<h2>References:</h2><ul><li><a href="https://knowledge.informatica.com/s/article/519867?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/519867?language=en_US</a></li><li><a href="https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/microsoft-azure-synapse-sql-connector/connections-for-microsoft-azure-synapse-sql/prerequisites.html" target="_blank">https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/microsoft-azure-synapse-sql-connector/connections-for-microsoft-azure-synapse-sql/prerequisites.html</a></li><li><a href="https://knowledge.informatica.com/s/article/HOW-TO-Enable-snoop-logging-for-Oracle-SQL-Server-data-direct-ODBC-drivers?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/HOW-TO-Enable-snoop-logging-for-Oracle-SQL-Server-data-direct-ODBC-drivers?language=en_US</a></li><li><a href="https://knowledge.informatica.com/s/article/524247?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/524247?language=en_US</a></li><li><a href="https://knowledge.informatica.com/s/article/HOW-TO-July-2024-Major-Release-Rolling-back-the-SQL-Server-or-Oracle-drivers?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/HOW-TO-July-2024-Major-Release-Rolling-back-the-SQL-Server-or-Oracle-drivers?language=en_US</a></li><li><a href="https://knowledge.informatica.com/s/article/FAQ-What-are-the-supported-application-versions-for-relational-NoSQL-and-real-time-connectors-and-supported-distribution-versions-for-big-data-connectors-in-IICS-Cloud-Data-Integration?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/FAQ-What-are-the-supported-application-versions-for-relational-NoSQL-and-real-time-connectors-and-supported-distribution-versions-for-big-data-connectors-in-IICS-Cloud-Data-Integration?language=en_US</a></li><li><a href="https://knowledge.informatica.com/s/article/000204512?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/000204512?language=en_US</a></li></ul>

---

# Mapping crashed with error FATAL ERROR : Signal Received: SIGSEGV (11)

**Case Number:** 4700219

**Priority:** P2

**Environment:** PROD

**Created Date:** 2024-08-02

**Description:**
Hi team,

We have mapping suddenly failing with error - FATAL ERROR : Signal Received: SIGSEGV (11)

this was running fine .  On crash ,i could not find core file .

Maping name - MC_SFDC_OEBS_BILLINGS-290175

Please call +91-8105259235

Thanks,
Inderjeet Singh

**Closing Notes:**
<h2>Problem Statement:</h2>A customer has reported an unexpected failure of their mapping operation, accompanied by the error message &quot;SIGSEGV (11)&quot;. Despite attempts to locate a core file, none were found. The mapping task in question is named &quot;MC_SFDC_OEBS_BILLINGS-290175&quot;.<h2>Root Cause:</h2>Upon investigation, it appears that the root cause of the issue lies within the Sorter Transformation [lkp_orderitem_SBQQ__OrderedQuantity_c{{SRT}}]. This transformation necessitated a 2-pass sort procedure, which resulted in the observed error.<h2>Resolution:</h2>To address this issue, several potential solutions were proposed. Firstly, splitting the records into Srt_Invoice_lines allowed the job to complete successfully. Secondly, adjusting the DTM (Data Transformation Manager) buffer size at MCT (Mapping Configuration Task) from 1GB to 4GB did not rectify the situation. However, setting the cache size to 148 MB or higher for 1-pass in-memory sort seemed to alleviate the problem temporarily. Lastly, the customer was advised to manually input a larger sort cache size of 300MB as per the session log. 

---

# CDI mapping not reading data intermittently

**Case Number:** 4698958

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-07-31

**Description:**
Hi Team,

We have mapping config which pull the data from MS Dataverse via SQL server connection We observed that some time in mapping source qualifier is returning zero records but on re run  completed with records .
Mapping name -  MC_D365_ETLXREF_RELEASEDPRODUCTITEMGRP

Attached log in verbose mode .

Thanks,
Inderjeet Singh

**Closing Notes:**
<h2><span style="font-size: 14px;">No Response from the customer</span></h2><h2>Problem Statement:</h2>Our customer has brought to our attention an inconsistency they&#39;ve noticed when running a Cloud Data Integration (CDI) mapping. The mapping, named MC_D365_ETLXREF_RELEASEDPRODUCTITEMGRP, occasionally fails to retrieve data from MS Dataverse via a SQL server connection. This issue seems sporadic, with the mapping source qualifier sometimes reporting zero records before successfully completing the task upon retry.<h2>Resolution:</h2>To address this issue, it was suggested to the customer to attempt to create a connection using either ODBC/JDBC for the same endpoint (MS Dataverse). However, due to various reasons such as non-responsiveness over phone calls, the case remains open for further assistance.<h2>
</h2>

---

# OpenAir Native connector API limits Usage

**Case Number:** 4693405

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-07-19

**Description:**
Hi Team,

We are connecting to OpenAir via Informatica OpenAir native connector, recently we faced that the OpenAir API daily limits are exhausted for us.So, we want to understand the following things regarding OpenAir connector..
	
1. How Informatica OpenAir native connector works and make use of API calls at backend in different transformations like Source, Target and Lookup?
	
2. The current batch size is set to 200 at OpenAir connection level, How this batch size will affect the OpenAir API limits?

Thanks

**Closing Notes:**
<h2><span style="font-size: 14px;">Root Cause:</span></h2><span style="font-size: 14px;">Upon investigation, it was determined that the root cause of the issue was a malfunction within the system settings. Specifically, the &quot;Connection Retry Attempts&quot; parameter was configured incorrectly, leading to over 80,000 retries. Despite being set to three attempts, the system continued to try logging out approximately 89,000 times, contributing to an escalating API call count once the API limit had been surpassed.</span><h2><span style="font-size: 14px;">Resolution:</span></h2><span style="font-size: 14px;">To rectify this situation, it was recommended to adjust the &quot;Connection Retry Attempts&quot; parameter. However, upon verification of the application code and configuration, it was discovered that the issue originated from a misconfiguration on the UI. A bug report (CCON-100034) was subsequently filed to address this issue. Customers were advised to monitor the progress of the bug through the network portal.</span><h2>
</h2>

---

# Invalid encoding of non-xml characters during target transformation to XML flat file

**Case Number:** 4690352

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-07-12

**Description:**
This is the invoice notes from Salesforce: Notes from Salesforce: ORDER NOTES: UKG Launch is based on the Launch Quantity of 220 Time Employees. In the event that the number of Customer’s employees exceeds 110% of the Launch Quantity herein as of the applicable Subscription Service live date, then Customer agrees to pay UKG $100.00 per each additional employee. For clarification purposes, this additional Launch fee if applicable shall only be charged to Customer as of the applicable Application live date and Customer shall not be charged for any additional Launch fees subsequent to that date.    Time Employees are defined as persons active or setup as a user of UKG Pro Time and Scheduling application at any time during a given month.    The Subscription Fees for the applicable monthly Minimum Quantities are due quarterly and invoiced (30) days in advance of the quarter. To reconcile the actual employee counts, promptly following the end of each quarter term starting from the Billing Start Date, UKG will invoice Customer for the actual number of employees in each month of the previous quarter term that exceed the Monthly Minimum Quantity.   The monthly subscription amount (number of employees multiplied by the applicable Subscription Fee) may increase or decrease if the number of employees increases or decreases, but in no event shall the monthly Subscription Fee be calculated on less than the Monthly Minimum Quantity above.   After the Initial Term, the Subscription Fee shall increase per annum by the Uplift amount set forth above. GENERAL TERMS: This Order is subject to and governed by the terms and conditions of UKG’s Master Services Agreement (“Agreement”) located at: www.ukg.com/msa   All versions of the Master Services Agreement, including the version effective as of the Effective Date of this Order and prior versions, can be found at: www.ukg.com/global-msas   Equipment sold (or rented) to Customer under this Order, and any related Equipment Support Services, shall be further subject to and governed by the terms and conditions set forth in the Equipment Addendum located at: www.ukg.com/equipment-addendum   All versions of the Equipment Addendums, including the version effective as of the Effective Date of this Order and prior versions, can be found at: https://www.ukg.com/global-equipment-addendums   UKG will provide the Services in accordance with the Services Descriptions and Statements of Work located at: www.ukg.com/services-descriptions   UKG will provide the Support Services in accordance with the UKG Support Policy located at: www.ukg.com/saas-support-policies-and-services   Customer’s use of the Subscription Services is further subject to the Acceptable Use Policy located at: www.ukg.com/acceptable-use-policy   All Customer Data (as defined in the Agreement) will be secured and protected as set forth in the Technical and Organizational Measures of UKG’s Data Processing Addendum. Any personal data provided to UKG through the Subscription Services will be processed in accordance with UKG’s Data Processing Addendum located at: www.ukg.com/ukg-unified-dpa

and attached is the XML file generated.

**Closing Notes:**

<span style="font-size: 16px;">I&#39;ve tested the same on my end and I&#39;m able to get the data as it is.</span>
<span style="font-size: 16px;">Source XML:</span><span style="font-size: 16px;"><img src="/servlet/rtaImage?eid=500VM00000EwBSw&amp;feoid=00N3f000000Jhqg&amp;refid=0EMVM000008GoQr"></img></span><span style="font-size: 16px;">Target flat file:</span><span style="font-size: 16px;"><img src="/servlet/rtaImage?eid=500VM00000EwBSw&amp;feoid=00N3f000000Jhqg&amp;refid=0EMVM000008GoU5"></img></span>
<span style="font-size: 16px;">Could you please check and confirm the below points?</span><ul><li style="text-align: justify;"><span style="font-size: 16px;">Are you using an XML connector to read the XML source?</span></li><li style="text-align: justify;"><span style="font-size: 16px;">What is the target connection that you are using? in that connection have you defined the code page as UTF-8?</span></li><li style="text-align: justify;"><span style="font-size: 16px;">What is the server code page value?</span></li></ul><span style="font-size: 16px;">Please run your mapping task in verbose mode with the same sample file which you have shared and share the session log?</span>
<span style="font-size: 16px;">You can reopen the same case if you hit an issue even after following above steps. So that we can take it forward.</span><h2>
</h2>

---

# Atlassian Jira Cloud CDI Connector License

**Case Number:** 4687465

**Priority:** P1

**Environment:** PROD

**Created Date:** 2024-07-08

**Description:**
Hi Team,

Could you please enable Subscription license for Atlassian Jira Cloud CDI Connector for below orgs. Currently it is showing as trial license. Thanks.

1PvDLigbbUMlt6GfKWsb4C
5mSeGwC5wLNftiAWL1ddup
1P2DhYcNZRfbIr1qDvuSkg
kDoSzQdObwUf3aZWGFLyIC

Thanks,
Naveed Shaik

**Closing Notes:**
Kindly check and confirm now whether <span style="font-size: 14px;">Jira Cloud is visible in every other orgs.</span>


---

# OpenAir Native connector API limits Usage

**Case Number:** 4686900

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-07-05

**Description:**
Hi Team,

We are connecting to OpenAir via Informatica OpenAir native connector, recently we faced that the OpenAir API daily limits are exhausted for us.So, we want to understand the following things regarding OpenAir connector..
	
1. How Informatica OpenAir native connector works and make use of API calls at backend in different transformations like Source, Target and Lookup?
	
2. The current batch size is set to 200 at OpenAir connection level, How this batch size will affect the OpenAir API limits?

Thanks

**Closing Notes:**
<h2>Root Cause:</h2>Upon investigation, it was determined that the root cause of the issue was the exhaustion of the daily API limit. This led to the failure of certain tasks.<h2>Resolution:</h2>To address this issue, the customer was guided to augment the API limit from their endpoint. Following these adjustments, all operations resumed without any complications. However, the customer continues to seek more detailed insights into how the OpenAir connector functions, particularly in relation to its API calls.Since we didn&#39;t get the requested log. Please reopen the case once you have the logs available.<h2>
</h2>

---

# Unable to find standard/system ISSUE field in CDI Jira Cloud Connector source field mapping

**Case Number:** 4684517

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-07-01

**Description:**
Hi,

We are using CDI Jira Cloud Connector to read data from Jira ISSUES. We are using the CDI Jira Cloud Connector in source connection in the mapping and using operation GET_ISSUES. In the field mapping we can see all the fields listed related to ISSUES and select them. But we are unable to find one of the standard/system field i.e. statusCategoryChangedDate or statusCategoryChangeDate in the list even though we are able to use the field in the jql Request Message. When we create a custom CAI service connector for Jira GET ISSUES then we can see that the field is there. So, it looks like there is some problem in the CDI Jira Cloud Connector configuration. Could you please check this. Thanks.

**Closing Notes:**
<h2>Problem Statement:</h2>Our customer encountered difficulties while utilizing CDI (Cloud Data Integration) Jira Cloud Connector to extract data from Jira ISSUES. They were attempting to locate the standard/system field &#39;statusCategoryChangedDate&#39; within the CDI (Cloud Data Integration), however, they couldn&#39;t find it despite its presence in the JQL Request Message.
<h2>Resolution:</h2>We acknowledged the current unsupported state of the &#39;statusCategoryChangedDate&#39; field by the Jira cloud connector. To address this, a new Feature Request (CCON-99540) was initiated to incorporate this feature into the system. Our customer was guided to monitor the status of this request via the network portal.<h2>
</h2>

---

# Google Cloud Storage V2 license

**Case Number:** 4684493

**Priority:** P1

**Environment:** PROD

**Created Date:** 2024-07-01

**Description:**
Hi Team,

Please check if we are licensed for Google Cloud Storage V2 connector .

if yes please extend the license 

1PvDLigbbUMlt6GfKWsb4C
5mSeGwC5wLNftiAWL1ddup
1P2DhYcNZRfbIr1qDvuSkg
kDoSzQdObwUf3aZWGFLyIC

Thanks,
Inderjeet Singh

Thanks,
Inderjeet Singh

**Closing Notes:**
We have changed the license to subscription.


---

# Azure blob storage connector

**Case Number:** 4682607

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-06-26

**Description:**
Hi Team,
We are trying to use the Azure blob storage connector in CDI. We wanted help with the following :
How to get the files/blobs from a container in azure to local IICS repository?
How to get files from a specified time duration ? like since a particular date/time?
Thanks

**Closing Notes:**
<h2><strong>Solution:</strong></h2>The solution would involve providing detailed instructions on how to use the Azure Blob Storage Connector in CDI to transfer files from a container in Azure to the local IICS repository and also retrieving files from a specific time duration. Relevant Knowledge Base articles could be shared for reference.
<h2><strong>References:</strong></h2><ul><li><a href="https://knowledge.informatica.com/s/article/575209?language=en_US](https://knowledge.informatica.com/s/article/575209?language=en_US)" target="_blank">https://knowledge.informatica.com/s/article/575209?language=en_US</a></li></ul><h2>
</h2>

---

# Enable mass ingestion task

**Case Number:** 4682000

**Priority:** P2

**Environment:** PROD

**Created Date:** 2024-06-25

**Description:**
Hi Team, 
Kindly help in enabling the mass ingestion task in DEV environment as it is required for a POC.
Secondly, we are using the Azure blob storage V3 connector. Please let us know on how to select the blobs/files based on the creation date of the files in Azure container.
Thanks

**Closing Notes:**
The Cloud Unified Mass Ingestion Trial edition has been enabled on the org kDoSzQdObwUf3aZWGFLyIC.
For the secondary question, please open up a GCS Cloud &quot;Technical&quot; case and one of our Global Support Engineers can help you further with the connector.


---

# Re-open the case Case #04641502

**Case Number:** 4681011

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-06-24

**Description:**
Hi Team,

We checked with Microsoft for this issue and they did not find any issue on SQL cluster side  and they have requested  a call with Informatica support team .Please let me know if we can have call on 26 June.

Thanks,
Inderjeet Singh

**Closing Notes:**
<h2>Problem Statement:</h2>A customer has brought to our attention an issue where their SQL load mapping takes significantly longer than expected when the SQL server database undergoes failover. The expectation is that the operation should either succeed or fail immediately upon failover, however, it remains idle until the database recovers. Interestingly, the customer had previously been advised by Microsoft that there was nothing amiss with the SQL cluster side.<h2>Root Cause:</h2>Upon investigation, it was determined that the root cause of the issue lies in the lack of a specific property configured at the connection level. This property, which enables MultiSubnet Failover, is crucial for handling scenarios where the database experiences a failover.<h2>Resolution:</h2>The recommended solution involves adding the necessary property at the connection level. A Knowledge Base article detailing how to enable Multi Subnet Failover for SQL Server Connections with Always ON Cluster setup in CDI (Cloud Data Integration) was shared with the customer for guidance. After implementing this change in the lower environment, the customer was instructed to monitor the situation and report back if the issue persists after the upcoming patching process.<h2>References:</h2><a href="https://knowledge.informatica.com/s/article/000213723?language=en_US" target="_blank">HOW TO: Enable Multi Subnet Failover for SQL Server Connections having Always ON Cluster setup in CDI (informatica.com)</a>


---

# Need assistance with JIRA Cloud Native Connector

**Case Number:** 4674633

**Priority:** P2

**Environment:** PROD

**Created Date:** 2024-06-10

**Description:**
We have a new integration which we were hoping to use this native connector for JIRA Cloud.  

We need support/examples for building the Request message using the Request Message template. We already have a previous integration to another JIRA Instance for which we are using a CAI Custom Service Connector - but we would like to leverage the native connector.  We have looked into Informatica support for any documentation but we couldn't find any.  Can we please have a call with support to show us examples?

**Closing Notes:**
We went on call and helped in configuring the mapping with the Jira cloud connector. We gave the JQL query in the request as in the service connector and tried to map the fields in the s<span style="">ource. Then we tried running the mapping it ran successfully with the ID from the response of CAI. </span>

---

# Session long status not updating in monitor

**Case Number:** 4671237

**Priority:** P3

**Environment:** QA

**Created Date:** 2024-06-03

**Description:**
Hi team,

We checked the issue and found that some mapping configurations were completed in session logs, but their status appears to be running monitor and the end time was not updated in monitor .

**Closing Notes:**
<h2>Problem Statement:</h2>Our customers have brought to our attention an ongoing concern regarding the discrepancy between the completion status displayed in the session logs and the status reflected in the monitor. Despite the tasks being marked as complete in the session logs, their status remains unchanged in the monitor, displaying as &#39;Running&#39;. This anomaly is causing disruptions in the progression of other active tasks.<h2>Root Cause:</h2>Upon investigation, it was determined that the underlying cause of this issue lies in the delayed transmission of task status updates from the Secure Agent machine to the Informatica Intelligent Cloud Services (IICS) server. This delay results in the Dynamic Response System (DRS) incorrectly identifying the task status as &#39;Running&#39;, despite its actual completion.<h2>Resolution:</h2>To address this issue, our engineering team is actively developing a solution to handle these types of situations directly within the application. This solution is expected to be implemented during the upcoming August release. <h2>
</h2>

---

# Please enable Google Cloud Storage V2 Type C connector

**Case Number:** 4670462

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-05-31

**Description:**
Please enable Google Cloud Storage V2 Type C connector for UKG in all Orgs:
DEV- kDoSzQdObwUf3aZWGFLyIC
QA-5mSeGwC5wLNftiAWL1ddup
UAT-1P2DhYcNZRfbIr1qDvuSkg
PROD-1PvDLigbbUMlt6GfKWsb4C
And Pre Release environment- 2pXEyFTUC26jkSNDsVoPwO

**Closing Notes:**
<h2>Problem Statement:</h2>
Our customer encountered difficulties while attempting to activate the Google Cloud Storage V2 Type C connector across their entire organization, including DEV, QA, UAT, and PROD environments. Additionally, they were seeking activation within the pre-release environment.
<h2>Root Cause:</h2>
The primary cause of these issues was likely due to the lack of necessary permissions or access rights that the customer held at the time of the attempt.
<h2>Resolution:</h2>
To address this, we guided the customer through the process of enabling the connectors via the specified URL. After successfully executing these steps in the development and quality assurance settings, the customer proceeded to implement them in the production environment. The final step involved activating the connector in the pre-release setting. Following these actions, the customer confirmed that the connector was functioning correctly in the production environment.
<h2>References:</h2>
<ul><li><a href="https://knowledge.informatica.com/s/article/000204512?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/000204512?language=en_US</a></li></ul>

---

# Not able to append Datetime in file for Google Cloud storage connection

**Case Number:** 4669077

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-05-29

**Description:**
Not able to append Datetime in file for Google Cloud storage connection.

**Closing Notes:**
<h2>Problem Statement:</h2>
A customer encountered difficulties while attempting to add DateTime in a file for Google Cloud storage connection. The error message displayed was &quot;Unable to append DateTime in file for Google Cloud storage connection.&quot;
<h2>Root Cause:</h2>
Upon investigation, it was determined that the root cause of the issue lies within the system itself. Currently, there is no capability to produce a file with a timestamp at runtime for Google Cloud Storage.
<h2>Resolution:</h2>
At present, a solution hasn&#39;t been found due to the inherent limitations of the system. However, a suggestion has been made to initiate a feature request to incorporate this functionality into the system.
<h2>References:</h2>
N/A 

---

# Please enable Google Cloud Storage connector

**Case Number:** 4667311

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-05-24

**Description:**
Please enable Google Cloud Storage Type C connector for UKG in all Orgs:
DEV- kDoSzQdObwUf3aZWGFLyIC
QA-5mSeGwC5wLNftiAWL1ddup 
UAT-1P2DhYcNZRfbIr1qDvuSkg
PROD-1PvDLigbbUMlt6GfKWsb4C
And Pre Release environment- 2pXEyFTUC26jkSNDsVoPwO

**Closing Notes:**
Connector is enabled in all the mentioned orgs.


---

# Long running taskflow on monitor UI

**Case Number:** 4666157

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-05-22

**Description:**
In Our org , Due to bug on Informatica side around 600 task flow are in running status on IICS monitor window . Could you please help us to clean up these .

Attaching screen shot

**Closing Notes:**
<h2>Problem Statement:</h2>
Our customer has brought to our attention a situation where approximately 600 task flows remain active on the monitor interface within their organization due to a recognized bug on the Informatica side. They kindly requested assistance in terminating these long-running task flows.
<h2>Root Cause:</h2>
The root cause of this issue stems from a known bug present on the Informatica platform, which has resulted in the prolonged activation of numerous task flows on the monitor interface.
<h2>Resolution:</h2>
We have initiated contact with our internal support team to address this matter promptly. Additionally, we recommended the use of the REST API resource to manually halt the job execution. However, the customer reported difficulties in doing so. As part of the ongoing solution, our internal team is currently working diligently to eliminate the persistent task flows from the system.
<h2>References:</h2>
<ul><li><a href="https://docs.informatica.com/integration-cloud/data-integration/current-version/rest-api-reference/platform-rest-api-version-2-resources/job.html" target="_blank">https://docs.informatica.com/integration-cloud/data-integration/current-version/rest-api-reference/platform-rest-api-version-2-resources/job.html</a></li></ul>

---

# update salesforce data session timeout in IICS job

**Case Number:** 4665124

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2024-05-20

**Description:**
TRANSF_1_3_1> TE_7212 [2024-05-20 13:59:21.596] Increasing [Data Cache] size for transformation [JNR_ORDER_INVOICE] from [89478484] to [89488640].
TRANSF_1_3_1> CMN_1690 [2024-05-20 13:59:21.616] Created new data file [/infa1/infaagent/apps/Data_Integration_Server/data/cache/PMJNR892192371_14_0.dat] and index file [/infa1/infaagent/apps/Data_Integration_Server/data/cache/PMJNR892192371_14_0.idx] for Joiner [JNR_ORDER_INVOICE].
MONITOR> CMN_1053 [2024-05-20 14:10:11.958] updateDTMStats failed error=Update failed with error [Operation timed out after 5005 milliseconds with 0 bytes received] for dtmstats[{"pid": 3598613,"pdoType": "NONE","sqlEltCategory": "NONE","workflowName": "wf_mtt_001CAG0Z0000000000PS","sessionName": "s_mtt_001CAG0Z0000000000PS","firstError": "No errors encountered.","sourceSuccessRows": 3512258,"sourceFailedRows": 0,"targetSuccessRows": 0,"targetFailedRows": 0,"transformationErrors": 0,"runStatus": 6,"longRunningJob": "false","firstErrorCode": 0,"transformationStats": [{"instanceUIName": "SF_CREDITNOTE","name": "SF_CREDITNOTE","widgetType": 45,"cdcMode": "false","appliedRows": 36611,"affectedRows": 36611,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "SF_INVOICELINE","name": "SF_INVOICELINE","widgetType": 45,"cdcMode": "false","appliedRows": 85504,"affectedRows": 85504,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "SF_CONTRACTLINEITEM","name": "SF_CONTRACTLINEITEM","widgetType": 45,"cdcMode": "false","appliedRows": 689043,"affectedRows": 689043,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "SF_QUOTELINE","name": "SF_QUOTELINE","widgetType": 45,"cdcMode": "false","appliedRows": 1664461,"affectedRows": 1664461,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "SF_ORDERITEM","name": "SF_ORDERITEM","widgetType": 45,"cdcMode": "false","appliedRows": 1036639,"affectedRows": 1036639,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "CPQ_REF_ID_MAPPING_INS","name": "CPQ_REF_ID_MAPPING","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."}],"performanceStats": [],"sessionVariables": [],"generatorValues": [],"dtmReportedHostMachineStats": {"cpuCores": 2,"cpuSockets": 2,"modelName": " Intel(R) Xeon(R) Gold 5118 CPU @ 2.30GHz","hyperThreading": 0,"virtualMachine": 1}}]
Wait and retry update DTM stats

READER_1_2_1> CMN_1761 [2024-05-20 14:10:17.672] Timestamp Event: [Mon May 20 14:10:17 2024]
READER_1_2_1> SDKC_37015 [2024-05-20 14:10:17.672] Plug-in Error: IRdrBuffer[groupNum 0] could not obtain a new block due to internal error.

READER_1_2_1> CMN_1761 [2024-05-20 14:10:18.319] Timestamp Event: [Mon May 20 14:10:18 2024]
READER_1_2_1> GENERIC_READ_12 [2024-05-20 14:10:18.319] [FATAL] Fatal runtime error occured : [Flush operation failed.]
READER_1_2_1> CMN_1761 [2024-05-20 14:10:18.769] Timestamp Event: [Mon May 20 14:10:18 2024]
READER_1_2_1> JAVA PLUGIN_1762 [2024-05-20 14:10:18.769] [ERROR] com.informatica.powercenter.sdk.SDKException: com.informatica.cloud.api.adapter.runtime.exception.FatalRuntimeException: Flush operation failed.
                at com.informatica.cloud.api.adapter.reader.runtime.OutputDataBufferImpl.createRow(Unknown Source)
                at com.informatica.cloud.api.adapter.reader.runtime.OutputDataBufferImpl.setData(Unknown Source)
                at com.informatica.cloud.adapter.sfdc.runtime.SFDCRead.setData(Unknown Source)
                at com.informatica.cloud.adapter.sfdc.runtime.SFDCRead.fetch(Unknown Source)
                at com.informatica.cloud.adapter.sfdc.runtime.SFDCRead.read(Unknown Source)
                at com.informatica.cloud.adapter.sfdc.lw.runtime.SFDCReadLW.read(Unknown Source)
                at com.informatica.cloud.api.adapter.reader.runtime.GenericRdrPartitionDriver.run(Unknown Source)
READER_1_2_1> CMN_1761 [2024-05-20 14:10:18.777] Timestamp Event: [Mon May 20 14:10:18 2024]
READER_1_2_1> JAVA PLUGIN_1762 [2024-05-20 14:10:18.777] [ERROR] 
READER_1_2_1> CMN_1761 [2024-05-20 14:10:18.777] Timestamp Event: [Mon May 20 14:10:18 2024]
READER_1_2_1> JAVA PLUGIN_1762 [2024-05-20 14:10:18.777] [ERROR]       at com.informatica.cloud.api.adapter.reader.runtime.GenericRdrPartitionDriver.run(Unknown Source)
READER_1_2_1> CMN_1761 [2024-05-20 14:10:18.824] Timestamp Event: [Mon May 20 14:10:18 2024]
READER_1_2_1> SDKS_38200 [2024-05-20 14:10:18.824] Partition-level [SF_INVOICELINE]: Plug-in #500100 failed in run().

**Closing Notes:**
<h2>Problem Statement:</h2>Our customer encountered a difficulty where the Salesforce data session timeout in Informatica Intelligent Cloud Services (IICS) was failing. The system was unable to execute tasks efficiently due to a timeout error during the execution of the task.<h2>Resolution:</h2>To address this issue, we recommended several steps to improve the performance of the system. These included increasing the Data Cache size for the transformation [JNR_ORDER_INVOICE], creating new data files and index files for the Joiner [JNR_ORDER_INVOICE], and monitoring the system for potential updates on DTM Stats. Additionally, we suggested keeping track of the system&#39;s long running jobs and adjusting the settings accordingly.<h2>
</h2>

---

# updateDTMStats failed error=Update failed with error

**Case Number:** 4653732

**Priority:** P2

**Environment:** QA

**Created Date:** 2024-04-25

**Description:**
Hi team,

In our QA org . We are observing job are intermittently failing with error.
Could you please check and let us know this issue .

TRANSF_1_2_1> DBG_21216 [2024-04-25 06:27:55.235] Finished transformations for Source Qualifier [Src_SFDC_SERVICECONTRACTS]. Total errors [0] 
MONITOR> CMN_1053 [2024-04-25 06:28:08.666] updateDTMStats failed error=Update failed with error [Operation timed out after 5002 milliseconds with 0 bytes received] for dtmstats[{"pid": 2377038,"pdoType": "NONE","sqlEltCategory": "NONE","workflowName": "wf_mtt_001CAF0Z00000000002D","sessionName": "s_mtt_001CAF0Z00000000002D","firstError": "No errors encountered.","sourceSuccessRows": 848062,"sourceFailedRows": 0,"targetSuccessRows": 0,"targetFailedRows": 0,"transformationErrors": 0,"runStatus": 6,"longRunningJob": "false","firstErrorCode": 0,"transformationStats": [{"instanceUIName": "Src_SFDC_QUOTE_TERM","name": "Src_SFDC_QUOTE_TERM","widgetType": 45,"cdcMode": "false","appliedRows": 1680,"affectedRows": 1680,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Src_SFDC_SERVICECONTRACTS","name": "Src_SFDC_SERVICECONTRACTS","widgetType": 45,"cdcMode": "false","appliedRows": 585978,"affectedRows": 585978,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Src_SFDC_BILLINGS","name": "Src_SFDC_BILLINGS","widgetType": 45,"cdcMode": "false","appliedRows": 88,"affectedRows": 88,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "LKP_InvoiceLines","name": "LKP_InvoiceLines","widgetType": 45,"cdcMode": "false","appliedRows": 260316,"affectedRows": 260316,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_XXKRON_INF_AR_INVOICE_Invoice","name": "INF_AR_INVOICE","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_XXKRON_INF_AR_INVOICE_NegativeAmmendments","name": "INF_AR_INVOICE_1","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."}],"performanceStats": [],"sessionVariables": [],"generatorValues": [],"dtmReportedHostMachineStats": {"cpuCores": 2,"cpuSockets": 2,"modelName": " Intel(R) Xeon(R) Gold 5118 CPU @ 2.30GHz","hyperThreading": 0,"virtualMachine": 1}}]
Wait and retry update DTM stats

**Closing Notes:**
<h2><span style="font-size: 14px;">After setting the below property at the agent level, the issue was resolved.</span></h2>
Service: Data Integration ServerType: DTMName: AgentMaxRetryAttemptsValue: 15


---

# Hierarchy Builder not working as Expected

**Case Number:** 4648957

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-04-16

**Description:**
Hierarchy not working as expected..
An incorrect message is displayed for rejected rows..like the one in this article

https://knowledge.informatica.com/s/article/572146?language=en_US

Team can show and explain the issue in detail on call.

**Closing Notes:**
Problem Statement: The user reported an issue with the Hierarchy Builder not functioning as expected. An incorrect message is being displayed for rejected rows, which the user wants to understand in detail.
Root Cause: The root cause of the issue is not explicitly mentioned in the conversation. However, it seems to be related to the mismatch of the primary key in the parent group and the foreign key in the child group.
Resolution: The support team suggested checking the data in each group to ensure that the primary key in the parent group matches the foreign key in the child group. This should help avoid the error message that is displayed in the mapping log even though the target data generates successfully.
KB Referred: The support team referred to the following KB article: <a href="https://knowledge.informatica.com/s/article/572146?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/572146?language=en_US</a>. However, the user&#39;s issue seems to be different from the one described in the article. 

---

# MultiSubnetFailover support

**Case Number:** 4641992

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-04-02

**Description:**
Hi Team,

Please let us know if MultiSubnetFailover is supported in Informatica cloud 

Thanks,
Inderjeet Singh

**Closing Notes:**
No Response from the customer.Please find the attached KB Article for MultiSubnetFailover parameter for SQL Server.KB Article: <a href="https://knowledge.informatica.com/s/article/525995?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/525995?language=en_US</a>


---

# IICS job stuck in prod

**Case Number:** 4641502

**Priority:** P2

**Environment:** PROD

**Created Date:** 2024-04-01

**Description:**
We have IICS job reading and writing from SQL server .  We noticed that job is long running on further investigation we found that SQL server failover happened on same  .

But IICS job connection should break then job should faulted but that's not happening .




Thanks,
Inderjeet Singh

**Closing Notes:**
<ul><li>Since the failover happened at cluster, the error/warning message needs to be sent from the cluster end, as IICS will have no information of the configuration at Database.</li><li>If there are not error message thrown from Cluster, IICS is not supposed to autoclose the connection, or result in failure by itself. Hence the wait at IICS is expected.</li><li>IICS only works with the hostname and port number to connect to database. Your cluster decides which node will be utilized for the connection request from IICS, and all these mechanism are hidden to IICS.</li><li>All the other configuration at IICS Connection Properties and Agent Properties looks correct, and no changes or modification is required on the same.</li></ul>In failover scenario, it is expected from your cluster to throw any error, or connection reset packet, so that IICS understand that the DB is no more available, thus resulting in failure or retry attempts. If no error gets thrown from cluster, IICS is designed to wait, in order to complete the job.


---

# Upgrade Analyzer report failing

**Case Number:** 4635927

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-03-20

**Description:**
Hi team,

In , Assurance service when we're running upgrade impact report it's failing .Please check 

Thanks,
Inderjeet Singh

**Closing Notes:**
Problem Statement: The user was facing an issue with the Upgrade Analyzer report failing in the Assurance service while running the upgrade impact report. The error was a Forbidden error, indicating a lack of privilege to export &quot;Integrations&quot;.Root Cause: The root cause of the issue was identified as permission set on some mapping and mapping tasks within the project. This was causing a timeout error after 5 minutes due to the limit of 5 minutes for the report generation.Resolution: The engineer suggested the user to run a report on all the folders within the project instead of the whole project. This was to avoid the Forbidden error and the timeout issue.

---

# CDI Mapping failed to load complete dataset from source into target. Only partial dataset loaded.

**Case Number:** 4634713

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-03-18

**Description:**
CDI Mapping failed to load complete dataset from source into target. Only partial dataset loaded.
It should have failed instead of loading partial data  the as downstream mappings continued with partial data and caused incomplete data sent to the vendor.

I am attaching the log file for the reference.

**Closing Notes:**
Problem Statement: The user reported an issue where a CDI Mapping failed to load the complete dataset from the source into the target. Only a partial dataset was loaded. The issue caused incomplete data to be sent to the vendor, as downstream mappings continued with the partial data.Root Cause: The root cause of the issue was diagnosed to be at the database table side. The number of records fetched by Informatica using the same query during this period was not consistent, indicating a problem at the database level.Resolution: The support team suggested the user to monitor the situation and run a specific query to check the count difference. The user was also advised to check with their DB team for any discrepancies.
Thank you for contacting Informatica Global Customer Support.

---

# IICS secure agent migration on GCP

**Case Number:** 4633890

**Priority:** P3

**Environment:** QA

**Created Date:** 2024-03-15

**Description:**
We're working on POC to migrate on-premise IICS secure agent to GCP VM While testing performance , we found that job are taking longer which fetching data and loading from on-premise database. We involved our Network team and they have few questions and want meeting on understand more application behaves . 

Meeting time - 3/18 - 6 PM -6:30 PM IST

Does Informatica cloud supports traffic support WLAN.

Thanks,
Inderjeet Singh

**Closing Notes:**
Suggested below:
<span style="font-size: 9pt; font-family: Roboto;">Below is the traceroute output shared and we could see delays in the network, Highlighted the same for your reference. The delay is high when compared to the traceroute command shared from onprem secure agent machine to the same endpoint</span><span style="font-size: 9pt; font-family: Roboto;"> </span><span style="font-size: 9pt; font-family: Roboto;">From GCP servers:</span><span style="font-size: 9pt; font-family: Roboto;">[infoadm@dap-iics1 bin]$ traceroute 10.40.65.60</span><span style="font-size: 9pt; font-family: Roboto;">traceroute to 10.40.65.60 (10.40.65.60), 30 hops max, 60 byte packets</span><span style="font-size: 9pt; font-family: Roboto;"> 1 172.24.0.18 (172.24.0.18) 1.892 ms 1.827 ms 1.779 ms</span><span style="font-size: 9pt; font-family: Roboto;"> 2 </span><a href="https://urldefense.com/v3/__https://u23488495.ct.sendgrid.net/ls/click?upn=u001.LiZm04PgdIb4SzbUbj3yxV3vGQBrkoChwEGRXgBmZnFrsR3bZJTMPTdTs-2B-2BI1fFHGnUYEYHBnjvMxxQ2mcCrqQ-3D-3Dmgpg_B7HxG1C39uNAhKuSftncgMObhQZLWC8YHB-2BcLwX19Z9ONwc4ccFbJ0PTHEsf9Ioch3ux11YPbKFeEGc-2BBKzUjOZ8hXmPJI68aImoXTBoJKePNAgH0Lj52AvLI2OMI8MkS7lXGIti4fjR8SjTR6yk2s-2FPRF62RNxNvVkTCeQ7YGIQAf5NwPwV-2F-2ByU8k9HFBsTmFBMthiEoJ23LRS23x2Cd40ILK8BrPQ1ESdOivi8kcewCsSUfbseIBwLIXXVcwBgv3Isa0o1A3OkuNU-2Bmkz8AtPQwSJM3w7HAd1TiOEYu6xF-2BQ-2FUtCqqRASc15mof-2BoSeguMYy3lwwEcsb4mUIyIaInSTL3Qay3EdUgsUR64HXjV2Ou9QBawo6B5meoqluxcSSDeN7cPF6YIeZMaYvRQEw-3D-3D__;!!KpaPruflFCEp!kKRboq9xuMsKdACDVyeCqDU326XTz2eM8OaAZWAFRf8qVGCi_gjQe3FSpMcRSwlaoqtomjMdwXYzAriqYzztrYZHKB4$" target="_blank" style="font-size: 9pt; font-family: Roboto;">pa-gus-e4b-intsec0-merge.us.kronos.com</a><span style="font-size: 9pt; font-family: Roboto;"> (172.27.16.29) 3.194 ms 3.183 ms 3.153 ms</span><span style="font-size: 9pt; font-family: Roboto;"> 3 </span><a href="https://urldefense.com/v3/__https://u23488495.ct.sendgrid.net/ls/click?upn=u001.LiZm04PgdIb4SzbUbj3yxcvvf-2B0uFZbrAal3g8X-2BFGUeI4mapV17EtMWooY5uwKoUeEHwHnGzoOhWamnoIamPg-3D-3DkxoV_B7HxG1C39uNAhKuSftncgMObhQZLWC8YHB-2BcLwX19Z9ONwc4ccFbJ0PTHEsf9Ioch3ux11YPbKFeEGc-2BBKzUjOZ8hXmPJI68aImoXTBoJKePNAgH0Lj52AvLI2OMI8MkS7lXGIti4fjR8SjTR6yk2s-2FPRF62RNxNvVkTCeQ7YGIQAf5NwPwV-2F-2ByU8k9HFBsTmFBMthiEoJ23LRS23x2Cd40ILK8BrPQ1ESdOivi8kcewCsSUfbseIBwLIXXVcwBgKfroaeRdn1zt539HcOFA2KDnpResKB55L2k8dEwLbveUOe-2Fsi0eGbmVNdWRYFSzDzFQ-2BGPJQwHo65L3Cew5rQTLoeM8kL-2BChBsf68c4P4J378Q3T52-2FbYUL9lIXORvuv-2B-2BtA7p93b9wOlN9hyXE6Cw-3D-3D__;!!KpaPruflFCEp!kKRboq9xuMsKdACDVyeCqDU326XTz2eM8OaAZWAFRf8qVGCi_gjQe3FSpMcRSwlaoqtomjMdwXYzAriqYzzt1ofYTI0$" target="_blank" style="font-size: 9pt; font-family: Roboto;">msp-gus-e4b-uec0-old.core.ukg.com</a><span style="font-size: 9pt; font-family: Roboto;"> (172.27.16.5) 3.661 ms 3.643 ms 3.686 ms</span><span style="font-size: 9pt; font-family: Roboto;"> 4 </span><a href="https://urldefense.com/v3/__https://u23488495.ct.sendgrid.net/ls/click?upn=u001.LiZm04PgdIb4SzbUbj3yxW0ChpChkVd2BqgrfDCK5zx-2F-2BR28DFMK5pALbTpnorb12oYvP-2FS0jVS2wt-2B2QX6XzQ-3D-3Dwjby_B7HxG1C39uNAhKuSftncgMObhQZLWC8YHB-2BcLwX19Z9ONwc4ccFbJ0PTHEsf9Ioch3ux11YPbKFeEGc-2BBKzUjOZ8hXmPJI68aImoXTBoJKePNAgH0Lj52AvLI2OMI8MkS7lXGIti4fjR8SjTR6yk2s-2FPRF62RNxNvVkTCeQ7YGIQAf5NwPwV-2F-2ByU8k9HFBsTmFBMthiEoJ23LRS23x2Cd40ILK8BrPQ1ESdOivi8kcewCsSUfbseIBwLIXXVcwBgJtCBPz4AdTFBLbVqHQk2Vu-2FvToiZ6RaPOr6TEOACxlgu0BQEQWDCVgP25Nd5n7U-2BYjP-2Bxi6UK1kSJleG8-2Bj3tx-2By3iIzSGdEe9YKVkXg1fKiCfJAR1IbJKWM-2BRPi65UQRnXW3w32fCFwC64eHdYxFA-3D-3D__;!!KpaPruflFCEp!kKRboq9xuMsKdACDVyeCqDU326XTz2eM8OaAZWAFRf8qVGCi_gjQe3FSpMcRSwlaoqtomjMdwXYzAriqYzztJWZirz0$" target="_blank" style="font-size: 9pt; font-family: Roboto;">r590sp-us-uec1.core.kronos.com</a><span style="font-size: 9pt; font-family: Roboto;"> (172.27.8.253)</span><strong style="font-size: 9pt; font-family: Roboto;"> 18.294 ms 18.267 ms 18.244 ms</strong><span style="font-size: 9pt; font-family: Roboto;"> 5 </span><a href="https://urldefense.com/v3/__https://u23488495.ct.sendgrid.net/ls/click?upn=u001.LiZm04PgdIb4SzbUbj3yxdkOIaI2VpM5KNuyJXsEsNL6PfRDiTFk87u-2For6p5EoysiLR-2B1HPJ3y8SqsUkGzKQg-3D-3D3VB__B7HxG1C39uNAhKuSftncgMObhQZLWC8YHB-2BcLwX19Z9ONwc4ccFbJ0PTHEsf9Ioch3ux11YPbKFeEGc-2BBKzUjOZ8hXmPJI68aImoXTBoJKePNAgH0Lj52AvLI2OMI8MkS7lXGIti4fjR8SjTR6yk2s-2FPRF62RNxNvVkTCeQ7YGIQAf5NwPwV-2F-2ByU8k9HFBsTmFBMthiEoJ23LRS23x2Cd40ILK8BrPQ1ESdOivi8kcewCsSUfbseIBwLIXXVcwBgoi8tFjmxE4cEl7qHNgzHDtFyd3LsF19iit-2BQnK3su3cGQPWx3-2B-2Bnfw57MeuAAu8-2BOHwfT0NgRwetyAvRCOTVv2pvFrKrmVn3-2BKfJaWVKdd8n1N9fQ6Gq7jvwDICmCCRvrlzdw2IML-2BKzQeuuNtHrrw-3D-3D__;!!KpaPruflFCEp!kKRboq9xuMsKdACDVyeCqDU326XTz2eM8OaAZWAFRf8qVGCi_gjQe3FSpMcRSwlaoqtomjMdwXYzAriqYzztJoTDZiU$" target="_blank" style="font-size: 9pt; font-family: Roboto;">r590ju-us-core0.core.kronos.com</a><span style="font-size: 9pt; font-family: Roboto;"> (172.27.8.249) </span><strong style="font-size: 9pt; font-family: Roboto;">57.342 ms 57.323 ms 57.279 ms</strong><span style="font-size: 9pt; font-family: Roboto;"> 6 </span><a href="https://urldefense.com/v3/__https://u23488495.ct.sendgrid.net/ls/click?upn=u001.LiZm04PgdIb4SzbUbj3yxRztL9NrbWW3fhCKfdIDUet8QldFYrDl6ikC04wZsOCIGVIzaa5RDd91u30V4h-2F-2FsQ-3D-3DK-_h_B7HxG1C39uNAhKuSftncgMObhQZLWC8YHB-2BcLwX19Z9ONwc4ccFbJ0PTHEsf9Ioch3ux11YPbKFeEGc-2BBKzUjOZ8hXmPJI68aImoXTBoJKePNAgH0Lj52AvLI2OMI8MkS7lXGIti4fjR8SjTR6yk2s-2FPRF62RNxNvVkTCeQ7YGIQAf5NwPwV-2F-2ByU8k9HFBsTmFBMthiEoJ23LRS23x2Cd40ILK8BrPQ1ESdOivi8kcewCsSUfbseIBwLIXXVcwBgkdGZG70nQ0xmhYppkdy0rl9V3XVbjHOoXNQ5aDc99Nz9X-2Bl8O57pHRHFo1mWIqIHAerH5v4h-2FhYC-2BV7VJDLMwaJMd0MYurloQVDxVLdyHQbkkKKXgDu8YjtO7gFLW2eEmV-2BIJIVbT6R1TLX-2Fou0sGw-3D-3D__;!!KpaPruflFCEp!kKRboq9xuMsKdACDVyeCqDU326XTz2eM8OaAZWAFRf8qVGCi_gjQe3FSpMcRSwlaoqtomjMdwXYzAriqYzztWvsIYNk$" target="_blank" style="font-size: 9pt; font-family: Roboto;">r797pa-us-devsec0.core.kronos.com</a><span style="font-size: 9pt; font-family: Roboto;"> (172.27.8.66) </span><strong style="font-size: 9pt; font-family: Roboto;">17.830 ms 16.546 ms 16.522 ms</strong><span style="font-size: 9pt; font-family: Roboto;"> 7 </span><a href="https://urldefense.com/v3/__https://u23488495.ct.sendgrid.net/ls/click?upn=u001.LiZm04PgdIb4SzbUbj3yxQEQ5cQmZdus9ik3V6zQVg9ojLe-2BkHh04RWiJyqMbuWzqf-j_B7HxG1C39uNAhKuSftncgMObhQZLWC8YHB-2BcLwX19Z9ONwc4ccFbJ0PTHEsf9Ioch3ux11YPbKFeEGc-2BBKzUjOZ8hXmPJI68aImoXTBoJKePNAgH0Lj52AvLI2OMI8MkS7lXGIti4fjR8SjTR6yk2s-2FPRF62RNxNvVkTCeQ7YGIQAf5NwPwV-2F-2ByU8k9HFBsTmFBMthiEoJ23LRS23x2Cd40ILK8BrPQ1ESdOivi8kcewCsSUfbseIBwLIXXVcwBgDMLMRlV6G1QJ-2FEqqXh7kbWt15JlIsDlwabbohsKjtiDJWBhtFBuvt3IdC8JgsZB-2BhS9WtZya7kjF-2BO604HFEzeL9lQTGR6bR1UXByt8G0edLuPZo1Z-2FtWWTGlevUIJve7UHlT2NjmfmHFUC6y8Ao8Q-3D-3D__;!!KpaPruflFCEp!kKRboq9xuMsKdACDVyeCqDU326XTz2eM8OaAZWAFRf8qVGCi_gjQe3FSpMcRSwlaoqtomjMdwXYzAriqYzzti5_RVZk$" target="_blank" style="font-size: 9pt; font-family: Roboto;">ddb-edwdev-vip.us.kronos.com</a><span style="font-size: 9pt; font-family: Roboto;"> (10.40.65.60) </span><strong style="font-size: 9pt; font-family: Roboto;">17.851 ms * 16.964 ms</strong><span style="font-size: 9pt; font-family: Roboto;"> </span><span style="font-size: 9pt; font-family: Roboto;">From On-prem servers:</span><span style="font-size: 9pt; font-family: Roboto;">[infoadm@dap-infocloud2 bin]$ traceroute 10.40.65.60</span><span style="font-size: 9pt; font-family: Roboto;">traceroute to 10.40.65.60 (10.40.65.60), 30 hops max, 60 byte packets</span><span style="font-size: 9pt; font-family: Roboto;">1 </span><a href="https://urldefense.com/v3/__https://u23488495.ct.sendgrid.net/ls/click?upn=u001.LiZm04PgdIb4SzbUbj3yxcyPWmECz8mvXHusHcHPz2VxWxABmGCjyB4Mq0O-2BgSX6k-2FlS0IrnRdqRgEmXORIVeQ-3D-3DX5OA_B7HxG1C39uNAhKuSftncgMObhQZLWC8YHB-2BcLwX19Z9ONwc4ccFbJ0PTHEsf9Ioch3ux11YPbKFeEGc-2BBKzUjOZ8hXmPJI68aImoXTBoJKePNAgH0Lj52AvLI2OMI8MkS7lXGIti4fjR8SjTR6yk2s-2FPRF62RNxNvVkTCeQ7YGIQAf5NwPwV-2F-2ByU8k9HFBsTmFBMthiEoJ23LRS23x2Cd40ILK8BrPQ1ESdOivi8kcewCsSUfbseIBwLIXXVcwBgf2BB3Z3og3AJMuA3zDsMdDTDvgjg3MyHiLNkGwbj6T6cfWgZ8l6HTQAS5kaXvAuVsYblhVQEK6iD3adExLRAAyrwssw8nEPymGiGUKKY54zI1oRY6EBu9TTpsEzTTRlkBRyp9bwhesTDfJp40sdi5g-3D-3D__;!!KpaPruflFCEp!kKRboq9xuMsKdACDVyeCqDU326XTz2eM8OaAZWAFRf8qVGCi_gjQe3FSpMcRSwlaoqtomjMdwXYzAriqYzzt8wMYQW0$" target="_blank" style="font-size: 9pt; font-family: Roboto;">n400pa-us-podsec.us.kronos.com</a><span style="font-size: 9pt; font-family: Roboto;"> (10.40.0.1) 5.345 ms 5.312 ms 5.275 ms</span><span style="font-size: 9pt; font-family: Roboto;">2 * </span><a href="https://urldefense.com/v3/__https://u23488495.ct.sendgrid.net/ls/click?upn=u001.LiZm04PgdIb4SzbUbj3yxQEQ5cQmZdus9ik3V6zQVg9ojLe-2BkHh04RWiJyqMbuWzzCxp_B7HxG1C39uNAhKuSftncgMObhQZLWC8YHB-2BcLwX19Z9ONwc4ccFbJ0PTHEsf9Ioch3ux11YPbKFeEGc-2BBKzUjOZ8hXmPJI68aImoXTBoJKePNAgH0Lj52AvLI2OMI8MkS7lXGIti4fjR8SjTR6yk2s-2FPRF62RNxNvVkTCeQ7YGIQAf5NwPwV-2F-2ByU8k9HFBsTmFBMthiEoJ23LRS23x2Cd40ILK8BrPQ1ESdOivi8kcewCsSUfbseIBwLIXXVcwBg10UBtxjHgMx9WguxmyMKGMtTwrXmGfSd2f-2BMGSu9uk-2BEE2QEcATLQdx05iZKkxmAXwtMiiDT89Tru8w5yf4I5B6iEVGiSqr5XtDxhLxmRSEcpERDIi3Mp7dIojWK-2BgjCk1yUEHbOUk5XhFDjxsaeqw-3D-3D__;!!KpaPruflFCEp!kKRboq9xuMsKdACDVyeCqDU326XTz2eM8OaAZWAFRf8qVGCi_gjQe3FSpMcRSwlaoqtomjMdwXYzAriqYzztJV4l28k$" target="_blank" style="font-size: 9pt; font-family: Roboto;">ddb-edwdev-vip.us.kronos.com</a><span style="font-size: 9pt; font-family: Roboto;"> (10.40.65.60) 5.242 ms *</span><span style="font-size: 9pt; font-family: Roboto;"> </span>Please be informed that as mentioned above, below is stack from traces and we could see that there is a delay at the server when communicating to the DB.
Also, find the threads to be performing a database SQLExecute() operation and are waiting on the database.Below is the thread snippet.
#0 0x00007f83ad97cd36 in <strong>recv ()</strong> from /lib64/libpthread.so.0#1 0x00007f83412400f7 in ?? ()  from /infa1/infaagent/drivers/odbc/datadirect/base/DWora28.so....#12 0x00007f83410a7bf0 in <strong>SQLExecute ()</strong><span style="font-size: 9pt; font-family: Roboto;">  from /infa1/infaagent/drivers/odbc/datadirect/base/DWora28.so</span><span style="font-size: 9pt; font-family: Roboto;">#13 0x00007f83426f92c7 in ?? ()</span><span style="font-size: 9pt; font-family: Roboto;">  from /infa1/infaagent/apps/Data_Integration_Server/../../drivers/misc/base/bin/libodbc.so</span><span style="font-size: 9pt; font-family: Roboto;">#14 0x00007f83426b86ee in </span><strong>SQLExecute ()</strong><span style="font-size: 9pt; font-family: Roboto;">  from /infa1/infaagent/apps/Data_Integration_Server/../../drivers/misc/base/bin/libodbc.so</span>
We suggest you work on this with your network team to have this delay fixed. Kindly let me know if any further queries.


---

# Please add missing connnectors

**Case Number:** 4629472

**Priority:** P2

**Environment:** PRE-RELEASE

**Created Date:** 2024-03-07

**Description:**
Hi Team,

Below connections are not enabled in pre-release org . Please enable them.

Azure Data lake Store Gen2
Microsoft Azure Data lake store v3
Microsoft Dynamics 365 for Operations

**Closing Notes:**
Mentioned connectors are enabled in the org.


---

# XML file not generating in desired format

**Case Number:** 4627479

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-03-04

**Description:**
Hi Team,
This is in reference to Case #04598541 which we had raised earlier for generating an XML in the desired format.
The XML format which we have is currently not able to support the Parent-Child relationship present in the data.(One parent can have multiple children)
Attaching the sample XML in this ticket(dummy.xml), where in for 1 header entity data, we can have multiple Lines data.
In that case, XML should have header columns only once, and Lines for as many records it has in it(Header-- Parent; Lines--Child). But currently it is creating separate header records for each line which is not the expectation.
Kindly help us on the same.

**Closing Notes:**
Problem Statement: The user was facing an issue with the XML file format not generating as per the user&#39;s requirement. The user was unable to support the Parent-Child relationship present in the data. The XML file was creating separate header records for each line, which was not the user&#39;s expectation.Root Cause: The root cause of the issue was the XML file not being able to support the Parent-Child relationship present in the data. The XML file was creating separate header records for each line, which was not the user&#39;s expectation.
Resolution: During a zoom session, provided step by step approach to handle nested parent-child relationship. The customer later confirmed that the case could be closed as they were satisfied with the solution.

---

# Not able to update values in LDAP Target

**Case Number:** 4614198

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-02-06

**Description:**
We are able to fetch data from same object and LDAP connection, but while updating target, it is throwing error:
[ERROR] The write operation for entry [employeeNumber=12159] failed due to the following error: [javax.naming.NameNotFoundException: [LDAP: error code 32 - 0000208D: NameErr: DSID-0310028D, problem 2001 (NO_OBJECT), data 0, best match of: 'OU=XXXX-YYYY,DC=ZZZZZZ,DC=com'

**Closing Notes:**
Problem Statement: The user was unable to update values in the LDAP Target. The error message indicated a problem with the XML value for the attribute [cn=fstUKGUser598 lstUKGUser598] and the write operation for the entry failed due to a NoSuchElementException.
Root Cause: The issue occurred due to the user having insufficient permissions in the LDAP connector. The user needed to have write and create all child objects permissions in the respective Organizational Unit/Folder/Group etc where the user intended to perform the write operation. Additionally, the fields BuildingName and DepartmentNumber were multivalued attributes, which required input in XML format.
Resolution: The user was advised to provide input in XML format for the multivalued attributes in the LDAP directory server. The user was also advised to work with their LDAP admin and convert the particular field into a single-valued attribute if the requirement was to have only a single value. If that was not feasible, the user was advised to create a new single-valued attribute field and write the value to the newly created field. The user was also able to use two columns as a primary key after making the necessary adjustments.
KB Referred: The user was referred to the following KB articles: <a href="https://knowledge.informatica.com/s/article/532268?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/532268?language=en_US</a> and <a href="https://knowledge.informatica.com/s/article/5004w000023y0nxAAA?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/5004w000023y0nxAAA?language=en_US</a>.

---

# Mapping Config log files are not stored in the specified directory

**Case Number:** 4612030

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-01-31

**Description:**
Org ID:kDoSzQdObwUf3aZWGFLyIC
MCT name: MC_SRCSTG_D365_CustomersV3_update

I want to write the session log and error file to a specific directory, but it's not getting written to the specified location.

Here is what I have on "Advanced Session Properties",  but still not getting created and going to default log file directory "/infa1/infaagent/apps/Data_Integration_Server/logs". 

Session Log File Name	$CurrentTaskName_$CurrentRunId.log
Session Log File Directory	/infa1/infa_shared/TgtFiles/GL_D365_DataMigration
Error Log File Directory	/infa1/infa_shared/TgtFiles/GL_D365_DataMigration
Error Log File Name	$CurrentTaskName_$CurrentRunId.error


Org ID:kDoSzQdObwUf3aZWGFLyIC
MCT name: MC_SRCSTG_D365_CustomersV3_update



Attached the latest log file

**Closing Notes:**
Issue: Mapping Config log files are not stored in the specified directory
Solution: I tried the below from my end:
Specified the Parameter file directory, parameter file name and advanced properties of session log file directoty.
<img src="/servlet/rtaImage?eid=500VM0000040Erx&amp;feoid=00N3f000000Jhqg&amp;refid=0EMVM000001rpBv"></img>
PFB parameter file contents:
#USE_SECTIONS[PRIYA].[MappingTask26]$$ABC=/root/temp/[Global]
It generated log in the folder as expected.
<img src="/servlet/rtaImage?eid=500VM0000040Erx&amp;feoid=00N3f000000Jhqg&amp;refid=0EMVM000001ryGn"></img>
Same is working from customer end now.
Proceeding with case closure as per customer confirmation.

---

# Internal error. An error occurred while loading the Secure Agent group. Contact Informatica Global Customer Support.

**Case Number:** 4610160

**Priority:** P3

**Environment:** QA

**Created Date:** 2024-01-29

**Description:**
Job failing in US 4 pod with error  Please check 

Error message :



503 Service Unavailable: "upstream connect error or disconnect/reset before headers. reset reason: connection failure, transport failure reason: delayed connect error: 111"

**Closing Notes:**
The issue is resolved by our internal team. You could track the RCA using the below status page link.https://status.informatica.com/incidents/6v3fp8gjsh0j

---

# Please share IP address or domain name for pre-release org

**Case Number:** 4605792

**Priority:** P3

**Environment:** PRE-RELEASE

**Created Date:** 2024-01-18

**Description:**
Hi Team,

Could you please IP address or domain name for pre-release org .
 We 'are  migrating our on-perm hosted VM to GCP.

Thanks,
Inderjeet Singh

**Closing Notes:**
Please refer to the below KB and let us know if you have any queries.<a href="https://knowledge.informatica.com/s/article/629498?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/629498?language=en_US</a>


---

# Cloud-Data-Integration-Assurance

**Case Number:** 4605329

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-01-17

**Description:**
Hi All,
We are thinking to build a CICD pipeline to migrate the code from DEV to QA/UAT- eventually in production. This is still in discussion phase. 

Can you please help us scheduling us a domo for us for the Assurance Service. We already did some internal POC and found some issue, probably we can discuss those in meeting. 

I am working from Eastern Day time. 

Thanks,
Mafiq Ali | Lead IT Software Engineer | UKG
Ultimate Kronos Group
M: +1 614 329 9142

**Closing Notes:**
Kindly refer the below video and if you are looking for demo, kindly open AAE request and our experts will be able to provide the demo on the same.
<a href="https://youtu.be/fGZPaOy4hPo?si=hzHoBd2h2V9we1Rk" target="_blank">https://youtu.be/fGZPaOy4hPo?si=hzHoBd2h2V9we1Rk</a>


---

# CDI RestV2 unable to auto generate the Access Token for D365 when it is not behind the firewall

**Case Number:** 4603392

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2024-01-12

**Description:**
We have a requirement to delete the data from D365 CustomerV3 and the CDI connector for D365 Finance & Operations is not deleting and we opened  a support ticket Case 04591170.
Informatica support suggested using Rest V2 with Swagger file to delete the CustomerV3 from D365. 
Now we are facing another issue, IICS is able to auto generate the "Access Token" when the D365 org is behind our UKG org, if it's not behind the firewall it is failed to auto generate and the job fails with the error message

[ERROR] Failed to establish a connection because of the following error: java.io.EOFException 

However, when we hit "Generate  Access Token", new token is being generated and then the job runs fine. The token is active for 60 mins. so when ever we want to run the job we will have to generate the token manually.  

Please advise how can we configure the restv2 connector to connect with D365 outside UKG firewall.

**Closing Notes:**
We have given a patch to customer which helps to mitigate the issue, we have recommended not to use restv2 ( to use only for testing ) once customer gets fixed native connector from informatica .

---

# Not able to update Oracle table in Target with SQL Server table as Source

**Case Number:** 4602551

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2024-01-11

**Description:**
We are trying to update 2 columns in Oracle Target table having datatype varchar(1) and varchar(2000)  using a double column(Appears as double in IICS but in Oracle it is NUMBER) as key, but the mapping is failing with the error mentioned in the error message.
Source as SQL Server has datatype:
 Staging_ID as decimal(38) and varchar(1),varchar(2000) as the other 2 required columns.

Mapping Name for your reference:
M_UPDATE_OEBS_UKG_INV_INT_D365_STAGING
Path: Integrations\Oracle_D365_Invoices

Attached the session log too for your reference.
Please try to contact me(Yash Chheda) preferably during IST time(11.30AM-8.30 PM)

**Closing Notes:**
Initially, we faced an issue with the mapping  :M_UPDATE_OEBS_UKG_INV_INT_D365_STAGING_18Which is resolved after removing the expression transformation and syncing the metadata.
Then we also configured the one-to-one mapping where the extra field is added but it is the same metadata fails with the same error. After changing the datatype of RECORD_STATUS to NCHAR(1) instead of VARCHAR2(1 BYTE) in the Oracle table, the issue is resolved as each character needs 2 bytes for storage that&#39;s why varchar2(1 byte) was not working.

---

# Need Information on shared storage solution

**Case Number:** 4600121

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-01-05

**Description:**
Hi Team,

In the current configuration, each organisation has two secure agents.These secure agents use NFS for shared directories that contain parameter files and source/target files.   
This appears to be a poor solution for load balancing because when the primary node fails, shared directories become unavailable.  
We want to get rid of NFS and replace it with another shared storage location. Could you please tell me what else I can use or what your recommendations are?

Thanks,
Inderjeet Singh

**Closing Notes:**

Consider exploring the use of external file structures that can be mounted on secure agent machines as NFS shared drives, like those available on AWS or Azure file systems. This setup ensures that the shared drive is hosted by an external endpoint rather than the secure agent machines, helping to mitigate potential issues.
Below is the documentation for your reference:
<a href="https://docs.aws.amazon.com/filegateway/latest/files3/CreatingAnNFSFileShare.html" target="_blank">https://docs.aws.amazon.com/filegateway/latest/files3/CreatingAnNFSFileShare.html</a>
If the secure agent machine from the Informatica side has access to the NFS-mounted path, it will be capable of reading files from the NFS path, regardless of whether the Linux machines are hosted on the GCP platform or any other platform.
It is essential to maintain continuous accessibility to the NFS path for the secure agent machine. Alternatively, as advised in our prior communication, you can utilize external NFS systems and integrate them into your agent machine. Please consult with your relevant team for further assistance on this infrastructure requirement, as our expertise is limited in providing specific recommendations for your setup.


---

# IICS secure agent migration

**Case Number:** 4599409

**Priority:** P3

**Environment:** QA

**Created Date:** 2024-01-04

**Description:**
Hi Team,

We have 2 secure agent in each org which are hosted on-perm now infra team has decided to move every thing in CGP host VM so we want to understand what should be  migration approach and what all aspects we should check.

**Closing Notes:**
Please find the below answers
1) What approach we should follow ? Lift and shift or Installation new secure agent ?
Please refer below KB
<a href="https://knowledge.informatica.com/s/article/451986?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/451986?language=en_US</a><a href="https://knowledge.informatica.com/s/article/526096?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/526096?language=en_US</a>
2) How tomigrate asset which are publish on Secure agent group or induvial secure agent?
Please have the assets pointed to secure agent group instead of individual secure agent, so you don&#39;t want to migrate any asset as you will be adding newly installed secure agent in the same secure agent group. You don&#39;t have to copy the connections as well as its stored on cloud.
3) if we go with new installation what all directory we should copy from old VM to new VM.
<span style="font-family: Calibri, sans-serif; font-size: 11pt;">This will be helpful to take required backups in order to avoid any impact. Following are some useful points mentioned here.</span>
<ul><li><strong style="font-family: Calibri, sans-serif; font-size: 11pt;">Verify the following things-</strong><span style="font-family: Calibri, sans-serif; font-size: 11pt;">Review the Org for any ODBC type connections</span></li><li><span style="font-family: Calibri, sans-serif; font-size: 11pt;">JDBC_Ic connections</span></li><li><span style="font-family: Calibri, sans-serif; font-size: 11pt;">SAP connections</span></li><li><span style="font-family: Calibri, sans-serif; font-size: 11pt;">If you have any custom packages, jar, patches that Informatica has given you for any fix or EBF, kindly keep them with you and re-apply them after installing agent</span></li><li><strong style="font-family: Calibri, sans-serif; font-size: 11pt;">Ensure required backups-</strong><span style="font-family: Calibri, sans-serif; font-size: 11pt;">The above connections have system dependency on specific drivers, JARs, and SAP transport files for SAP connections. Ensure you take a backup of those files.</span></li><li><strong style="font-family: Calibri, sans-serif; font-size: 11pt;">It is always useful to take a full Agent folder backup.</strong><span style="font-family: Calibri, sans-serif; font-size: 11pt;"> If possible take it outside of the Agent machine or at least in the other Drive in the agent.</span></li><li><strong style="font-family: Calibri, sans-serif; font-size: 11pt;">Pre-checks before old Agent un-installation</strong></li><li><span style="font-family: Calibri, sans-serif; font-size: 11pt;">backup of the user parameter files</span></li><li><span style="font-family: Calibri, sans-serif; font-size: 11pt;">Infa Agent Dir/Apps/Runajobcli/restenv.properties</span></li><li><span style="font-family: Calibri, sans-serif; font-size: 11pt;">Infa Agent Dir/Date Integration Server/ext</span></li><li><span style="font-family: Calibri, sans-serif; font-size: 11pt;">back up of any custom files or folders If you have placed them within the agent directory</span></li></ul>
<ul><li><strong style="font-family: Calibri, sans-serif; font-size: 11pt;">Post-checks after Successful New Agent installation</strong></li><li><span style="font-family: Calibri, sans-serif; font-size: 11pt;">Ensure you replace the above backup files in the same place</span></li><li><span style="font-family: Calibri, sans-serif; font-size: 11pt;">Ensure you re-apply the patches</span></li></ul>
Also, Check and verify all the following steps while migrating the agent: <ol><li>Mappings and other assets created on IICS are dependent on the Runtime Environment Group and not the agent, so it is possible to <a href="https://docs.informatica.com/integration-cloud/data-integration/current-version/getting-started/installing-secure-agents/secure-agent-installation-on-windows/downloading-and-installing-the-secure-agent-on-windows.html" target="_blank">install new agent in the </a>linux machine and add that agent to the Runtime Environment Group that is been used by all assets.</li><li>Now with this agent also if all the assets and connections work fine, then remove the old agent from this group.</li><li>Before that make sure to edit all the flat file connections and file path-based connections to same format and also get the new drivers and Jar files. (Especially if JDBC and ODBC connections are used)</li><li>Copy all Jar files if any (If Java transformation is used anywhere).</li><li>After adding the new agent to the group, compare and match all the agent properties</li><li>Also can take a backup of the infaagent directory from the Linux machine (just in case any custom files or configurations are added to the agent) and it can be shut down.</li><li>Verify the supported version of OS and other components in the <a href="https://knowledge.informatica.com/s/article/DOC-17579?language=en_US" target="_blank">PAM</a> before migrating.</li><li>Rename the Agent and Group as needed to avoid editing processes in Cloud Application Integration (CAI) that are deployed on specific agents.</li><li>Ensure to take all the required backups and match the folder structure the same as before to avoid any issues.</li><li>Once this is done, stop the old Linux agent and test the new agent explicitly.</li><li>After the testing is done, remove the old Linux agent from the group.</li><li>With regards to the CAI, ensure to move the certificates if there are any to the new server. Also, check if there are any BPEL processes present and if there are any re-deploy them again on the linux server. You can take the complete backup of process-engine folder.</li><li>Make sure to re-publish all the CAI assets after making changes to the agent group.</li></ol>




---

# XML file not generating in desired format

**Case Number:** 4598541

**Priority:** P2

**Environment:** PROD

**Created Date:** 2024-01-02

**Description:**
We are trying to create a XML file for the Header and Lines data of an object, sample metadata XML for which is attached in the request.
It creates record seperately with  seperate root (e.g. document in our case) wherein records should be under Header and Lines..in the format present in the metadata xml.
Please help us on resolving this!!
NA INVOICES is the metadata xml file
Mapping64 is the output file(which is incorrect ideallY!)

**Closing Notes:**
Provided the sample mapping to the customer requirement.Case closure confirmed.

---

# Writing data to very slow on D365 (Microsoft Dynamics 365 for Operations)

**Case Number:** 4594085

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-12-15

**Description:**
We are integrating the Contact data from Salesforce to D365 (Microsoft Dynamics 365 for Operations). and to process 130K records it's taking almost 10 hours.

There is not transformation logic, it's a straight load. 

Org id: kDoSzQdObwUf3aZWGFLyIC
mapping name: mc_RAJ_POC_IDS_D365_PartyContactV3_insert


Please advise how to improve the performance.

**Closing Notes:**
Can you kindly enable partitioning on both source and target and share the logs? Please refer to the document for enabling the partitioning options.
<a href="https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/microsoft-dynamics-365-for-sales-connector/mappings-and-mapping-tasks-with-microsoft-dynamics-365-for-sales/key-range-partitioning/configuring-key-range-partitioning.html" target="_blank">https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/microsoft-dynamics-365-for-sales-connector/mappings-and-mapping-tasks-with-microsoft-dynamics-365-for-sales/key-range-partitioning/configuring-key-range-partitioning.html</a>


---

# Error file for D365 rejected records

**Case Number:** 4592184

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-12-12

**Description:**
When we use Salesforce target, the iics generates the error file and that contains the rejected record and error message. but it's not generating any such file for D365 targets.
We have a critical Invoice Integration and we want to capture the error records in the error file.

**Closing Notes:**
<span style="font-size: 14px;">Hi Raj,</span>
<span style="font-size: 14px;">Thank you for confirming the case closure.</span>
<span style="font-size: 14px;">Feature request has already been raised for the same FR → CCON-90902 for Support for</span><strong style="font-size: 14px;"> FR : Require error file directory and forward Rejected rows</strong><span style="font-size: 14px;">  </span><span style="font-size: 14px;">The requested feature will be reviewed by our Product Management team and R&amp;D - and will be implemented in one of the future releases based on the effort and complexity involved.</span><span style="font-size: 14px;"> </span><span style="font-size: 14px;"> </span><span style="font-size: 14px;">The latest status of the FR can be tracked in our network portal - </span><a href="https://network.informatica.com/s/change-request" target="_blank" style="font-size: 14px;">https://network.informatica.com/s/change-request</a>

<span style="font-size: 14px;">FYI: The same issue was raised from your team as well, on the case </span><strong style="font-size: 14px;">04559749 [Josh] </strong><span style="font-size: 14px;">in October 2023.</span>
<span style="font-size: 14px;"> </span><span style="font-size: 14px;">We will proceed with the closure of the case with your permission. Please feel free to raise a case if you need any assistance.</span><span style="font-size: 14px;"> </span><span style="font-size: 14px;">You will receive a short survey email once I mark this case for closure. Please spare two mins to give your feedback and give </span><strong style="font-size: 14px;">the highest CSAT as 5 and valuable comments as well.</strong><span style="font-size: 14px;"> </span><strong style="font-size: 14px;">Please take it up as this is important for us.</strong><span style="font-size: 14px;"> </span><span style="font-size: 14px;"> </span><span style="font-size: 14px;">Thanks,</span><span style="font-size: 14px;">Bhargav</span>

---

# Error records while writing to D365

**Case Number:** 4592180

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-12-12

**Description:**
When a record is rejected by D365 connector the log file doesn't show the failed record, but it shows the reason for failure. ex: if 10 records are rejected/error for 10 different reasons, it shows the 10 different errors, but what error belongs to what record it doesn't show.

we have a very Critical Invoice integration, where we want to see the source record id for the corresponding error message.

Attached a session log while writing the records to CustomerV3 entity it rejected few records, but didn't give the source record id or the full record.  For salesforce, or any relational database, the log shows the entire record that was attempted to write to the target.

**Closing Notes:**
<span style="font-size: 16px;">The error records are not completely written to the session log as per the design since the error message we capture from the D365 has a partial row of data. We have a feature request raised. This feature request is for writing the error rows to the error file which is not supported currently. please find the feature request number CCON-90902. We will involve your CSM in the discussion and prioritize the feature request.</span><span style="font-size: 16px;">We are marking this case for closure as the issue will be addressed and tracked via the feature request.</span>

---

# Deleteing data from Dynamics 365

**Case Number:** 4591170

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-12-11

**Description:**
we have a DI connection "D365_SvcIICS_T1" Connecting to "Microsoft Dynamics 365". The connection user in D365 belongs to LE/Legal Entity 0110, we have a requirement to delete the Customer that belongs Legal Entity 0120. When I tried to delete using DI mapping, I am getting the below error 
"	[ERROR] The request failed with the following error: [An error has occurred."No resources were found when selecting for update."] "

When I change the user to Legal Entity 0120 in D365 and then the mapping successfully deleted the customer under LE 0120.

Mapping name: MC_d365_POC_CustomerV3_delete
It's in our Dev Org, Org id: kDoSzQdObwUf3aZWGFLyIC 

Please advise how to delete the Customer under a different Legal Entity.

**Closing Notes:**
Hi Team, we have encountered with the DI connection named &quot;D365_SvcIICS_T1,&quot; which is connecting to &quot;Microsoft Dynamics 365.&quot; <strong><u>Issue:</u></strong> Our current requirement involves deleting a Customer that belongs to Legal Entity 0120, while the connection user in Dynamics 365 belongs to LE/Legal Entity 0110. However, attempts to delete the Customer using DI mapping have resulted in the following error:&quot; [ERROR] The request failed with the following error: [An error has occurred. &#39;No resources were found when selecting for update.&#39;] &quot; <strong><u>Root Cause:</u></strong> Upon investigation, it has been observed that the API call works correctly when sent to Dynamics 365 from tools such as Postman or SOAP UI. It was noted that appending &quot;?cross-company=true&quot; to the API call was required to make it work in those scenarios. This crucial detail has been identified as missing in the DI connection configuration. Therefore, the root cause of the issue is that &quot;?cross-company=true&quot; needs to be added to the connection string for the Microsoft Dynamics 365 for Operations Connector within the DI mapping. This addition is necessary to align with Dynamics 365&#39;s requirement when updating data, as indicated by our successful tests outside of IICS. It is important to note that there is an existing Feature Request (CCON-48313) to address this issue, and we recommend soft-closing this particular incident given its association with the ongoing feature request. <strong><u>Resolution Steps:</u></strong> To resolve this issue, we propose adding &quot;?cross-company=true&quot; to the connection string for the Microsoft Dynamics 365 for Operations Connector within the DI mapping. For further details and updates on the ongoing feature request, you can refer to the following link: CCON-48313. This parameter should be added to the PostMan request while making a call with Dynamics 365.
When the API call is sent to Dynamics 365 using programs like Postman or SOAP UI, it functions well but the parameter &quot;cross-company=true&quot; has to be added.
we have requested to use the same functionality in our connector and R&amp;D has been actively working on this issue now.
For further details and updates on the ongoing feature request, you can refer to the following link: CCON-48313.
<a href="https://network.informatica.com/s/ideadetail?id=0876S0000003HivQAE" target="_blank">https://network.informatica.com/s/ideadetail?id=0876S0000003HivQAE</a>
Should you have any queries or concerns regarding this matter, please feel free to reach out. We appreciate your prompt attention to this issue and look forward to a resolution.

Thanks,Sujai S  

---

# Loop Through List in DI

**Case Number:** 4589452

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-12-06

**Description:**
We are working on an integration where we would like to retrieve a list of values from a database table, then loop through that list of values calling a parameterized mapping and passing the value from the list in as an input parameter. The target will be an output XML file with Dynamic naming. Example, query a table and retrieve values 100, 200, 300 for OrgId. Then call parameterized mapping 3 times, each time passing in OrgId value as a parameter to filter the source data on in the mapping and outputting that data to a target file.

The issue we are having is how do we iterate through a list in DI mapping or DI taskflow to pass in the individual OrgId values with each mapping execution?

**Closing Notes:**
<span style="font-size: 16px;">In data integration, there is no direct way to create a separate file for each record we read from the source using the mapping. We have to make our own logic to implement our use case.</span>

---

# Unable to login on US POD4

**Case Number:** 4588422

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-12-05

**Description:**
Unable to login on US POD4

**Closing Notes:**
Please find the below RCA for the USE4 outage
<a href="https://knowledge.informatica.com/s/article/RCA-for-Incident-on-US-East-4-Services-on-December-05" target="_blank">https://knowledge.informatica.com/s/article/RCA-for-Incident-on-US-East-4-Services-on-December-05</a>


---

# Unable to see an ID value from Salesforce after Join

**Case Number:** 4581532

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-11-20

**Description:**
We have a simple mapping that is pulling data from 2 sources & joining the required data. One source is DB & other is Salesforce. We're trying to add another Salesforce source for a different object (RecordType) & join the data. 

When we test through preview, the Id from the RecordType source is visible before the Joiner but it is NOT visible from the Joiner.

If we run the mapping with verbose logs, the logs show that the ID is not being pulled.

We have tried the same thing by having a Salesforce lookup & the results were same.

**Closing Notes:**

<span style="">We tried the data preview and also checked verbose logs.</span><span style="">Initially, we faced an issue in the data preview then we checked the verbose log we got null values for the id.</span><span style="">Then I tried to understand so I asked what are the source is used and what is the use case.</span><span style="">Here there are two salesforce and the data preview is working before both expressions.</span><span style="">But in the joiner when the data is previewed the id is null and it is also null from the source.</span>Then we tried to change the object type but the customer suggested changing the Soql query in Salesforce and issue was resolvedThe issue is happen both sources have id fields.
Refer:https://knowledge.informatica.com/s/article/000174260?language=en_US
For the feature request please login to the network portal and upvote. The latest status of the FR can be tracked on our network portal - <a href="https://network.informatica.com/s/change-request" target="_blank">https://network.informatica.com/s/change-request</a> .

---

# All subtasks not visible in monitor UI

**Case Number:** 4570386

**Priority:** P2

**Environment:** PROD

**Created Date:** 2023-10-26

**Description:**
We have couple of task flow which have more than 25 subtasks .In monitor UI when we click on sub task in taskflow only 25 visible in UI screen .

Attaching screenshot in case .

Please check and let us know what is issue .

**Closing Notes:**
<ol><li style="text-align: justify;">Checked for the taskflow that has many subtasks.</li><li style="text-align: justify;">When we change the Items per page they are able to see all the subtasks</li><li style="text-align: justify;">We already raised a Bug regarding the same you can track it with POP-43035 through the network portal of Informatica.</li></ol>


---

# Inserting data to Dynamics 365 for Operations

**Case Number:** 4570261

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2023-10-25

**Description:**
Mapping name: MC_d365_POC_PartyContactV3_import
Dev ORG ID :kDoSzQdObwUf3aZWGFLyIC 

While writing the data to D365, from the session log I don't see the Odata call. 
While reading the session log shows the Odata call.

what's the Odata call batch size while inserting the records? 
How to improve the performance while writing data to D365 using the connector "Microsoft Dynamics 365 for Operations"?
what is the recommended record count to write data to D365 per exection?

**Closing Notes:**
Hi Raj,
 Thank you for confirming the case closure.
As got confirmation for case closure upon issue got resolved, refer below:
<span style="font-size: 14px;">1) Difference between Number of rows to read and Page Size in Source Advanced Properties.</span>
<span style="font-size: 14px;">2) What is the default batch size with D365 operations connector in targets?</span>
<a href="https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/microsoft-dynamics-365-for-operations-connector/mappings-and-mapping-tasks-with-microsoft-dynamics-365-for-opera/microsoft-dynamics-365-for-operations-targets-in-mappings.html" target="_blank" style="font-size: 14px;">https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/microsoft-dynamics-365-for-operations-connector/mappings-and-mapping-tasks-with-microsoft-dynamics-365-for-opera/microsoft-dynamics-365-for-operations-targets-in-mappings.html</a>

1) Difference between the Number of rows to read and Page Size in Source Advanced Properties.
Number of rows to read: total number of rows to read from top.Page Size: number of rows to read per API call (batch size).

2) What is the default batch size with the D365 operations connector in targets?
When utilizing the D365 Operations connector as the target, the default batch size is not applicable. This is because when inserting data, the operation occurs row by row. In other words, the connector does not inherently employ a batch mode for insertion. Therefore, there isn&#39;t a default value for batch size, as batch processing is not employed by default.
KB → https://knowledge.informatica.com/s/article/000211170?language=en_US
We will proceed with the closure of the case with your permission. Please feel free to raise a case if you need any assistance. You will receive a short survey email once I mark this case for closure. Please spare two mins to give your feedback and give <strong>the highest CSAT as 5 and valuable comments as well.</strong> <strong>Please take it up as this is important for us.</strong>  Thanks,Bhargav



---

# Deleteing data from Dynamics 365

**Case Number:** 4570260

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-10-25

**Description:**
we have a DI connection "D365_SvcIICS_T1" Connecting to "Microsoft Dynamics 365". The connection user in D365 belongs to LE/Legal Entity 0110, we have a requirement to delete the Customer that belongs Legal Entity 0120. When I tried to delete using DI mapping, I am getting the below error 
"	[ERROR] The request failed with the following error: [An error has occurred."No resources were found when selecting for update."] "

When I change the user to Legal Entity 0120 in D365 and then the mapping successfully deleted the customer under LE 0120.

Mapping name: MC_d365_POC_CustomerV3_delete
It's in our Dev Org, Org id: kDoSzQdObwUf3aZWGFLyIC 

Please advise how to delete the Customer under a different Legal Entity.

**Closing Notes:**
Hi Team, I have tried to call you with the contact number : 19784837968, a couple of times to convey the status/update of the case, but we are not able to reach you. As we haven&#39;t received back from you. 
<strong>FYI:</strong>
<strong style="font-family: serif; font-size: 14px;">Issue : Deleteing data from Dynamics 365 </strong><strong style="font-family: serif; font-size: 14px;">Description : </strong><span style="font-family: serif; font-size: 14px;">We have a DI connection &quot;D365_SvcIICS_T1&quot; Connecting to &quot;Microsoft Dynamics 365&quot;. The connection user in D365 belongs to LE/Legal Entity 0110, we have a requirement to delete the Customer that belongs Legal Entity 0120. When I tried to delete using DI mapping, I am getting the below error</span><span style="font-family: serif; font-size: 14px;">&quot; [ERROR] The request failed with the following error: [An error has occurred.&quot;No resources were found when selecting for update.&quot;] &quot;</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">When I change the user to Legal Entity 0120 in D365 and then the mapping successfully deleted the customer under LE 0120.</span><span style="font-family: serif; font-size: 14px;">                                          </span><span style="font-family: serif; font-size: 14px;"> </span><strong style="font-family: serif; font-size: 14px;">Analysis:</strong><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">Customer is able to delete the Legal entity outside of informatica using postman succesfully, we have attached the Response code and requested logs to the case.</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">Customer is using account is system admin user and unable to delete the other legal entity via login 0110. getting error as &quot; [ERROR] The request failed with the following error: [An error has occurred.&quot;No resources were found when selecting for update.&quot;] &quot;</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">I have been able to see the below entires in the request for the reading but not in the writing/deleting request so its been not deleting the own entries.</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">cross-company=true</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">Current Code:</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">                                          oDataRuntimeInstance.setParams(params);</span><span style="font-family: serif; font-size: 14px;">                                         if (capAttrs instanceof ReadCapabilityAttributes) {</span><span style="font-family: serif; font-size: 14px;">                                                      SEMEntitySetReadCapabilityAttributesExtension readCapabilityExtension = (SEMEntitySetReadCapabilityAttributesExtension) ((ReadCapabilityAttributes) capAttrs)</span><span style="font-family: serif; font-size: 14px;">                                                                                    .getExtensions();</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">                                                        int topRows = readCapabilityExtension.getTop();</span><span style="font-family: serif; font-size: 14px;">                                                        if(topRows &gt; 0)</span><span style="font-family: serif; font-size: 14px;">{                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.MSDAX7_GEN_TOP_ROWS_405,                                                                                                   topRows);                                                        } else if(topRows &lt; 0) {                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.MSDAX7_GEN_NEGATIVE_TOP_ROWS_409);                                                        }</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                                        int skipRows = readCapabilityExtension.getSkip();</span>
<span style="font-family: serif; font-size: 14px;">                                                        if(skipRows &gt; 0) {                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.MSDAX7_GEN_SKIP_ROWS_406,                                                                                                   skipRows);                                                        } else if(skipRows &lt; 0) {                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.MSDAX7_GEN_NEGATIVE_SKIP_ROWS_410);                                                        }</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                                        int pageSize = readCapabilityExtension.getPageSize();</span>
<span style="font-family: serif; font-size: 14px;">                                                        if(pageSize &lt; 0) {                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE,                                                                                                 Messages.MSDAX7_GEN_PAGE_SIZE_NEGATIVE_408);                                                        } else if(pageSize == 0) {                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE,                                                                                                 Messages.MSDAX7_GEN_PAGE_SIZE_DEFAULT_407);                                                        } else {                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.MSDAX7_GEN_PAGE_SIZE_404,                                                                                                   pageSize);                                                        }</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                                        contentType = ODataUtils.APPLICATION_JSON;</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                                        // Use this to initialize the runtime instance.</span>
<span style="font-family: serif; font-size: 14px;">                                                        ODataReadParams readParams = new ODataReadParams();</span>
<span style="font-family: serif; font-size: 14px;">                                                        readParams.setContentType(contentType);</span>
<span style="font-family: serif; font-size: 14px;">                                                        readParams.setServiceRoot(url);</span>
<span style="font-family: serif; font-size: 14px;">                                                      readParams.setEntitySetName(entitySetName);</span>
<span style="font-family: serif; font-size: 14px;">                                                      //readParams.setSelectFields(getSelectString());</span>
<span style="font-family: serif; font-size: 14px;">                                                        readParams.setFilterQuery(filterQuery);</span>
<span style="font-family: serif; font-size: 14px;">                                                        readParams.setSortQuery(sortQuery);</span>
<span style="font-family: serif; font-size: 14px;">                                                        readParams.setTopRows(topRows);</span>
<span style="font-family: serif; font-size: 14px;">                                                        readParams.setSkipRows(skipRows);</span>
<span style="font-family: serif; font-size: 14px;">                                                        readParams.setPageSize(pageSize);</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                                        readParams.setUrlParams(new HashMap&lt;String, String&gt;() {</span>
<span style="font-family: serif; font-size: 14px;">                                                                      private static final long serialVersionUID = 1L;</span>
<span style="font-family: serif; font-size: 14px;">                                                                      {                                                                                    put(&quot;cross-company&quot;, &quot;true&quot;);                                                                      }</span>
<span style="font-family: serif; font-size: 14px;">                                                        });</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                                      oDataRuntimeInstance.initializeRead(readParams);</span>
<span style="font-family: serif; font-size: 14px;">                                                        try {                                                                      String dataQueryUri = oDataRuntimeInstance.readDataFromSource();                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.ODATA_RDR_CONSTRUCTED_URI_303,                                                                                                   dataQueryUri);                                                         } catch (ResponseInfoException rie) {</span>
<span style="font-family: serif; font-size: 14px;">                                                                      if(rie.getInfo().getQueryURI() != null) {                                                                                   logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.ODATA_RDR_CONSTRUCTED_URI_303,                                                                                                                rie.getInfo().getQueryURI());                                                                      }</span>
<span style="font-family: serif; font-size: 14px;">                                                                      if(rie.getInfo().getResponseCode() == 401 || rie.getInfo().getResponseMessage().equalsIgnoreCase(ODataUtils.AUTHORIZATION_ERROR)) {                                                                      oDataRuntimeInstance.getParams().setAccessToken(runtimeConn.getNewAccessToken());                                                                                   oDataRuntimeInstance.resetAccessToken();                                                                                    String dataQueryUri = oDataRuntimeInstance.readDataFromSource();                                                                                   logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.ODATA_RDR_CONSTRUCTED_URI_303,                                                                                                                dataQueryUri);                                                                      } else {                                                                                    return logResponseError(rie, true);                                                                      }</span>
<span style="font-family: serif; font-size: 14px;">                                                        }</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                                        /*int responseCode = responseInfo.getResponseCode();</span>
<span style="font-family: serif; font-size: 14px;">                                                        if(responseCode == 200) {                                                                      ///Dont do anything                                                        } else if(responseCode == 401){                                                        oDataRuntimeInstance.getParams().setAccessToken(runtimeConn.getNewAccessToken());                                                                     oDataRuntimeInstance.resetAccessToken();                                                                     oDataRuntimeInstance.readDataFromSource();                                                        } else {                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE,                                                                                                 Messages.MSDAX7_GEN_REQUEST_FAILED_401, responseCode, responseInfo.getResponseMessage());                                                                      return EReturnStatus.FAILURE;                                                        }*/</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                         } else {                                                      SEMEntitySetWriteCapabilityAttributesExtension writeCapabilityExtension = (SEMEntitySetWriteCapabilityAttributesExtension) ((WriteCapabilityAttributes) capAttrs)                                                                                    .getExtensions();                                                        contentType = ODataUtils.APPLICATION_JSON;                                                        ODataWriteParams writeParams = new ODataWriteParams();                                                      writeParams.setContentType(contentType);                                                        writeParams.setServiceRoot(url);                                                      writeParams.setEntitySetName(entitySetName);                                                      writeParams.setEntityTypeName(entityTypeName);                                                      writeParams.setNamespace(recExtension.getNamespace());                                                      writeParams.setUpdateMode(ODataUtils.PARTIAL_UPDATE);                                                      oDataRuntimeInstance.initializeWrite(writeParams);                                         }</span>
<span style="font-family: serif; font-size: 14px;">                           } catch(ResponseInfoException rie) {</span>
<span style="font-family: serif; font-size: 14px;">                                         if(rie.getInfo().getQueryURI() != null) {                                                      logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.ODATA_RDR_CONSTRUCTED_URI_303,                                                                                   rie.getInfo().getQueryURI());                                         }</span>
<span style="font-family: serif; font-size: 14px;">                                         return logResponseError(rie, true);</span>
<span style="font-family: serif; font-size: 14px;">                           } catch (Exception e) {                                         logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE,                                                                     Messages.MSDAX7_GEN_REQUEST_FAILED_402, e.getMessage());                                         return EReturnStatus.FAILURE;                           }</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">Proposed Code:</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                          oDataRuntimeInstance.setParams(params);</span>
<span style="font-family: serif; font-size: 14px;">                                         if (capAttrs instanceof ReadCapabilityAttributes) {</span>
<span style="font-family: serif; font-size: 14px;">                                                      SEMEntitySetReadCapabilityAttributesExtension readCapabilityExtension = (SEMEntitySetReadCapabilityAttributesExtension) ((ReadCapabilityAttributes) capAttrs)</span>
<span style="font-family: serif; font-size: 14px;">                                                                                    .getExtensions();</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                                        int topRows = readCapabilityExtension.getTop();</span>
<span style="font-family: serif; font-size: 14px;">                                                        if(topRows &gt; 0) {                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.MSDAX7_GEN_TOP_ROWS_405,                                                                                                   topRows);                                                        }</span><span style="font-family: serif; font-size: 14px;">else if(topRows &lt; 0)</span><span style="font-family: serif; font-size: 14px;">{                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.MSDAX7_GEN_NEGATIVE_TOP_ROWS_409);                                                        }</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">                                                        int skipRows = readCapabilityExtension.getSkip();</span><span style="font-family: serif; font-size: 14px;">                                                        if(skipRows &gt; 0)</span><span style="font-family: serif; font-size: 14px;">{                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.MSDAX7_GEN_SKIP_ROWS_406,                                                                                                   skipRows);                                                        }</span><span style="font-family: serif; font-size: 14px;">else if(skipRows &lt; 0)</span><span style="font-family: serif; font-size: 14px;">{                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.MSDAX7_GEN_NEGATIVE_SKIP_ROWS_410);                                                        }</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">                                                        int pageSize = readCapabilityExtension.getPageSize();</span><span style="font-family: serif; font-size: 14px;">                                                        if(pageSize &lt; 0)</span><span style="font-family: serif; font-size: 14px;">{                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE,                                                                                                 Messages.MSDAX7_GEN_PAGE_SIZE_NEGATIVE_408);                                                        }</span><span style="font-family: serif; font-size: 14px;">else if(pageSize == 0)</span><span style="font-family: serif; font-size: 14px;">{                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE,                                                                                                 Messages.MSDAX7_GEN_PAGE_SIZE_DEFAULT_407);                                                        }</span><span style="font-family: serif; font-size: 14px;">else</span><span style="font-family: serif; font-size: 14px;">{                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.MSDAX7_GEN_PAGE_SIZE_404,                                                                                                   pageSize);                                                        }</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">                                                        contentType = ODataUtils.APPLICATION_JSON;</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">                                                        // Use this to initialize the runtime instance.</span><span style="font-family: serif; font-size: 14px;">                                                        ODataReadParams readParams = new ODataReadParams();</span><span style="font-family: serif; font-size: 14px;">                                                        readParams.setContentType(contentType);</span><span style="font-family: serif; font-size: 14px;">                                                        readParams.setServiceRoot(url);</span><span style="font-family: serif; font-size: 14px;">                                                      readParams.setEntitySetName(entitySetName);</span><span style="font-family: serif; font-size: 14px;">                                                      //readParams.setSelectFields(getSelectString());</span><span style="font-family: serif; font-size: 14px;">                                                        readParams.setFilterQuery(filterQuery);</span><span style="font-family: serif; font-size: 14px;">                                                        readParams.setSortQuery(sortQuery);</span><span style="font-family: serif; font-size: 14px;">                                                        readParams.setTopRows(topRows);</span><span style="font-family: serif; font-size: 14px;">                                                        readParams.setSkipRows(skipRows);</span><span style="font-family: serif; font-size: 14px;">                                                        readParams.setPageSize(pageSize);</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">                                                        readParams.setUrlParams(new HashMap&lt;String, String&gt;() {</span><span style="font-family: serif; font-size: 14px;">                                                                      private static final long serialVersionUID = 1L;</span><span style="font-family: serif; font-size: 14px;">                                                                      </span><span style="font-family: serif; font-size: 14px;">{                                                                                    put(&quot;cross-company&quot;, &quot;true&quot;);                                                                      }</span>
<span style="font-family: serif; font-size: 14px;">                                                        });</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                                      oDataRuntimeInstance.initializeRead(readParams);</span>
<span style="font-family: serif; font-size: 14px;">                                                        try {                                                                      String dataQueryUri = oDataRuntimeInstance.readDataFromSource();                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.ODATA_RDR_CONSTRUCTED_URI_303,                                                                                                   dataQueryUri);                                                         } catch (ResponseInfoException rie) {</span>
<span style="font-family: serif; font-size: 14px;">                                                                      if(rie.getInfo().getQueryURI() != null) {                                                                                   logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.ODATA_RDR_CONSTRUCTED_URI_303,                                                                                                                rie.getInfo().getQueryURI());                                                                      }</span>
<span style="font-family: serif; font-size: 14px;">                                                                      if(rie.getInfo().getResponseCode() == 401 || rie.getInfo().getResponseMessage().equalsIgnoreCase(ODataUtils.AUTHORIZATION_ERROR)) {                                                                      oDataRuntimeInstance.getParams().setAccessToken(runtimeConn.getNewAccessToken());                                                                                   oDataRuntimeInstance.resetAccessToken();                                                                                    String dataQueryUri = oDataRuntimeInstance.readDataFromSource();                                                                                   logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.ODATA_RDR_CONSTRUCTED_URI_303,                                                                                                                dataQueryUri);                                                                      } else {                                                                                    return logResponseError(rie, true);                                                                      }</span>
<span style="font-family: serif; font-size: 14px;">                                                        }</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                                        /*int responseCode = responseInfo.getResponseCode();</span>
<span style="font-family: serif; font-size: 14px;">                                                        if(responseCode == 200) {                                                                      ///Dont do anything                                                        } else if(responseCode == 401){                                                        oDataRuntimeInstance.getParams().setAccessToken(runtimeConn.getNewAccessToken());                                                                     oDataRuntimeInstance.resetAccessToken();                                                                     oDataRuntimeInstance.readDataFromSource();                                                        } else {                                                                     logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE,                                                                                                 Messages.MSDAX7_GEN_REQUEST_FAILED_401, responseCode, responseInfo.getResponseMessage());                                                                      return EReturnStatus.FAILURE;                                                        }*/</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                         } else {</span>
<span style="font-family: serif; font-size: 14px;">                                                      SEMEntitySetWriteCapabilityAttributesExtension writeCapabilityExtension = (SEMEntitySetWriteCapabilityAttributesExtension) ((WriteCapabilityAttributes) capAttrs)</span>
<span style="font-family: serif; font-size: 14px;">                                                                                    .getExtensions();</span>
<span style="font-family: serif; font-size: 14px;">                                                        contentType = ODataUtils.APPLICATION_JSON;</span>
<span style="font-family: serif; font-size: 14px;">                                                        ODataWriteParams writeParams = new ODataWriteParams();</span>
<span style="font-family: serif; font-size: 14px;">                                                      writeParams.setContentType(contentType);</span>
<span style="font-family: serif; font-size: 14px;">                                                        writeParams.setServiceRoot(url);</span>
<span style="font-family: serif; font-size: 14px;">                                                      writeParams.setEntitySetName(entitySetName);</span>
<span style="font-family: serif; font-size: 14px;">                                                      writeParams.setEntityTypeName(entityTypeName);</span>
<span style="font-family: serif; font-size: 14px;">                                                      writeParams.setNamespace(recExtension.getNamespace());</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">                                                      writeParams.setUpdateMode(ODataUtils.PARTIAL_UPDATE);</span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;"> </span>
<span style="font-family: serif; font-size: 14px;">writeParams.setUrlParams(new HashMap&lt;String, String&gt;() {</span>
<span style="font-family: serif; font-size: 14px;">                                                                      private static final long serialVersionUID = 1L;</span>
<span style="font-family: serif; font-size: 14px;">                                                                      {                                                                                    put(&quot;cross-company&quot;, &quot;true&quot;);                                                                      }</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">                                                      oDataRuntimeInstance.initializeWrite(writeParams);</span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;"> </span><span style="font-family: serif; font-size: 14px;">                                         }</span><span style="font-family: serif; font-size: 14px;">                           } catch(ResponseInfoException rie) {</span><span style="font-family: serif; font-size: 14px;">                                         if(rie.getInfo().getQueryURI() != null)</span><span style="font-family: serif; font-size: 14px;">{                                                      logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE, Messages.ODATA_RDR_CONSTRUCTED_URI_303,                                                                                   rie.getInfo().getQueryURI());                                         }</span><span style="font-family: serif; font-size: 14px;">                                         return logResponseError(rie, true);</span><span style="font-family: serif; font-size: 14px;">                           } catch (Exception e)</span><span style="font-family: serif; font-size: 14px;">{                                         logger.logMessage(MessageBundle.getInstance(), ELogLevel.TRACE_NONE,                                                                     Messages.MSDAX7_GEN_REQUEST_FAILED_402, e.getMessage());                                         return EReturnStatus.FAILURE;                           }</span><span style="font-family: serif; font-size: 14px;"> </span>
 The case can&#39;t be kept for inactive for so long, we are soft closing the case. If the issue still exists, you have the option to re-open the ticket within 30 days from the day of case closure, or you can raise a new case for further assistance if needed. Regards,Bhargav

---

# Access IICS API via PostMan with SSO

**Case Number:** 4569205

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-10-24

**Description:**
Trying to work with IICS API via Postman in order to access scheduling and run times for Data Integration mappings. The issue is our IICS Org is setup with SSO so the standard API calls do not allow me access from Postman. I would like to learn how I can login into IICS API with Postman when our Org is using SSO login. Our URL for accessing IICS org is https://dev-iics.sso.ukg.com

**Closing Notes:**
The customer had followed a different approach to follow their use case.They will reach out to us if will face any issues.

---

# Hosted or Azure based Secure Agent for integrating On-premise applications

**Case Number:** 4563996

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-10-12

**Description:**
Some questions about Hosted or Azure based Secure Agent for integrating On-premise applications

1. Can we use Hosted (Informatica hosted) or Azure based Secure Agent for extracting or loading data from / to On-premise applications & databases? Currently, we use locally hosted secure agent, installed within UKG's network.
2. Any limitations?
3. Provide information on setup needed to enable connectivity

**Closing Notes:**
Thank you for confirming the case closure. Once we close the case you will get a feedback link please provide the highest rating as feedback. It will be highly appreciated.Also, please take a couple of minutes to provide your valuable comments in the feedback survey.


Regards,
Faraz

---

# Apply license for D365 Operations Connector

**Case Number:** 4561842

**Priority:** P2

**Environment:** PROD

**Created Date:** 2023-10-09

**Description:**
Recently PO was processed to purchase Microsoft Dynamics 365 Operations connector.
This has not been applied to ALL Orgs correctly yet. Please do so asap, this is impacting our development.
                Dev – Expiry still seen as Oct 7,2023, this should be Feb 26,2025
                QA - Connector not enabled
                UAT - Connector not enabled
                Pre-Release - Connector not enabled
                PROD – Connector looks correct
PO# PO 1001002313.

Please email or call me if any doubts.

**Closing Notes:**
I have enabled the connection for your orgs.

---

# Advanced taskflow concurrent execution

**Case Number:** 4561348

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-10-06

**Description:**
Hi,

We have a CDI advanced taskflow (TF_UPSTREAM_REVPRO) which recently had 2 instances running concurrently in production causing data inconsistency issues.

Looking at options to prevent such an occurrence again, found the below article which states that selecting "Disable concurrent execution" in the Advanced properties section of "Start" in taskflow will prevent a new instance of a taskflow from starting if one is already running. https://docs.informatica.com/integration-cloud/data-integration/current-version/taskflows/taskflows/setting-taskflow-properties/advanced-properties.html

I was able to verify this behavior in our Dev environment by scheduling a job 5 minutes apart. The second instance did not start. I also tried running the taskflow again manually when one instance was already running but did not see a new instance in "My Jobs" or the monitor in both cases. However, I got a pop up message "Taskflow started" and noticed that there was no explicit error message on screen about failure to start a new instance of the job because another one was running. 

Is there a way to be notified or get an error message when a second instance fails to start because a previous instance is already running (or suspended)?

Thanks,
Anita

**Closing Notes:**
Hi Anita,
As discussed over the Zoom call with Raj over the case → <span style="font-size: 14px;">04570261 we are proceeding with case closure. </span>If the issue still exists, you have the option to re-open the ticket within 30 days from the day of case closure, or you can raise a new case for further assistance if needed.
<strong>Solution conveyed over the case communication:</strong>
→ Currently, we have no other workaround as well as, to identify to get notification/to check or see in log information/tracking for second instance of the job queue up to run later.
→ If you enabled &quot;Disable Concurrent Task flows&quot; option for a schedule Task flow, &quot; to track or show as pop up message as failed because of a previously running instance using a log on the agent server&quot; like this requirement is valid but still it was not available in our IICS.
So that we have taken this feature as high priority, and we have forwarded the request to Informatica R&amp;D team to prioritize the request.

<strong>FYI:</strong>
When Task flow is already running, when you click on the run again it does not show any error/warning messages. Rather, it just says &#39;<strong>Started</strong>&#39;, but task flow does not run.
<strong>This feature request is to print a proper error message/ warning when the user triggers the same Job again.</strong>
This was expected to be addressed in the future releases of the product.
<strong>→ </strong><a href="https://network.informatica.com/s/global-search/%20#q=TF-2259&amp;t=All&amp;sort=relevancy" target="_blank">https://network.informatica.com/s/global-search/%20#q=TF-2259&amp;t=All&amp;sort=relevancy</a>
 You can also work with your CSM - Akshay Kashyap (akashyap@informatica.com) to help prioritize this feature. 
Regards,Bhargav


---

# Microsoft D365 Connector

**Case Number:** 4559749

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-10-04

**Description:**
We are implementing the Microsoft D365 connector to integrate data from Oracle db to Microsoft D365. There is a requirement to capture the error messages from the D365 connector whenever records are unsuccessful in loading to D365. Given the the D365 connector does not have error file output functionality we would like to learn the best practices for capturing these error messages on failed executions. Can you please share IICS best practices for handling failures and capturing error messages when using the D365 connector, or share how other clients are handling these scenarios when using the D365 connector?

**Closing Notes:**
<span style="font-size: 16px;">Hi Team,</span><span style="font-size: 16px;">I tried to reach you over the provided number to discuss this issue, but I was not able to connection with you as the line was busy.</span>
<span style="font-size: 16px;">This option is not available as of now and this has be tracked as an enhancement, I tried to test a few things on my end, but I was not able to be successful on getting the error files as well.</span>
<span style="font-size: 16px;">I have opened a enhancement request for the same.</span><span style="font-size: 16px;">Change request number - CCON-90902</span><span style="font-size: 16px;">https://network.informatica.com/s/ideadetail?id=0876S000000g6mDQAQ</span>
<span style="font-size: 16px;">Kind Regards,</span><span style="font-size: 16px;">Ramanuja.</span>


---

# DH Key Size of 1024 disable

**Case Number:** 4557144

**Priority:** P3

**Environment:** QA

**Created Date:** 2023-09-28

**Description:**
Hi Team,

Will DH Key Size of 1024 disable automatically after upgrade or customer has to manually do it .

In pre-release environment ,it was not disabled and had manually updated java security file
Thanks,

**Closing Notes:**
Oct release is by default Enabled for 2048 Key size and old versions are disabled here.
There is no action needed from the user here.
Please do not edit the file as it may cause service disruptions.


---

# FAQs on D365 Connector

**Case Number:** 4546180

**Priority:** P3

**Environment:** NA

**Created Date:** 2023-09-06

**Description:**
1) Difference between Number of rows to read and Page Size in Source Advanced Properties.

2) What is the default batch size with D365 operations connector in targets?

https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/microsoft-dynamics-365-for-operations-connector/mappings-and-mapping-tasks-with-microsoft-dynamics-365-for-opera/microsoft-dynamics-365-for-operations-targets-in-mappings.html

**Closing Notes:**
1) Difference between the Number of rows to read and Page Size in Source Advanced Properties.
Number of rows to read: total number of rows to read from top.Page Size: number of rows to read per API call (batch size).

2) What is the default batch size with the D365 operations connector in targets?
When utilizing the D365 Operations connector as the target, the default batch size is not applicable. This is because when inserting data, the operation occurs row by row. In other words, the connector does not inherently employ a batch mode for insertion. Therefore, there isn&#39;t a default value for batch size as batch processing is not employed by default.


---

# CI/CD Prod deployment

**Case Number:** 4543432

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-08-31

**Description:**
We are implementing CI/CD for automatic IICS code deployment. We have DEV,QA, and PROD branches where IICS code has placed We are migrating from DEV to QA by cherry packing, deploying in the QA branch, and then pushing code into IICS QA. We want to understand how to migrate code from QA to Prod. Due to ongoing testing/bug, a couple of deployments that went code QA should not be deployed in Prod. Please let us know how we can tackle this

**Closing Notes:**
(empty)

---

# CI/CD Prod deployment

**Case Number:** 4542122

**Priority:** P2

**Environment:** QA

**Created Date:** 2023-08-29

**Description:**
We are implementing CI/CD for automatic IICS code deployment. We have DEV,QA, and PROD branches where IICS code has placed We are migrating from DEV to QA by cherry packing, deploying in the QA branch, and then pushing code into IICS QA. We want to understand how to migrate code from QA to Prod. Due to ongoing testing/bug, a couple of deployments that went code QA should not be deployed in Prod. Please let us know how we can tackle this

**Closing Notes:**
Delivered through AAE

---

# Extend trial license for D365 Connector

**Case Number:** 4538939

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-08-22

**Description:**
D365 Connector was enabled in IICS Dev Org via Case# 04527981. Request you to extend the connector for 2 months (Until 31/Oct/2023). We are in the process of starting  a new program to implement D365 functionality. Program is running late, hence need some more time to POC the D365 Connector. 
Let me know if any issue.

**Closing Notes:**
I have extended the connection for 30 days.

---

# Taskflow is still in running state but the subtasks are completed and end time is updated in the monitor

**Case Number:** 4537365

**Priority:** P2

**Environment:** PROD

**Created Date:** 2023-08-18

**Description:**
Hi Team,
Taskflow is still in a running state but the subtasks are completed and the end time is updated in the monitor.

Thanks,
Inderjeet Singh

**Closing Notes:**
<span style="font-size: 14px;">We are currently working on a possible fix for this issue. However, since this is in a critical flow, it will need to be reviewed by a wider audience and will require some effort. We are planning to deliver this fix in the April Major release.</span>

---

# Functionality around CDI Connector for Dynamics 365 Finance & Operations

**Case Number:** 4536401

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-08-16

**Description:**
Enabled trial for CDI Connector for Dynamics 365 Finance & Operations. Before deciding on the continued use, need an overview on below -   - Functionality  - Known limitations

**Closing Notes:**
(empty)

---

# Change IICS login page on session out

**Case Number:** 4534261

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-08-11

**Description:**
Hi team,

We recently enabled SSO for Informatica dev org and User are using vanity URL to login with SSO .

On the session log out and timeout by default IICS login page appearing .

We want log out page to redirect to Vanity URL.

Could you please check let us know if we can do this 
.

Thanks,
Inderjeet Singh

**Closing Notes:**
Unfortunately its not possible and you will be redirected to the login page itself. 

---

# IICS-DevOps, Is there is way to export only specific code from informatica

**Case Number:** 4533622

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2023-08-10

**Description:**
Hi Team,
IICS-DevOps, Is there is way to export only specific code from informatica based on git branches.

For example, if a developer checks-in for one asset and other developer checks-in something for the same asset, but we want only changes to be deployed for 1st check-in. Is there is any way to export based on git branches. As of now we are using REST API for exporting asset from informatica.

**Closing Notes:**
When we do a check-in operation on github, it is pushed to github as a version.We could retrieve the desired asset version using the pull operation in IICS.
Please refer to the below documentation for more information in pull operation.https://docs.informatica.com/integration-cloud/data-integration/current-version/asset-management/source-control/source-control-pulls/pulling-an-object.html

---

# IICS UI slow after Database Maintenance on US EAST 4

**Case Number:** 4531413

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-08-07

**Description:**
Hi Team,

We're observing slowness in IICS UI after Database Maintenance on US EAST 4

Please check issue priority

**Closing Notes:**
I could see the RCA is published for the outage. Hence, marking the case for closure now.<a href="https://knowledge.informatica.com/s/article/RCA-incident-for-US-East-4-Services-on-Aug-07" target="_blank">Support (informatica.com)</a>

Please reach out in case of any further queries/concerns.

---

# User deletion warning

**Case Number:** 4530420

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2023-08-04

**Description:**
Hi team,

When i'm deleting one user in Org I'm getting below warning . What does it mean and what is impact of this .

This user owns assets, tasks, or jobs. which will become unassigned if you delete the user. Are you sure you want to delete this user?

Thanks,
Inderjeet Singh

**Closing Notes:**
Went on a call and explained that Warning which occurred when deleting the user does not have any impact.

---

# Trial license for D365 Connector

**Case Number:** 4527981

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-07-31

**Description:**
Please enable trial license for D365 Connectors in Dev ORG (kDoSzQdObwUf3aZWGFLyIC).
Connectors - 
Microsoft Dynamics 365 Finance 
Microsoft Dynamics 365 Operations

**Closing Notes:**
The Microsoft Dyanmics 365 trial connectors have been enabled.

---

# Notes to  ContentNotes with gibberish data

**Case Number:** 4508776

**Priority:** P3

**Environment:** NA

**Created Date:** 2023-06-21

**Description:**
Body filed data is getting corrupted  while loading data from Salesforce Note to Salesforce ContentNote object. Please see the attached screenshot for more details.
This issue is happening for few records only many of the records got loaded without any issue.

**Closing Notes:**
We faced the same issue when we tried inserting the data manually using workbench. The customer will check with salesforce team to fix this issue.

---

# Data synchronization completed in session log but monitor stil running

**Case Number:** 4505507

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-06-14

**Description:**
Hi Team,

Under taskflow TF_LOAD_U_SF_EDW_SALES_RECAP -> DSS_SFDC_ULTI_EDW_Datalake_AccountHistory-782  - In session log Data synchronization completed but in monitor it's still showing running .

Could you please check and let us know what is issue .

Thanks,
Inderjeet Singh

**Closing Notes:**
The issue has been fixed.

---

# Devops Strategy for Informatica cloud

**Case Number:** 4504860

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-06-13

**Description:**
Hi Team,    We want implement Devops for Informatica cloud so we want understand from Informatica team how can we achieve this.    Thanks,  Inderjeet Singh

**Closing Notes:**
(empty)

---

# IICS loaded not visible in table

**Case Number:** 4490514

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-05-15

**Description:**
Hi Team,

As per session log ,IICS job mct_LK_SF_ESR_DC_CASE_STAGE loaded data in SQL server table but we don;t see data in table .Please call me +

91-8105259235 .

Thanks,
Inderjeet Singh

**Closing Notes:**
Suggested steps:We see that the data is being processed as expected from the session logs but the DB count is less compared to the record count in the session logs.Therefore, asked the customer to have a flat file connection at the target connection and check whether the data is getting processed as expected. If there is no difference seen in the record count of the target object and the record count from the session logs, then, please contact your DBA to understand why the database is not loading the complete data.
The customer confirmed a case closure.If the issue is seen, please feel free to re-open the case within 30 days of the current case closure and we shall reach out to you right away.

---

# DSS using OBM job keeps on getting triggered in iics production

**Case Number:** 4490325

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-05-12

**Description:**
we have a DSS job 'DSS_OBM_KR_ULTI_SFDC_KRONOS_OPPORTUNITY__C' and that is triggered by Salesforce using Out Bound Message. We deactivated the SF production workflow that is calling this OBM, and this OBM still runs. we have a huge data migration project currently in progress and we don't want this data sync to be run.  we have many SF non-prod orgs and checks all of them and none of them are calling this OBM. we need help to understand from what SF org this OBM is getting triggered and how to stop it from iics. we updated the OBM property from 'Schedule' tab 'Do not run', but still this DSS is keep on getting executed.
IICS ORG ID: 1PvDLigbbUMlt6GfKWsb4C

Your immediate response is highly appreciated.

**Closing Notes:**
<span style="font-family: verdana; font-size: 14px;">There should few messages that are stuck in the Agent&#39;s OBM queue and thus causing the task to be retriggered frequently. And due to the user lockedout error, the messages are not getting processed in each retry of the task and this it is getting triggered forever.</span>
<span style="font-size: 14px; font-family: verdana;">We checked the tomcat log for both agents.</span>
<span style="font-size: 14px; font-family: verdana;">Its seen that the, 144315th execution of the task first failed due to USERLOCKEDOUT issue and since then they should be facing this issue.(for connection Ultimate_SFDC)</span><span style="font-size: 14px; font-family: verdana;">Option:</span><span style="font-size: 14px; font-family: verdana;">You can try to fix the USER LOCKEDOUT issue for the salesforce connection and that would help the task to process the stuck messages and continue to behave normally.</span>
<span style="font-size: 14px; font-family: verdana;">Alternatively, You can try to STOP-START DIS /Spin up new version of DIS and make sure that old version goes down/ restart the whole agent, for agent </span><a href="https://pap-infocloud1.us.kronos.com/" target="_blank" style="font-size: 14px; font-family: verdana;">pap-infocloud1.us.kronos.com</a><span style="font-size: 14px; font-family: verdana;">.</span>
<span style="font-size: 14px; font-family: verdana;">How to Spin new DIS:</span><a href="https://knowledge.informatica.com/s/article/How-To-Spin-a-new-Version-of-Data-Integration-Server-DIS-using-IICS?language=en_US" target="_blank" style="font-size: 14px; font-family: verdana;">https://knowledge.informatica.com/s/article/How-To-Spin-a-new-Version-of-Data-Integration-Server-DIS-using-IICS?language=en_US</a>
<span style="font-family: verdana; font-size: 14px;">After restarting the agent issue is resolved.  As Requested raised the Feature Request </span><strong style="font-size: 14px; font-family: verdana;">CCON-60496:Clear Stuck Salesforce Out Bound Messages without Agent Restart. </strong><span style="font-size: 14px; font-family: verdana;">You can track this via network portal after 24 hours.As per your confirmation marking this case for closure. </span>

---

# Question on IICS

**Case Number:** 4487655

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-05-08

**Description:**
We are doing POC on IICS integration will SSO. We have multiple IICS Orgs in US 4 pod . We need your confirmation below point sand also need recommendations 

1)    Does IICS license depend on number of user in org .
2)    For SSO , i think that we only need SSO license but please confirm any other license require.


Also we see user provisioning through auto or SCIM.  What informatica recommend to use auto provisioning/just in time provisioning or SCIM 
We have maximum 100 users..

Thanks,
Inderjeet Singh

**Closing Notes:**
1) IICS licenses are not dependent on the number of users. However, please reach out to your CSM to know if there are any limits defined in your SLA.2) Only the SAML SSO license is needed.3) From Informatica&#39;s end, we do not provide any specific recommendations on the use of means of provisioning. Please identify the best option for your environment and go ahead with the same.

---

# I am using git to check in IICS component on Azure DevOps

**Case Number:** 4484724

**Priority:** P3

**Environment:** PRE-RELEASE

**Created Date:** 2023-05-02

**Description:**
Hi Team,

I am using GIT to check in IICS component on Azure DevOps but after check in, I can see the file name are starting with .m_userdeatilswithmanagerid.DTEMPLATE.json and ending with .json. I want to export artifact but while using the exact same name above, I am getting bad request using IICS CLI. Is there is any way to exclude the starting . (dot) and .json from the artifact name or the file name.

Please let me know anytime, if any clarification or detail is required.

**Closing Notes:**
Thank You for your time over the call.
As discussed, PFB.

&quot;this is expected behavior, we cant remove the . in the prefix and .json in the suffix automatically&quot;

<span style="font-size: 10pt;">Thank you for confirming this case for closure over the call. Please feel free to reach out to us over a new case for any further support.</span><span style="font-size: 10pt;"> </span><span style="font-size: 10pt;">The team may receive a feedback survey link upon closure of this case. It would be great if the team could provide the highest rating along with your valuable feedback in the feedback comments if the team found the support provided helpful.</span>



---

# Handler dispatch failed; nested exception is java.lang.OutOfMemoryError

**Case Number:** 4483626

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-04-28

**Description:**
Hi Team,

mapping task failed in prod with error Handler dispatch failed; nested exception is java.lang.OutOfMemoryError . When i'm opening log it downloaded older log.  i could not found any error in tomcat log .

Taskflow - TF_UPSTREAM_REVPRO 

failed mapping task - MC_SRCSTG_IDS_RPRO_INVOICE_DTLS 

error message - Handler dispatch failed; nested exception is java.lang.OutOfMemoryError: Java heap space

Thanks,
Inderjeet Singh

**Closing Notes:**
Thank You for your time over the call.

As discussed, PFB.
<span style="font-size: 10.5pt;">As discussed over the call, if you happen to see the issue again you can reopen this case, for now as the issue occurred only once, it&#39;s difficult to trace with the available traces.</span>

<span style="font-family: Roboto, sans-serif; font-size: 13.8px;">for increasing the Java Xmx setting for the Data Integration Server. For more information, refer to the following Knowledge Base article:</span>
https://knowledge.informatica.com/s/article/516046?language=en_US

<span style="font-size: 10pt;">Thank you for confirming this case for closure. Please feel free to reach out to us over a new case for any further support.</span><span style="font-size: 10pt;"> </span><span style="font-size: 10pt;">The team may receive a feedback survey link upon closure of this case. It would be great if the team could provide the highest rating along with your valuable feedback in the feedback comments if the team found the support provided helpful.</span>



---

# Question on multiple orgs

**Case Number:** 4475750

**Priority:** P3

**Environment:** QA

**Created Date:** 2023-04-13

**Description:**
Hi Team,

We're planning configure SSO in IICS . We have multiple org Dev,QA,UAT, Prod .

Could you please let us know how we can use same user email address in multiple orgs and what will be user name for each org.

Current we have user name inderjeet.singh@kornos.com.dev , inderjeet.singh@kornos.com.test, inderjeet.singh@kornos.com.uat, inderjeet.singh@kornos.com.prod but what will be when we use SSO.

Thanks
Inderjeet Singh

**Closing Notes:**
A single IDP user can be used in multiple orgs. However, a unique username for every org is auto-generated.
For example, if the IDP username is <a href="mailto:abc@xyz.com" target="_blank">abc@xyz.com</a>, the username for the multiple orgs under same pod will be as follows:<ol><li style="text-align: justify;">for dev - <a href="mailto:abc@xyz.com" target="_blank">abc@xyz.com</a></li><li style="text-align: justify;">for QA - <a href="mailto:abc@xyz.com.SAML" target="_blank">abc@xyz.com.SAML</a></li><li style="text-align: justify;">for PROD - <a href="mailto:abc@xyz.com.SAML2" target="_blank">abc@xyz.com.SAML2</a></li></ol>To customize the username, please contact you IDP vendor


---

# How to override IICS prod url with pre-release url  in IICS Asset Management CLI V2 Utility

**Case Number:** 4472638

**Priority:** P3

**Environment:** PRE-RELEASE

**Created Date:** 2023-04-06

**Description:**
Hi team,

We're using IICS Asset Management CLI V2 Utility to export object from pre-release org .

By default IICS Asset Management CLI V2 Utility is redirecting to https://dm-us.informaticacloud.com/identity-service/home  but we want to conenct  pre-release url  https://dmr-us.informaticacloud.com/ma/home .

Could you please check help us on this .

Thanks,
Inderjeet Singh

**Closing Notes:**
Used the below command to export the files:<span style="font-size: 14px;">iics export --username &lt;username&gt; --password &lt;password&gt; --region us --podHostName </span><a href="https://dmr-us.informaticacloud.com/" target="_blank" style="font-size: 14px;">dmr-us.informaticacloud.com</a><span style="font-size: 14px;"> --zipFilePath &lt;zip_file&gt; --artifacts &lt;Explore/..&gt;</span>

---

# Please able API center and Assurance service in pre-release environment

**Case Number:** 4467821

**Priority:** P2

**Environment:** PRE-RELEASE

**Created Date:** 2023-03-28

**Description:**
Hi team,

Could you please enable below services in pre-release org (2pXEyFTUC26jkSNDsVoPwO) if we licensed for this .

 
•	API Center
•	Assurance Package

**Closing Notes:**
The Assurance edition is not available in the Pre-Release POD. API Center has been enabled on the org.

---

# GITHUB for IICS

**Case Number:** 4465390

**Priority:** P3

**Environment:** NA

**Created Date:** 2023-03-22

**Description:**
Hi 
We would like to use GITHUB as source control for IICS code. Can you help us activate that

**Closing Notes:**
After enabling the License for GIT the issue is resolved

---

# DI mapping not reading all records from SQL tables

**Case Number:** 4459164

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-03-09

**Description:**
I have this mapping in Dev org MC_COMM_ESR_DC_LU_Feeditem_upd, this joins multiples SQL tables and updates one of them (ULTI_SF_COMMUNITY_FEEDITEM), and sometimes this mapping is not reading all the dataset from data base. it's SQL server on premise database.  
I have seen this on the same mapping few other times also. In first run the expected records to be extracted is 30096 , but it extracted 14029, I have executed it multiple time and then on 5th try it extracted expected records. 
and we made some updates to one of the source tables in the same mapping and as a result of that I have to run this mapping again, and this time the expected records is 30111, for seven executions it extracted only 14042 records only, then I updated the MC with the advanced session property 'set Commit interval' to 10,000 and on eight execution it completed as expected.  (and out of 7  low volume records one of the execution was failed with error 'RR_4053 Row error occured while fetching data from database. ')
When I run this on DB I see all the records returned.

This uncertain behavior causing lots of data quality issues, I have attached the logs for low volume extract, failed extracted and success.

can you take a look why this uncertain behavior.



Org ID: kDoSzQdObwUf3aZWGFLyIC
Mapping name: m_COMM_ESR_DC_LU_Feeditem_upd

**Closing Notes:**
I am trying to follow up with you on this open issue and since we have not been able to get a response from you since our last communication, I am doing a soft closure for the case.
However, if the issue still persists, please place a re-open request with the below details and we shall reach out to you right away.
Looking at the query used as part of the mapping the same table is referred in both source and target transformation not sure if any updates during the runs are causing the varied result.To verify on this can you change the target to a simple flat file and run the task a few times to see if we are seeing such varied results?


---

# CDI MCT getting hang while loading 200K records in SF & DB targets simultaneously

**Case Number:** 4454125

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-02-28

**Description:**
CDI MCT getting hang while loading 200K records in SF & DB targets simultaneously. source is same DB table
If we are processing 50K batch its successful.

Also we did few hit and try, if we load SF & DB sequentially load working fine even for 500K or 2M records. Not sure about reason for this behavior.

**Closing Notes:**
The task is getting hung or running very slowly because it is running into a deadlock because of the multiple targets. When &#39;Session Retry on Deadlock&#39; is enabled, the task will retry the write on the target when a deadlock occurs. This retry is breaking the deadlock and resolving the issue.

---

# IICS DI Long running job

**Case Number:** 4451763

**Priority:** P3

**Environment:** QA

**Created Date:** 2023-02-22

**Description:**
We have few integrations that started running for long, they never got completed. There is no recent code change and all of them were running fine until Yesterday/Today.

Mapping config name: 
1) MC_SFDC_OEBS_BILLINGS (part of taskflow  TF_SFDC_OEBS_BILLINGS)  , the last successful execution was Feb 21, 2023, 10:55 AM 
2) MC_SFDC_OEBS_CREDITNOTES (part of taskflow TF_SFDC_OEBS_CREDIT_NOTES), the last successfully execution was Feb 22, 2023, 11:25 AM.

No code changes,
MC_SFDC_OEBS_BILLINGS  the same is running in Dev  (not in production yet) ;
, and MC_SFDC_OEBS_CREDITNOTES this is running in UAT and production also.

We have enough space on disk and memory, we restarted "Data Integration Server"  on both agents in our QA environment, but nothing helped.

Last line from the log shows 
"DIRECTOR> TT_11185 [2023-02-22 17:47:54.878] No more lookup cache to build by additional concurrent pipeline in the current concurrent source set."

This is our QA environment, org id: 5mSeGwC5wLNftiAWL1ddup

Can you please help us to figure out what was the issue.

**Closing Notes:**
Issue:Job hung on while executing an job.Error:TT_11185 [2023-02-22 17:25:13.304] No more lookup cache to build by additional concurrent pipeline in the current concurrent source set
This issue will happen when there is no enough space on cache file directory. Currently there is no information why the job went on hung state for an while. To find it out we need to collect the jstack. Based on the JSTACK trace we can confirm what caused.Since the restart resolved the issue we need to wait for reoccurrence. If the issue hitting again please collect the jstack and share it with us to debug it.






---

# Long Running Mapping

**Case Number:** 4451024

**Priority:** P2

**Environment:** QA

**Created Date:** 2023-02-21

**Description:**
We are trying to troubleshoot this issue with a mapping that we have deployed to our QA Environment. The same mapping is running with no issues in our DEV Environment. Trying to understand where the issue is - we have been having Query locator issues with Salesforce and would like to understand if this is the same issue.

**Closing Notes:**
<span style="font-size: 14px;"> have checked both tasks from the test and dev environments -&gt;</span>
<span style="font-size: 14px; font-family: Arial, sans-serif;">M_SFDC_OEBS_BILLINGS_packagename_upd from</span><strong style="font-size: 14px; font-family: Arial, sans-serif;"> kDoSzQdObwUf3aZWGFLyIC</strong><span style="font-size: 14px; font-family: Arial, sans-serif;"> &amp; M_SFDC_OEBS_BILLINGS_packagename_upd from </span><strong style="font-size: 14px; font-family: Calibri, sans-serif;">5mSeGwC5wLNftiAWL1ddup</strong>
<strong style="font-size: 14px; font-family: Calibri, sans-serif;">Even though the mapping names are the same, the design of the mapping is not the same:</strong><strong style="font-size: 14px; font-family: Calibri, sans-serif;">(Please check below)</strong><span style="font-size: 14px;"><img src="/servlet/rtaImage?eid=5006S000029zAFF&amp;feoid=00N3f000000Jhqg&amp;refid=0EM6S000007LALj"></img></span><span style="font-size: 14px;"><img src="/servlet/rtaImage?eid=5006S000029zAFF&amp;feoid=00N3f000000Jhqg&amp;refid=0EM6S000007LALo"></img></span>
<span style="font-size: 14px;">As you can see certain transformations are missing in the failing environment.</span>
<span style="font-size: 14px;">Also, from the session log, we found the below:</span>
<span style="font-size: 14px;">The job started at</span><span style="font-size: 14px;">02/21/2023 14:19:35 **** Importing Connection: Conn_001CAF0B00000000001P ...</span>
<span style="font-size: 14px;">And processing all the transformations is completed in less than a second but when the executor reached the Joiner, the job didn&#39;t go further until you terminate the session at 2023-02-21 </span><strong style="font-size: 14px;">15:30:47.912.</strong>
<span style="font-size: 14px;">TRANSF_1_4_1&gt; TE_7212 [2023-02-21 14:19:42.688] Increasing [Data Cache] size for transformation [</span><strong style="font-size: 14px;">Joiner</strong><span style="font-size: 14px;">] from [63161282] to [63161928].</span><span style="font-size: 14px;">TRANSF_1_4_1&gt; CMN_1690 [2023-02-21 </span><strong style="font-size: 14px;">14:19:42.695</strong><span style="font-size: 14px;">] Created new data file [/infa1/infaagent/apps/Data_Integration_Server/data/cache/PMJNR1156544349_24_0.dat] and index file [/infa1/infaagent/apps/Data_Integration_Server/data/cache/PMJNR1156544349_24_0.idx] for </span><strong style="font-size: 14px;">Joiner [Joiner].</strong><span style="font-size: 14px;">MONITOR&gt; PETL_24092 [2023-02-21 </span><strong style="font-size: 14px;">15:30:47.912</strong><span style="font-size: 14px;">] Received request to stop session run cleanly.</span><span style="font-size: 14px;">MONITOR&gt; TM_6250 [2023-02-21 15:30:47.929] Received request to stop [s_mtt_001CAF0Z0000000001G1] from the LM. The request has been handled.</span><span style="font-size: 14px;">DIRECTOR&gt; PETL_24007 [2023-02-21 15:30:47.929] Received request to stop session run. Attempting to stop worker threads.</span>
<span style="font-size: 14px;">So, please re-check the Mapping and if possible re-import the job from the working environment with correct design and dependencies and then re-run the job and share the outcome with us.</span>


---

# Data replication behavior with salesforce source

**Case Number:** 4448702

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-02-16

**Description:**
Hi Team,

We want to understand few scenario related Data replication when source  is salesforce. 
1) When new column is added in source
2) When an existing column is dropped in source
3)When an existing column is renamed
3) When an existing column's datatype/length is changed
Idea is to understand, will DR kick off full load in any of these scenarios? Does it need any manual intervention to load data for any scenario?

**Closing Notes:**
<span style="font-family: Roboto; font-size: 14px;">We have tested the below scenarios in-house and below is the observation.</span><ol><li><span style="font-family: Roboto; font-size: 14px;"> When new column is added in source - The new column automatically gets reflected in the target during full load or incremental load</span></li><li><span style="font-family: Roboto; font-size: 14px;">When an existing column is dropped in source - The column gets automatically dropped in the target during full load or incremental load</span></li><li><span style="font-family: Roboto; font-size: 14px;">When an existing column is renamed - The column gets automatically renamed in the target during full load or incremental load</span></li><li><span style="font-family: Roboto; font-size: 14px;">When an existing column&#39;s datatype/length is changed - The datatype/length doesn&#39;t change automatically. You either have to reset the target table with the new datatype/length or set </span><strong style="font-size: 14px;">AutoAlterColumnType=True </strong><span style="font-size: 14px;">to have the changes reflected automatically.</span></li></ol>
<span style="font-size: 14px;">In the case of column dropped at source, customer is getting &quot;No such Column&quot; error in their main org.  But since we are unable to replicate this behavior in-house or in any of customer&#39;s lower env we&#39;re proceeding for case closure. Please feel free to open a new case in case of any further concerns,</span><span style="font-size: 14px;">Kindly spare two minutes of your precious time to fill the survey link and provide your comments on case handling.</span>
<span style="font-size: 14px;">Thanks,</span><span style="font-size: 14px;">Meghana</span><span style="font-family: Roboto; font-size: 9pt;"> </span>

---

# Best practice for SQL server TLS1.2 connection

**Case Number:** 4446439

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-02-13

**Description:**
Hi Team,

DBA team recently enabled TLS1.2 with SSL on SQL server . 

I see there two option in IICS for secure connection for SQL server .

1) Encryption method . 
2) Validate Server Certificate

Could you please suggest best practice which option we should use for On premise database .

**Closing Notes:**
<span style="font-size: 14px;">Customer has reached out for for secure connection method to connect to SQL server method from IICS .</span>
<span style="font-size: 14px;">1) Encryption method .</span><span style="font-size: 14px;">2) Validate Server Certificate</span>
<span style="font-size: 14px;">Encryption is the method that the Secure Agent uses to encrypt the data sent between the driver and the database server. You can use the encryption method to connect to SQL Database.</span>
<span style="font-size: 14px;">When set to True, Secure Agent validates the certificate that is sent by the database server. This would be like additional security.</span><span style="font-size: 14px;">If you specify the HostNameInCertificate parameter in connection properties, Secure Agent also validates the host name in the certificate.</span>
<span style="font-size: 14px;">As you said you have secure agent and Database are within your network you may have to choose the option which is better for your use case. </span>


---

# updateDTMStats failed

**Case Number:** 4442077

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-02-03

**Description:**
Mapping failed with below error . Could you please check this issue .

ONITOR> CMN_1053 [2023-01-06 05:52:22.897] updateDTMStats failed error=Update failed with error [Operation timed out after 5000 milliseconds with 0 bytes received] for dtmstats[{"pid": 24862,"pdoType": "NONE","workflowName": "wf_mtt_001CAF0Z000000000198","sessionName": "s_mtt_001CAF0Z000000000198","firstError": "No errors encountered.","sourceSuccessRows": 3017881,"sourceFailedRows": 0,"targetSuccessRows": 281,"targetFailedRows": 0,"transformationErrors": 0,"runStatus": 6,"longRunningJob": "false","firstErrorCode": 0,"transformationStats": [{"instanceUIName": "Source","name": "Source","widgetType": 45,"cdcMode": "false","appliedRows": 3,"affectedRows": 3,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "UKG_acocunt","name": "UKG_acocunt","widgetType": 45,"cdcMode": "false","appliedRows": 2805452,"affectedRows": 2805452,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Src_LU_ESR_ACCOUNT","name": "Src_LU_ESR_ACCOUNT","widgetType": 3,"cdcMode": "false","appliedRows": 212426,"affectedRows": 212426,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Account_Insert","name": "Account","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_CB_CB","name": "Account_1","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_CB","name": "Account_2","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_CB_NL_Error","name": "Account_CB_NLERROR_csv","widgetType": 2,"cdcMode": "false","appliedRows": 279,"affectedRows": 279,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_Default","name": "Account_DEFAULT_csv","widgetType": 2,"cdcMode": "false","appliedRows": 2,"affectedRows": 2,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_NL","name": "Account_3","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_NL_EXP","name": "Account_4","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."}],"performanceStats": [],"sessionVariables": [],"generatorValues": [],"dtmReportedHostMachineStats": {"cpuCores": 2,"cpuSockets": 2,"modelName": " Intel(R) Xeon(R) CPU E5-2643 v4 @ 3.40GHz","hyperThreading": 0,"virtualMachine": 1}}]
Wait and retry update DTM stats

MONITOR> TM_6249 [2023-01-06 05:52:22.913] Received request to abort [s_mtt_001CAF0Z000000000198] from the LM. The request has been handled.
DIRECTOR> PETL_24008 [2023-01-06 05:52:22.913] Received request to abort session run.  Attempting to stop worker threads.  If they do not stop within the abort timeout [60 seconds] the session run will be terminated.
DIRECTOR> PETL_24016 [2023-01-06 05:52:22.913] Abort Comment: [DTM aborting due to the following informatica agent update failure [Update failed with error [Operation timed out after 5000 milliseconds with 0 bytes received] for dtmstats[{"pid": 24862,"pdoType": "NONE","workflowName": "wf_mtt_001CAF0Z000000000198","sessionName": "s_mtt_001CAF0Z000000000198","firstError": "No errors encountered.","sourceSuccessRows": 3017881,"sourceFailedRows": 0,"targetSuccessRows": 281,"targetFailedRows": 0,"transformationErrors": 0,"runStatus": 6,"longRunningJob": "false","firstErrorCode": 0,"transformationStats": [{"instanceUIName": "Source","name": "Source","widgetType": 45,"cdcMode": "false","appliedRows": 3,"affectedRows": 3,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "UKG_acocunt","name": "UKG_acocunt","widgetType": 45,"cdcMode": "false","appliedRows": 2805452,"affectedRows": 2805452,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Src_LU_ESR_ACCOUNT","name": "Src_LU_ESR_ACCOUNT","widgetType": 3,"cdcMode": "false","appliedRows": 212426,"affectedRows": 212426,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Account_Insert","name": "Account","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_CB_CB","name": "Account_1","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_CB","name": "Account_2","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_CB_NL_Error","name": "Account_CB_NLERROR_csv","widgetType": 2,"cdcMode": "false","appliedRows": 279,"affectedRows": 279,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_Default","name": "Account_DEFAULT_csv","widgetType": 2,"cdcMode": "false","appliedRows": 2,"affectedRows": 2,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_NL","name": "Account_3","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_NL_EXP","name": "Account_4","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."}],"performanceStats": [],"sessionVariables": [],"generatorValues": [],"dtmReportedHostMachineStats": {"cpuCores": 2,"cpuSockets": 2,"modelName": " Intel(R) Xeon(R) CPU E5-2643 v4 @ 3.40GHz","hyperThreading": 0,"virtualMachine": 1}}]
Wait and retry update DTM stats
].]
MANAGER> PETL_24008 [2023-01-06 05:52:22.913] Received request to abort session run.  Attempting to stop worker threads.  If they do not stop within the abort timeout [60 seconds] the session run will be terminated.
MANAGER> PETL_24016 [2023-01-06 05:52:22.913] Abort Comment: [DTM aborting due to the following informatica agent update failure [Update failed with error [Operation timed out after 5000 milliseconds with 0 bytes received] for dtmstats[{"pid": 24862,"pdoType": "NONE","workflowName": "wf_mtt_001CAF0Z000000000198","sessionName": "s_mtt_001CAF0Z000000000198","firstError": "No errors encountered.","sourceSuccessRows": 3017881,"sourceFailedRows": 0,"targetSuccessRows": 281,"targetFailedRows": 0,"transformationErrors": 0,"runStatus": 6,"longRunningJob": "false","firstErrorCode": 0,"transformationStats": [{"instanceUIName": "Source","name": "Source","widgetType": 45,"cdcMode": "false","appliedRows": 3,"affectedRows": 3,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "UKG_acocunt","name": "UKG_acocunt","widgetType": 45,"cdcMode": "false","appliedRows": 2805452,"affectedRows": 2805452,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Src_LU_ESR_ACCOUNT","name": "Src_LU_ESR_ACCOUNT","widgetType": 3,"cdcMode": "false","appliedRows": 212426,"affectedRows": 212426,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Account_Insert","name": "Account","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_CB_CB","name": "Account_1","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_CB","name": "Account_2","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_CB_NL_Error","name": "Account_CB_NLERROR_csv","widgetType": 2,"cdcMode": "false","appliedRows": 279,"affectedRows": 279,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_Default","name": "Account_DEFAULT_csv","widgetType": 2,"cdcMode": "false","appliedRows": 2,"affectedRows": 2,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_NL","name": "Account_3","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_NL_EXP","name": "Account_4","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."}],"performanceStats": [],"sessionVariables": [],"generatorValues": [],"dtmReportedHostMachineStats": {"cpuCores": 2,"cpuSockets": 2,"modelName": " Intel(R) Xeon(R) CPU E5-2643 v4 @ 3.40GHz","hyperThreading": 0,"virtualMachine": 1}}]
Wait and retry update DTM stats
].]

**Closing Notes:**
Suggested setting up the flag in the following article to enable SFDC bulk retry to avoid this issue:https://knowledge.informatica.com/s/article/534164?language=en_US

---

# Getting UNABLE_TO_LOCK_ROW error when updating Salesforce Opportunity Object

**Case Number:** 4438461

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2023-01-27

**Description:**
Just recently, we have been getting this "unable to obtain exclusive access" to records in Salesforce, mostly with the Salesforce Opportunity object.  What can we do to implement a retry when this happens since this is a CDI mapping config task.  We have a similar problem in our CAI processes when updating single records and a retry works 99% of the time and updates successfully on first retry.  However, this mapping task updates around 200~ records and scheduled every 5 minutes.

**Closing Notes:**
<span style="font-size: 16px;">Thank you for your kind time over the call Bey,</span>
<strong style="font-size: 16px;">The resolution applied now</strong><span style="font-size: 16px;">The Max rows per batch was set to 25 and the issue was resolved as of now.</span>
<span style="font-size: 16px;">But in case you see performance issues, try running the task in bulk mode.</span><span style="font-size: 16px;"><img src="/servlet/rtaImage?eid=5006S000027rEa0&amp;feoid=00N3f000000Jhqg&amp;refid=0EM6S000007K9GB"></img></span><span style="font-size: 16px;">If you still face any issues, please feel free to reach out to us.</span>
<span style="font-size: 16px;">Documentation for Bulk API - </span><a href="https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/salesforce-connector/mappings-and-mapping-tasks-with-salesforce/salesforce-bulk-api-in-mappings-and-mapping-tasks.html" target="_blank" style="font-size: 16px;">https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/salesforce-connector/mappings-and-mapping-tasks-with-salesforce/salesforce-bulk-api-in-mappings-and-mapping-tasks.html</a>
<span style="font-size: 16px;">If you think we have done a good job by providing the right steps and all possible solutions to try out from the IICS perspective and doing the right follow up, please provide us with your best feedback in the short feedback survey that is sent along with this email, it will be of great help in terms of assessing and improvement.</span><span style="font-size: 16px;">Thanks in advance.</span>

<span style="font-size: 16px;">Best Regards,</span><span style="font-size: 16px;">Ramanuja.</span>

---

# Replication task truncating column name length more than 30 characters

**Case Number:** 4431620

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-01-12

**Description:**
Hi Team,

We have one replication task which replicating data from salesforce to oracle table . We observed that column name more than 30 characters is getting truncated .Could you please check and let us know if this is expected behavior

Note - We are manually able to create column name more than 30 characters in oracle  

Thanks,
Inderjeet Singh

**Closing Notes:**
<span style="font-size: 14px;">Thank you for confirming this case for closure. Please feel free to raise a new case if you need any assistance. There would be a short survey on this case and it would be great if you could fill it up and provide your feedback or comments.</span>

---

# IICS services failed with connection timeout

**Case Number:** 4430326

**Priority:** P2

**Environment:** PROD

**Created Date:** 2023-01-10

**Description:**
Hi Team,

IICS secure agent suddenly failed in 2:15 AM EST .Could you please check what was the issue .

Thanks,
Inderjeet Singh

**Closing Notes:**
The customer&#39;s secure agent was down at <span style="font-size: 14px;">2:15 AM EST. </span><span style="font-size: 14px;">We checked the agent core log and found that there are multiple instances of network-related errors.</span><span style="font-size: 14px;">Below are some errors which we have identified:</span>-<span style="font-size: 7pt;">       </span>HTTP Status 404 – Not Found-<span style="font-size: 7pt;">       </span>connect timed out-<span style="font-size: 7pt;">       </span>doPostWithRetry(): Http Post Failed
So, we asked the customer to contact their network team.


---

# question on secure agent

**Case Number:** 4429839

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2023-01-09

**Description:**
Hi Team,

We want to increase number of CPU in secure agent machine . Please confirm that this will have no impact on license. 

Thanks,
Inderjeet Singh

**Closing Notes:**
Regarding the license could you please check with your CSM Aanchal Patnaik(<a href="mailto:aapatnaik@informatica.com" target="_blank">aapatnaik@informatica.com</a>) as your CSM would be having more information regarding the license.
GCS would be able to assist you incase of any technical issues. Hence we request you to reach out to your CSM on this query.


---

# updateDTMStats failed

**Case Number:** 4429219

**Priority:** P3

**Environment:** QA

**Created Date:** 2023-01-06

**Description:**
Mapping failed with below error . Could you please check this issue .

ONITOR> CMN_1053 [2023-01-06 05:52:22.897] updateDTMStats failed error=Update failed with error [Operation timed out after 5000 milliseconds with 0 bytes received] for dtmstats[{"pid": 24862,"pdoType": "NONE","workflowName": "wf_mtt_001CAF0Z000000000198","sessionName": "s_mtt_001CAF0Z000000000198","firstError": "No errors encountered.","sourceSuccessRows": 3017881,"sourceFailedRows": 0,"targetSuccessRows": 281,"targetFailedRows": 0,"transformationErrors": 0,"runStatus": 6,"longRunningJob": "false","firstErrorCode": 0,"transformationStats": [{"instanceUIName": "Source","name": "Source","widgetType": 45,"cdcMode": "false","appliedRows": 3,"affectedRows": 3,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "UKG_acocunt","name": "UKG_acocunt","widgetType": 45,"cdcMode": "false","appliedRows": 2805452,"affectedRows": 2805452,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Src_LU_ESR_ACCOUNT","name": "Src_LU_ESR_ACCOUNT","widgetType": 3,"cdcMode": "false","appliedRows": 212426,"affectedRows": 212426,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Account_Insert","name": "Account","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_CB_CB","name": "Account_1","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_CB","name": "Account_2","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_CB_NL_Error","name": "Account_CB_NLERROR_csv","widgetType": 2,"cdcMode": "false","appliedRows": 279,"affectedRows": 279,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_Default","name": "Account_DEFAULT_csv","widgetType": 2,"cdcMode": "false","appliedRows": 2,"affectedRows": 2,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_NL","name": "Account_3","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_NL_EXP","name": "Account_4","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."}],"performanceStats": [],"sessionVariables": [],"generatorValues": [],"dtmReportedHostMachineStats": {"cpuCores": 2,"cpuSockets": 2,"modelName": " Intel(R) Xeon(R) CPU E5-2643 v4 @ 3.40GHz","hyperThreading": 0,"virtualMachine": 1}}]
Wait and retry update DTM stats

MONITOR> TM_6249 [2023-01-06 05:52:22.913] Received request to abort [s_mtt_001CAF0Z000000000198] from the LM. The request has been handled.
DIRECTOR> PETL_24008 [2023-01-06 05:52:22.913] Received request to abort session run.  Attempting to stop worker threads.  If they do not stop within the abort timeout [60 seconds] the session run will be terminated.
DIRECTOR> PETL_24016 [2023-01-06 05:52:22.913] Abort Comment: [DTM aborting due to the following informatica agent update failure [Update failed with error [Operation timed out after 5000 milliseconds with 0 bytes received] for dtmstats[{"pid": 24862,"pdoType": "NONE","workflowName": "wf_mtt_001CAF0Z000000000198","sessionName": "s_mtt_001CAF0Z000000000198","firstError": "No errors encountered.","sourceSuccessRows": 3017881,"sourceFailedRows": 0,"targetSuccessRows": 281,"targetFailedRows": 0,"transformationErrors": 0,"runStatus": 6,"longRunningJob": "false","firstErrorCode": 0,"transformationStats": [{"instanceUIName": "Source","name": "Source","widgetType": 45,"cdcMode": "false","appliedRows": 3,"affectedRows": 3,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "UKG_acocunt","name": "UKG_acocunt","widgetType": 45,"cdcMode": "false","appliedRows": 2805452,"affectedRows": 2805452,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Src_LU_ESR_ACCOUNT","name": "Src_LU_ESR_ACCOUNT","widgetType": 3,"cdcMode": "false","appliedRows": 212426,"affectedRows": 212426,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Account_Insert","name": "Account","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_CB_CB","name": "Account_1","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_CB","name": "Account_2","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_CB_NL_Error","name": "Account_CB_NLERROR_csv","widgetType": 2,"cdcMode": "false","appliedRows": 279,"affectedRows": 279,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_Default","name": "Account_DEFAULT_csv","widgetType": 2,"cdcMode": "false","appliedRows": 2,"affectedRows": 2,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_NL","name": "Account_3","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_NL_EXP","name": "Account_4","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."}],"performanceStats": [],"sessionVariables": [],"generatorValues": [],"dtmReportedHostMachineStats": {"cpuCores": 2,"cpuSockets": 2,"modelName": " Intel(R) Xeon(R) CPU E5-2643 v4 @ 3.40GHz","hyperThreading": 0,"virtualMachine": 1}}]
Wait and retry update DTM stats
].]
MANAGER> PETL_24008 [2023-01-06 05:52:22.913] Received request to abort session run.  Attempting to stop worker threads.  If they do not stop within the abort timeout [60 seconds] the session run will be terminated.
MANAGER> PETL_24016 [2023-01-06 05:52:22.913] Abort Comment: [DTM aborting due to the following informatica agent update failure [Update failed with error [Operation timed out after 5000 milliseconds with 0 bytes received] for dtmstats[{"pid": 24862,"pdoType": "NONE","workflowName": "wf_mtt_001CAF0Z000000000198","sessionName": "s_mtt_001CAF0Z000000000198","firstError": "No errors encountered.","sourceSuccessRows": 3017881,"sourceFailedRows": 0,"targetSuccessRows": 281,"targetFailedRows": 0,"transformationErrors": 0,"runStatus": 6,"longRunningJob": "false","firstErrorCode": 0,"transformationStats": [{"instanceUIName": "Source","name": "Source","widgetType": 45,"cdcMode": "false","appliedRows": 3,"affectedRows": 3,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "UKG_acocunt","name": "UKG_acocunt","widgetType": 45,"cdcMode": "false","appliedRows": 2805452,"affectedRows": 2805452,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Src_LU_ESR_ACCOUNT","name": "Src_LU_ESR_ACCOUNT","widgetType": 3,"cdcMode": "false","appliedRows": 212426,"affectedRows": 212426,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Account_Insert","name": "Account","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_CB_CB","name": "Account_1","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_CB","name": "Account_2","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_CB_NL_Error","name": "Account_CB_NLERROR_csv","widgetType": 2,"cdcMode": "false","appliedRows": 279,"affectedRows": 279,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_Default","name": "Account_DEFAULT_csv","widgetType": 2,"cdcMode": "false","appliedRows": 2,"affectedRows": 2,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_NL","name": "Account_3","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Account_UPD_NL_NL_EXP","name": "Account_4","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."}],"performanceStats": [],"sessionVariables": [],"generatorValues": [],"dtmReportedHostMachineStats": {"cpuCores": 2,"cpuSockets": 2,"modelName": " Intel(R) Xeon(R) CPU E5-2643 v4 @ 3.40GHz","hyperThreading": 0,"virtualMachine": 1}}]
Wait and retry update DTM stats
].]

**Closing Notes:**
The &#39;updateDTMStats failed&#39; error means that the agent could not send the task status update to the IICS cloud server. The most likely cause of this issue is a network/connectivity issue. The error message &quot;Operation timed out after 5000 milliseconds with 0 bytes received&quot; also seems to support this.To validate if it is a network issue, we checked the agentcore logs, tomcat logs, and server-side logs. However, unfortunately, we do not see any entries in any of the logs for the time of the error. As such we are not able to isolate this issue at this point.
If this issue reoccurs in any pattern or at any particular time regularly, then we can capture a network trace to pinpoint the cause of the behavior. So please monitor the task runs and reopen if the issue reoccurs.

---

# Please reopen the case 04425371

**Case Number:** 4426054

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2022-12-27

**Description:**
2)	I am unable to link this Sub-Org 4u7KR8y6Z2IhkdypSRWIUl to this Parent Org 5mSeGwC5wLNftiAWL1ddup  as per analysis done by Informatica Technical support team via case 04425570; Informatica technical team requested Shipping team to disable Hierarchy License from the Org 4u7KR8y6Z2IhkdypSRWIUl because any Org with Hierarchy License enabled in it cannot be a Sub Org to another Org.

**Closing Notes:**
The Organization Hierarchy feature has been disabled on the org.

---

# Org sublink failed

**Case Number:** 4425570

**Priority:** P3

**Environment:** PEPM

**Created Date:** 2022-12-23

**Description:**
Hi Team,

Org sub link failed with error message attached in case .Please check and help on this

**Closing Notes:**
Please refer the below article:<a href="https://knowledge.informatica.com/s/article/604769?language=en_US&amp;type=external" target="_blank">https://knowledge.informatica.com/s/article/604769?language=en_US&amp;type=external</a>
Please let us know if you need any help in raising a shipping request.

---

# IICS Capacity Planning

**Case Number:** 4424152

**Priority:** P3

**Environment:** PROD

**Created Date:** 2022-12-20

**Description:**
Hi Team,

We have data migration project which will be live next year .Looking at that we will be having new data migration and application integration .

a.	Data Migrations – For 92 salesforce objects , ~800 jobs (although not all will run at the same time) to be done immediately as part of the cutover 
b.	Integrations - Number of integrations will be approx. 1.5 times

As of now we have two secure agents in prod with 4 CPU each and 32GB RAM . MaxDTM process value to 6 .

We need you suggestion on below point .

1) Number of concurrent processes that can be run on each Secure Agent – Within current server capacity, to what extent we can increase this number?

2) Do we need to scale up the server ?

Thanks,
Inderjeet Singh

**Closing Notes:**

-Please refer the below kb to set the maxDTMProcesses for the secure agent<a href="https://docs.informatica.com/integration-cloud/cloud-data-integration/h2l/1515-secure-agent-best-practices-and-tuning-guidelines/secure-agent-best-practices-and-tuning-guidelines/tuning-the-data-integration-server/maxdtmprocesses-custom-property.html" target="_blank">https://docs.informatica.com/integration-cloud/cloud-data-integration/h2l/1515-secure-agent-best-practices-and-tuning-guidelines/secure-agent-best-practices-and-tuning-guidelines/tuning-the-data-integration-server/maxdtmprocesses-custom-property.html</a>
-There is no fixed value for the maxDTMProcesses. The calculation mentioned in the kb articlae/documentation is the tested value in house with which the jobs can run seamlessly.
-However the maxDTMProcesses value can depend on number of factors like the OS RAM, Load of the jobs that are running on the secure agent etc., You can also set the maxDTMProcesses value slightly higher than the calculated value to run more concurrent jobs but it can also sometimes cause high CPU load and perfromance issues.
-You can refer the below kb for more info on the maxDTMProcesses and jobs:
<a href="https://docs.informatica.com/integration-cloud/cloud-data-integration/h2l/1515-secure-agent-best-practices-and-tuning-guidelines/secure-agent-best-practices-and-tuning-guidelines/tuning-the-data-integration-server/maxdtmprocesses-custom-property.html" target="_blank">https://docs.informatica.com/integration-cloud/cloud-data-integration/h2l/1515-secure-agent-best-practices-and-tuning-guidelines/secure-agent-best-practices-and-tuning-guidelines/tuning-the-data-integration-server/maxdtmprocesses-custom-property.html</a>


---

# Not receiving org activation link

**Case Number:** 4421445

**Priority:** P2

**Environment:** PROD

**Created Date:** 2022-12-14

**Description:**
Hi Team,

We recently order new Org provision but we're not getting org activation link from admin@informaticacloud.com.

User Name:	FFL56335.ukgitinvoices@ukg.com

URL:	https://dm-us.informaticacloud.com

Could you please send link for activation or check where  is it getting blocked .

**Closing Notes:**

<span style="font-size: 14px;">The customer recently order a new Org provision but we&#39;re not getting the org activation link from we have informed kindly check with CSM they will help to provide org id details </span>

---

# Mapping failing with invalid symbol reference ...

**Case Number:** 4403810

**Priority:** P3

**Environment:** PROD

**Created Date:** 2022-11-04

**Description:**
Hi Team,

We have one mapping which is failing with error message This mapping was working before upgrade .

TE_7002 Transformation stopped due to a fatal error in the mapping. The expression [IIF(NOT(ISNULL(__Items)),IIF(__Items!='0',To_Decimal(Total_Amount, 2) / To_Decimal(__Items, 2),null),null)] contains the following errors [<<PM Parse Error>> [__Items)),IIF(__Items!='0',To_Decimal(Total_Amount, 2) / To_Decimal(__Items, 2),null),null)]: invalid symbol reference ... IIF(NOT(ISNULL(>>>>__Items<<<<)),IIF(__Items!='0',To_Decimal(Total_Amount, 2) / To_Decimal(__Items, 2),null),null)].  

Attaching log in case .

Thanks,
Inderjeet Singh

**Closing Notes:**
<span style="font-size: 14px;">The current design is like whenever the source metadata changes we need to synchronize the fields in source.</span><span style="font-size: 14px;">So when different files are being processed with same mapping, all the files should have the same structure which is Fields and no of fields should be exactly same else the processing might be incorrect. So the recommended design is to have exactly the same structure of files to be processed from now on to avoid this issue happening after every monthly releases.</span>


---

# Mapping intermittent failing with error

**Case Number:** 4401921

**Priority:** P3

**Environment:** QA

**Created Date:** 2022-11-01

**Description:**
Hi Team,

We have one advanced task flow which has some mapping as sub task .Mapping intermittently failing below error message in QA.

Could you please check this issue .

Attaching log session log in case .


MONITOR> CMN_1053 [2022-11-01 07:23:06.249] updateDTMStats failed error=Update failed with error [Operation timed out after 5000 milliseconds with 0 bytes received] for dtmstats[{"pid": 13333,"pdoType": "NONE","workflowName": "wf_mtt_001CAF0Z0000000001BF","sessionName": "s_mtt_001CAF0Z0000000001BF","firstError": "No errors encountered.","sourceSuccessRows": 821641,"sourceFailedRows": 0,"targetSuccessRows": 766992,"targetFailedRows": 0,"transformationErrors": 0,"runStatus": 6,"longRunningJob": "false","firstErrorCode": 0,"transformationStats": [{"instanceUIName": "Src_iHUB_Case","name": "Src_iHUB_Case","widgetType": 3,"cdcMode": "false","appliedRows": 821641,"affectedRows": 821641,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Src_UKG_SF_Case","name": "Src_UKG_SF_Case","widgetType": 45,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_IDS","name": "ULTI_SF_CASE","widgetType": 2,"cdcMode": "false","appliedRows": 766992,"affectedRows": 766992,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Create_LU_Case","name": "Case","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."},{"instanceUIName": "Tgt_Update_LU_Case","name": "Case_1","widgetType": 2,"cdcMode": "false","appliedRows": 0,"affectedRows": 0,"rejectedRows": 0,"lastErrorMsg": "No errors encountered."}],"performanceStats": [],"sessionVariables": [],"generatorValues": [],"dtmReportedHostMachineStats": {"cpuCores": 2,"cpuSockets": 2,"modelName": " Intel(R) Xeon(R) CPU E5-2643 v4 @ 3.40GHz","hyperThreading": 0,"virtualMachine": 1}}]
Wait and retry update DTM stats

**Closing Notes:**
No response from customer on sharing the details requested.

---

# Mapping is not processing Source Records

**Case Number:** 4398377

**Priority:** P1

**Environment:** PROD

**Created Date:** 2022-10-24

**Description:**
For mapping M_TRGSTG_OPENAIR_Envelope_Ticket_Insert, no records are getting processed. When view data is selected, records are displayed.

**Closing Notes:**
<span style="color: rgb(24, 24, 24); text-align: justify; white-space: normal;">The issue was that the Process calling the various mapping tasks was not waiting for them to finish before moving on to the next task. When max wait was added to the task calls, the process ran successfully.</span>

---

# Fields name in Salesforce error file

**Case Number:** 4397656

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-10-21

**Description:**
I have a Salesfroce target and I selected "Yes" for "Use SFDC Error File". The error file containg the data rejected by salesforce, doesn't have the SF field  names, it's difficult find what value goes to what field without field names.  Please advise if any settings/configuration to write the field names in the error file.  Attached a error file that was generated by iics mapping.

**Closing Notes:**
This is a known issue at our end. We are trying to prioritize this in future releases.
Can be tracked: <a href="https://network.informatica.com/s/ideadetail?id=0876S000000KBlJQAW" target="_blank">https://network.informatica.com/s/ideadetail?id=0876S000000KBlJQAW</a>


---

# SQL connection failing after enabling TLS1.2 with validate certificate

**Case Number:** 4391316

**Priority:** P3

**Environment:** QA

**Created Date:** 2022-10-10

**Description:**
Hi Team,

We enabled TLS1.2 in SQL connection and also choose the option to validate certificate .but connection is failing even added SSL on trust store file .

Could you please check this .

Attached screenshot in case .

Thanks,
Inderjeet Singh

**Closing Notes:**
Changed the certificate to pkf format and test the connection and mapping and working successful.

---

# Active directory authentication failed with Azure server less pool

**Case Number:** 4386522

**Priority:** P3

**Environment:** QA

**Created Date:** 2022-09-28

**Description:**
Hi Team,

We're using Active directory authentication  while connecting to Azure Server less pool database using SQL server connection type in IICS . Test connection from conection tab is working fine but when we're running mapping .Its failing with below error . Could you please help us troubleshoot this issue 

[Informatica][ODBC SQL Server Wire Protocol driver]General error.WSDL security policies invalid or not found[Informatica][ODBC SQL Server Wire Protocol driver]Failed to authenticate the user 'svcAZIICSIntegrationUserDev@ukg.com' in Active Directory (Authentication Method is '13 - Active Directory Password').
Database driver error...
Function Name : Connect
Database driver error...
Function Name : Connect
Database Error: Failed to connect to database using user [svcAZIICSIntegrationUserDev@ukg.com] and connection string [Driver=DataDirect CLOSED 8.0 SQL Server Wire Protocol for Informatica - R40;DB=AppIntDB;HOST=m-ue10-d-syn-edw02-ondemand.sql.azuresynapse.net;PORT=1433;UID=svcAZIICSIntegrationUserDev@ukg.com;WorkArounds2=2050;EQI=1;AM=13;EncryptionMethod=1;CryptoProtocolVersion=TLSv1.2;ValidateServerCertificate=0;APP=Informatica;LoginTimeout=300;ConnectionRetryCount=5;ConnectionRetryDelay=5;FailoverMode=0;PacketSize=0;SeedBeforeConnect=1;TimestampTruncationBehavior=1].].

**Closing Notes:**
Customer was trying to connect to azure sql via sql connector using Active directory authentication.
Hence asked them to use JDBCV2 connection and try once. KB: <a href="https://knowledge.informatica.com/s/article/FAQ-What-are-JDBC-driver-class-name-and-connection-strings-for-various-Informatica-provided-JDBC-drivers?language=en_US&amp;type=external" target="_blank">https://knowledge.informatica.com/s/article/FAQ-What-are-JDBC-driver-class-name-and-connection-strings-for-various-Informatica-provided-JDBC-drivers?language=en_US&amp;type=external</a> <span style="font-family: Calibri; font-size: 11pt;">Example: </span><span style="font-family: futura-pt; font-size: 9.75pt;">jdbc:informatica:sqlserver://&lt;host_name&gt;:&lt;port&gt;;databaseName=&lt;&gt;;AuthenticationMethod=ActiveDirectoryPassword</span>
Post that we didnt receive any update from customer and hence soft closing the case. If you still face the issue please reopen the case and we will be happy to assist you.


---

# LDAP Connector

**Case Number:** 4385298

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2022-09-26

**Description:**
Hi support team,
Please enable LDAP connector in our Dev, QA, UAT and production Orgs. Kronos/UKG license has Unlimited Type C Connectors, and LDAP is Type C.
Our Orgs details:
Dev kDoSzQdObwUf3aZWGFLyIC
Test 5mSeGwC5wLNftiAWL1ddup
UAT 1P2DhYcNZRfbIr1qDvuSkg
Prod 1PvDLigbbUMlt6GfKWsb4C

**Closing Notes:**
I have enabled the connection for the orgs.

---

# SF Attachment to files migration

**Case Number:** 4381678

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-09-19

**Description:**
Hi,
we are migrating Salesforce Attachments from one SF Org to Contentversion (Files) in Another Org. the job is running very slow,
I have the below mapping for Attachment -> File migration for the Contact records and it took around two and half hours to read 5986 record and insert 1210  records.  ( 5986 -1210  = 4776, 4776 records does not meet criteria to migrate, so the filter in the code skipped those records)

Mapping name: MC_LU_UKG_Attachment_Contentversion_Contact
Org ID:  kDoSzQdObwUf3aZWGFLyIC

Please advise any setting we should follow to improve the performance. Also is there any other recommended approach from Informatica for Attachment to File migration between the different SF Orgs.

**Closing Notes:**
I have gone through the Session Log Shared. Here is the session load summary:
MANAGER&gt; PETL_24031 [2022-09-23 02:19:13.012] ***** RUN INFO FOR TGT LOAD ORDER GROUP [1], CONCURRENT SET [1] *****Thread [READER_1_1_1] created for [the read stage] of partition point [Source] has completed.Total Run Time = [15891.047171] secsTotal Idle Time = [0.000000] secsBusy Percentage = [100.000000]Thread [TRANSF_1_1_1] created for [the transformation stage] of partition point [Source] has completed.Total Run Time = [15885.700989] secsTotal Idle Time = [15883.619679] secsBusy Percentage = [0.013102]Transformation-specific statistics for this thread were not accurate enough to report.Thread [WRITER_1_*_1] created for [the write stage] of partition point [ContentVersion] has completed.Total Run Time = [15889.503315] secsTotal Idle Time = [15839.819138] secsBusy Percentage = [0.312686]
If you see the above analysis we can see the Busy percentage is more in the reader thread and also I am seeing some Timeout based commit points <span style="font-family: Roboto, Arial, sans-serif; font-size: 14px;">where the writer is waiting for data from the reader to be processed.</span>
<span style="font-family: Roboto, Arial, sans-serif; font-size: 14px;">I see in the reader currently you are using a standard API, rather can you try using Bulk API or Bulk V2 API, if possible use PK chunking also and see if it improves the performance.</span>
<img src="/servlet/rtaImage?eid=5006S000021QcoW&amp;feoid=00N3f000000Jhqg&amp;refid=0EM6S0000066gX5"></img>

As you are having binary fields we cannot use Bulk API because of Salesforce Limitation. 
For Standard API, we do not have salesforce properties to enhance the performance. You can try increasing the DTM JVM -Xmx it may help

---

# LDAP Connector

**Case Number:** 4376525

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-09-07

**Description:**
Hi,

we are doing a POC to extract data from LAP and when I checked from IICS Dev Admin console for "LDAP Connector", it shows "Expired - Contact Us". Can you please enable the connector.

**Closing Notes:**
Enabling the connector resolved the issue.

---

# LDAP Connector

**Case Number:** 4372400

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2022-08-29

**Description:**
Hi,

we are doing a POC to extract data from LAP and when I checked from IICS Dev Admin console for "LDAP Connector", it shows "Expired - Contact Us". Can you please enable the connector.

**Closing Notes:**
Thanks for your request. To further assist, please provide us with your org id.
https://kb.informatica.com/howto/6/Pages/20/524870.aspx?myk=find%20my%20org%20id


---

# Microsoft Azure Synapse SQL Connector

**Case Number:** 4367471

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-08-18

**Description:**
Hi,

Do we have (Microsoft Azure Synapse SQL) connector in our contract?

Thanks,

**Closing Notes:**
(empty)

---

# Unable to create OpenAir User using OpenAir Connector

**Case Number:** 4364252

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2022-08-10

**Description:**
We are working a POC via mapping m_OpenAir_User_POC in All Projetcs >> Integrations >> MikeE to create a user in OpenAir using the OpenAir Connector when the error occurred.

**Closing Notes:**
We needed to Pass a password even though using SAML.

---

# Expression validate button disabled

**Case Number:** 4358714

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-07-29

**Description:**
Hi Team,

We have one mapping M_SRCSTG_IDS_RPRO_ORDER_DTLS_SFDC - Copy 1 .Expression validate button is disabled in one expression transformation others are working .
Could you please check the issue .

Thanks
Inderjeet Singh

**Closing Notes:**
The issue has been resolved with the link shared as per below:-<a href="https://knowledge.informatica.com/s/article/5004w00002D3y2fAAB?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/5004w00002D3y2fAAB?language=en_US</a>


---

# Experiencing Intermittent DTM Errors after Deployment

**Case Number:** 4358400

**Priority:** P3

**Environment:** QA

**Created Date:** 2022-07-28

**Description:**
We just deployed our code from Informatica DEV to QA instance (Exported code from Informatica DEV and checked into SVN source control and then pulled from SVN and Imported to QA).  Now we are getting intermittent errors in the task flows and mappings when we run in QA.

**Closing Notes:**
Logs and Error path were not setup hence causing the problem.

---

# Question on "Session retry on deadlock"

**Case Number:** 4354676

**Priority:** P3

**Environment:** PROD

**Created Date:** 2022-07-21

**Description:**
Hi Team,

We're observing intermittent "Deadlock issue" in our few mappings in IICS .Could you please let us know if we can use  "Session retry on deadlock"  avoid failure and also let us know after how session  will wait for retry on deadlock.

FnName: Execute Direct -- [Informatica][ODBC SQL Server Wire Protocol driver][Microsoft SQL Server]Transaction (Process ID 63) was deadlocked on lock | communication buffer resources with another process and has been chosen as the deadlock victim. Rerun the transaction. ] 

Thanks,
Inderjeet Singh

**Closing Notes:**
<span style="font-family: Roboto; font-size: 9pt;">The error message you are facing can happen when too many simultaneous processes are accessing the same set of resources.</span><span style="font-family: Roboto; font-size: 9pt;"> </span><span style="font-family: Roboto; font-size: 9pt;">This includes also accesses by users with database tools, database internal tools like backups or scans, and any other process that requests these resources.</span><span style="font-family: Roboto; font-size: 9pt;"> </span><span style="font-family: Roboto; font-size: 9pt;">To resolve the issue, minimize the volume of requests, optimally to one request at a time, to reduce the risk of such a deadlock.</span><span style="font-family: Roboto; font-size: 9pt;"> </span><span style="font-family: Roboto; font-size: 9pt;">Yes you can also use session retry on deadlock and you can refer below document for more information.</span><span style="font-family: Roboto; font-size: 9pt;"> </span><a href="https://urldefense.com/v3/__https://u23488495.ct.sendgrid.net/ls/click?upn=6VMhutOohbfkp2aknuZPuKhYe4xtDIrNwJ34-2BnFA6LKfhFZEDFLRjS7QpI-2BLI1-2BWgzO-2FD9SnbvcySyev-2B-2B7mZyjvwkYQ08m3C12FQKgUENRPMJEqFAsNBdigKHISKxVpU0J1BGubcPp7nE4m0rFUOoQcyTMqGxKhWz1HRnVK70sVUtDiEL7flIJOZQ3i6V1C1XNgv6hzD-2Fa195Cn5wxfHg-3D-3DIPEw_QgaODI6Gl1AvLoMpZSr95eKfs9q2zMsWT7AFwMx1ccSqzDvltia-2FiF4P0FSfYgZOEtF4mj0Eu8f-2BYSSWyGfPrk32bd4G20p1cbJDF-2FNO2qGfJ2dqz1kJ8SUcapmwqFkuYzLS4CQZisLzcZuM0zewnpHczlnN5qIsMBWu39bcpqpqAUR6ol3vCKzclc5WVAJSL8jQwlJF14Ugvl-2FjLSjjNA47MFL1o-2Bf-2BD6k3pve-2Bq0cBqZkeQqj95N70ZFxMgg9IAYbUKhXTtoZAEksu7HrqxGLwoCqD1EMTpl67ydXVW1O2SJmZmi0-2F7WU5oseSk1Pw3aD7SebZypGTOtYfEMgTHpyyWhuwsY1P5Nqjv-2Frs4nr0Y4zs8m18mejbCJbGNkWb__;!!KpaPruflFCEp!kRNalIMAh0OKf6WO_dlc_UtNfVhsUFk76FM1L9dNl5-8N7p7ZEZULIkGklObx5I2tCSs-QOHCekon3ogClQE66qmtWk$" target="_blank" style="font-family: Roboto; font-size: 9pt;">https://docs.informatica.com/data-integration/powercenter/10-4-0/workflow-basics-guide/targets/working-with-relational-targets/deadlock-retry.html</a>

---

# Please extend ADLS connector in all orgs

**Case Number:** 4353452

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2022-07-19

**Description:**
Hi Team,

Please extend ADLS connector in all org .Attaching connector screenshot in case .

Thanks
Inderjeet Singh

**Closing Notes:**
Thanks for your request. To further assist, please provide us with your org id.
https://kb.informatica.com/howto/6/Pages/20/524870.aspx?myk=find%20my%20org%20id

---

# Please enable ADLS  connector

**Case Number:** 4353281

**Priority:** P2

**Environment:** QA

**Created Date:** 2022-07-19

**Description:**
Hi Team,

We are licensed for ADLS connector in our IICS org .Could you please activate  ADLS  connector.

Thanks,
Inderjeet Singh

**Closing Notes:**
As there is no license for customer asked them to contact shipping team and they asked to close the case.

---

# runAJobCli not able to trigger the job

**Case Number:** 4348866

**Priority:** P3

**Environment:** PROD

**Created Date:** 2022-07-08

**Description:**
Hi Team,

runAJobCli utilities jobs are failing with below error .Could you please check and help to fix this .

https://dm-us.informaticacloud.com/ma/api/v3/InternalLogin
https://use4.dm-us.informaticacloud.com/active-bpel/tf/TF_IOSD_Critical_Applications_Load
11:08:09.655 [main] ERROR com.informatica.saas.delegate.BaseDelegate - Received fatal alert: handshake_failure
javax.net.ssl.SSLHandshakeException: Received fatal alert: handshake_failure
        at sun.security.ssl.Alerts.getSSLException(Alerts.java:192) ~[?:1.8.0_65]
        at sun.security.ssl.Alerts.getSSLException(Alerts.java:154) ~[?:1.8.0_65]
        at sun.security.ssl.SSLSocketImpl.recvAlert(SSLSocketImpl.java:2023) ~[?:1.8.0_65]
        at sun.security.ssl.SSLSocketImpl.readRecord(SSLSocketImpl.java:1125) ~[?:1.8.0_65]
        at sun.security.ssl.SSLSocketImpl.performInitialHandshake(SSLSocketImpl.java:1375) ~[?:1.8.0_65]
        at sun.security.ssl.SSLSocketImpl.startHandshake(SSLSocketImpl.java:1403) ~[?:1.8.0_65]
        at sun.security.ssl.SSLSocketImpl.startHandshake(SSLSocketImpl.java:1387) ~[?:1.8.0_65]
        at sun.net.www.protocol.https.HttpsClient.afterConnect(HttpsClient.java:559) ~[?:1.8.0_65]
        at sun.net.www.protocol.https.AbstractDelegateHttpsURLConnection.connect(AbstractDelegateHttpsURLConnection.java:185) ~[?:1.8.0_65]
        at sun.net.www.protocol.https.HttpsURLConnectionImpl.connect(HttpsURLConnectionImpl.java:153) ~[?:1.8.0_65]
        at com.informatica.saas.delegate.BaseDelegate.excuteRequest(BaseDelegate.java:218) [saas-utilities-common.jar:?]
        at com.informatica.saas.delegate.BaseDelegate.excuteRequest(BaseDelegate.java:160) [saas-utilities-common.jar:?]
        at com.informatica.saas.delegate.BaseDelegate.doGet(BaseDelegate.java:60) [saas-utilities-common.jar:?]
        at com.informatica.saas.utilities.delegate.ICRTTaskDelegate.runTaskFlow(ICRTTaskDelegate.java:32) [runAJobCli.jar:?]
        at com.informatica.saas.utilities.task.ICRTTask.runTask(ICRTTask.java:61) [runAJobCli.jar:?]
        at com.informatica.saas.utilities.plugins.RunAJobPlugin.run(RunAJobPlugin.java:131) [runAJobCli.jar:?]
        at com.informatica.saas.RestClient.main(RestClient.java:92) [runAJobCli.jar:?]
11:08:09.663 [main] ERROR com.informatica.saas.utilities.plugins.RunAJobPlugin - Error during request execution: Received fatal alert: handshake_failure, url=https://use4.dm-us.informaticacloud.com/active-bpel/tf/TF_IOSD_Critical_Applications_Load
https://dm-us.informaticacloud.com/ma/api/v3/Logout

**Closing Notes:**
<span style="font-family: sans-serif;">As discussed, the runAJobCli uses the Java configured on the system or a script that has the runAJobCli configured.</span><span style="font-family: sans-serif;">I understand you have used Java from the secure agent which works fine. In general, this is the recommended method.</span>
<span style="font-family: sans-serif;">On the issue, there were some changes to the ciphers with the IP changes (ALB changes) which only allowed strict ciphers to be used.</span><span style="font-family: sans-serif;">In a case where the client (Java in this case) does not use or support strict ciphers, the connectivity will fail.</span><span style="font-family: sans-serif;">However, this, for the time being, has been rolled back and we now support a few other ciphers as well which are supported by clients on lower versions.</span><span style="font-family: sans-serif;">The customer may move to the older configuration which also should work fine now.</span><span style="font-family: sans-serif;">But, going forward Informatica will eventually support only the strict ciphers and hence it is recommended to use the latest version of Java that comes with the application which eventually will meet the requirement.</span>
<span style="font-size: 10.5pt; font-family: sans-serif;">Thank you for confirming this case for closure over the call. Please feel free to raise a new case if you need any assistance. There would be a short survey on this case and it would be great if you could fill it up and provide your feedback or comments.</span>


---

# Please re-open  Case 04323905

**Case Number:** 4343586

**Priority:** P2

**Environment:** PROD

**Created Date:** 2022-06-28

**Description:**
Hi Team,

We have same issue again .Please reopen the case 04323905

Thanks,
Inderjeet Singh

**Closing Notes:**
e have checked the email status from our email delivery service and we found that the email_id was in an Unsubscribe state, so we have removed it. Now it&#39;s showing a valid mail id going ahead with this we have also sent a test mail from noreply@informatica.com.
We have updated   
&quot; the user wished to unsubscribe from receiving emails hence we don&#39;t deliver emails to the unsubscribed group users, Only after removing from the mail-wrapper suppression list the email are attempted to deliver. In order to avoid user emails getting blocked is ensuring no hard bounce or unsubscribe from your end.&quot;

We have updated soft Bounce and hard bounce.Soft bounces are a type of delivery error that occur for a specific instance of time and it hampers the delivery of that particular email and the next delivery attempt should go fine. Soft bounce will be retried and future email attempt delivery is not impacted.
Eg: email box full, server busy, quota limit exceeded, etc.


Hard bounce are type of delivery errors which occurs due to customer smtp rejection accepting email. IT indicates a permanent reason an email cannot be delivered further anymore. Explicitly we need to remove email from suppression list in mailwrapper to allow customer receive emails.
Eg: invalid emails, user inbox not available, smtp rejection errors.


From UKG perspective, earlier users wished to unsubscribe from receiving emails hence we don&#39;t deliver emails to the unsubscribed group users to maintain our Sendgrid reputation. We removed this from the mail wrapper and now email delivery seems fine. In the future to avoid email interruptions, the customer SMTP should ensure no hard bounces like rejecting emails, etc.



---

# OpenAir job failing

**Case Number:** 4340962

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-06-22

**Description:**
Hi Team,

OpenAir data integration jobs are failing from today same job ran yesterday without any issue .

Even we noticed package  version is change from 14 to 12 .

Could you please check .

Thanks
Inderjeet Singh

**Closing Notes:**
As per the connector bug <strong>CCON-45972, </strong>fix ETA is mentioned as Oct&#39;22.

---

# Informatica OpenAir Native connector

**Case Number:** 4335319

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-06-09

**Description:**
We are not seeing majority of fields in OpenAir Budget object from Informatica DEV via the native connector.  Please see the following fields. Are these not available through the native connector? We also checked OpenAir XML API documentation and these fields are not there either.  Please advise.
<budget_billing_role__c/>
<budget_line_number__c/>
<budget_orderline_qty__c/>
<budget_order_id__c/>
<budget_order_number__c/>
<budget_source__c/>
<budget_source_type__c/>
<budget_unit_of_measure__c/>
<budget_unit_price__c/>
<budget_external_id__c/>
<budget_hrly_rate__c/>
<budget_is_changeorder__c/>
<budget_orderline_hours__c/>
<budget_original_order_number__c/>
<budget_salesforce_order_number__c/>

**Closing Notes:**
PS

---

# Mapping not returning data

**Case Number:** 4332415

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2022-06-03

**Description:**
Hi Team,

We have one mapping M_OEBS_STG_GL_JE_LINES_Anirban_TEST which having Sql query .This mapping isn't reading data from source but same sql is returning data when directly run database even In SQL editor, we can see the data .

But source preview is not returning any data .

Thanks,
Inderjeet Singh

**Closing Notes:**
When we run same query directly on database, it&#39;s not fetching any records. So customer told they will do changes in query level to fetch the records.

---

# task failed with java.lang.OutOfMemoryError

**Case Number:** 4330012

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-05-30

**Description:**
Hi Team,

We have one task failing with error "java.lang.OutOfMemoryError" in dev environment . Heap size is already set 4 GB on agent . Could you please look into it .

Thanks,
Inderjeet Singh

**Closing Notes:**
- Verified the max size of record from the version data column ( which was causing the issue).-- Upon trying to query that single column we could see OOM error in the preview as well.
-- The size was also almost 1GB and this is limitation from java that we cannot have a object holding more than a GB.-- Tried removing that particular record and previewed, it was success.
-- Ran the job by excluding record size more than 800MB-- This was still failing.-- Limiting the attachments size to 500MB helped resolving the issue.
From heapdump, we could see the memory being held for one object was 1GB, which was a problem.

---

# Not receiving  email from prod Org for DL itssenterpriseintegration@ukg.com

**Case Number:** 4323905

**Priority:** P2

**Environment:** PROD

**Created Date:** 2022-05-17

**Description:**
Hi Team,

User part of this itssenterpriseintegration@ukg.com DL isn't receiving email from prod org. 1PvDLigbbUMlt6GfKWsb4C

Please check.

Thanks,
Inderjeet Singh

**Closing Notes:**

 We have checked the email status from our email delivery service and we found that the email_id was in the Unsubscribe state, so we have removed it. Now it&#39;s showing a valid mail id going ahead with this we have also sent a test mail from noreply@informatica.com.

---

# Issue with CDI Upsert

**Case Number:** 4319561

**Priority:** P3

**Environment:** DEV

**Created Date:** 2022-05-09

**Description:**
Getting duplicate records when running CDI mapping which is supposed to UPSERT records into SQL DB Table.  Pls see attachment.  Please set up Zoom call between 8am-10am EST for demo. Pls send invite to ravinder.r.singh@ukg.com and bey.calderon@ukg.com.

**Closing Notes:**
Either m_PSA_TRGSTG_PROCAUDIT_OAProjectTaskAssignment_Upsert or m_PSA_TRGSTG_PROCAUDIT_OAProjectTask_Upsert mappings updating those three fields with value because these mapping also loading into the same target. Kindly disable this mapping from the taskflow and test and confirm.

---

# IICS task  intermittently failing with error message Resource temporarily unavailable

**Case Number:** 4317947

**Priority:** P3

**Environment:** PROD

**Created Date:** 2022-05-05

**Description:**
Hi Team,

TF_ExceptionHandling_Notification is failing intermittently  in prod org with error message .Could you please check this issue .

[Error opening session output file [/infa1/files/Exception_handling/all_error_exceptions.csv] [error=Resource temporarily unavailable]]. Writer terminating.

**Closing Notes:**
Customer is monitoring the issue. will report if its seen again.No response received since May12th.

---

# SQL connection failing in pre release environment

**Case Number:** 4304102

**Priority:** P3

**Environment:** PRE-RELEASE

**Created Date:** 2022-04-06

**Description:**
Hi Team,

In pre-release environment , jobs are failing with below  error message .  As my analysis odbcinst.ini file wasn't updated after driver upgrade on pre -release environment which causing issue  .Please check this . 

R_4036 Error connecting to database [ [DataDirect][ODBC lib] Driver Manager Message file not found. Please check for the value of InstallDir in your odbc.ini. Database driver error... Function Name : Connect Database driver error... Function Name : Connect Database Error: Failed to connect to database using user [infa_cloud] and connection string [Driver=DataDirect CLOSED 8.0 SQL Server Wire Protocol for Informatica - R38;DB=ihub;HOST=ddb-

**Closing Notes:**
This is a known issue and it&#39;s been raised as a bug CCON-43242.This issue happens in Pre-release POD/preview POD because the driver_deployed.properties file was created during the upgrade and so it did not update the odbcinst.ini file with the latest entries and caused a regression. This is expected because driver_deployed.properties only get updated when the driver gets upgraded.This will never happen on production upgrade because driver_deployed.properties files will not be present prior to upgrade. For the current issue, the workaround is you can revert back the changes (changing to the latest path) that have been done in odbcinst.ini file and delete the driver_deployed.properties file located at &lt;Agent_location&gt;/drivers/driver_deployed.properties path and restart the agent.Now you can notice the odbcinst.ini file is updated with the latest version details.
No response from customer hence closing the case.


---

# Question on secure agent

**Case Number:** 4303504

**Priority:** P2

**Environment:** PROD

**Created Date:** 2022-04-05

**Description:**
Hi Team,

We have 4 orgs and each org has 2 secure agent .Each secure agent has 2 CPU  .We're planning to increase CPU from 2 to 4 in each secure agent .Could you please let us if you see any impact on license with this .

Thanks,
Inderjeet Singh

**Closing Notes:**
<span style="font-size: 14px;">There is no impact seen on license with this change. You can safely increase the CPU count with the help of your System admins. </span>
<span style="font-size: 14px;">There should not be any License impact for increasing the CPU to 4. However if you need more clarity on license and CPU , please check with your Sales representative once.</span>
<span style="font-size: 14px;">We have received no response for our updates. Hence soft closing the case for now. Please reopen the case if required.</span>

---

# Not able to login in pre-release org

**Case Number:** 4299838

**Priority:** P3

**Environment:** PRE-RELEASE

**Created Date:** 2022-03-29

**Description:**
Hi Team,

We're unable to login in pre-release org .Please check.
Error message :

Your organization has been disabled. Contact your organization administrator.

Thanks,
Inderjeet Singh

**Closing Notes:**
<span style="font-size: 10.5pt;">Thank you for confirming this case for closure. Please feel free to raise a new case if you need any assistance. There would be a short survey on this case and it would be great if you could fill it up and provide your feedback or comments.</span>

---

# Question on TLSv1.1 and TLS1.0

**Case Number:** 4299820

**Priority:** P3

**Environment:** PRE-RELEASE

**Created Date:** 2022-03-29

**Description:**
Hi Team,

Connection in pre- release environment with TLSv1.0 and TLSv1.1 still working .As pre-release environment already upgraded these connection should not working .Could you please check .

Connection name - Oracle_EBS_XXKRON
Crypto Protocol Version:  TLSv1

Thanks,
Inderjeet Singh

**Closing Notes:**
<span style="font-size: 14px;">If &quot;Encryption Method&quot; is set to None, our connector WILL NOT connect via SSL/TLS and it will be a normal plaintext connection.</span><span style="font-size: 14px;">Therefore with the &quot;Encryption Method&quot; as &quot;None&quot;, the test connection in PreRelease will work even if you choose TLS1.0 and TLS1.1.</span><span style="font-size: 14px;">If you want to ENFORCE SSL/TLS, you need to select the Encryption Method to SSL, only then can you check behavior with TLS1.1 vs TLS1.2.</span>



---

# DI mapping failed to extract data from Workplace_Salesforce_Help_Internal__DataCategorySelection

**Case Number:** 4298855

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-03-25

**Description:**
I have a DI mapping to extract data from Salesforce object "Workplace_Salesforce_Help_Internal__DataCategorySelection" and the mapping is  with the error message "Unknown PowerCenter Type: datacategorygroupreference ". and MCT is failed with the error message "Couldn't fetch session logs_mtt_001CAG0Z0000000003Y0". 

DI mapping to extract the data from the below six tables failed with the same error. when I created the replication task, it worked for all five objects except  "Workplace_Salesforce_Help_Internal__DataCategorySelection". 

How_To__DataCategorySelection
Known_Issue__DataCategorySelection
Q_A__DataCategorySelection
Solution__DataCategorySelection
Workplace_Process__DataCategorySelection
Workplace_Salesforce_Help_Internal__DataCategorySelection

**Closing Notes:**
by updating the native data type of the field from datacategroygroupreference to string, we were able to read the data as expected.
From:<img src="/servlet/rtaImage?eid=5006S00001tZShj&amp;feoid=00N3f000000Jhqg&amp;refid=0EM6S000004mV2O"></img>

To:<img src="/servlet/rtaImage?eid=5006S00001tZShj&amp;feoid=00N3f000000Jhqg&amp;refid=0EM6S000004mUzZ"></img>
I have raised a bug - CCON-43347 for this issue. The requested bug will be reviewed and resolved in one of our future releases by our product managers based on the effort and complexity involved. The same can be tracked in our network portal - usually within 7 business days from this email -<a href="https://network.informatica.com/community/informatica-network/cr" target="_blank">https://network.informatica.com/community/informatica-network/cr</a>


---

# Timely communication not received for IICS April'22 Upgrade

**Case Number:** 4297213

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-03-23

**Description:**
Timely communication not received for IICS April'22 Upgrade

Refer to the attached email.
We usually get an advance notification with the timelines for Pre-release upgrade and actual upgrade. This time we were communicated by Bhanu on the day of Pre-release upgrade. There was no communication email from Informatica Cloud Support. 

This provides us lesser time for planning activities to support the upgrade.
Please investigate and confirm why email communications were not sent timely. 

Thanks.

**Closing Notes:**
The license on the Org has expired hence it was excluded from the pre release communication. All Orgs used to be included earlier however with the current model in place, all expired Org will be excluded.
Request you to please connect with CSM to provision pre release Org license.


---

# Salesforce error Error loading into target [Knowledge__kav] : Error received from salesforce.com. Fields [Title]. Status code [REQUIRED_FIELD_MISSING]. Message [Required fields are missing: [Title]].

**Case Number:** 4294853

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-03-17

**Description:**
We are migrating data from SQL server database to Salesforce , and when inserting the data to Knowledge__kav objects the data  is rejected with the below error message 

Error loading into target [Knowledge__kav] : Error received from salesforce.com. Fields [Title]. Status code [REQUIRED_FIELD_MISSING]. Message [Required fields are missing: [Title]].  

if I use the rejected file to load it from Workbench, it is accepted by salesforce. 
Our mapping is very simple direct mapping from SQL server to Salesforce  Knowledge__kav.

This is blocking our development work completely, appreciate your quick response.

mapping config name: MC_iHUB_ulti_sf_Q_A_Article_kav_UKG_Stg

I have attached these files:

Session log-> "MC_iHUB_ulti_sf_Q_A_Article_kav_UKG_Stg_38.log"

IICS SF rejected data-> "s_mtt_001CAG0Z0000000004BQ_3_17_2022_14_22_standard_error.csv"

Work bench upload results -> "create_results20220317184822.CSV"

**Closing Notes:**
After refreshing the Target fields, the issue got resolved. 

---

# IICS and Azure SQL DB connection issue

**Case Number:** 4292107

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-03-11

**Description:**
the connection worked before when both IICS & Azure SQL server have TLS version 1.0.

Then it stopped to work after we set up the TLs to version 1.2  on both side.

Now even we changed back to v1.0 on both side, the code still does not work.

**Closing Notes:**
Customer was able to isolate the issue and requested for closure

---

# Amazon S3 (informatica CLoud) new connection setup

**Case Number:** 4285566

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-02-28

**Description:**
Gainsight_AmazonS3_Qualtrics new setup does not work

**Closing Notes:**
<span style="font-family: Roboto; font-size: 9pt;">As per our </span><a href="https://urldefense.com/v3/__https://u23488495.ct.sendgrid.net/ls/click?upn=6VMhutOohbfkp2aknuZPuKhYe4xtDIrNwJ34-2BnFA6LIk5t1J78-2B62Z9YcxgLMx-2FoC2LNVM4d6ovM2XrPN-2Bh32EyBYQOUivZVs620WPopM51ydUAZuTQFJokfudHtVtP4fDZmcNjK3IiRVDtDPz7gZ6bnUZtuUEaHGQIB0r2WSjBCIUIdzC5IUj2eOdeIeypUYGodj5hp79iNazGKSTvSQ6Ggy-2FK9dQit5q7fjORu8rMTBGE7ui0qHeNUWfp-2FDzyCzj5k5-2BdAODA1-2BbozVFNkHnvwkm62Q5kjUw2culeRz109oPDUFLd7vpkZwSPgFEVNDwwbfKCNaEYJVzaato42rA-3D-3D7CZ5_Y6Jix7DRg-2BMEzYvDDz0AbxZqooVYe8NDJeX6d1mH7RUb6cl34qKUV0WhzQ3j67fUY5qYPB6jjC16dVy8ZqD-2FLNSw-2Fuw-2FGyPXn0MlBcsHmfAOEhxvC93D-2FGOweZ5HAFuU-2FZilenpsCqsciqYIOboADQFHGzccVGmCURSOBZ0-2FcfwFCYvghVeuk-2Fpe-2BiTqp0yjVvqphFl1AylNoFHwSx0poneou-2BKRBRMUHeeWM4wJOcyb-2BaxRvT14QHL3pMDpYcwCoocXjNkblF16sEEjm89rqwHXiwamrpgV6APpwLtd-2BOcRCWnaaUzntTXUiodToZcNum2RgxYlN4CSYPPbMGJ-2Bz3Oop3qmIEq9uTWV20UfQj0n7NVtt2rsP1ubdduPTVwW__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzfyv1ih-A$" target="_blank" style="font-family: Roboto; font-size: 9pt;">connector document</a><span style="font-family: Roboto; font-size: 9pt;"> we need the following minimum policy for the resource: Resource&quot;: [ &quot;arn:aws:s3:::&lt;bucket_name&gt;/*&quot;, &quot;arn:aws:s3:::&lt;bucket_name&gt;&quot;</span><span style="font-family: Roboto; font-size: 9pt;"> </span><span style="font-family: Roboto; font-size: 9pt;"> </span><ul><li><span style="font-family: Roboto; font-size: 9pt;">PutObject</span></li><li><span style="font-family: Roboto; font-size: 9pt;">GetObject</span></li><li><span style="font-family: Roboto; font-size: 9pt;">DeleteObject</span></li><li><span style="font-family: Roboto; font-size: 9pt;">ListBucket</span></li></ul>
<span style="font-family: Roboto; font-size: 9pt;">Request AWS admin to set the below policy and request for access key and secret key of user - svc-gainsight-readobject</span><span style="font-family: Roboto; font-size: 9pt;"> </span><span style="font-family: Roboto; font-size: 9pt;">{</span><span style="font-family: Roboto; font-size: 9pt;">&quot;Version&quot;: &quot;2022-03-02&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;Statement&quot;: [</span><span style="font-family: Roboto; font-size: 9pt;">{</span><span style="font-family: Roboto; font-size: 9pt;">&quot;Effect&quot;: &quot;Allow&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;Principal&quot;: {</span><span style="font-family: Roboto; font-size: 9pt;">&quot;AWS&quot;: &quot;arn:aws:iam::744750986120:user/svc-gainsight-readobject&quot;</span><span style="font-family: Roboto; font-size: 9pt;">},</span><span style="font-family: Roboto; font-size: 9pt;">&quot;Action&quot;: [</span><span style="font-family: Roboto; font-size: 9pt;">&quot;s3:PutObject&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;s3:GetObject&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;s3:DeleteObject&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;s3:ListBucket&quot;</span><span style="font-family: Roboto; font-size: 9pt;">],</span><span style="font-family: Roboto; font-size: 9pt;">&quot;Resource&quot;: [</span><span style="font-family: Roboto; font-size: 9pt;">&quot;arn:aws:s3:::is-gainsight-data/*&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;arn:aws:s3:::is-gainsight-data&quot;</span><span style="font-family: Roboto; font-size: 9pt;">],</span><span style="font-family: Roboto; font-size: 9pt;">&quot;Condition&quot;: {</span><span style="font-family: Roboto; font-size: 9pt;">&quot;IpAddress&quot;: {</span><span style="font-family: Roboto; font-size: 9pt;">&quot;aws:SourceIp&quot;: [</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://34.192.175.91/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzcpWGjU9w$" target="_blank" style="font-family: Roboto; font-size: 9pt;">34.192.175.91/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://34.199.145.46/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzfIo8_icg$" target="_blank" style="font-family: Roboto; font-size: 9pt;">34.199.145.46/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://34.205.235.172/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzfuGt2DBA$" target="_blank" style="font-family: Roboto; font-size: 9pt;">34.205.235.172/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://18.211.252.246/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzdP8AiCEA$" target="_blank" style="font-family: Roboto; font-size: 9pt;">18.211.252.246/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://52.21.150.125/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzdNxTBajA$" target="_blank" style="font-family: Roboto; font-size: 9pt;">52.21.150.125/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://34.225.86.95/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzfRtGofNA$" target="_blank" style="font-family: Roboto; font-size: 9pt;">34.225.86.95/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://34.234.28.149/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzdzk9Mmjg$" target="_blank" style="font-family: Roboto; font-size: 9pt;">34.234.28.149/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://52.203.252.39/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzedFtoLZw$" target="_blank" style="font-family: Roboto; font-size: 9pt;">52.203.252.39/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://52.4.129.28/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzf1GmV2Zg$" target="_blank" style="font-family: Roboto; font-size: 9pt;">52.4.129.28/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://52.206.129.117/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzdFrB_Gpg$" target="_blank" style="font-family: Roboto; font-size: 9pt;">52.206.129.117/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://52.207.62.167/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzcyW6r5Qg$" target="_blank" style="font-family: Roboto; font-size: 9pt;">52.207.62.167/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://52.206.51.108/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzdRNfKOVg$" target="_blank" style="font-family: Roboto; font-size: 9pt;">52.206.51.108/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;,</span><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><a href="https://urldefense.com/v3/__http://158.228.48.1/32__;!!KpaPruflFCEp!y1hxadmW_CP4Whv6JRqjGwhilI5-Uq4mH72lhCkoijEl0uZ1W7PA_p5jXzeVd3TZDA$" target="_blank" style="font-family: Roboto; font-size: 9pt;">158.228.48.1/32</a><span style="font-family: Roboto; font-size: 9pt;">&quot;</span><span style="font-family: Roboto; font-size: 9pt;">]</span><span style="font-family: Roboto; font-size: 9pt;">}</span><span style="font-family: Roboto; font-size: 9pt;">}</span><span style="font-family: Roboto; font-size: 9pt;">}</span><span style="font-family: Roboto; font-size: 9pt;">]</span><span style="font-family: Roboto; font-size: 9pt;">}</span><span style="font-family: Roboto; font-size: 9pt;"> </span><span style="font-family: Roboto; font-size: 9pt;"> </span><span style="font-family: Roboto; font-size: 9pt;">Regards,</span><span style="font-family: Roboto; font-size: 9pt;">Prashanth</span><span style="font-family: Roboto; font-size: 9pt;">Informatica GCS Cloud</span>

---

# Question on IICS HA capability

**Case Number:** 4284626

**Priority:** P3

**Environment:** PROD

**Created Date:** 2022-02-25

**Description:**
Hi Team,

We have two secure agent and using secure agent group for Load balancing purpose but we're looking option to achieve HA for Data integration and Process server .Could you please let us know if Informatica cloud has any solution available for HA ?

Another question on CAI process scheduled on agent level how can we have load balancing and HA for this ?

Thanks,
Inderjeet Singh

**Closing Notes:**
<span style="font-size: 10.5pt;">Kindly be advised, Due to delayed response even after follow ups, the case has become inactive. Hence soft closing this case. if you have any further questions please create a new case and we will be happy to assist you.</span><span style="font-size: 10.5pt;"> </span>

---

# Mapping failing after deployment in QA

**Case Number:** 4283890

**Priority:** P3

**Environment:** QA

**Created Date:** 2022-02-24

**Description:**
Hi Team,

We have 2 MCT which are failing after QA deployment with following error .These mapping was running file before deploy. Could you please check and let us know what is issue here .

MC - MC_SF_LAND_blng__Usage__c

TE_7002 Transformation stopped due to a fatal error in the mapping. The expression [SetMaxVariable($$last_extract_date, to_char(SystemModstamp, 'YYYY-MM-DD')||'T'||to_char(SystemModstamp,'HH24:MI:SS')||'Z')] contains the following errors [<<PM Parse Error>> [SETMAXVARIABLE]: first argument can reference to user-defined mapping variable only. ... SetMaxVariable(>>>>$$last_extract_date<<<<, to_char(SystemModstamp, 'YYYY-MM-DD')||'T'||to_char(SystemModstamp,'HH24:MI:SS')||'Z')].  

Thanks,
inderjeet Singh

**Closing Notes:**
Bugs were raised CLDDI-11588, CLDDI-11943Our R&amp;D team has updated that they have ro<span style="font-size: 14px;">lled back the component which was causing issue.</span><span style="font-size: 14px;">Try migrating the object (task with setmaxvariables that was having issue) again and the issue should not be faced.</span>


---

# API Microgateway service not able to start

**Case Number:** 4279895

**Priority:** P2

**Environment:** PROD

**Created Date:** 2022-02-16

**Description:**
Hi Team,

We noticed that  API Microgateway service was recently added in Informatica cloud but this service is unable to start in all orgs .Please check .

**Closing Notes:**
The application run was failing in the package 1.2 might be due to package corruption.Error starting ApplicationContext. To display the conditions report re-run your application with &#39;debug&#39; enabled.2022-02-15 19:22:33,657 ERROR [org.springframework.boot.SpringApplication] {main} Application run failedorg.springframework.boot.web.server.WebServerException: Unable to start embedded Tomcat server
The exact root cause is not know.Agent or service restart would deploy a new package for the service component. The new package deployment has resolved the issue.Marking for closure as per confirmation.


---

# Secure agent system requirement

**Case Number:** 4279109

**Priority:** P2

**Environment:** PROD

**Created Date:** 2022-02-15

**Description:**
Hi Team,

We have two secure agent in each org and services running Process Server
OI Data Collector
Mass Ingestion
Common Integration Components
Data Integration Server

Could you please let us know what is minimum system requirement for secure agent .As of now we have each secure agent with 2 CPU..

Thanks,
Inderjeet Singh

**Closing Notes:**
It is recommended that you have multi-core CPU machine where at at least 4 CPUs or processors are present. This helps in effective parallel processing of jobs or tasks.Suggested below kb for more information.<a href="https://knowledge.informatica.com/s/article/526096?" target="_blank">https://knowledge.informatica.com/s/article/526096?</a>

---

# TF_UPSTREAM Job is taking longer time to run

**Case Number:** 4277664

**Priority:** P2

**Environment:** PROD

**Created Date:** 2022-02-11

**Description:**
Team,
We are observing a subjob for upstream revpro is taking longer time during Cache creation, attached complete log for the same. Is there a way we can reduce runtime for this Job further by some settings on IICS end to reduce cache creation time.
Please suggest

**Closing Notes:**
Closing the case as there is no response. Please reopen the case if you still face any issues.

---

# Losing Expression Calcs

**Case Number:** 4277564

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-02-11

**Description:**
I enter several expressions save the mapping. Expression calcs get lost. See Attached screenshots. This has happened with Firefox and Chrome.

**Closing Notes:**
<span style="font-size: 16px;">I was able to import the same Mapping export into my Org and saw similar UI hanging issues</span>
<span style="font-size: 16px;">After our analysis, it seems that the initial assumption of the mapping being corrupted seems to be correct</span>
<span style="font-size: 16px;">We were able to conclude this by doing the following</span>

<span style="font-size: 16px;">1) We opened the original mapping as well as a brand new mapping</span>
<span style="font-size: 16px;">2) We coped over each transformation one after the other from the original to the newer mapping page</span>
<span style="font-size: 16px;">3) We rebuilt the links between transformations</span>

<span style="font-size: 16px;">Next, we clicked the validate button and then we saw the following validation errors show up:</span>
<span style="font-size: 16px;"><img src="/servlet/rtaImage?eid=5006S00001rz9QH&amp;feoid=00N3f000000Jhqg&amp;refid=0EM6S000004XntN"></img></span>
<span style="font-size: 16px;">However if we go back to the original mapping from where we copied over these transformations, that original mapping does not give us any validation errors</span>

<span style="font-size: 16px;">It is not exactly clear to me what situation might have lead to this type of inconsistency during the mapping development</span>

<span style="font-size: 16px;">However i did try to replicate the same in-house as per customer instructions , however we saw the following:</span>

<span style="font-size: 16px;">I did try to do the same on my side after copying over the expression i.e. create and save fields and only then come back to map the fields and save again</span>
<span style="font-size: 16px;">I simply added a new field and saved it. Then went on to add a field to that created expression field without validating the datatype</span>

<span style="font-size: 16px;">Though i was able to save in both cases, </span><b style="font-size: 16px;">it however still flagged the mapping as invalid despite my multiple attempts to get the same result as the original</b>

<span style="font-size: 16px;">So it is not clear to me in which stage/operation of mapping development this was able to save successfully to IICS without validation errors</span>

<span style="font-size: 16px;">As of now i recommended customer to follow localized validations of added expression fields as soon as they are created and then save the mapping after mapping the corresponding fields as a best practice to avoid the same in the future</span>


<span style="font-size: 16px;">Customer agreed for case closure as per the above</span>

---

# Questions around SOC2 Reports

**Case Number:** 4270107

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-01-27

**Description:**
Please clarify below - 

1. We had received the SOC2 Report and Bridge Letter in April 2021. 
Is this the latest report? If not, please share the latest report with us.

2. What is the frequency of SOC2 reports? Is this once or twice annually? What are the dates by when report is available?

3. Is SOC1 Report also available? If yes, same questions above

Thanks.

Regards,
Nilesh Kulkarni
630-251-8921

**Closing Notes:**
<span style="font-family: -apple-system, serif; font-size: 10pt;">We got the below information from the security team. </span><span style="font-family: -apple-system, serif; font-size: 10pt;"> </span><span style="font-family: -apple-system, serif; font-size: 10pt;">Please clarify below -</span><span style="font-family: -apple-system, serif; font-size: 10pt;">1. We had received the SOC2 Report and Bridge Letter in April 2021.</span><span style="font-family: -apple-system, serif; font-size: 10pt;">Is this the latest report? If not, please share the latest report with us.</span><span style="font-family: -apple-system, serif; font-size: 10pt;"> </span><b style="font-family: -apple-system, serif; font-size: 10pt;">The SOC2 report that was shared is for the audit period of Feb 2020 till April 2021. The bridge letter is available for the month of Jan 2022, which I have attached in the email.</b><span style="font-family: -apple-system, serif; font-size: 10pt;"> </span><span style="font-family: -apple-system, serif; font-size: 10pt;">2. What is the frequency of SOC2 reports? Is this once or twice annually? What are the dates by when report is available?</span><span style="font-family: -apple-system, serif; font-size: 10pt;"> </span><b style="font-family: -apple-system, serif; font-size: 10pt;">SOC2 reports are audited annually</b><span style="font-family: -apple-system, serif; font-size: 10pt;">. </span><b style="font-family: -apple-system, serif; font-size: 10pt;">The review of May 2021- April 2022 is still in progress and new report will be made available by mid May 2022</b><span style="font-family: -apple-system, serif; font-size: 10pt;"> </span><span style="font-family: -apple-system, serif; font-size: 10pt;">3. Is SOC1 Report also available? If yes, same questions above.:</span><span style="font-family: -apple-system, serif; font-size: 10pt;"> </span><span style="font-family: -apple-system, serif; font-size: 10pt;"> </span><b style="font-family: -apple-system, serif; font-size: 10pt;">Informatica does not maintain a SOC 1 – as these are specific towards financial institutions, creditors or organizations that process financial inform</b> 

---

# OpenAir (Informatica Cloud Labs) Connector Slow to process records

**Case Number:** 4269245

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2022-01-26

**Description:**
We are attempting to use the OpenAir (Informatica Cloud Labs) connector to do a lookup up on a table in OpenAir with approximately 61K records. It is taking almost an hour for the data to load.  Similar results happen when using other tables.

Can you provide a recommendation for increasing the throughput?

**Closing Notes:**
Issue: Mapping with multiple lookup transformation on Open Air source takes much time to load.
Solution: Reading data from Open Air consuming much time is a known issue. We had recommended to increase the batch size to 1000 which almost took same time as the default ones.Customer optimized it by disabling cache for the lookup transformations which considerably improved the performance for the job. Same observation will be documented to optimize lookup o Open Air objects.

---

# open air connection bug

**Case Number:** 4258513

**Priority:** P2

**Environment:** QA

**Created Date:** 2022-01-05

**Description:**
“While trying to pull the Project object data from OpenAir using the OpenAir connector in Informatica Cloud, we are getting the below error:
[ERROR] Jan 04, 2022 1:37:32 AM org.apache.axis.client.Call invoke SEVERE: Exception: org.xml.sax.SAXException: Invalid element in com.openair.api.OaProject - project_designated_for_partner_delivery__c at org.apache.axis.encoding.ser.BeanDeserializer.onStartChild(BeanDeserializer.java:258) at org.apache.axis.encoding.DeserializationContext.startElement(DeserializationContext.java:1035) at org.apache.axis.message.SAX2EventRecorder.replay(SAX2EventRecorder.java:165) at org.apache.axis.message.MessageElement.publishToHandler(MessageElement.java:1141) at org.apache.axis.message.RPCElement.de

We have checked the OpenAir webservice Response logs and there is no error being thrown there. So the error occurs when Informatica reads the data fetched from OpenAir.
This integration was running fine till 27th Dec and started failing from 28th with the above error.
Kindly suggest a possible resolution for this. PFA the session log from a failed run, and also the sample Web service Request & Response log.”

**Closing Notes:**
When IICS job creates a request, it calls a function in metadata jar which further modifies it and send it to server. If any object is been added with new fields in Openair side, it&#39;s server will expect that new field in the request. So when we are using old metadata jar then it will not add the new field in the request and openair server will give the error org.apache.axis.client.Call invoke SEVERE: Exception: org.xml.sax.SAXException: Invalid element in com.openair.api.OaUser - &lt;&gt; at org.apache.axis.encoding.ser.BeanDeserializer.onStartChild. WSDL is only used to fetch the fields of objects but metadata jar is used to make api requests. So we need to have a new metadata jar file using the latest WSDL.&quot;
If we do not want to use those fields, we can unmap them in the task or remove them from wsdl after generating metadata jar but its necessary to generate metadata jar using new wsdl to resolve the above mentioned error. 
Its been mentioned in our connector user guide too.https://network.informatica.com/onlinehelp/IICS/prod/CDI/en/index.htm#page/cloud-data-integration-openair-connector/Future_Enhancements_and_Current_Issues_2.html


---

# log4j remediation

**Case Number:** 4257101

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-01-03

**Description:**
Hi Team,

In Jan 2022 release, Does Informatica upgrading log4j version to 2.17 for IICS if not ,Informatica has any plan to upgrade log4j version or we can upgrade to log4j version .

Thanks,
Inderjeet Singh

**Closing Notes:**
Addressed the Customer queries 

---

# CVE-2021-45046 IICS remediation

**Case Number:** 4253365

**Priority:** P3

**Environment:** PROD

**Created Date:** 2021-12-21

**Description:**
Hi Team,

For IICS secure agent ,We have run step 1 and step 2 for CVE-2021-45046  remediation  .But still i'm getting few files after step1 and step2 .

Vaidation step 3 - find . -name "*log4j-core-2*.jar" -exec unzip -l {} \; | grep JndiLookup 

Could you please assist me .

Thanks,
Inderjeet Singh

**Closing Notes:**
<a href="https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-45046" target="_blank" style="font-family: Roboto; font-size: 10.5pt;"><u>CVE-2021-45046</u></a><u style="font-family: Roboto; font-size: 10.5pt;"> – reported publicly on December 14, 2021</u><span style="font-family: Roboto; font-size: 10pt;">Informatica has taken industry best practice steps to protect Informatica Intelligent Cloud Services from the vulnerabilities associated with the Log4j threats. Specifically, our Security Incident Response team has gone beyond the recommendations from Apache and conducted our own assessment and have remediated accordingly. We evaluated our code and confirmed that it cannot invoke the affected Apache class and trigger the vulnerability. </span><b style="font-family: Roboto; font-size: 10.5pt;">New libraries and a permanent fix will be included in January 2022 release.</b><span style="font-size: 10.5pt;"> </span><b style="font-family: Roboto; font-size: 10.5pt;">We are providing optional steps for customers to remediate CVE-2021-45046. </b><b style="font-family: Roboto; font-size: 10.5pt;">If you would like to address this vulnerability before January ’22 release (</b><a href="https://network.informatica.com/community/informatica-network/products/cloud-integration/cloud_data_integration/place-calendar.jspa?container=2014&amp;containerType=14" target="_blank" style="font-family: Roboto; font-size: 10.5pt;"><b>calendar</b></a><b style="font-family: Roboto; font-size: 10.5pt;">), you’ll need to remove the JndiLookup class from the log4j2 jar files on the Secure agent installation. Please refer below KB for steps.</b><span style="font-family: Roboto; font-size: 10.5pt;"> </span><span style="font-family: Roboto; font-size: 10.5pt;">Please follow and continue to check the below article for details on how to remove the jndiclass:</span><ul><li><span style="font-family: Roboto; font-size: 10.5pt;">IICS Services: </span><a href="https://knowledge.informatica.com/s/article/Log4j-remediation-for-Informatica-Intelligent-Cloud-Services?language=en_US" target="_blank" style="font-family: Roboto; font-size: 10.5pt;">https://knowledge.informatica.com/s/article/Log4j-remediation-for-Informatica-Intelligent-Cloud-Services?language=en_US</a></li><li><span style="font-family: Roboto; font-size: 10.5pt;">IICS Connectors: </span><a href="https://knowledge.informatica.com/s/article/Log4j-remediation-for-Cloud-Data-Integration-Connectors?language=en_US&amp;type=external" target="_blank" style="font-family: Roboto; font-size: 10.5pt;">https://knowledge.informatica.com/s/article/Log4j-remediation-for-Cloud-Data-Integration-Connectors?language=en_US&amp;type=external</a></li></ul><span style="font-family: Roboto; font-size: 10.5pt;"> </span><a href="https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-45105" target="_blank" style="font-family: Roboto; font-size: 10.5pt;"><u>CVE-2021-45105</u></a><u style="font-family: Roboto; font-size: 10.5pt;"> - reported publicly December 18, 2021.</u><b style="font-family: Roboto; font-size: 10.5pt;">Apache’s Description: </b><span style="font-family: Roboto; font-size: 10.5pt;">“Apache Log4j2 versions 2.0-alpha1 through 2.16.0 did not protect from uncontrolled recursion from self-referential lookups. When the logging configuration uses a non-default Pattern Layout with a Context Lookup (for example, $${ctx:loginId}), attackers with control over Thread Context Map (MDC) input data can craft malicious input data that contains a recursive lookup, resulting in a StackOverflowError that will terminate the process. This is also known as a DOS (Denial of Service) attack.”</span><span style="font-family: Roboto; font-size: 10.5pt;"> </span><b style="font-family: Roboto; font-size: 10.5pt;">Informatica’s Response:</b><ol><li><span style="font-family: Roboto; font-size: 10.5pt;">We analyzed how each of our products perform logging and specifically if they invoke Context Lookups. </span><b style="font-family: Roboto; font-size: 10.5pt;">We confirmed that our products do not use JNDI lookups and do not use a “Pattern Layout with a Context Lookup” for any user-controlled input from external sources.</b><span style="font-family: Roboto; font-size: 10.5pt;"> </span></li><li><span style="font-family: Roboto; font-size: 10.5pt;">We tested several known published exploits against a system configured as above to confirm it was functional and not vulnerable to this CVE.</span></li></ol><span style="font-family: Roboto; font-size: 10.5pt;"> </span><span style="font-family: Roboto; font-size: 10.5pt;"> </span><span style="font-family: Roboto; font-size: 10.5pt;">Details about the above vulnerabilities and our responses are also available in our blog post here, please follow the blog to get latest updates:</span><a href="https://network.informatica.com/community/informatica-network/blog/2021/12/10/log4j-vulnerability-update" target="_blank" style="font-family: Roboto; font-size: 10.5pt;">https://network.informatica.com/community/informatica-network/blog/2021/12/10/log4j-vulnerability-update</a><span style="font-family: Roboto; font-size: 10.5pt;"> </span><span style="font-family: Roboto; font-size: 10.5pt;">IICS log4j updates are available here, please follow the KB to get latest updates:</span><a href="https://knowledge.informatica.com/s/article/Apache-Zero-Day-log4j-RCE-Vulnerability-updates-for-Informatica-Cloud-and-Cloud-Hosted-Software?language=en_US" target="_blank" style="font-family: Roboto; font-size: 10.5pt;">https://knowledge.informatica.com/s/article/Apache-Zero-Day-log4j-RCE-Vulnerability-updates-for-Informatica-Cloud-and-Cloud-Hosted-Software?language=en_US</a><span style="font-family: Roboto; font-size: 10.5pt;"> </span><span style="font-family: Roboto; font-size: 10.5pt;">Also, if not already subscribed to our status page, please do so, </span><a href="https://status.informatica.com/" target="_blank" style="font-family: Roboto; font-size: 10.5pt;">https://status.informatica.com/</a><a href="https://www.youtube.com/watch?v=pZCnEzJaZDw" target="_blank" style="font-family: Roboto; font-size: 10.5pt;">https://www.youtube.com/watch?v=pZCnEzJaZDw</a>

---

# IICS SSO support

**Case Number:** 4252612

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-12-20

**Description:**
Hi Team,

We're want enable SSO in IICS .In our organization ,Ping federation is used identity provider . Could you please let us know if IICS support Ping federation and also help on enablement .

Thanks,
Inderjeet Singh

**Closing Notes:**

Ping federated Authentication(SAML 2.0) is supported. We support every IDP that supports SAML 2.0.
Below is some documentation for SAML SSO Setup, it&#39;s generic for every IDP. Also, one example for OKTA is also shared in the KB article.
<b>IICS SAML SSO documentation:</b>
<a href="https://docs.informatica.com/integration-cloud/cloud-platform/current-version/user-administration/saml-single-sign-on/configuring-provider-settings-and-mapping-attributes/sso-configuration-properties.html" target="_blank">https://docs.informatica.com/integration-cloud/cloud-platform/current-version/user-administration/saml-single-sign-on/configuring-provider-settings-and-mapping-attributes/sso-configuration-properties.html</a>
<b>HOW TO: Configure SAML SSO in IICS</b>
<a href="https://knowledge.informatica.com/s/article/565916?" target="_blank">https://knowledge.informatica.com/s/article/565916?</a>
<b>HOW TO: Configure SAML Single Sign On(SSO) using OKTA in IICS</b>
<a href="https://knowledge.informatica.com/s/article/320570?" target="_blank">https://knowledge.informatica.com/s/article/320570?</a>


---

# Error during request execution: connect timed out,

**Case Number:** 4251072

**Priority:** P3

**Environment:** PROD

**Created Date:** 2021-12-16

**Description:**
Hi Team,

We had similar issue in past and worked with support case 02940695 to fix this issue .We're observing similar issue again .Could you please check.

0    [main] INFO  com.informatica.saas.utilities.plugins.EncryptTextPlugin  - Keystore : key-store.txt
303  [main] INFO  com.informatica.saas.plugins.RestClientPlugin  - Welcome to Informatica CLI tool
306  [main] INFO  com.informatica.saas.plugins.RestClientPlugin  - Based on your configuration CLI tool will assume you are working in Florence(IICS) mode
https://protect-us.mimecast.com/s/HjHeC31plLFmXJ5xvhgf9Gf?domain=dm-us.informaticacloud.com
1036 [main] INFO  com.informatica.saas.delegate.florence.FlorenceUserDelegate  - SaaS URL was not set. Using SaaS URL: https://protect-us.mimecast.com/s/kRtUC4xq8MSJzQp6xHx5ewR?domain=use4.dm-us.informaticacloud.com
1036 [main] INFO  com.informatica.saas.delegate.florence.FlorenceUserDelegate  - Logged IN, IDS-SESSION-ID=jm8D8Hy2tsjjZ56kQesPae
1038 [main] INFO  com.informatica.saas.utilities.plugins.UserHandler  - Logged in at Thu Dec 16 05:36:28 EST 2021
https://protect-us.mimecast.com/s/7y3PC5yr8Nh0MQVR1cy5Dgm?domain=use4.dm-us.informaticacloud.com
6056 [main] ERROR com.informatica.saas.utilities.plugins.RunAJobPlugin  - Error during request execution: connect timed out, url=https://protect-us.mimecast.com/s/7y3PC5yr8Nh0MQVR1cy5Dgm?domain=use4.dm-us.informaticacloud.com
https://protect-us.mimecast.com/s/TWgTC68v6OfoPAnMJc5qIjt?domain=dm-us.informaticacloud.com
6609 [main] INFO  com.informatica.saas.delegate.florence.FlorenceUserDelegate  - Logged OUT, IDS-SESSION-ID=jm8D8Hy2tsjjZ56kQesPae
6609 [main] INFO  com.informatica.saas.utilities.plugins.UserHandler  - Logged out at Thu Dec 16 05:36:33 EST 2021
6610 [main] INFO  com.informatica.saas.utilities.plugins.RunAJobPlugin  - Main returning: 7


Thanks.
Inderjeet Singh

**Closing Notes:**
 This case is being soft closed since there has been no response to our inquiries and it has been inactive. If you feel the issue was not satisfactorily addressed and the issue is not resolved, please contact us for re-opening this case.

---

# Viewing Object Dependencies in CDI & CAI

**Case Number:** 4242111

**Priority:** P3

**Environment:** PROD

**Created Date:** 2021-12-01

**Description:**
Hello Team,

We have a requirement to check dependency of a Saleforce object in all IICS CDI & CAI components (i.e. mapping, DSS, Process, etc.) for all read & write operations.
 
What is the optimum way of Viewing any Salesforce/DB object dependencies in IICS?

**Closing Notes:**
Informed, currently it is not possible to list all the dependent assets using the particular object name (Account, contact, etc.).
Suggested to see if lookup Api or object API can help in achieving the use-case-<a href="https://knowledge.informatica.com/s/article/5004w00002Bv6YOAAZ?language=en_US" target="_blank" style="font-size: 9pt; font-family: Roboto;">https://knowledge.informatica.com/s/article/5004w00002Bv6YOAAZ?language=en_US</a><span style="font-size: 9pt; font-family: Roboto;"> </span><a href="https://docs.informatica.com/integration-cloud/cloud-platform/current-version/rest-api-reference/platform-rest-api-version-3-resources/objects/finding-assets.html" target="_blank" style="font-size: 9pt; font-family: Roboto;">https://docs.informatica.com/integration-cloud/cloud-platform/current-version/rest-api-reference/platform-rest-api-version-3-resources/objects/finding-assets.html</a><span style="font-size: 9pt; font-family: Roboto;"> </span><a href="https://docs.informatica.com/integration-cloud/cloud-platform/current-version/rest-api-reference/platform-rest-api-version-3-resources/objects/finding-asset-dependencies.html" target="_blank" style="font-size: 9pt; font-family: Roboto;">https://docs.informatica.com/integration-cloud/cloud-platform/current-version/rest-api-reference/platform-rest-api-version-3-resources/objects/finding-asset-dependencies.html</a><span style="font-size: 9pt; font-family: Roboto;"> </span><a href="https://knowledge.informatica.com/s/article/5004A000020wBbXQAU?language=en_US" target="_blank" style="font-size: 9pt; font-family: Roboto;">https://knowledge.informatica.com/s/article/5004A000020wBbXQAU?language=en_US</a>


---

# Data Integration Server cannot start

**Case Number:** 4236612

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-11-17

**Description:**
ORG ID: kDoSzQdObwUf3aZWGFLyIC
agent: dap-infocloud1.us.kronos.com
Data Integration Server is down, cannot start

**Closing Notes:**
In the log we could see issue on package-BigMachines.344.Disabling it in the agent and restarting the Data integration Server worked fine.It would have been due to <span style="">Network glitch or some reason, the package got corrupted ,so we deleted and start up and which downloaded a new package.</span>
Please try enabling that package again and check if the new version of Data Integration Service is working fine.

---

# Reading Salesforce KAV (knowledge Article Version) data

**Case Number:** 4235723

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2021-11-16

**Description:**
Hi,
I want to process data from one Salesforce Org to another org, and am reading from this table 
Workplace_Salesforce_Help_Internal__kav.

This is a knowledge article table and does have archived articles. I want to process all Article records to new SF org, but when I select 'Incude Archived and deleted records' option I still don't see IICS (Data Integration) processing the archived records.

Please advise how to process Archived Knowledge Article records from Salesforce.

my Dev ORG: kDoSzQdObwUf3aZWGFLyIC
my datasync jobname: DSS_Ulti_KnowledgeArticle_POC. this is reading from salesforce and writing into SQL server table.

**Closing Notes:**
Informatica Salesforce connector uses QueryALL() API when we use Include archived and Deleted rows. Using this API, we have verified that even outside Informatica, we won&#39;t get Archived records. We saw some articles where salesforce suggests using filter &quot;isArchived=True&quot; which can capture this. Can you try this outside Informatica maybe Workbench or force.com and let us know if you are able to Pull Archived rows.
Also, when we use just a query, the API call used is Query() hence you are able to pull the specific Archived row data.
Archived rows:<a href="https://help.salesforce.com/s/articleView?id=000323570&amp;type=1" target="_blank">https://help.salesforce.com/s/articleView?id=000323570&amp;type=1</a>
To see the objects archived:
1)Add &quot;ALL ROWS&quot; at the end of the query if it&#39;s in the system log / API.
2)Check the &quot;include&quot; button in &quot;deleted and archived records&quot; if you use the workbench.
3)Use &quot;Where isArchived = TRUE&quot; if it is in the schema explorer or API.

Please refer to this article regarding queryAll():<a href="https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_queryall.htm" target="_blank">https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_queryall.htm</a>

---

# Bigmachines connection

**Case Number:** 4235256

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-11-15

**Description:**
I am trying to setup Bigmachines connection by following the steps from the connector guide.

I was able to run until wsimport  successfully

1) set JAVA_HOME= C:\Program Files\Java\jdk1.7.0_25\bin
2) set classpath=%JAVA_HOME%
3) set PATH=%JAVA_HOME%;%PATH%
4) mkdir C:\Applications\BigMachines\MetaData_Jars\BM
5) mkdir C:\Applications\BigMachines\MetaData_Jars\classeswsimport
6) wsimport C:\Applications\BigMachines\MetaData_Jars\Login.wsdl -B-XautoNameResolution -XadditionalHeaders -Xnocompile -d C:\Applications\BigMachines\MetaData_Jars\BM -keep -p com.bigmachines.login.api

but while executing the below command i am getting error
javac -cp .;"%classpath%" C:\Applications\BigMachines\MetaData_Jars\BM\com\bigmachines\login\api\*.java C:\Applications\BigMachines\MetaData_Jars\BM\com\bigmachines\login\api\runtime\*.java -d C:\Applications\BigMachines\MetaData_Jars\classes

Error message 
"javac: file not found: C:\Applications\BigMachines\MetaData_Jars\BM\com\bigmachines\login\api\runtime\*.java"

I checked and I don't see any folder runtime in the path "C:\Applications\BigMachines\MetaData_Jars\BM\com\bigmachines\login\api".

Please advise, how to run this command successfully.

**Closing Notes:**
this connector is in maintenance mode and will be decommissioned anytime soon.The recommended approach is using our <a href="https://docs.informatica.com/integration-cloud/cloud-data-integration-connectors/current-version/rest-v2-connector/rest-v2-connections/rest-v2-connection-properties.html" target="_blank">Rest V2 Connector</a> to consume the data from the BigMachines Rest endpoints - <a href="https://docs.oracle.com/en/cloud/saas/configure-price-quote/cxcpq/index.html" target="_blank">https://docs.oracle.com/en/cloud/saas/configure-price-quote/cxcpq/index.html</a>
<b><i><u>EOL Documentation:</u></i></b><a href="https://network.informatica.com/community/informatica-network/products/cloud-integration/cloud_data_integration/blog/2019/04/25/informatica-cloud-connector-end-of-life-and-maintenance-mode-iics" target="_blank">https://network.informatica.com/community/informatica-network/products/cloud-integration/cloud_data_integration/blog/2019/04/25/informatica-cloud-connector-end-of-life-and-maintenance-mode-iics</a>


---

# Microsoft Dynamics 365 for Operations and Microsoft Dynamics 365 for Sales

**Case Number:** 4235203

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2021-11-15

**Description:**
Hi,
we are working on a POC using  Microsoft Dynamics 365 for Operations and Microsoft Dynamics 365 for Sales. We have a dependency on Azure AD team, and they took long time to setup Azure AD account, and now our trail period on "Microsoft Dynamics 365 for Operations" is expired. 

Can you please extend the trail period for Microsoft Dynamics 365 for Operations and Microsoft Dynamics 365 for Sales.

Thanks

**Closing Notes:**
The connections have been extended for 30 days

---

# BigMachines connector documentation

**Case Number:** 4231735

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2021-11-08

**Description:**
Recently we have enabled Bigmachines connector, but I don't see the connector guide is available on network portal. from this link I tired to access but no luck.

https://network.informatica.com/docs/DOC-17997 

can you please provide me the latest connector (Bigmachines) documentation.

**Closing Notes:**
(empty)

---

# Knowledge Article with Images migration from Salesforce Org to Org

**Case Number:** 4230720

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-11-04

**Description:**
we are migrating Knowledge article data from one salesforce Org to another Org. The source Salesforce Org has images in one of the fields in the the Knowledge Article table, and when I migrated using data sync/mapping task,, it didn't move the Image. We want to know how to  migrate the data along with the Images.

**Closing Notes:**
(empty)

---

# proactive :  Proactive case for updating DTM 10.2 for org >  1PvDLigbbUMlt6GfKWsb4C

**Case Number:** 4229856

**Priority:** P3

**Environment:** PROD

**Created Date:** 2021-11-03

**Description:**
Customer IICS Kronos  Incorporated was facing an issue with some of the mappings post the monthly release.


So that time we have done rollback to 9.1

hence this proactive case we are opening for updating DTM 10.2


org : 1PvDLigbbUMlt6GfKWsb4C

pod :use4

**Closing Notes:**
Updated DTM to 10.2 on orgs. Monitored the task runs which are successful.

---

# Big Machines connector

**Case Number:** 4229693

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2021-11-02

**Description:**
Can you please enable Big Machines connector for Data Integration Org ID "kDoSzQdObwUf3aZWGFLyIC"

**Closing Notes:**
The feature has been enabled for your org

---

# Data migration from Salesforce org to org

**Case Number:** 4227895

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-10-28

**Description:**
we are migrating Knowledge article data from one salesforce Org to another Org. The source Salesforce Org has images in one of the fields in the the Knowledge Article table, 

here is my data looks like in the source org field:

test detail 23

<img alt="User-added image" height="420" src="https://ultimatesoftware--flosk2--c.documentforce.com/servlet/rtaImage?eid=ka6K00000000ICa&amp;feoid=00N60000002OnMp&amp;refid=0EMK00000009ZfX" width="500"></img>


and when I migrated using data sync job, the data in the target field is like 
test detail 23



Please advise, how can I migrate the data along with the Images.

**Closing Notes:**
Requested customer to reach out to CSM team as this involved building a custom solution to address problems for customers

---

# Please enable database Ingestion service license

**Case Number:** 4221753

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2021-10-18

**Description:**
Hi Team,

Please extend trail license for 30 days  attached service .

We want to disable this service but not getting option to disable due to expire trail license .

Thanks,
Inderjeet Singh

**Closing Notes:**
Auto-Close

---

# Microsoft Dynamics 365 for Operations

**Case Number:** 4220594

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2021-10-14

**Description:**
I don't see Microsoft Dynamics 365 for Operations connection, please enable it for Kronos Dev Org: kDoSzQdObwUf3aZWGFLyIC

**Closing Notes:**
(empty)

---

# Please enable database Ingestion service license

**Case Number:** 4221078

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2021-10-12

**Description:**
Hi Team,

As per Case 03213846 , Informatica support has requested enabling Ingestion service license  on temporary basis to disabling this service at the runtime environment.

Could you please temporary license for database Ingestion service

Thanks,
Inderjeet Singh

**Closing Notes:**
(empty)

---

# DEV IICS service error after Oct10 release: Database Ingestion, CMI Streaming Agent

**Case Number:** 4218850

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-10-10

**Description:**
The both Database Ingestion  and CMI Streaming Agent services are only in our DEV environment.
I checked, we do not have these two services in QA, UAT and Prod.
Please let us know why we only have them at DEV, and both do not work.

**Closing Notes:**
Customer were able to disable the services once after license was extended.

---

# In prerelease environment, Advanced taskflow license is expired.  Please change it to unexpired

**Case Number:** 3631037

**Priority:** P2

**Environment:** PRE-RELEASE

**Created Date:** 2021-09-27

**Description:**
In prerelease environment, Advanced taskflow license is expired. 
Please change it to unexpired, we need to test taskflow function before IICS Oct’21 release on October 10th.

File listener also needs license, Can IICS keep the licenses unexpired forever
Thanks. Jeff

**Closing Notes:**
(empty)

---

# mapping failed with Unable to convert parameter 1.  Cannot convert from C type 11 to SQL type 11.;

**Case Number:** 3631045

**Priority:** P2

**Environment:** PROD

**Created Date:** 2021-08-31

**Description:**
Hi Team ,

We have one mapping configuration MC_UC4_IHUB_IOSD_JOB_RUN_STATUS_UPD which was running fine till Aug 17th after that it's failing with error message .This mapping is using SQL transformation . 

Could you please help us to troubleshoot this issue .


 FnName: Execute -- [DataDirect][ODBC SQL Server Wire Protocol driver]Unable to convert parameter 1.  Cannot convert from C type 11 to SQL type 11.;


Thanks,
Inderjeet Singh

**Closing Notes:**
We have tested in the R38 Pre release environment fro our side, we see there is no issue there.

we have release in october and this issue will no longer exist in that r38 release.

with customers permission we are closing this case.

---

# Informatica ignoring hints in a post-sql query of a target instance

**Case Number:** 3631044

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2021-08-19

**Description:**
Informatica ignoring hints in a post-sql query of a target instance. Hint is shown in informatica log , please see attached , but when it runs on Oracle DB , hint is getting ignored  , please suggest

**Closing Notes:**
Hints are unsupported in Informatica cloud. Feature request has been raised for this.

---

# Need latest SOC1 report for Informatica Cloud.

**Case Number:** 3631033

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-07-21

**Description:**
Need latest SOC1 report for Informatica Cloud. This is needed for UKG Internal Audit purposes.
As an existing IICS customer, Informatica & Kronos (now called UKG) already have the NDA and MSA in place.
In the past, Customer Success Manager has shared SOC1 Report (password protected) and Bridge letter as applicable.

**Closing Notes:**
We are closing the case as per your confirmation.

---

# DR_SFDC_EDW_Datalake_KnowledgeObjects cannot start at org-id: 5mSeGwC5wLNftiAWL1ddup

**Case Number:** 3631035

**Priority:** P3

**Environment:** QA

**Created Date:** 2021-07-15

**Description:**
as we cnnnot see the DR_SFDC_EDW_Datalake_KnowledgeObjects-76 running at jobs monitor, so we cannot kill it.
when we start this job, it gives the error : The Data Replication task failed to run. Another instance of the task is currently running.

**Closing Notes:**
Requested to check if they see session log in below folder for missing run:

infaagent/apps/Data_Integration_Server/logs

Customer confirmed closure meanwhile, 

---

# SQL server jobs failing in pre-release environment

**Case Number:** 3631029

**Priority:** P2

**Environment:** PRE-RELEASE

**Created Date:** 2021-07-07

**Description:**
Hi Team,

SQL job are failing in pre-release environment with below error ..


Failure Reason: CMN_1022 Database driver error... CMN_1022 [Database driver event...Error occurred loading library [libodbc.so cannot open shared object file: No such file or directory]Database driver event...Error occurred loading library [libpmodbcdd.so ]

These jobs were run fine yesterday . I can see that IICS package-ICSAgentDriver_V11.1 package updated package-ICSAgentDriver_V11.2 due to this driver files aren't copied .Could you please check this issue  .

Thanks,
Inderjeet Singh

**Closing Notes:**
The issue was caused in the Pre-Release environment due to the broken symbolic links which we re-created manually and fixed the problem.

This issue is related to an update we had pushed in the Pre-Release environment to the native Oracle/SQL Server drivers.

The Pre-Release environment is actively used to address any issues so that we may understand and solve them appropriately.


Customer confirmed this case for closure, so we are closing this case.

 

---

# In Prod Mapping, one of the mapped target field not being populated in Salesforce

**Case Number:** 3631055

**Priority:** P2

**Environment:** PROD

**Created Date:** 2021-07-07

**Description:**
Following are the details for this issue:

OrgID- 1PvDLigbbUMlt6GfKWsb4C
Mapping name - m_IHUB_ULTI_SFDC_LEAD_CONTACT_UPD

in this mapping we have Salesforce target (tgt_Ulti_contact_upd) in which we are updating SF contact object. All fields are being populated in SF except Lead_Score_NEW__c.

We have enabled the verbose logging in mapping, sharing log file here. Also sharing the screenshot of target mapping and values being sent to SF target.

Refer attachments and let me know if you need more details.

**Closing Notes:**
Recreating the SF target in mapping resolved the issue.

---

# runAJobCli package issue in pre-release

**Case Number:** 3631031

**Priority:** P2

**Environment:** PRE-RELEASE

**Created Date:** 2021-06-30

**Description:**
Hi Team,

After enabling license runAJobCli  in case 03123392, runAJobCli package deployment failed in pre-release environment .We fixed this issue after renaming runAJobCli directory from Agent_Dir}/apps/.  Please let us know we anticipate this issue after prod upgrade as well .

Error message -

2021-06-30 02:38:51,802 EDT ERROR [com.informatica.saas.lcm.lcmnative.ApplicationWorker$DependencyJob] - Can not process packageInfo.xml for dependency com.informatica.saas.infaagent.packages.AgentPackageException: Fail to copy [/infa1/infaagent/downloads/package-runAJobCli.18/package/cli.bat] to [/infa1/infaagent/apps/Data_Integration_Server/60.0.2.1/../../runAJobCli/cli.bat]. because: package-runAJobCli.18 


Also as part of Case 02940695 ,Informatica support provided customized jar file saas-utilities-common.jar for timeout time .Please let us know if new package is incorporating  change in this jar file  or do we need to do  same step after upgrade .


Thanks,
Inderjeet Singh

**Closing Notes:**
Issue: runAJobCli package deployment failed in pre-release environment .We fixed this issue after renaming runAJobCli directory from Agent_Dir}/apps/. Please let us know we anticipate this issue after prod upgrade as well .

Solution : It should not 
It should be a one-time scenario where the package becomes corrupted

Issue: Informatica support provided customized jar file saas-utilities-common.jar for timeout time .Please let us know if new package is incorporating change in this jar file or do we need to do same step after upgrade .

Solution: This will fix in 2021.07.M and it will not come as the issue got fixed in the fixed version.

The Jira says they have increased the default timeout to 30 which was 5 before
 

---

# Please enable license for runAJobCli in pre-release

**Case Number:** 3631030

**Priority:** P2

**Environment:** PRE-RELEASE

**Created Date:** 2021-06-29

**Description:**
Hi Team,

Please enable license for runAJobCli in pre-release org - 2pXEyFTUC26jkSNDsVoPwO

Thanks,
Inderjeet Singh

**Closing Notes:**
(empty)

---

# Need latest SOC2 report & Bridge letter (if applicable) for Informatica Cloud.

**Case Number:** 3631036

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-06-25

**Description:**
Need latest SOC2 report for Informatica Cloud. This is needed for UKG Internal Audit purposes.
As an existing IICS customer, Informatica & Kronos (now called UKG) already have the NDA and MSA in place.
In the past, Customer Success Manager has shared SOC2 Report (password protected) and Bridge letter as applicable.

**Closing Notes:**
Issue is resolved.SOc2 report wsa shared

---

# Discovery IQ dashboard not opening

**Case Number:** 3631053

**Priority:** P3

**Environment:** PROD

**Created Date:** 2021-06-25

**Description:**
Hi  Team,

IICS Discovery IQ dashboard isn't opening even after waiting almost 30 min .Attached screenshot.
Please check.

Thanks,
Inderjeet Singh

**Closing Notes:**
From the customer details, I understand that this is the first time they are trying to access Discovery IQ.


Are you planning to use it for your future use cases?

If it is a new use case then I would recommend you not to continue with Discovery IQ as it is reaching End of Life next Month (July 2021) 

https://network.informatica.com/community/informatica-network/products/cloud-integration/cloud_data_integration/blog/2021/06/24/iics-discoveryiq-end-of-life?et=watches.email.blog


You can explore the Operational insight option.

---

# Please enable license in pre-release environment

**Case Number:** 3631054

**Priority:** P2

**Environment:** PRE-RELEASE

**Created Date:** 2021-06-22

**Description:**
Hi Team,

We're getting below error while starting file listener .Could you please enable  license in pre-release environment .
 
Secure Agent group "Kronos IICS Agent", which is used by this file listener, is inactive or does not have a Mass Ingestion license.

org id -2pXEyFTUC26jkSNDsVoPwO

Thanks,
Inderjeet Singh

**Closing Notes:**
(empty)

---

# Salesforce replication taking long and failing after one week

**Case Number:** 3631026

**Priority:** P3

**Environment:** PROD

**Created Date:** 2021-05-11

**Description:**
We are replicating the CASE table and in QA it took 6 days to copy 15 million rows. We are running it in our production environment and it loaded 4.9 million rows in 7 days and failed with the above error. 

We are using the bulk API and PK chunking.

Why would it fail on job it when it was running for 7 days?
Why is it running so much slower?

**Closing Notes:**
This case is being soft closed since there has been no response from the customer and with the assumption that the solution provided has resolved the issue. If you feel that this issue was not satisfactorily resolved, please contact us for re-opening the case .

---

# Not export /Import objects from IICS

**Case Number:** 3631064

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-04-26

**Description:**
Hi Team,

We're not able to export/import objects from IICS console .Could you please check..
This issue isn't specific to object and org.

Organization ID:	kDoSzQdObwUf3aZWGFLyIC

Thanks,
Inderjeet Singh

**Closing Notes:**
RCA is provided for the issue. The bug has been fixed at our end.

---

# Need latest SOC2 report for Informatica Cloud. This is needed for UKG Internal Audit purposes.

**Case Number:** 3631028

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-04-23

**Description:**
Need latest SOC2 report for Informatica Cloud. This is needed for UKG Internal Audit purposes.

**Closing Notes:**
This case is soft closed for now. Kindly feel free to open to reopen the case

---

# Extract data from Salesforce Report

**Case Number:** 3631025

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-04-13

**Description:**
We want to extract data from a salesforce report, and would like to know how to extract it using IICS Data integration or Application Integration.

**Closing Notes:**
Customer Confirmed to close the case. Salesforce reports cannot be read via IICS as it does not have exposed API&#39;s. Asked customer to contact Salesforce Support for further steps.

---

# Data replication task failure

**Case Number:** 3631024

**Priority:** P2

**Environment:** QA

**Created Date:** 2021-04-07

**Description:**
Data replication task is failing to load the data into oracle stage table when we select BUlK API.

Below are the two jobs in QA environment.

1. DR_SFDC_ULTI_EDW_Datalake_Case
2.DR_SFDC_ULTI_EDW_Datalake_Contact

**Closing Notes:**
Customer confirmed that the job is running fine after rerunning this with Bulk API and PK chunking. Guided the customer to make DIS Level configuration update &quot;OptimizeOracleSQLServerWrite&quot; to &#39;Yes&#39; from &#39;No&#39;. This will spawn a new version of DIS and then guided the customer to rerun the job to observe the performance. 

Marked this case for soft closure and suggested the customer to reopen the case in case the issue resurfaces.

---

# New sub folders appearing under Error folder

**Case Number:** 3631063

**Priority:** P2

**Environment:** PROD

**Created Date:** 2021-02-22

**Description:**
Sub folders created under the Error folder after IICS Feb'21 release. Could you please clarify what they are and how to understand the folder name.
Ex: folder name:"46KOm9gsi2ZgKkPydmCMEG" under path "/infa1/infaagent/apps/Data_Integration_Server/data/error".
and this sub folder "46KOm9gsi2ZgKkPydmCMEG" has some .bad files

**Closing Notes:**
Issue: New sub folder in error folder.

Solution: this is a part of release and the folder name refers to the frs id.
 

---

# Keyword restrictions in  Summary option in "Check In Asset to Source Code Control"

**Case Number:** 3631046

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-02-19

**Description:**
Hi Team,

When we're doing Check-in of any objects in IICS .Please let us know we can put any constraint on Summary option like Developer should enter some specific comments release number ,bug number.

Please check screenshot .

Thanks,
Inderjeet Singh

**Closing Notes:**
Informed, as such there is no feature in IICS to restrict the Check -in Summary Option in source control. Please refer to the below document link to know more about the same:

https://docs.informatica.com/integration-cloud/cloud-data-integration/current-version/asset-management/source-control.html

https://docs.informatica.com/integration-cloud/cloud-data-integration/h2l/single-asset-check-in-and-check-out-in-a-source-controlled-organ/single-asset-check-in-and-check-out/checking-in-an-asset.html
 

---

# Import failed with missing dependency

**Case Number:** 3631047

**Priority:** P3

**Environment:** PROD

**Created Date:** 2021-02-19

**Description:**
Hi Team,

I'm trying import asset with Asset management CLI it's failed with missing depended objects .
Could you please check and let us know how can we include all dependency in package file .

Attached error 


Thanks,
Inderjeet Singh

**Closing Notes:**
Currently the auto check out feature is not available due to which it has to be done manually. As CLI v2 was rolled out long before Git Integration, there is no link between the two yet. We have a feature request open for the same, CLDDI-4258.

You can follow the progress of the same from below network portal -
https://network.informatica.com/community/informatica-network/blog/2018/02/16/tracking-change-request-on-informatica-network-is-now-just-a-click-away
 

---

# Question on IICS

**Case Number:** 3631058

**Priority:** P3

**Environment:** PROD

**Created Date:** 2021-02-16

**Description:**
Hi Team,

We have questions on IICS 

















1) Can we use SVN repository for CI/CD instead GIT repository if yes then please provide KB link .


Thanks,
Inderjeet Singh

**Closing Notes:**
Informed the below mentioned community post (DOC-18287) discusses how the IICS Asset Management CLI v2 utility can be integrated with Jenkins Pipeline to perform version control. Here, the Asset Management CLI V2 Utility is only used to export/import the IICS artifacts that can be exported as zip files. It is the Jenkins platform that integrates to the GitHub or BitBucket. As such, you will need to check with the Jenkins team or documents to see if the integration that you need to perform is possible.

Currently IICS supports direct integration to GitHub and Azure DevOps Git repository for version control. You can refer to the below link to more about the same:
<a href="https://network.informatica.com/onlinehelp/IICS/prod/admin/en/index.htm#page/cc-iics-orgadmin/Source_control_and_service_upgrade_settings.html" target="_blank">https://network.informatica.com/onlinehelp/IICS/prod/admin/en/index.htm#page/cc-iics-orgadmin/Source_control_and_service_upgrade_settings.html</a>

In the ongoing R36 release, IICS is introducing support for a few on-premises repositories as well. You can find details for the same in the following link:
<a href="https://network.informatica.com/onlinehelp/IICS/prod/admin/en/index.htm#page/aa-admin-whats-new/Source_control.html" target="_blank">https://network.informatica.com/onlinehelp/IICS/prod/admin/en/index.htm#page/aa-admin-whats-new/Source_control.html</a>

Below answers for asked queries:
 
<strong>QUERY 1:</strong> How we can use the branching strategy with GitHub integration?
<strong>SUPPOR</strong><strong>T:  </strong>No. Currently IICS does not support working with multiple branches in the repository. It expects the Master branch and the same has to be the Default branch as well. We have a Feature Request [POP-687]  already raised to get the support to allow working with multiple branches in GitHub. You can track the progress with the FR number on our Change Request Tracking system in the network portal. 
(<a href="https://network.informatica.com/community/informatica-network/blog/2018/02/16/tracking-change-request-on-informatica-network-is-now-just-a-click-away" target="_blank">https://network.informatica.com/community/informatica-network/blog/2018/02/16/tracking-change-request-on-informatica-network-is-now-just-a-click-away</a>)

Refer to the below link to know more:
<a href="https://knowledge.informatica.com/s/article/000079972?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/000079972?language=en_US</a>
 

<strong>QUERY 2:</strong> How we can do deployment from DEV to QA /Prod with GitHub integration?
<strong>SUPPORT:  </strong>Please refer t the below link to perform the version control with GITHub Integration:
<a href="https://knowledge.informatica.com/s/article/608756?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/608756?language=en_US</a>
<a href="https://knowledge.informatica.com/s/article/FAQ-Can?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/FAQ-Can?language=en_US</a>

<strong>QUERY 3: </strong>Can we use Git integration with Asset management CLI to deploy code in QA/Prod ?
<strong>SUPPORT:</strong>  Yes, you can use Git integration with Asset management CLI to deploy code. Refer to the below link as an example:
<a href="https://network.informatica.com/docs/DOC-18287" target="_blank">https://network.informatica.com/docs/DOC-18287</a>
<a href="https://knowledge.informatica.com/s/article/615472?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/615472?language=en_US</a>
<a href="https://knowledge.informatica.com/s/article/615471?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/615471?language=en_US</a>


 

---

# Please enable Github  Source control option in pre-release org.

**Case Number:** 3631060

**Priority:** P2

**Environment:** PRE-RELEASE

**Created Date:** 2021-02-12

**Description:**
Hi Team,

Please enable Git hub Source control option in pre-release org.

Org id - 2pXEyFTUC26jkSNDsVoPwO

Also does it maintain different versions of files/objects

Thanks,
Inderjeet Singh

**Closing Notes:**
(empty)

---

# Data Replication records loaded mismatch from salesforce

**Case Number:** 3631061

**Priority:** P3

**Environment:** PROD

**Created Date:** 2021-02-11

**Description:**
Hi Team,

While fetching data for the below 4 SF objects using Data Replication & Synchronization tasks, and loading them into Oracle tables, we are seeing a mismatch in the count of records received compared to the count in SF:
              CaseArticle (Data Replication)
              CaseMilestone (Data Synchronization)
              CaseHistory (Data Synchronization)
              Knowledge__kav (Data Synchronization)

There are no filters applied in the tasks.
We have tried running the tasks with and without the option to “Include archived and deleted rows in the source”. We have also tried with both SF Standard and Bulk API. And we have also tried with 2 different SF users. But none of the approaches have worked. The tasks complete successfully but the records loaded in the tables are always less than what we have in SF.
In the session logs, we see that the correct count is mentioned in the "Total Expected Records from Salesforce" section. But the records loaded in Oracle is lesser.

For e.g., for CaseArticle, the expected records is 612761. But we're always getting only 595258 records loaded in the table.
PFA the session log for CaseArticle for reference.


Thanks,
Inderjeet Singh

**Closing Notes:**
Issue was isolated to be at SFDC end, suggested the customer to reach out to salesforce support for furhter clarificaiton. Provided a workaround to extract the data by using 31version of sfdc api. Marking the case for closure with their consent.

---

# Salesforce connector

**Case Number:** 3631051

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-02-02

**Description:**
Is the Salesforce connector using SOAP or REST API  to process the data to Saleforce (Insert, update, deletes)? can I see this anywhere in the log files?

**Closing Notes:**
Salesforce connector uses Salesforce Standard and Bulk API which are SOAP APIs.

 Refer below KB for this:

<a href="https://knowledge.informatica.com/s/article/531809" target="_blank">https://knowledge.informatica.com/s/article/531809</a>
 

---

# How to retain runtime environment and Connections in target environment

**Case Number:** 3631052

**Priority:** P3

**Environment:** PROD

**Created Date:** 2021-02-01

**Description:**
Hi Team,

We want import Asset in IICS org with IICS Asset Management CLI V2 Utility.

Please let us know if there is any option available to retain target connection and retain runtime environment .

Thanks,
Inderjeet Singh

**Closing Notes:**
<strong>Query:</strong>
How to retain the connection and runtime environment details when importing using Asset Management CLI?

<strong>Response:</strong>
The connections and runtime environment for the source environment will be retained in the target environment, by default, when importing the tasks using the Asset Management CLI. You can simply import the tasks.

---

# Minimum requirement for CPU in Secure agent

**Case Number:** 3631039

**Priority:** P3

**Environment:** PROD

**Created Date:** 2021-01-29

**Description:**
Hi Team,

We have currently 2 CPU machine for IICS secure agent but as per below article, it say that 4 CPU minimum is requirement  https://knowledge.informatica.com/s/article/526096?language=en_US



So please let us know if  we can increase number of CPU in machine .

**Closing Notes:**
Like you rightly pointed out, 4 CPUs are the Minimum requirement for the Secure agent to run.

You can safely increase the CPU count with the help of your System admins. 

There should not be any License impact for increasing the CPU to 4. However if you need more clarity on license and CPU , please check with your Sales representative once. 

---

# Using IICS Rest API update the Email on DSS, DRS and Linear Taskflow

**Case Number:** 3631042

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-01-06

**Description:**
I want to update errorTaskEmail , successTaskEmail and warningTaskEmail on Data sync (DSS), Data Replication (DRS) , Linear Taskflow.
I am able to update these emails for Mapping config Task (MTT) using IICS Rest API. I tried updating it on DRS but it didn't work. Please let me know how to update using the Rest API.

**Closing Notes:**
The issue is with the @type in body.

The values are &quot;@type&quot;: &quot;drsTask&quot; and &quot;@type&quot;: &quot;dssTask&quot; for drs and dss respectively.

Inform you that these APIs are not released for public and currently un documented.
However, I recommend you to use/test this drs and dss APIs on one or more jobs and test run those jobs before going for bulk update.

---

# timeout issue with run runAJobCli

**Case Number:** 3631043

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-12-16

**Description:**
Hi Team,

We're seeing intermittent timeout issue with runAJobCli while triggering taskflow .I checked with Network team as mention in below KB .We don't use proxy .

https://knowledge.informatica.com/s/article/563724?language=en_US

Could you please check let us know issue .


Logs :


************************************************************************
**  ucxjlx6m   version 11.2.6+build.1747        changelist 1507797792   **
**  JOB 06930445 (ProcID:0000014119) START AT 15.12.2020 / 06:35:39   **
**                                   UTC TIME 15.12.2020 / 11:35:39   **
**  TEXT="        Job started             "                           **
************************************************************************
Pseudo-terminal will not be allocated because stdin is not a terminal.

0    [main] INFO  com.informatica.saas.plugins.RestClientPlugin  - Welcome to Informatica CLI tool
5    [main] INFO  com.informatica.saas.plugins.RestClientPlugin  - Based on your configuration CLI tool will assume you are working in Florence(IICS) mode
https://dm-us.informaticacloud.com/ma/api/v3/InternalLogin
3087 [main] INFO  com.informatica.saas.delegate.florence.FlorenceUserDelegate  - SaaS URL was not set. Using SaaS URL: https://use4.dm-us.informaticacloud.com/saas
3088 [main] INFO  com.informatica.saas.delegate.florence.FlorenceUserDelegate  - Logged IN, IDS-SESSION-ID=2nlMVR78gWQg5EhILrQm6d
3090 [main] INFO  com.informatica.saas.utilities.plugins.UserHandler  - Logged in at Tue Dec 15 06:35:45 EST 2020
https://use4.dm-us.informaticacloud.com/saas/api/v2/activity/activityMonitor
8130 [main] ERROR com.informatica.saas.utilities.plugins.RunAJobPlugin  - Error during request execution: connect timed out, url=https://use4.dm-us.informaticacloud.com/saas/api/v2/activity/activityMonitor
https://dm-us.informaticacloud.com/ma/api/v3/Logout
8744 [main] INFO  com.informatica.saas.delegate.florence.FlorenceUserDelegate  - Logged OUT, IDS-SESSION-ID=2nlMVR78gWQg5EhILrQm6d
8744 [main] INFO  com.informatica.saas.utilities.plugins.UserHandler  - Logged out at Tue Dec 15 06:35:50 EST 2020
8744 [main] INFO  com.informatica.saas.utilities.plugins.RunAJobPlugin  - Main returning: 7
************************************************************************
**  ucxjlx6m   version 11.2.6+build.1747        changelist 1507797792   **
**  JOB 06930445 (ProcID:0000014119) ENDED AT 15.12.2020 / 06:35:50   **
**                                   UTC TIME 15.12.2020 / 11:35:50   **
**  TEXT="        Job ended               "  RETCODE=07               **
************************************************************************


Thanks,
Inderjeet Singh

**Closing Notes:**
<span style="font-size: 11pt;"><span style=""><span style="">Issue: Timeout issue with run runAJobCli.</span></span></span>

<span style="font-size: 11pt;"><span style=""><span style="">Customer confirmed that the jar file provided is working correctly and no issues noticed in lower environment. CLDDI-6164 has been updated with the jar file that has been shared with customer.</span></span></span>

 

---

# IICS mapping not picking index

**Case Number:** 4018503

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-12-14

**Description:**
Hi Team,

We're trying to update oracle table through IICS mapping task based on column data type as Number. This is running slow and not using Index created on database side as update column is primary key in DB.

When we using Update override like below its picking index on DB side .Could you please let us know why its not working through mapping .

UPDATE
STAGING.EQ_WEBVISITS
SET
REC_CURRENT_IND = :TU.REC_CURRENT_IND,
REC_EFFECTIVE_END_DATE = :TU.REC_EFFECTIVE_END_DATE
WHERE
REC_SEQ_KEY = TO_NUMBER(:TU.REC_SEQ_KEY)

Thanks,
Inderjeet Singh

**Closing Notes:**
It is recommended to keep Oracle index datatype with Number(p,s) so that number(28,0) is used instead of double which would lead to full table scan.
Kb ref - <a href="https://knowledge.informatica.com/s/article/571313?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/571313?language=en_US</a>

---

# Linear Taskflow failed to run. Another instance of the Linear Taskflow is currently running.

**Case Number:** 4018501

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-12-11

**Description:**
none of the task in this workflow is running independently, or run in other taskflow

**Closing Notes:**
This issue has been considered as a BUG <a href="https://infajira.informatica.com/browse/CLDDI-5385" target="_blank">CLDDI-5385</a>.
And it will be fixed and released as part of January Patch. 

As of now we have cleared the entry of the MCT from the backend. Now the tasks are running as expected.

---

# Secure agent Java process is taking high CPU.

**Case Number:** 3631041

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-12-07

**Description:**
Hi Team,

Secure agent Java process is taking high CPU .Could you please check . 

[infoadm@pap-infocloud1 org.eclipse.osgi]$ ps -ef |grep 20161
infoadm  20161 20154 35 Nov11 ?        9-06:01:57 /infa1/infaagent/apps/jdk/1.8.0_252_SA/jre/bin/java -Xrs -Dinfa.apploader.usessl=true -Xms32m -Xmx512m -Ddtm.path=../bin/rdtm -Dsun.reflect.inflationThreshold=0 -cp :.:./saas-apploader.jar:lib/tomcat-embed-core.jar:lib/tomcat-embed-jasper.jar:lib/annotations-api.jar com.informatica.saas.tomcat.AppLoader ../infaagent.ini tomcat.cfg

Thanks,
Inderjeet Singh

**Closing Notes:**
We have validated this issue from our end and this is reported as a high priority bug. An infinite loop condition is leading to this behavior.
CLDDI-5567 is raised for this and the progress of the same can be tracked from below network portal -
<a href="https://network.informatica.com/community/informatica-network/blog/2018/02/16/tracking-change-request-on-informatica-network-is-now-just-a-click-away" target="_blank">https://network.informatica.com/community/informatica-network/blog/2018/02/16/tracking-change-request-on-informatica-network-is-now-just-a-click-away</a>

---

# Trial license for Mass Ingestion in DEV

**Case Number:** 4018498

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-11-27

**Description:**
Please enable Trial license for Mass Ingestion in our DEV ORG (001CAG - kDoSzQdObwUf3aZWGFLyIC).
Also, provide link to documentation to enable this feature.

**Closing Notes:**
(empty)

---

# Aggregator with sorted input not working. Sorter & aggregator has port defined in same order.

**Case Number:** 4018497

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-11-27

**Description:**
No.of ports in group by are more than 3 in aggregator. Sorting has been done on all group by ports in same order. Case sensitive option is also checked in sorter. Still mapping failing with error "TE_7073 Aggregate Error: Expecting keys to be ascending "

**Closing Notes:**
1)Sort the data at source level and dump the data to compare the data been sorted in IICS

2)to check the discrepancy wrt to the data that is causing this issue.

From the sample data I see this two columns don&#39;t have the data sorted in order due to the values appeared

HEADER_DEAL_TYPE
SRC_BILLING_FREQUENC

---

# Mapping shows blank screen

**Case Number:** 4018499

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-11-23

**Description:**
when I open the mapping it is showing me blank screen, mapping config is fine. I am seeing this from past one hour, tried with Chrome, firefox and edge, same issue on all three browsers.

**Closing Notes:**
Clearing out the browser cache has helped and the issue got resolved. 

---

# Not able to trigger linear taskflow

**Case Number:** 4018495

**Priority:** P3

**Environment:** QA

**Created Date:** 2020-11-06

**Description:**
Hi team,

We're trying to run linear taskflow TF_UPSTREAM_REVPRO in QA but giving warning "Linear Taskflow failed to run. Another instance of the Linear Taskflow is currently running."

I checked in monitor no instance is running state .

Attached screenshot for QA org.

**Closing Notes:**
Cleaned up the sub-task monitor entries.Helped to isolate the issue
 

---

# Issue with Error log file generated through adv session propety in mapping task(MCT) with regards to old 02862870

**Case Number:** 4018496

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-11-05

**Description:**
GCS support raised this separate case with regards to the old 02862870.

As per our discussion, you noticed another issue with the error log file generated through adv session property on mapping task(MCT). The error logs are sometimes misleading which shows error for the healthy record instead of the faulty one.

Lets' have a call where you can reproduce the behavior on call. I will have to reproduce the same in my environment and raise it with the R&D team. Without the error repro, it would be difficult for them to diagnose and fix the issue with the error log file.

The same engineer Yagnik will continue to assist you with this new case.

Why separate case- As every issue would have their own cause of resolution. And as a support process, we support one issue per case for better tracking purposes. Please let me know for any queries.

We would request you use this new case for communication on this new query.

**Closing Notes:**
Case soft-closed. 
Spoke with Dinesh.
We approached to schedule a call where he can reproduce the issue
we will then try to reproduce the similar issue in house
this is required for our R&amp;D to diagnose this and fix if this turns out to be a defect with error log file.
Dinesh is currently on leave hence discussed that we can have a call after he comes back to office.
discussed that case cannot be inactive as per SLAs hence we will need to soft-close this case.
He will re-open the same case 02883777 upon return and we will continue to work together.

---

# MCT issue after upgrade

**Case Number:** 4018491

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-10-29

**Description:**
Hi team,

We have one MCT which using pre-session command to create source file for MCT . This MCT was running fine till 24th OCT. After Cloud upgrade ,This MCT is failing with error
  [Failed] 	Operation failed: Object SS_SF_CPD.csv is not valid: File [/infa1/infa_shared/SrcFiles/CPD/running/SS_SF_CPD.csv] does not exist..

SS_SF_CPD.csv file create in precession command 

To resolve this issue we did same step mentioned in KB article https://knowledge.informatica.com/s/article/510020.

Could you please check and  let us know this issue .


org name - 1PvDLigbbUMlt6GfKWsb4C

MCT name -MC_FF_IHUB_WFR_Cust_Prd_data

Thanks,
Inderjeet Singh

**Closing Notes:**
Please note this is an expected behavior post every upgrade. The metadata file needs to be placed for the first run after upgrade to avoid this issue.

---

# Not able to trigger linear taskflow

**Case Number:** 4018492

**Priority:** P3

**Environment:** QA

**Created Date:** 2020-10-27

**Description:**
Hi team,

We're trying to run linear taskflow TF_UPSTREAM_REVPRO in QA but giving warning "Linear Taskflow failed to run. Another instance of the Linear Taskflow is currently running."

I checked in monitor no instance is running state .

Attached screenshot for QA org.

**Closing Notes:**
This case is being soft closed since there has been no response to our inquiries and it has been inactive. If you feel the issue was not satisfactorily addressed and the issue is not resolved, please contact us for re-opening this case.

---

# how to connect with MySQL database

**Case Number:** 4018494

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-10-27

**Description:**
Hi Team,

How we can connect with MySQL database from IICS .

Thanks,
inderjeet Singh

**Closing Notes:**
We will proceed with the closure of the case with your permission. Please feel free to raise a case if you need any assistance. 

---

# SQL transformation executing procedure but not returning any value.

**Case Number:** 4018487

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-10-22

**Description:**
I am executing a SQL Procedure in informatica via SQL Transformation, I can see input and output fields being created. When the value is supplied to it manually in the Database it works but it does not return any value in Informatica. I would this be checked.

**Closing Notes:**
 This case is being closed as the customer has other pressing issues. Customer would reopen the case at a later date to address this issue

---

# Rest API activityLog is returning different data

**Case Number:** 4018488

**Priority:** P3

**Environment:** QA

**Created Date:** 2020-10-19

**Description:**
Hi Team,

We're running Rest API activityLog to capture for job run details .REST API is returning different data what we see on IICS UI.Could you please check 

Attaching Screen for UI

ORG -5mSeGwC5wLNftiAWL1ddup

Task run id - 357447

https://use4.dm-us.informaticacloud.com/saas/api/v2/activity/activityLog?runId=357447

REST API Response :

[
    {
        "@type": "activityLogEntry",
        "id": "001CAFC100000003RHHR",
        "type": "MTT",
        "objectId": "001CAF0Z000000000027",
        "objectName": "MC_SFDC_OEBS_Contacts_RelatedContAccts_Insert",
        "runId": 357447,
        "startTime": "2020-10-16T22:05:56.000Z",
        "endTime": "2020-10-16T22:05:56.000Z",
        "startTimeUtc": "2020-10-17T02:05:56.000Z",
        "endTimeUtc": "2020-10-17T02:05:56.000Z",
        "state": 3,
        "failedSourceRows": 0,
        "successSourceRows": 0,
        "failedTargetRows": 0,
        "successTargetRows": 0,
        "errorMsg": "An error occurred while updating a monitor entry.",
        "runContextType": "SCHEDULER",
        "scheduleName": "Schedule_5_Minutes",
        "entries": [
            {
                "@type": "activityLogEntry",
                "id": "1043116095",
                "type": "MTT",
                "objectName": "",
                "runId": 357447,
                "agentId": "001CAF08000000000002",
                "runtimeEnvironmentId": "001CAF25000000000002",
                "startTime": "2020-10-16T22:05:56.000Z",
                "endTime": "2020-10-16T22:05:56.000Z",
                "startTimeUtc": "2020-10-17T02:05:56.000Z",
                "endTimeUtc": "2020-10-17T02:05:56.000Z",
                "state": 3,
                "failedSourceRows": 0,
                "successSourceRows": 0,
                "failedTargetRows": 0,
                "successTargetRows": 0,
                "errorMsg": "An error occurred while updating a monitor entry.",
                "runContextType": "SCHEDULER",
                "scheduleName": "Schedule_5_Minutes",
                "entries": [],
                "subTaskEntries": [],
                "logEntryItemAttrs": {
                    "IS_SERVER_LESS": "false",
                    "Session Log File Name": "MC_SFDC_OEBS_Contacts_RelatedContAccts_Insert.log"
                },
                "totalSuccessRows": 0,
                "totalFailedRows": 0,
                "stopOnError": false,
                "hasStopOnErrorRecord": false,
                "contextExternalId": "001CAF0Z000000000027",
                "transformationEntries": []
            }
        ],
        "totalSuccessRows": 0,
        "totalFailedRows": 0,
        "stopOnError": false,
        "hasStopOnErrorRecord": false
    },
    {
        "@type": "activityLogEntry",
        "id": "001CAFC100000003RHHO",
        "type": "MTT",
        "objectId": "001CAF0Z000000000027",
        "objectName": "MC_SFDC_OEBS_Contacts_RelatedContAccts_Insert",
        "runId": 357447,
        "startTime": "2020-10-16T22:05:50.000Z",
        "endTime": "2020-10-16T22:05:52.000Z",
        "startTimeUtc": "2020-10-17T02:05:50.000Z",
        "endTimeUtc": "2020-10-17T02:05:52.000Z",
        "state": 3,
        "failedSourceRows": 0,
        "successSourceRows": 0,
        "failedTargetRows": 0,
        "successTargetRows": 0,
        "errorMsg": "Aborted by agent disconnection.",
        "runContextType": "SCHEDULER",
        "scheduleName": "Schedule_5_Minutes",
        "entries": [
            {
                "@type": "activityLogEntry",
                "id": "1043115946",
                "type": "MTT",
                "objectName": "",
                "runId": 357447,
                "agentId": "001CAF08000000000002",
                "runtimeEnvironmentId": "001CAF25000000000002",
                "startTime": "2020-10-16T22:05:50.000Z",
                "endTime": "2020-10-16T22:05:52.000Z",
                "startTimeUtc": "2020-10-17T02:05:50.000Z",
                "endTimeUtc": "2020-10-17T02:05:52.000Z",
                "state": 3,
                "failedSourceRows": 0,
                "successSourceRows": 0,
                "failedTargetRows": 0,
                "successTargetRows": 0,
                "errorMsg": "Aborted by agent disconnection.",
                "runContextType": "SCHEDULER",
                "scheduleName": "Schedule_5_Minutes",
                "entries": [],
                "subTaskEntries": [],
                "logEntryItemAttrs": {
                    "IS_SERVER_LESS": "false",
                    "Session Log File Name": "MC_SFDC_OEBS_Contacts_RelatedContAccts_Insert.log"
                },
                "totalSuccessRows": 0,
                "totalFailedRows": 0,
                "stopOnError": false,
                "hasStopOnErrorRecord": false,
                "contextExternalId": "001CAF0Z000000000027",
                "transformationEntries": []
            }
        ],
        "totalSuccessRows": 0,
        "totalFailedRows": 0,
        "stopOnError": false,
        "hasStopOnErrorRecord": false
    }
]



On IICS UI:

Job Properties
Task Name: 	MC_SFDC_OEBS_Contacts_RelatedContAccts_Insert
Instance ID: 	357447
Task Type: 	[Mapping Task]  Mapping Task
Started By: 	Schedule "Schedule_5_Minutes"
Start Time: 	Oct 16, 2020 10:05:50 PM
End Time: 	Oct 16, 2020 10:05:52 PM
Duration: 	2 seconds
Runtime Environment: 	Kronos IICS Agent
Secure Agent: 	tap-infocloud1.us.kronos.com
	
Results
Status: 	
[Failed]  Failed
Success Rows: 	0
Errors: 	0
Session Log: 	[Download Logs] Download Session Log

Error Message
[Failed] 	Aborted by agent disconnection.
	

Recommendation
[Information] 	An authenticated user logged in to the Informatica Cloud application, accessed the Activity Monitor, and stopped the task or taskflow. 
Individual Source/Target Results

**Closing Notes:**
Informed our Enginnering Team has identified the issue as a Bug, we have raised the Bug: CCON-29142 for the same. Can track the progress with the FR number on our Change Request Tracking system in the network portal. 

Please feel free to raise a case if you need any assistance. 

---

# Please enable  Mass Ingestion license in pre release environment

**Case Number:** 4018489

**Priority:** P2

**Environment:** PRE-RELEASE

**Created Date:** 2020-10-16

**Description:**
Hi Team,


Please enable Mass Ingestion service license in pre release environment  

Org id - 2pXEyFTUC26jkSNDsVoPwO

Thanks,
Inderjeet Singh

**Closing Notes:**
(empty)

---

# Block Out Period

**Case Number:** 4018490

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-10-15

**Description:**
we have some urgent fix planned for production this Friday, want to know what all Tasks will not run when a Block out Period Set.

In our ORG, we have scheduled Mapping Task, scheduled Taskflow, scheduled Advanced Task flows, File listener triggering Advanced Taskflow, and scheduled jobs on Application Integration, also Application Integration jobs being called from Salesforce (for Real time Integration).

Your quick response is highly appreciated.


Thank you,

**Closing Notes:**
Issue:
Queries on setting black out period.

Answered all the queries.

---

# Advanced Taskflow details using Rest API

**Case Number:** 4018483

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-10-12

**Description:**
Hi,


I want to get list of Advanced Taskflows and it's properties under my Org using Rest API. I don't see them in Rest API document, please let me know how get I get such details.


Thanks,

**Closing Notes:**
Informed customer that Taskflow API  is not available. Marking this case as complete for now, please feel free to re-open if the issue is not completely resolved or observe the issue again.

---

# Need help to understand IICS mapping

**Case Number:** 4018484

**Priority:** P3

**Environment:** QA

**Created Date:** 2020-10-09

**Description:**
Hi Team,

We have one mapping MC_IOSD_IICS-AI_IHUB_PROCESS_STATUS which updating records and inserting records in sql server.We have mentioned "UID" as update column but when i see session logs" UID" , PROCESS_STARTTIME" .

Could you help me to understand this .


UPDATE procaudit.IOSD_IICS_AI_PROCESS_STATUS SET ENVIRONMENT = ?, AGENT_URL = ?, PLATFORM = ?, PROCESS_ID = ?, PROCESS_NAME = ?, PROCESS_STATE = ?, PROCESS_ENDTIME = ?, PROCESS_RUNTIME = ?, PROCESS_PLAN_ID = ?, IHUB_LOAD_DATE = ?, ERROR_MESSAGE = ?, UPDATE_DATE = ? WHERE "UID" = ? AND PROCESS_STARTTIME = ?
WRITER_1_*_1> WRT_8124 [2020-09-11 06:59:03.866] Target Table IOSD_IICS_AI_PROCESS_STATUS :SQL DELETE statement:
DELETE FROM procaudit.IOSD_IICS_AI_PROCESS_STATUS WHERE "UID" = ? AND PROCESS_STARTTIME = ?

**Closing Notes:**
This case is being soft closed since there has been no response to our inquiries and it has been inactive. If you feel the issue was not satisfactorily addressed and the issue is not resolved, please contact us for re-opening this case.

---

# Request on Error logfile fix - Informatica CR #IF-18256  -- in R35 release

**Case Number:** 4018486

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-10-05

**Description:**
Hi ,

We need to know whether the Informatica CR #IF-18256 is fixed as part of the R35 release or not. We are trying to capture errors that occurs in the our DI process in a separate file and planning to write some scripts to send those errors to the business automatically once the error occurred. The functionality was there in Informatica, but it was not capturing the errors properly hence the above CR is raised at Informatica end. Now after the R345 release in our pre-release environment, while i am testing i noticed the file still have the same issue. So i am wondering whether the fix has been released or not. If yes, then how can we achieve the one what we are looking.

Please refer to the case 02569309 which we created long back for any additional information.

Regards,
Dinesh

**Closing Notes:**
Closure code- error logfile in MCT missing header (FR) -IPR-2027
Following points discussed over call.
For salesforce target, recommended to use salesforce target adv property to enable error log feature
currently header is missing in the error log file when it is generated though advance session properties from mapping task (mct)
this is an expected behavior and a feature enhancement request is already open with R&amp;D to support this feature in future release
feature request (FR) -IPR-2027
R&amp;D is currently evaluating this FR and will update the fix version so that it can be tracked over Informatica&#39;s network portal below.
<a href="https://network.informatica.com/ideas/83056" target="_blank">https://network.informatica.com/ideas/83056</a>
(sign into <a href="https://network.informatica.com" target="_blank">https://network.informatica.com</a> is required to access the URL).
Please track this URL for fix version.
 

---

# Replication job errors

**Case Number:** 4018477

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-09-28

**Description:**
I am getting the below error in one of the data replication job which we newly developed and the records are loaded partially. Please look into it 


WRT_8229 Database errors occurred: FnName: Execute -- [Informatica][ODBC Oracle Wire Protocol driver]Error tolerance exceeded. Bulk load operation terminated. Error in parameter 20. FnName: Execute -- [Informatica][ODBC Oracle Wire Protocol driver][Oracle]Invalid Position. Error in row 101. Error in parameter 20. FnName: Execute -- [DataDirect][ODBC lib] Function sequence error.

Attached the log file as well for your reference

**Closing Notes:**
In this case, it was seen that a replication task reading Multiselect (Picklist) field from Salesforce and Writing to an <strong>Oracle Target in Bulk Mode </strong>does not replicate source rows to target table correctly.

After checking internally change request <strong>CLDDI-4335 </strong>was raised, requested customer to track the same via network portal.

Customer then confirmed for case closure.

---

# IICS/CDI Log file shows wrong date in the error message while updating a record on Salesforce

**Case Number:** 4018480

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-09-23

**Description:**
I have a mapping config task “MC_OEBS_SFDC_Service_Contracts“ that is reading data from Oracle EBS view and upserting data to Salesforce ServiceContract table, from log file i can see some records are rejected while updating them on Salesforce.  



WRITER_1_*_1> WRT_8164 [2020-09-08 10:46:27.699] Error loading into target [ServiceContract] : Error received from salesforce.com. Fields [Scheduled_Invoice_Date__c]. Status code [FIELD_INTEGRITY_EXCEPTION]. Message [Scheduled Invoice Date: invalid date: Fri Oct 23 00:00:00 GMT 201].

but the date value the log file has for Scheduled_invoice date is "09/25/2019 00:00:00.000000000", where is the date coming from that showed in the error message?

this is the value that is sent to SF to update 
Scheduled_Invoice_Date__c (Scheduled_Invoice_Date__c:Date:): "09/25/2019 00:00:00.000000000"

Please check the log file for first rejected record and that has the above error message.

We are using Data Driven and Data Driven Condition is : IIF(ISNULL (sfdcServiceContract_Id), DD_INSERT, DD_UPDATE)

**Closing Notes:**
Here we have requested for following information but unfortunately case went to inactive state hence we need to mark this case for soft closure as per support procedure.

-----------

As we know issue is occurring for date format column due to which records are getting rejected. In some of the rejected records, date field is having incorrect date but some records are having correct date but still issue is present.

Note: Here I have requested you to take 2 correct records and 2 bad records from source and load towards target. Run the mapping task in verbose and share verbose log with us.

-----------

Customer can reach us once requested information will be handy and we will be gald to help them out.

---

# Session log file not showing correct details

**Case Number:** 4018481

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-09-23

**Description:**
I have a mapping config task “MC_OEBS_SFDC_Service_Contracts“ that is reading data from Oracle EBS view and upserting data to Salesforce ServiceContract table, I think the log file is not showing all rejected records while inserting data to SF and error message for the rejection is not correct.


1) From the session log load summary it shows it rejected 11 records and 2 while inserting and 11 while updating,  but when I checked the rejected data from the same log file all 11 record were rejected while updating, this log file is not showing the rejections for Inserts. 

WRT_8036 Target: ServiceContract: Partition 1 (Instance Name: [ServiceContract])
WRT_8038 Inserted rows - Requested: 16         Applied: 7          Rejected: 9          Affected: 7         
WRT_8041 Updated rows  - Requested: 36         Applied: 34         Rejected: 2          Affected: 34        

2) same mapping: I have a record and that is not processed into Salesforce ServiceContract table and not in the session log as rejected, but when I update the source query to include that record alone then i can see that record getting rejected in the session log.


this is my actual source query and i am expecting a record to be inserted/rejected for contract_id='808906', but i don't see it.
SELECT * APPS.INF_SVC_CONTRACTS_VW WHERE INF_TXN_TYPE = 'SVC_CONTRACT_HEADER'

and i made a copy of the mapping and update the source query as 
SELECT * APPS.INF_SVC_CONTRACTS_VW WHERE INF_TXN_TYPE = 'SVC_CONTRACT_HEADER'
and contract_id='808906'
and now session log i can see this record getting rejected. 

Why this rejection info was missing in the actual mapping cofig log file?

3) when the Update was rejected log file has this error message, 

WRITER_1_*_1> WRT_8164 [2020-09-08 10:46:27.699] Error loading into target [ServiceContract] : Error received from salesforce.com.  Fields [Scheduled_Invoice_Date__c].  Status code [FIELD_INTEGRITY_EXCEPTION].  Message [Scheduled Invoice Date: invalid date: Fri Oct 23 00:00:00 GMT 201].

but the date value the log file has for Scheduled_invoice)data is 9/25/2019, where  is the date coming from that showed in the error message?

  Scheduled_Invoice_Date__c (Scheduled_Invoice_Date__c:Date:): "09/25/2019 00:00:00.000000000"

**Closing Notes:**
Here we have requested for following information but unfortunately case went to inactive state hence we need to mark this case for soft closure.

-------------
- Initially Error log was not generating which we generated using two properties:

  Error Log file name
  Error Log type

Note: Here you can validate the behavior internally and provide us an update.

- Another issue which we faced is due to summary in session log for inset records and update records.

Summary claims that insert rejected records are 8 but rejected records are having different details.

Similar behavior is for update records.

Here you will share session log and task name.

-------------

Customer can reach us once requested information will be handy and we will be gald to help them out.

---

# Cloud Mapping that have  hard coded email value.

**Case Number:** 4018482

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-09-21

**Description:**
Hi,

Some of our Cloud mappings  have a validation on email address for the emails that have domain name @kronos.com (hard coded value with in the mapping). We are not sure how many and what mappings have such email validation. We have mapping in Power Center as well with such hardcoded values, and Power Center we have metadata queries that we are using to identify such mappings.  

Please let us know how to get such mapping list for Cloud mapping and Cloud Application Integration objects.

**Closing Notes:**
For CDI assets, the following tool can be used to query and filter assets:

<a href="https://network.informatica.com/docs/DOC-18754" target="_blank">https://network.informatica.com/docs/DOC-18754</a>

For CAI assets published on agents, the PostgreSQL database that comes with the agent can be checked to find the metadata of various assets. However, please check the tables once to see if you could get proper results for your queries. For more details on accessing the database and querying:

<a href="https://kb.informatica.com/howto/6/Pages/19/503400.aspx" target="_blank">https://kb.informatica.com/howto/6/Pages/19/503400.aspx</a>
<a href="https://kb.informatica.com/howto/6/Pages/20/513364.aspx" target="_blank">https://kb.informatica.com/howto/6/Pages/20/513364.aspx</a>

---

# Need help to understand IICS mapping

**Case Number:** 4018469

**Priority:** P3

**Environment:** QA

**Created Date:** 2020-09-11

**Description:**
Hi Team,

We have one mapping MC_IOSD_IICS-AI_IHUB_PROCESS_STATUS which updating records and inserting records in sql server.We have mentioned "UID" as update column but when i see session logs" UID" , PROCESS_STARTTIME" .

Could you help me to understand this .


UPDATE procaudit.IOSD_IICS_AI_PROCESS_STATUS SET ENVIRONMENT = ?, AGENT_URL = ?, PLATFORM = ?, PROCESS_ID = ?, PROCESS_NAME = ?, PROCESS_STATE = ?, PROCESS_ENDTIME = ?, PROCESS_RUNTIME = ?, PROCESS_PLAN_ID = ?, IHUB_LOAD_DATE = ?, ERROR_MESSAGE = ?, UPDATE_DATE = ? WHERE "UID" = ? AND PROCESS_STARTTIME = ?
WRITER_1_*_1> WRT_8124 [2020-09-11 06:59:03.866] Target Table IOSD_IICS_AI_PROCESS_STATUS :SQL DELETE statement:
DELETE FROM procaudit.IOSD_IICS_AI_PROCESS_STATUS WHERE "UID" = ? AND PROCESS_STARTTIME = ?

**Closing Notes:**
From the DDL statement we see the PRIMARY KEY CLUSTERED defined its composite key and also the its defined as Not null constraints.To have valid query the Informatica as built the query based on the composite key.

You can validate the same by testing outside IICS,can you issue the update query without ROCESS_STARTTIME,see if your able to update the same

---

# IICS/CDI Log file shows wrong date in the error message while updating a record on Salesforce

**Case Number:** 4018471

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-09-08

**Description:**
I have a mapping config task “MC_OEBS_SFDC_Service_Contracts“ that is reading data from Oracle EBS view and upserting data to Salesforce ServiceContract table, from log file i can see some records are rejected while updating them on Salesforce.  



WRITER_1_*_1> WRT_8164 [2020-09-08 10:46:27.699] Error loading into target [ServiceContract] : Error received from salesforce.com. Fields [Scheduled_Invoice_Date__c]. Status code [FIELD_INTEGRITY_EXCEPTION]. Message [Scheduled Invoice Date: invalid date: Fri Oct 23 00:00:00 GMT 201].

but the date value the log file has for Scheduled_invoice date is "09/25/2019 00:00:00.000000000", where is the date coming from that showed in the error message?

this is the value that is sent to SF to update 
Scheduled_Invoice_Date__c (Scheduled_Invoice_Date__c:Date:): "09/25/2019 00:00:00.000000000"

Please check the log file for first rejected record and that has the above error message.

We are using Data Driven and Data Driven Condition is : IIF(ISNULL (sfdcServiceContract_Id), DD_INSERT, DD_UPDATE)

**Closing Notes:**
As discussed, we have raised a new case 02855314 to further troubleshoot this issue. And marked this case soft close.

---

# REST API error does not show any error message

**Case Number:** 4018474

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-09-08

**Description:**
I am using postman to update mapping config task for Session properties in XML format,

my POST request: https://use4.dm-us.informaticacloud.com/saas/api/v2/mttask/001CAG0Z000000000304

Headers
 
icSessionId
Accept: application/xml
Content-Type: application/xml

Body

 <mtTask>
 <mappingId>001CAG170000000002A5</mappingId>
        <maxLogs>20</maxLogs>
         <sessionProperties>
            <entry>
               <key>Stop on errors</key>
               <value>4</value>
            </entry>
         </sessionProperties>
      </mtTask>

and the error i am getting is:

<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<error>
    <code>0</code>
    <statusCode>403</statusCode>
</error>


It is not showing the error message .

**Closing Notes:**
 We have shared the steps to update the session log in the MCT through REST API on the POSTMAN

---

# Session log file not showing correct details

**Case Number:** 4018472

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-09-08

**Description:**
I have a mapping config task “MC_OEBS_SFDC_Service_Contracts“ that is reading data from Oracle EBS view and upserting data to Salesforce ServiceContract table, I think the log file is not showing all rejected records while inserting data to SF and error message for the rejection is not correct.


1) From the session log load summary it shows it rejected 11 records and 2 while inserting and 11 while updating,  but when I checked the rejected data from the same log file all 11 record were rejected while updating, this log file is not showing the rejections for Inserts. 

WRT_8036 Target: ServiceContract: Partition 1 (Instance Name: [ServiceContract])
WRT_8038 Inserted rows - Requested: 16         Applied: 7          Rejected: 9          Affected: 7         
WRT_8041 Updated rows  - Requested: 36         Applied: 34         Rejected: 2          Affected: 34        

2) same mapping: I have a record and that is not processed into Salesforce ServiceContract table and not in the session log as rejected, but when I update the source query to include that record alone then i can see that record getting rejected in the session log.


this is my actual source query and i am expecting a record to be inserted/rejected for contract_id='808906', but i don't see it.
SELECT * APPS.INF_SVC_CONTRACTS_VW WHERE INF_TXN_TYPE = 'SVC_CONTRACT_HEADER'

and i made a copy of the mapping and update the source query as 
SELECT * APPS.INF_SVC_CONTRACTS_VW WHERE INF_TXN_TYPE = 'SVC_CONTRACT_HEADER'
and contract_id='808906'
and now session log i can see this record getting rejected. 

Why this rejection info was missing in the actual mapping cofig log file?

3) when the Update was rejected log file has this error message, 

WRITER_1_*_1> WRT_8164 [2020-09-08 10:46:27.699] Error loading into target [ServiceContract] : Error received from salesforce.com.  Fields [Scheduled_Invoice_Date__c].  Status code [FIELD_INTEGRITY_EXCEPTION].  Message [Scheduled Invoice Date: invalid date: Fri Oct 23 00:00:00 GMT 201].

but the date value the log file has for Scheduled_invoice)data is 9/25/2019, where  is the date coming from that showed in the error message?

  Scheduled_Invoice_Date__c (Scheduled_Invoice_Date__c:Date:): "09/25/2019 00:00:00.000000000"

**Closing Notes:**
As discussed, we are soft closing this case due to case inactive. We have raised a new case (02855302) to further troubleshoot this issue.

---

# User access for specific agent level

**Case Number:** 4018475

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-09-08

**Description:**
Hi Team,

We have two secure agent installed  under one agent group (Kronos IICS agent ) .Could you please let us we can provide permission at agent level not group group level .

I did try this is not working .

Thanks,
Inderjeet Singh

**Closing Notes:**
Informed, cannot select the individual agent under the agent group to trigger the job. Please refer the below link and attached document for more information:
<a href="https://kb.informatica.com/faq/7/Pages/18/506729.aspx" target="_blank">https://kb.informatica.com/faq/7/Pages/18/506729.aspx</a>

---

# Connect to windows server without using SFTP

**Case Number:** 4018473

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-09-08

**Description:**
Requirement is to transfer files from Informatica cloud server to windows server. Please let me know possible ways to achieve this task.

**Closing Notes:**
Suggested to make use of File processor connector in IICS to transfer files from secure agent server to FTP/SFTP server. For more information on configuring this operation, please refer to the below articles:

https://kb.informatica.com/howto/6/Pages/18/472586.aspx

https://docs.informatica.com/integration-cloud/cloud-data-integration-connectors/current-version/file-processor-connector/file-processor-operations/transferring-files-between-a-local-file-system-and-an-ftp-or-sft.html

https://kb.informatica.com/howto/6/Pages/20/516647.aspx

IICS doesn&#39;t support connection level parameterization in File Processor connector. This feature is already being tracked by our Eng. Team via CCON-6975. You can track the latest status of this from your support portal with this ID under &quot;Change Request&quot; Tab.
 

---

# Please enable the File Processor connector license for one more month in Dev

**Case Number:** 4018464

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-09-03

**Description:**
Please enable the File Processor connector license for one more month in DEV environment.

**Closing Notes:**
(empty)

---

# String search on all assets

**Case Number:** 4018465

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-09-01

**Description:**
Hi,

With re-branding Kronos we need to identify all assets that currently use '@kronos.com', I need to do global search on all existing assets I do not see an easy way to do this, can you suggest if there is any API to for this? if not what is your suggestion on this?

**Closing Notes:**
Shared the REST API documentation for different assets.

---

# Code migration using Bundles

**Case Number:** 4018466

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-08-25

**Description:**
We want to bulk export and bulk import the IICS/CAI code across different environments in IICS. We heard from Informatica that currently there is no option to import more than one zip file at a time, so we want to use Bundles to copy the code. But in the Target environment when I copy the bundle it is asking for the target folder to copy the objects, on the other hand when I use Import it automatically detects the folder. Is there any option with Bundle that I can import the code to respective target folder instead of me selecting the folder name?. 

My objective is have one Bundle in Dev and that will have all the code from different folders in Dev, that is to be deployed to QA. FromQA when I copy the mapping config or taskflow they should be respective folders in QA

**Closing Notes:**
details provided

---

# Need information user access

**Case Number:** 4018460

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-08-18

**Description:**
Hi Team,

How can we prevent accidentally agent binary deletion or any other data file at Unix level ?.Like in Power center we have OS profile .Does anything similar we have in IICS .

We want to segregate access on department wise so that if any user accidentally run 'rm ' other command so should not impact other department stuff. Creating new agent for other department  does it solve this issue .

second question -  No of secure agent in per org limit depend on License and any other cost associated with it .

Thanks,
inderjeet Singh

**Closing Notes:**
<b>Queries:</b>
1. Is there any option similar to OS profiling in IICS?
2. How many agents can be installed in the Org?

<b>Response:</b>
1. We do not have any option similar to OS profiling for IICS secure agents.
2. As for the number of agents that you can install as per you license, please reach out to your sales representative or CSM for information about this.

---

# Sorter transformation addition failing the MCT

**Case Number:** 4018462

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-08-13

**Description:**
I just added sorter transformation in the pipeline and the pipeline contains only passive transformation means expression -> sorter -> expression->target. Sorter is also passive but the mapping is failing.

**Closing Notes:**
Issue is isolated when the mapping using the combination of SQL and Sorter Transformation is failed with the following Error: The job failed. We ahve reported the issue as a bug: CLDDI-3277 and can track the same using the Network portal.

---

# IICS Rest API

**Case Number:** 4018459

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-08-05

**Description:**
I am using IICS Rest API (Reference document - Spring April 2020) to get the Activity log for a specific task, I am using the below URL and I am expecting the Activity log for the Task ID 001C9Z0Z00000000000F and last 100 activity records. 
My task name is: MC_SFDC_OEBS_Account_Relationship_Insert  and ID 001C9Z0Z00000000000F

https://use4.dm-us.informaticacloud.com/saas/api/v2/activity/activityLog?taskid=001C9Z0Z00000000000F?rowLimit=100&icSessionId=6KmzsGj0eGMi16CEBQwLqy

But it is returning me Activity for all Task and 39097 rows of XML data and I think it is returning last 200 Activity log records.


2) Also I am trying to retrieve the session by using the HTTP Request: https://use4.dm-us.informaticacloud.com/saas/api/v2/activity/activityLog/001C9Z0N000000000005/sessionLog?icSessionId=6KmzsGj0eGMi16CEBQwLqy
It’s not working and am getting response ‘Resource not found’.

My Linear workflow details:     <id>001C9Z0N000000000005</id> and   <name>TF_SFDC_TO_OEBS_Acct_Rel_OU</name>
 And then I tried fetching the log for a mapping config task that is under the above Taskflow using the HTTP request: https://use4.dm-us.informaticacloud.com/saas/api/v2/activity/activityLog/001C9Z0N000000000005/sessionLog?itemId=001C9Z0Z00000000000F&icSessionId=6KmzsGj0eGMi16CEBQwLqy
And I got the error message “Internal error, please contact technical support”.

I have couple of questions on this API , 

3) How to retrieve session log for a task based on a date & time period?
4) How many previous session logs i can retrieve for a task/task flow.
5) How can I retrieve the Activity of Application Integration process?


All the above tasks are in Production ORG- 1PvDLigbbUMlt6GfKWsb4C and I am testing the API from Dev ORG: kDoSzQdObwUf3aZWGFLyIC

**Closing Notes:**
Issue:
Queries on activity log APi call.

Answered all the queries.

---

# File Listener stopped during upgrade.

**Case Number:** 4018457

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-07-29

**Description:**
Hi,

Recently we had some data issues in one of our integration and by debugging that further we observed that File listener stopped when the informatica upgrade started on 13th June and then it restarted at 14 june 12:00 AM as per the restart properties. Due to this files got piled up and got processed next time fully.

We would need to understand why this happen as upgrade was supposed to happen with no downtime.

**Closing Notes:**
Informed the file listener will not be stopped during upgrade as there will be Runtime Continuity. IICS Runtime Continuity are the capabilities Informatica implements to provide the ability for Cloud and on premises IICS services to be upgraded without interrupting the processing of your jobs or application payloads running on IICS Secure Agents and Cloud hosted services. 

The file listener will wait for the arrival of a file before proceeding to further processing steps.

Informed we have looked for server logs for 13th June timestamp when the file listener was not triggered/stopped but have not found any logs as the issue happened 1.5 months back. If the issue was reported within 10 days then there could be a possibility to get the server log for further troubleshooting. As of now it is not feasible to pin-point the Root cause of the reported behavior happened on 13th June 2020. However if the issue again happens in future please reach out to support team immediately with the below mentioned information to further analysis on the issue:
1)session logs 
2)tomcat log
3)Agentcore log

---

# Oracle NVARCHAR issue

**Case Number:** 4018516

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-07-28

**Description:**
We have a mapping in IICS that is writing the data to Oracle table “INF_QUOTELINE_STAGING”, this table have NVARCHAR columns and one of them is “SBQQ__PRODUCTCODE__C” NVARCHAR2(50). When this table is imported to IICS Dev ORG it is showing the field length as string(50). Usually when NVARCHAR is imported into IICS it shows the length double to what is defined in Database.

We are seeing this weird behavior for the source/targets that are imported from Oracle EBS Dev , QA database in IICS Dev. When imported EDW tables that is showing the double to the length what is defined in database (which is correct), I have tried importing OEBS Dev object into IICS QA and it shows the double the length. 

please let us know if we have to update any configuration in IICS Dev. 

Thanks,

**Closing Notes:**
The behaviour was caused by https://kb.informatica.com/solution/23/Pages/69/571313.aspx . setting set.jdbc.catalogoptions from 0 to 2 resolved the problem and precision is now 2x for nvarchar.

---

# Using MTT ID returned from IICS v2 API to get the details related to folder from IICSv3 API

**Case Number:** 4018517

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-07-21

**Description:**
I was trying to use IICS Rest API v2 and v3. API v2 to get the list of all MTT and using the ids further to get the further details of MTT. But i see the id returned by both are not matching and not allowing me to fetch the details from v3. Need your guidance to get the common id which can be used across.

**Closing Notes:**
You can use the below APIs to get it:
-&gt;Mapping
-&gt;Field
-&gt;Connection
https://docs.informatica.com/integration-cloud/cloud-platform/current-version/rest-api-reference/data-integration-rest-api/datapreview.html
there is a product feature already raised to integrate the APIs between v2 and v3 using the ID
-&gt;the taskid and taskfederatedid can&#39;t be retrieved from any api with feature request #CLDDI-2625

Hence i have tried the below workaround to use it:
-&gt;use the object api (v3) instead of task api which will provide you the path and the mct
-&gt;use the mCT name from the response field &quot;path&quot; in Mtt API and you should be able to get the details

Note:for the Mtts present in multiple folder need to be retrieved separately using the task api

---

# Informatica Rest API for certain details

**Case Number:** 4018435

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-07-02

**Description:**
Hi,

I would like to know is there any API which can provide details for the source and target used in the mapping. I was checking the informatica REST API but that just gives the alias name provided at mapping level. I was just looking for something which can provide the underlying database source and targets used in the mapping so that i can create a table out of it and then can probably easily search where my source and target are used as in which mappings. 

It would be great if you let me know if there is any API for that.

Thansk,
Poonam

**Closing Notes:**
<b>Query:</b>
Is there an API to get the source and targetr object name?

<b>Resolution:</b>
Suggested the mttask API resource to achieve the use case. Case closure requested.

---

# Not able able to resister agent with console

**Case Number:** 4018505

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-06-22

**Description:**
Hi Team,

We have installed cloud secure on agent on Azure VM when we registering agent with console and  getting below error .Could you please help us asap .


2020-06-22 13:47:36,961 UTC INFO [com.informatica.saas.discovery.client.ChannelClientService] - Shutting down channel service for agent 
2020-06-22 13:47:36,962 UTC WARN [org.apache.commons.httpclient.HttpConnection] - HttpConnectionManager is null.  Connection cannot be released.
2020-06-22 13:48:25,354 UTC INFO [com.informatica.saas.infaagent.agentcore.impls.MainApp] - Regular agent configuration
2020-06-22 13:48:25,360 UTC INFO [com.informatica.saas.infaagentv3.agentcore.AgentCorePublisher] - Starting RMI server...
2020-06-22 13:48:25,466 UTC INFO [com.informatica.saas.infaagent.agentcore.impls.MainApp] - Agent Core's RMI started up.
2020-06-22 14:02:24,043 UTC ERROR [com.informatica.saas.rest.client.spring.RestTemplateExtended] - HTTP request to URL [https://dm-ap.informaticacloud.com/ma/
api/v3/InternalLogin] failed with HTTP status [BAD_REQUEST ] and response body [{"error":{"code":"IDS_085","message":"User name or password is not valid.","de
bugMessage":"User name or password is not valid.","requestId":"klIGDr6vS4Fi9breKgrwKu","details":null}}]
2020-06-22 14:02:24,054 UTC ERROR [com.informatica.saas.infaagent.agentcore.AgentCoreStateMachine] - Authentication failed due to: [User name or password is n
ot valid.].

Thanks,
Inderjeet Singh

**Closing Notes:**
Customer was able to register by making changes to infaagent.ini file

---

# Extend the trail period for Microsoft Azure SQL Data Warehouse V3 and Azure Data Lake Store Gen2

**Case Number:** 4018506

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2020-06-15

**Description:**
We are working on POC for Azure Data lake and Azure Dataware house. and the trial license is expired, Can you please enable the license for another month for our Dev ORG: kDoSzQdObwUf3aZWGFLyIC.

This is the message I am getting when opened mapping that has ADLS source or Azure Datawarehouse as source.

You cannot edit this task. The following licenses are expired: Microsoft Azure SQL Data Warehouse V3. Contact Informatica Global Customer Support.

You cannot edit this task. The following licenses are expired: Azure Data Lake Store Gen2. Contact Informatica Global Customer Support.

I am in the middle of POC, I really appreciate your quick response.


Thank You

**Closing Notes:**
(empty)

---

# Information on consoleAgentManager.sh get status

**Case Number:** 4018511

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-06-15

**Description:**
Hi Team,

We're running below command to get agent status consoleAgentManager.sh getstatus . on pap-infocloud2

result :

NOT_ALL_SERVICES_ARE_RUNNING_OR_STOPPED Detail: Secure Agent Core is running. However, not all of the services are up and running or have completed successfully. Service Status Distribution: Deploying : 0 Running : 8 Stopped(services completed successfully) : 0 Restart(services recovering from failure) : 0 Unknown(services might be deploying) : 0

But when checking agent status in Cloud console its coming  " UP and running "

Could you please let us which status is correct .

Thanks,
inderjeet Singh

**Closing Notes:**
As discussed over call the status displayed in UI/returned by the consolemanager and rest API should be same.
As an expected behavior if the state of old service version is in error and the new version is up and running then it should display up and running,since one of the version is running fine.

<a href="" target="_blank">IF-29649</a>,
<table border="0" cellpadding="0" cellspacing="0"><tbody><tr><th colspan="1" rowspan="1"><a href="" target="_blank">SATS-21261</a></th></tr></tbody></table>

---

# Mapping isn't updating data in database

**Case Number:** 4018510

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-06-15

**Description:**
Hi Team,

We have one mapping which inserting and updating data in sql sever .In session log ,we're seeing data updated in target but in database date isn't update.

Could you please check this issue .

**Closing Notes:**
The issue is resolved after creating a new target with update operation and re-mapping the fields. As discussed over a call yesterday,  we will proceed with the closure of the case with your permission incase not heard back from you on 23rd June 2020 EOD.

 

---

# Data getting truncated while loading data in Oracle table NVARCHAR2 datatype column

**Case Number:** 4018513

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-06-09

**Description:**
In Prod org (1PvDLigbbUMlt6GfKWsb4C), for mapping "M_SFDC_OEBS_Account_Operating_Unit_Insert" in target transformation "tgt_OEBS_inf_account_staging" for 'oracle_defaul_email__c' target field data is getting truncated to 40 char.

This target is a Oracle table and column oracle_defaul_email__c having datatype NVARCHAR2(80).

Oracle table & Informatica mapping target fields are in sync. 
What's the reason for this trimming to half length, and what's the resolution for this.

**Closing Notes:**
After increasing the precision to NVARCHAR2(160) for the victim table, the issue was resolved and data got loaded as expected.

---

# IICS job running slow when using Azure ODBC connector

**Case Number:** 4018508

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-06-09

**Description:**
I am working on a POC to test the data load from IICS to Azure synapse Datawarehouse, I am using this document for reference to setup Push Down Optimization , "1339_PerformanceTuningGuidelinesForFullPushdownOptimizationForAzure(SQL)DataWarehouse_en_H2L.pdf".

I have two mappings 
MC_stage_edw_product_dim – using Microsoft Azure SQL Data Warehouse V3
MC_stage_edw_product_dim_ODBC – using ODBC connector. 

Source table stage.product_dim_initial
Target table select  edw.product_dim
NO of records in the source table : 16770783


As per the document, when the mapping task is configured to use PDO, it will be as faster as running them in Azure Datawarehouse. But when I run the mapping with ODBC connector it’s taking long time and I had to stop it after 2 hours and it processed only 60K rows, and the other mapping task that is using the Azure DW connector completed in 40 minutes, but I am expecting this to be much faster.

Please let us know if any other settings, configuration we should apply to make this job run faster.

I have to complete this POC by tomorrow, I really appreciate your quick response.

Thanks,

**Closing Notes:**
Following Rules and guidelines for pushdown optimization resolved the problem.

Ref - <a href="https://docs.informatica.com/integration-cloud/cloud-data-integration-connectors/current-version/snowflake-connector/snowflake-pushdown-optimization/rules-and-guidelines-for-pushdown-optimization.html" target="_blank">https://docs.informatica.com/integration-cloud/cloud-data-integration-connectors/current-version/snowflake-connector/snowflake-pushdown-optimization/rules-and-guidelines-for-pushdown-optimization.html</a>

---

# MC_synapse_LOAD_FACT_FINANCE_SUBLEDGER_RPRO failed

**Case Number:** 4018509

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-06-09

**Description:**
I have a mapping "MC_synapse_LOAD_FACT_FINANCE_SUBLEDGER_RPRO"  in IICS that reads and writes the data to Azure Synapse datawarehouse. I am using the connector "Microsoft Azure SQL Data Warehouse V3 (Informatica) ". this job ran fine with 200K records, and when I am running the jobs with few million records it is failing with the below error message:

WRITER_1_*_1> AZUREDWV3_10000 [2020-06-08 19:27:03.629] [INFO] INFO: 
WRITER_1_*_1> CMN_1761 [2020-06-08 19:27:03.629] Timestamp Event: [Mon Jun 08 19:27:03 2020]
WRITER_1_*_1> AZUREDWV3_10000 [2020-06-08 19:27:03.629] [ERROR] Exception while retrieving non-null columns
WRITER_1_*_1> CMN_1761 [2020-06-08 19:27:03.629] Timestamp Event: [Mon Jun 08 19:27:03 2020]
WRITER_1_*_1> AZUREDWV3_10000 [2020-06-08 19:27:03.629] [FATAL] Exception: com.informatica.adapter.azuredw.metadata.adapter.BlobException: com.microsoft.sqlserver.jdbc.SQLServerException: The connection is closed.
	at com.informatica.adapter.azuredw.metadata.adapter.DWUtil.getNonNullColumns(DWUtil.java:920)
	at com.informatica.adapter.azuredw.runtime.adapter.write.InsertHandler.<init>(InsertHandler.java:60)
	at com.informatica.adapter.azuredw.runtime.adapter.write.AzureDWWriter.initializeInsertHandler(AzureDWWriter.java:233)
	at com.informatica.adapter.azuredw.runtime.adapter.write.AzureDWNativeWriter.write(AzureDWNativeWriter.java:125)
	at com.informatica.adapter.azuredw.runtime.adapter.AzureDWTableDataAdapter.write(AzureDWTableDataAdapter.java:784)
	at com.informatica.cci.runtime.impl.CDataAdapterImpl.write(CDataAdapterImpl.java:193)
	at com.informatica.cci.cloud.client.impl.CCIRuntimeDataClientImpl.writeData(CCIRuntimeDataClientImpl.java:206)
	at com.informatica.cloud.api.adapter.cci.writer.CCIWrtPartitionDriver.execute(CCIWrtPartitionDriver.java:300)
Caused by: com.microsoft.sqlserver.jdbc.SQLServerException: The connection is closed.
	at com.microsoft.sqlserver.jdbc.SQLServerException.makeFromDriverError(SQLServerException.java:227)
	at com.microsoft.sqlserver.jdbc.SQLServerConnection.checkClosed(SQLServerConnection.java:796)
	at com.microsoft.sqlserver.jdbc.SQLServerConnection.getMetaData(SQLServerConnection.java:2800)
	at com.informatica.adapter.azuredw.metadata.adapter.DWUtil.getColumnInfoForTable(DWUtil.java:130)
	at com.informatica.adapter.azuredw.metadata.adapter.DWUtil.getNonNullColumns(DWUtil.java:908)
	... 7 more

**Closing Notes:**
Issue initially was with Azure DW v3 where performance issue was seen .We tested ODBC with PDO and we could see some improvement.Customer has used the same option and confirmed for closure of the case.

---

# IICS Spring 20 upgrade - USE4 pod

**Case Number:** 4018512

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2020-06-08

**Description:**
As part of IICS Spring'20 Upgrade Runtime continuity FAQ document, It is mentioned "Within three days before the maintenance window, new versions of the agent packages and new connectors will be automatically distributed to agents."


Our Kronos Org's are scheduled to be upgraded on Jun 13th.  Please let us know What date and time frame is the activity will be done, we are working internally to make sure we have enough space on all secure agent servers.

**Closing Notes:**
The packages for USE4 pod (June 13th ) are planned to be pre-pushed on Thursday June 11th between 7 - 10  AM  PT.

---

# Create Informatica Intelligent Cloud Services - BYOL

**Case Number:** 4018507

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-06-01

**Description:**
i am trying to install Secure agent on Azure, when I select the resource group i am getting this error message "This resource group contains existing sources. Choose an empty resource group or create new". 

Here is the reference document i am using to install the Agent on Azure.

https://azuredocsnew.blob.core.windows.net/azure-docs/IICS-winter2019/Informatica_Intelligent_Cloud_Services_in_Azure_Cloud_Deployment_Guide.pdf

**Closing Notes:**
customer was able to install

---

# Deadlock issue with SQL server job

**Case Number:** 4018451

**Priority:** P3

**Environment:** QA

**Created Date:** 2020-05-28

**Description:**
We are getting deadlock in SQL server. As per Informatic article "https://kb.informatica.com/solution/23/pages/65/526503.aspx" enabled the "Session retry on deadlock" to Yes but task flow failed with deadlock issue. 
After that I have set stop on error = 0 then deadlocks occurred multiple times but job completed.

 My question:
    If any other errors comes up then would get skipped because of stop on error is set to 0. 

 Can you let us know, if this is the intended functionality or we are missing anything?

 As per our understanding:
    If "Session retry on deadlock" to Yes and stop on error is set to 1 then it should try re-running the queries.

 How can we achieve this?


Thanks,
Inderjeet Singh

**Closing Notes:**
In addition to Session retry on deadlock, could you please add &#39;SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED&#39; flag and put value as &#39;ON&#39; at secure agent level by navigating to Configure --&gt; Secure agent name --&gt;Edit (top left) --&gt; System Configuration Details --&gt; set property at the bottom of the page(Custom Configuration Details) by clicking on the + symbol.
 
This flag is basically  built for onprem products like powercenter, its not specific to cloud.

This deadlock is mostly occurring from DB side and it is highly recommended to handle it at the DB side rather than handling it in Informatica. As the DB is deciding on which resource to put the lock on and when to put, we cannot guarantee if this would lead to data loss or not.

In ideal situation it is advisable to address DB lock issues at the DB end or schedule overlapping tasks after a gap. We do not certify such designs from our end which could lead to DB locks.
 

---

# Mapping failed to read data from Azure Synapse External table -Azure SQL Data Warehouse V3 Connector

**Case Number:** 4018445

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-05-26

**Description:**
ORG ID: kDoSzQdObwUf3aZWGFLyIC
Mapping name: m_SYNAPSE_ExternalTable_file_ParquetSampleSupplier
Source Azure DW - Synapse External table

Mapping failed to read the data from huge external table  , table name :ParquetSample and record count  10240000. same mapping ran successfully with table that have 4 records.

And the IICS mapping while running created an external table "Informatica_85c5b0bf_e316_47aa_ac62_5bcebb14fd2eExt" in the same schema on Azure DW. why IICS creating external table to read from another external table?



Below is the error message from the mapping task.


[ERROR] java.util.concurrent.ExecutionException: java.util.concurrent.ExecutionException: com.informatica.adapter.azuredw.metadata.adapter.BlobException: java.util.concurrent.ExecutionException: com.microsoft.azure.storage.StorageException: The server encountered an unknown failure: Partial Content  


attached the full session log,


From Knowledge base I found a document "https://network.informatica.com/ideas/35029.pdf" (https://network.informatica.com/ideas/35029) that shows as of July 2018, External tables not supported from IICS.

Does IICS Azure DW V3 connector supports reading data form External tables? If Yes, is there any known limitations reading from external tables?


I am working on a POC, appreciate your quick response on this.


Thank you,

**Closing Notes:**
Issue:
[ERROR] java.util.concurrent.ExecutionException: java.util.concurrent.ExecutionException: com.informatica.adapter.azuredw.metadata.adapter.BlobException: java.util.concurrent.ExecutionException: com.microsoft.azure.storage.StorageException: The server encountered an unknown failure: Partial Content

Customer was trying to read external tables from MS Azure SQL DW V3, currrently this has been reported as a feature CCON-12912.
So reading data from external tables from MS Azure SQL DW V3 is not yet certified.
 

---

# mapping failed to read data from parquet file

**Case Number:** 4018439

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2020-05-18

**Description:**
I created a mapping to read data from parquet file it is failing,  
Mapping name: m_Azure-Paruqet-to-csv
ORG ID: kDoSzQdObwUf3aZWGFLyIC

I have attached session log and parquet file that i am trying to read.

Below is from session log file reading section:

SDKTempThread> JAVA PLUGIN_1762 [2020-05-18 08:56:05.841] [DEBUG] [INFO] Got brand-new decompressor [.snappy]
READER_1_1_1> CMN_1761 [2020-05-18 08:56:06.129] Timestamp Event: [Mon May 18 08:56:06 2020]
READER_1_1_1> ADLSGEN2_10000 [2020-05-18 08:56:06.129] [FATAL] java.lang.RuntimeException: java.lang.RuntimeException: Type not supported
READER_1_1_1> CMN_1761 [2020-05-18 08:56:06.129] Timestamp Event: [Mon May 18 08:56:06 2020]
READER_1_1_1> JAVA PLUGIN_1762 [2020-05-18 08:56:06.129] [ERROR] com.informatica.cci.cloud.client.impl.CCIClientExceptionImpl: Unable to get result data: Adapter read method has returned failure.
READER_1_1_1> CMN_1761 [2020-05-18 08:56:06.129] Timestamp Event: [Mon May 18 08:56:06 2020]
READER_1_1_1> JAVA PLUGIN_1762 [2020-05-18 08:56:06.129] [ERROR] 	at com.informatica.cci.cloud.client.impl.CCIRuntimeDataClientImpl.readData(CCIRuntimeDataClientImpl.java:262)
READER_1_1_1> CMN_1761 [2020-05-18 08:56:06.129] Timestamp Event: [Mon May 18 08:56:06 2020]
READER_1_1_1> JAVA PLUGIN_1762 [2020-05-18 08:56:06.129] [ERROR] 	at com.informatica.cloud.api.adapter.cci.reader.CCIRdrPartitionDriver.run(CCIRdrPartitionDriver.java:154)
READER_1_1_1> CMN_1761 [2020-05-18 08:56:06.130] Timestamp Event: [Mon May 18 08:56:06 2020]
READER_1_1_1> JAVA PLUGIN_1762 [2020-05-18 08:56:06.130] [ERROR] com.informatica.powercenter.sdk.SDKException: Unable to get result data: Adapter read method has returned failure.
READER_1_1_1> CMN_1761 [2020-05-18 08:56:06.130] Timestamp Event: [Mon May 18 08:56:06 2020]
READER_1_1_1> JAVA PLUGIN_1762 [2020-05-18 08:56:06.130] [ERROR] 	at com.informatica.cloud.api.adapter.cci.reader.CCIRdrPartitionDriver.run(CCIRdrPartitionDriver.java:157)
READER_1_1_1> CMN_1761 [2020-05-18 08:56:06.130] Timestamp Event: [Mon May 18 08:56:06 2020]
READER_1_1_1> SDKS_38200 [2020-05-18 08:56:06.130] Partition-level [Source]: Plug-in #603501 failed in run().
TRANSF_1_1_1> DBG_21216 [2020-05-18 08:56:06.130] Finished transformations for Source Qualifier [Source]. Total errors [0] 
WRITER_1_*_1> WRT_8333 [2020-05-18 08:56:06.130] Rolling back all the targets due to fatal session error.
WRITER_1_*_1> WRT_8035 [2020-05-18 08:56:06.257] Load complete time: Mon May 18 08:56:05 2020

**Closing Notes:**
The issue was due to unsupported field types being used in the mapping while working with Parquet files. By excluding those fields the mapping ran successfully.

We have the CCON-19147 for supporting decimal and date time fields which is to be fixed in R34.

---

# IICS Mapping Task failed to write Parquet file on Azure ADLS

**Case Number:** 4018440

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2020-05-15

**Description:**
I create this mapping m_EDW_AZURE_PARQUET_stg_oa_project (org kDoSzQdObwUf3aZWGFLyIC) to read data from oracle database and write to Azure ADLS2 in Parquet format but it is failing with this error  "java.lang.RuntimeException: Type not supported".

Attached the DDL, sample records and the session log.

**Closing Notes:**
The issue was due to unsupported field types being used in the mapping while working with Parquet files. By excluding those fields the mapping ran successfully.

We have the CCON-19147 for supporting decimal and date time fields which is to be fixed in R34.

---

# Microsoft Azure SQL Data Warehouse V3

**Case Number:** 4018515

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2020-05-15

**Description:**
i am getting this error message when connecting to "Microsoft Azure SQL Data Warehouse V3" 

  The test connection for Kronos_Azure_DW failed. HTTP POST request failed due to IO error: Read timed out

I provided all the details and added secure agent IP on Azure firewall. please see the attached connection screenshot.

on Connector document it mentioned SDKPatch, do we have to install any patch on secure agent?

If you have an existing Microsoft Azure SQL Data Warehouse connection, apply the latest SDKPatch. To get the latest SDKPatch, contact Informatica Global Customer Support.

**Closing Notes:**
Customer faces an error while creating a connection for Microsoft Azure SQL Data Warehouse V3 with the Error - &quot;The test connection for Kronos_Azure_DW failed. HTTP POST request failed due to IO error: Read timed out&quot;.

Provided the customer the following KB Article that contains a tool to isolate the issue : 

https://kb.informatica.com/faq/7/Pages/21/560665.aspx

Customer replied that the issue was resolved and the reason was due to a network issue at their end.

Informed the customer that the case is being marked for closure.

---

# Hadoop cloudera 6.1distro license in Org kDoSzQdObwUf3aZWGFLyIC

**Case Number:** 4018514

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2020-05-14

**Description:**
Request to enable Cloudera 6.1 hadoop distro on the org:
kDoSzQdObwUf3aZWGFLyIC

**Closing Notes:**
(empty)

---

# Writign target files to Azure ADLS Gen2

**Case Number:** 4018519

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2020-05-13

**Description:**
I am trying to write data file on to Azure Data Lake Service Gen2, the preferred format is Parquet, but when I select option on target "Create New at Runtime", and enter the file name "project.parquet", when I save i am getting the below error


Parsing of the record failed[SDK_APP_COM_20000] error [The format or syntax of the schema is not valid. Make sure that that schema is valid and well-formed.javaj.io.IOException: INFA_HADOOP_DIST_DIR is not set]


When I refer to the connector document "CDI__MicrosoftAzureDataLakeStorageGen2Connector_en.pdf", on page 9 it was mentioned that 
"To read or write Avro, JSON, ORC, or Parquet files, ensure that only one Cloudera CDH version 6.1 license or higher is enabled in the Secure Agent. Avro, JSON, ORC, or Parquet files read and write operations are supported only with a Linux agent".

My question is, do i have to install Cloudera CDH version 6.1 on Secure agent or any configuration should be enabled?

**Closing Notes:**
Informed the customer that to work with Parquet files, Hadoop distribution is required and helped them get the same from Shipping.

They are able to get the of the reported error, however are facing issue with some data types. working on that via another case.

---

# IICS IP address to whitelist on Azure

**Case Number:** 4018523

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2020-05-12

**Description:**
I am getting this error while setup Azure Data Lake Service Gen2 (ADLS gen2) from IICS, and it think because we didn't whitelist IICS IP address on Azure, Can you please provide IICS IP address to whitelist them on Azure


    The test connection for Kronos_ADLS_Gen2 failed. Connection failed because of the following error: Connection not established with given account, Error: Status code 403, {"error":{"code":"AuthorizationFailure","message":"This request is not authorized to perform this operation.\nRequestId:f9ffdbf2-c01f-00dc-0eb0-286881000000\nTime:2020-05-12T22:54:22.0797532Z"}}

**Closing Notes:**
Shared the following KB to whitelist the IP addresses 
https://kb.informatica.com/faq/7/Pages/22/566418.aspx

---

# Upgrading  SF API from version 39 to 45 on IICS

**Case Number:** 4018524

**Priority:** P2

**Environment:** PROD

**Created Date:** 2020-05-04

**Description:**
We have SF connection using SF API version 39, and it is not supported by Salesforce to bring latest updates (I mean some recently added columns by Salesforce ) from some of the Salesforce objects, so we are planning to update the API to version 45.

Can you please confirm version 45 is compatible with previous versions, also after we upgrade it to version 45 and for whatever the reason if we want to switch back to previous version 39, will it cause any issues?


Thanks,

**Closing Notes:**
Salesforce API version 45 is compatible with the version 39 in IICS. We do not expect any issues in rolling back unless there are SFDC objects which have additional fields added in API 45.  For example, if there are fields added in API 45.0 (and not available in API 39.0) and those have been used in new mappings (or existing mappings metadata is refreshed), when the connection rolls back to API 39.0 those fields will not be visible (since SFDC API 39.0 does not have it). Those tasks will fail with errors like &quot;field not available&quot;.
 
SFDC managed package is not related with Cloud Data Integration so no updates are needed on that.
 
Close case requested.

---

# IICS mapping running long and not fetching data MC_Load_Gainsight_Survey_Data

**Case Number:** 4018525

**Priority:** P3

**Environment:** PRE-RELEASE

**Created Date:** 2020-04-29

**Description:**
Original Case Number 02745924  

in IICS preview environment the mapping config " MC_Load_Gainsight_Survey_Data" is running for long time and not fetching any data.
Source is oracle database and target is file.
once of the column in the select statement is of NCLOB.

**Closing Notes:**
<b>Issue:</b>
IICS task with NCLOB datatype is not executing as expected.

<b>Response:</b>
NCLOB dataype is not currently supported with the oracle connector. A feature request for the support of NCLOB datatype with the oracle connector is is open with the number CCON-24065.

---

# Export date from cloud UI

**Case Number:** 4018529

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2020-04-27

**Description:**
Hi Team,

Can we export data from cloud UI in .csv file  like all running job data in .csv file .

Note - i don't need API .


Thanks,
Inderjeet Singh

**Closing Notes:**
Customer was looking to export monitor information using the cloud UI.

We provided 2 available options to download monitor event information - Discovery IQ and REST API.
 

---

# Need information on the informtica CR #IF-18256

**Case Number:** 4018526

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2020-04-23

**Description:**
Hi ,

We need to know whether the Informatica CR #IF-18256 is fixed as part of the R34 release or not.   We are trying to capture errors that occurs in the our DI process in a separate file and planning to write some scripts to  send those errors to the business automatically once the error occurred. The functionality was there in Informatica,  but it was not capturing the errors properly hence the above CR is raised at Informatica end. Now after the R34 release in our pre-release environment, while i am testing i noticed the file itself is not being placed in the designated path. So i am wondering whether the fix has been released or not. If yes, then how can we achieve the one what we are looking.

Please refer to the case 02569309 which we created long back for any additional information.

Regards,
Dinesh

**Closing Notes:**
CR IF-18256 is deferred to R35 currently and the same can be tracked in the network portal. 

 

---

# Not able to add event task in task flow

**Case Number:** 4018520

**Priority:** P3

**Environment:** PRE-RELEASE

**Created Date:** 2020-04-21

**Description:**
Hi Team,

In pre- release org - We're not able to add event task from list in linner taskflow. Could you please check this .

 Task - TF_OB_SF_StartNotification
 Event task - FL_Objectiva_StartNotification

Org id - 2pXEyFTUC26jkSNDsVoPwO


Thanks,
Inderjeet Singh

**Closing Notes:**
Issue was resolved after enabling the mass ingestion runtime license and refreshing the file listeners.
There was another issue where all the file listeners were not listing that was due to few were disabled and enabling them all got listed.

---

# MC_Load_Gainsight_Survey_Data failed  with FATAL ERROR : Signal Received: SIGSEGV (11)

**Case Number:** 4018504

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-04-13

**Description:**
Hi Team,

Mapping configuration  MC_Load_Gainsight_Survey_Data  is failing with below error in IICS .Could you help us troubleshoot this .


Org id - 1PvDLigbbUMlt6GfKWsb4C

***********
FATAL ERROR : Caught a fatal signal or exception.
***********


***********
FATAL ERROR : Aborting the DTM process due to fatal signal or exception.
***********


***********
FATAL ERROR : Signal Received: SIGSEGV (11)
***********
 is failing with 


Thanks,
Inderjeet Singh

**Closing Notes:**
<strong>Issue:</strong>
Task failing with:
FATAL ERROR : Signal Received: SIGSEGV (11) 

<strong>Roslution:</strong>
Setting the default block size resolved the error. However no data was being read. This seemed to be caused by the CLOB/BLOB datatype in the task. The work around of remove that field from the source and using another source for it resolved the issue.
The task is hanging in pre-release. A new case will be opened for the same.

---

# Replication Job is failing when when a filed on Salesforce Account was deleted

**Case Number:** 4018450

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-04-01

**Description:**
We have a Data Replication Task, replicating data from Salesforce, we have one replication task "DR_SFDC_EDW_ServiceCloud" that is replicating all these objects:

Case, CaseArticle, CaseComment, CaseStatus, EmailMessage, Interaction__c, SlaProcess, RecordType, Entitlement, User, MilestoneType, Contact, Profile, Product2, QueueSobject, Group, KnowledgeArticle, Asset, ContractLineItem, ServiceContract, Account, CaseMilestone


Recently on Salesforce, a filed "'CLDR__Active__c" from Account object was removed. Since we are using Replication task, my understanding is it should delete that filed automatically. but not, failing with the below error.


READER_1_1_1> GENERIC_READ_18 [2020-04-01 15:06:10.953] [ERROR] Error occurred while reading data from the target native system : [[InvalidFieldFault [ApiQueryFault [ApiFault  exceptionCode='INVALID_FIELD'
 exceptionMessage='
Workforce_Management_Practice__c ,CLDR__Active__c ,CLDR__First_Dialed__c
                                  ^
ERROR at Row:1:Column:3474
No such column 'CLDR__Active__c' on entity 'Account'. If you are attempting to use a custom field, be sure to append the '__c' after the custom field name. Please reference your WSDL or the describe call for the appropriate names.'
 extendedErrorDetails='{[0]}'
]
 row='1'
 column='3474'
]
]
]


This is a production issues, appreciate your quick response.

Thanks,

**Closing Notes:**
<strong>Issue:- </strong>Replication Job is failing when when a filed on Salesforce Account was deleted.

<strong>Resolution:- </strong>Due to metadata corruption field was not updated for an &#39;account&#39; object. after refreshing the metadata, the task is working fine.

We will be marking the case for closure understanding the issue stands resolved,Feel free to open a new case if you have any queries

---

# Not getting task flow with Suspended state in activity monitor

**Case Number:** 4018456

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-03-25

**Description:**
Hi Team ,

We're running below command to listing task in activity monitor but taskflow which has state suspended not getting .Could you please check help on this 

 'C:\curl_760_0_ssl\curl -X GET -H "Content-Type: application/json" -H "Accept: application/xml" -H "icSessionId":"' + @icSessionId + '" https://use4.dm-us.informaticacloud.com/saas/api/v2/activity/activityLog?rowLimit=1000 -k > C:\curl_760_0_ssl\PROD\ActivityLog.xml'

Aslo let us know we can list all these status code .

https://network.informatica.com/onlinehelp/IICS/prod/CDI/en/index.htm#page/rr-cloud-monitor/Job_properties.html

**Closing Notes:**
Explained the below following information to customer:
--&gt;Currently cannot get an log for the suspended taskflow from the activitymonitor using the Rest API. If the Task with the below state are available in the monitor, can be obtained from the activity monitor using the Rest API. 
<ul><li>INITIALIZED</li><li>RUNNING</li><li>STOPPING</li><li>COMPLETED</li><li>FAILED</li></ul>
--&gt;You can make use of the Use the Error Handling section to customized the taskflow to behave when a Data Task step encounters a warning or an error. By default, suspend taskflow radio button is selected for &#39;Error&#39; option. Further, you can use custom error handling to handle the error in a manner you choose. Please refer the below link for more information:
<a href="https://docs.informatica.com/integration-cloud/cloud-data-integration/current-version/taskflows/taskflows/setting-taskflow-step-properties/data-task-step.html" target="_blank">https://docs.informatica.com/integration-cloud/cloud-data-integration/current-version/taskflows/taskflows/setting-taskflow-step-properties/data-task-step.html</a>

https://network.informatica.com/onlinehelp/IICS/prod/CDI/en/index.htm#page/mm-cloud-taskflows/Setting_taskflow_step_properties.html

--&gt;In order to get the email notification regarding the taskflow to the specified receipt you can make use of the notification task. Please refer the below link for more information:
<a href="https://docs.informatica.com/integration-cloud/cloud-data-integration/current-version/taskflows/taskflows/setting-taskflow-step-properties/notification-task-step.html" target="_blank">https://docs.informatica.com/integration-cloud/cloud-data-integration/current-version/taskflows/taskflows/setting-taskflow-step-properties/notification-task-step.html</a>

---

# increase timeout for SQL server connection IICS

**Case Number:** 4018448

**Priority:** P3

**Environment:** UAT

**Created Date:** 2020-03-23

**Description:**
Hi Team,

As per case 02706095 , we added below custom property in agent  to increase timeout but still i can see process failed with same issue .

Type:  DTM
Name:  SqlServerAdditionalConnectionProperties
Value:  EncryptionMethod=1;LoginTimeout=300;ConnectionRetryCount=5;ConnectionRetryDelay=5;FailoverMode=0;PacketSize=0;SeedBeforeConnect=1​



The Mapping Task MC_Update_SFDC_ORDERLINE_STATUS failed.
Start Time:	Mar 15, 2020 3:03:05 AM (EDT)
End Time:	Mar 15, 2020 3:03:34 AM (EDT)
Task Description:	
Mapping name:	M_Update_SFDC_ORDERLINE_STATUS
Source Connection:	IHUB_SRCSTG
Source Object:	SF_ORDER_LINEITEM
Target Connection:	Kronos_SFDC
Target Object:	OrderItem
Result:	0 Success Rows, 0 Error Rows.
Error Message:	RR_4036 Error connecting to database [ [Informatica][ODBC SQL Server Wire Protocol driver]Connection refused. Verify Host Name and Port Number. Database driver error... Function Name : Connect Database driver error... Function Name : Connect Database Error: Failed to connect to database using user [INFA_CLOUD] and connection string [Driver=DataDirect CLOSED 8.0 SQL Server Wire Protocol for Informatica - R33;DB=ihub;HOST=udb-hub.us.kronos.com;PORT=1433;UID=INFA_CLOUD;WorkArounds2=2050;EQI=1;APP=Informatica;LoginTimeout=300;ConnectionRetryCount=5;ConnectionRetryDelay=5;FailoverMode=0;PacketSize

**Closing Notes:**
Informed customer that SqlServerAdditionalConnectionProperties is used to connect to the DB again and again till this ConnectionRetryCount=5;ConnectionRetryDelay=5 many time as property value is defined. There could be a possibility that the database unexpectedly terminated the connection therefore this property is been added to retry the connection with DB and In order to communicate to DB and establish a connection. Please be informed incase if the issue persist in future need to collect the below following information in order troubleshoot the issue further.
--&gt;Session log of the failed instance.
--&gt;tomcat.log- {AgentInstallDir}\apps\Data_Integration_Server\logs\tomcat\tomcat_&lt;Latest_Version&gt;.log

---

# IICS agent service: Common Integration Components has error

**Case Number:** 4018449

**Priority:** P3

**Environment:** PRE-RELEASE

**Created Date:** 2020-03-18

**Description:**
[infoadm@dap-iics agentcore]$ ./consoleAgentManager.sh getstatus
JAVA_HOME=/infa1/infaagent/apps/agentcore/../jdk/1.8.0_202/jre
NOT_ALL_SERVICES_ARE_RUNNING_OR_STOPPED
Detail: Secure Agent Core is running. However, not all of the services are up and running or have completed successfully. Service Status Distribution:
Deploying                                    :      0
Running                                      :      3
Stopped(services completed successfully)     :      0
Restart(services recovering from failure)    :      0
Unknown(services might be deploying)         :      0

**Closing Notes:**
1.From the CIC logs we found that ther is only read permission defined on the CIC and failing while deploying the CIC pacakges
“java.nio.file.AccessDeniedException: /infa1/infaagent/apps/Common_Integration_Components/1.0.3.1/conf/command.cfg”.

2.Ran the command :chmond 777 CIC and given all the permissions

3.After that restarted the services and now all the services are running and confirmed the case for closure

---

# Running a TaskFlow with binding as Rest/Soap with CLI utility.

**Case Number:** 4018447

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-03-11

**Description:**
I am trying to run a taskflow in Data Integration with binding as Rest/SOAP using cli utility in automic scheduler. This one is not getting triggered and the report shows error.

I am using below command :

cd /infa1/infaagent/apps/runAJobCli/; bash ./cli.sh runAJobCli -t  TASKFLOW -un TF_EDW_OA_UPDATE -fp Integrations/PoonamR -d


------------------------------------------------------------------------------
But this one is not running and throwing error as :



Pseudo-terminal will not be allocated because stdin is not a terminal.

0    [main] INFO  com.informatica.saas.plugins.RestClientPlugin  - Welcome to Informatica CLI tool
5    [main] INFO  com.informatica.saas.plugins.RestClientPlugin  - Based on your configuration CLI tool will assume you are working in Florence(IICS) mode
https://dm-us.informaticacloud.com/ma/api/v3/InternalLogin
842  [main] INFO  com.informatica.saas.delegate.florence.FlorenceUserDelegate  - SaaS URL was not set. Using SaaS URL: https://use4.dm-us.informaticacloud.com/saas
843  [main] INFO  com.informatica.saas.delegate.florence.FlorenceUserDelegate  - Logged IN, IDS-SESSION-ID=3koQ3SNYLTZbdraiWAARAY
846  [main] INFO  com.informatica.saas.utilities.plugins.UserHandler  - Logged in at Wed Mar 11 04:46:22 EDT 2020
847  [main] INFO  com.informatica.saas.utilities.task.ICRTTask  - Wed Mar 11 04:46:22 EDT 2020 Running the task: TF_EDW_OA_UPDATE
https://use4.dm-us.informaticacloud.com/active-bpel/rt/TF_EDW_OA_UPDATE
1497 [main] ERROR com.informatica.saas.delegate.BaseDelegate  - ----- error: -----
<!doctype html><html lang="en"><head><title>HTTP Status 404 â€“ Not Found</title><style type="text/css">h1 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:22px;} h2 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:16px;} h3 {font-family:Tahoma,Arial,sans-serif;color:white;background-

**Closing Notes:**
The issue was resolved after using the unique name for running advance taskflow from cli.

---

# increase timeout for SQL server connection IICS

**Case Number:** 4018441

**Priority:** P3

**Environment:** PROD

**Created Date:** 2020-02-10

**Description:**
Hi Team,

We have database connection type SQL Server 2016 in IICS .This connection intermittently failed in prod and QA .Could you please let us know default timeout sitting and how can we increase timeout sitting for this connection .

Thanks,
Inderjeet Singh  

Error message :


WRT_8001 Error connecting to database... WRT_8001 [Session s_mtt_001C9Z0Z000000000005 Username infa_cloud DB Error -1 [Informatica][ODBC SQL Server Wire Protocol driver]Connection refused. Verify Host Name and Port Number. Database driver error... Function Name : Connect Database driver error... Function Name : Connect Database Error: Failed to connect to database using user [infa_cloud] and connection string [Driver=DataDirect CLOSED 8.0 SQL Server Wire Protocol for Informatica - R33;DB=ihub;HOST=pdb-hub.us.kronos.com;PORT=1433;UID=infa_cloud;WorkArounds2=2050;EQI=1;APP=Informatica;Timestam

**Closing Notes:**
Additional custom property,please follow below steps:

Add the below mentioned property to the agent under Custom Configuration Details, save the changes.
Service: Data Integration Server

Type:  DTM
Name:  SqlServerAdditionalConnectionProperties
Value:  EncryptionMethod=1;LoginTimeout=300;ConnectionRetryCount=5;ConnectionRetryDelay=5;FailoverMode=0;PacketSize=0;SeedBeforeConnect=1​

You can set the property according to your use case to avoid any network glitches

---

# Avature Connector on Cloud Data Integration

**Case Number:** 4018476

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-01-23

**Description:**
Hi,

i am working on a POC for Avature connectivity from Cloud Data Integration,  I don't see it on Add-on Connectors section, can you please let me know how can enable 30 day free trail for Avature Connector.


Thanks,

**Closing Notes:**
(empty)

---

# Updating Openair Project table

**Case Number:** 4018463

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-01-21

**Description:**
We have a mapping that is updating Project records on OpenAir, we have around 5000 records that will get updated. The job is failing with the below error message. 
I have updated the batch size to 10000 on OpenAir Connection object, but that didn't help.  


[ERROR] Exception occured in basicUpdate method: Maximum number of objects that can be accepted is 1000

**Closing Notes:**
Issue:
[ERROR] Exception occured in basicUpdate method: Maximum number of objects that can be accepted is 1000

Raised a bug CCON-21858, marking this for soft closure.



---

# How to pass input value for an input parameter from a param file instead of Mapping configuration?

**Case Number:** 4018458

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-01-07

**Description:**
How to pass input value for an input parameter from a param file instead of passing it in Mapping configuration?

I created a mapplet and created input parameter within it, used this mapplet in a mapping and added input parameter values in a param file however mapping configuration wouldn't run until I input value within mapping configuration. I need MC to pick input values from file how is this possible?

Below is reference to my work, please let me know a solution - 

Org ID: kDoSzQdObwUf3aZWGFLyIC
Path: Integrations/Facts
Mapplet Name: Mapplet_Exception_handling
Mapping Name: M_FACT_CONTRACT_SNAPSHOT
Mapping Configuration Name: MC_FACT_CONTRACT_SNAPSHOT

**Closing Notes:**
Issue:
Queries on how to pass mapplet input parameter in a MTT task by providing the value of User parameter.

Answered the query on mapplet input parameter.
 

---

