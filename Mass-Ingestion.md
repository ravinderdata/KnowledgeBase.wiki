# File listener did not trigger the taskflow

**Case Number:** 4597409

**Priority:** P3

**Environment:** PROD

**Created Date:** 2023-12-27

**Description:**
Hi Team,

FL_Person_Integration file listener has file arrive event at 9:40 AM EST but file listener did not trigger the taskflow .

Could you please check and let us know the reason for this .

Attaching screenshot for file listener and taskflow .

**Closing Notes:**
The Task flow <strong><em>TF_Person_Integrations </em></strong>is being triggered by a schedule <strong><em>TF_Person_Integrations_hourly</em></strong> that is starting the task-flow for every run (1 hour) but not the File Listener.For 10:00 AM EST run the scheduler missed running the task flow because of the below error.
<em>2023-12-26 15:01:25,379 ERROR [hystrix-JobTriggerCommand-21] [com.informatica.service.scheduler.service.hystrix.JobExecutionCommand] [reqid:scheduler-service-655fd4ddf-9zf5x17025420424781702545409197 app: jsid: aid: uid: org:1PvDLigbbUMlt6GfKWsb4C vorg: sid: un: sn:] [jobName:</em><strong><em>TF_Person_Integrations_hourly</em></strong><em>][correlationId:-9zf5x17025420424781702545409197][jobHashCode:54bb31b29617e0551b05edfe7f2e5d35] - JobExecutionCommand: Failed to fire: </em><strong><em>Exception: java.net.SocketTimeoutException: Read timed out encountered during JobExecution</em></strong><em>, for executionURL: </em><a href="https://taskflow-prod-use4-int-elb.infacloudops.net/activebpel-cert/odata/repository/v4/OdataRepository/Execute(Id=" target="_blank"><em>https://taskflow-prod-use4-int-elb.infacloudops.net/activebpel-cert/odata/repository/v4/OdataRepository/Execute(Id=</em></a><em>&#39;d5gCWzkiJ2KbkM9vIkMm40&#39;).</em>
There was a socket timed-out exception while waiting for the response, hence the failure.


---

