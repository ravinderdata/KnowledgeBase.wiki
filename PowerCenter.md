# Operation Inside - Missing Application Integration Dashboard

**Case Number:** 4602958

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-01-11

**Description:**
Hi All,
I had the Application Integration Dashboard in my Operational Insights a few weeks before.
 
Now I can only access Data Integration in Operational Insight. I asked my admin team - they advised us to create a ticket for you so that we can determine what role should be assigned to my ID.

Please let me know if you have any further information.

Thanks
Mafiq Ali
Lead IT Software Engineer.
Mafiq.Ali@ukg.com

**Closing Notes:**
This case is marked for soft closure to avoid inactivity. Please reopen the case if you get more queries on it in future. I will work on it from the point we have left off.

<strong><u>Analysis:</u></strong>Please refer to document <a href="https://docs.informatica.com/cloud-common-services/administrator/current-version/user-administration/user-roles/role-asset-and-feature-privileges/application-integration-feature-privileges.html" target="_blank">https://docs.informatica.com/cloud-common-services/administrator/current-version/user-administration/user-roles/role-asset-and-feature-privileges/application-integration-feature-privileges.html</a> to learn more on this. This is due the the role assigned to your user <a href="mailto:Mafiq.Ali@ukg.com" target="_blank" style="font-size: 14px;">Mafiq.Ali@ukg.com</a>, Developer, does not have proper access assigned for OperationalInsights. Follow below steps to resolve this issue.<ol><li>Open Administrator Service</li><li>Click on User Role tab</li><li>Open the role assigned to the user; Developer in this case</li><li>From Services dropdown select Application Integration</li><li>Check Read access under Assets</li><li>Check Enabled for Administration under Features</li><li>Logout of current login of the user</li><li>Re-login to IICS</li></ol>
<img src="/servlet/rtaImage?eid=500VM000002tnN8&amp;feoid=00N3f000000Jhqg&amp;refid=0EMVM000001BlxW"></img><img src="/servlet/rtaImage?eid=500VM000002tnN8&amp;feoid=00N3f000000Jhqg&amp;refid=0EMVM000001Bnxi"></img>

---

# Workflow running longer in prod

**Case Number:** 4293240

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-03-15

**Description:**
Hi Team, We have  workflow w_UC4_LOAD_DIM_COMPANIES_ORA which run every day .We observed that this workflow is taking longer time than normal ..Today it run for 1 hour 15  min
 1) Attaching session logs for good and bad run .
2) pmstack for bad run
3)  SAR report 

 . Could you please help us troubleshoot. Thanks, Inderjeet Singh

**Closing Notes:**
We haven’t received any update from you regarding this case. Hence under the assumption that the issue is resolved, marking this case for closure. If you feel that this issue is still outstanding or have any concerns on the way the issue was addressed, please re-open this Case.
The pmstack traces, as follows, points to the disk file read in the reader thread. This indicates that the session is reading the cache files of one of the transformations (Lookup from your session log)
The stack trace clearly suggests that the session is getting stuck while accessing the disk (pmsys_read) and the below thread is active in all the traces
Your disk I/O is a problem. Please involve your Unix admin/file share admin to get to a root cause. As a workaround, you can point to a local disk and check the performance.
You also need to work with OS admins and fix the disk I/O issue.
To resolve this issue, do the following:
1. Check with the System Admin and verify if there are abnormally high disk activities during the session run. Verify internally with the OS team why the disk I/O is getting impacted and causing the delay.
2. Alternatively, to minimize Disk utilization (Disk Spills) the transformations can be allotted more memory so the processing is completely done in-memory:
In the Session Properties &gt; Mapping tab, increase the Cache Allocation (Data and Index) for the corresponding transformation.
Save the changes and then run the session.

Also, please check if the infa_shared and $PMCacheDir​ is mounted in the shared file system, Please work on this if there is an issue with the file system.
Below is the problematic thread:
Thread 3 (Thread 0x7f917f7fe700 (LWP 39110)):#0 0x0000003db620e75d in read () from /lib64/libpthread.so.0#1 0x00007f92debcaf3e in pmsys_read(int, void*, unsigned long) () from /informatica/10.2.0/server/bin/<a href="https://libpmuti.so/" target="_blank">libpmuti.so</a>#2 0x00000000006a05a3 in PSDiskFile::read(long long, void*, long long) ()#3 0x000000000068be48 in PmCacheMgr::pin(long long, PageAccess&amp;, int, int) ()#4 0x0000000000675093 in PmBPlusTree&lt;PmRwBtreeCtrlTs&gt;::searchKey(char const*, PmBPlusTree&lt;PmRwBtreeCtrlTs&gt;::ParentAddrMap&amp;, int&amp;, PageAccess*) ()#5 0x0000000000687f4b in PmBPlusTree&lt;PmRwBtreeCtrlTs&gt;::search(long, long, int) ()#6 0x00000000007d062b in cacheAccess::lookupExactKey(char*, long long&amp;) ()#7 0x0000000000853108 in SLookupWidget::rowExec() ()#8 0x00000000008536b9 in SLookupWidget::execRows(SCmnExecInfo&amp;, int, unsigned long) ()#9 0x0000000000853acc in SLookupWidget::blkExecute(unsigned long) ()#10 0x0000000000819aff in SWidget::blkPush(unsigned long, unsigned long, SRowBlockingInfo*, int) ()#11 0x000000000081a383 in SWidget::blkPushDown(unsigned long, SRowBlockingInfo*, int) ()#12 0x0000000000853b74 in SLookupWidget::blkExecute(unsigned long) ()#13 0x0000000000819aff in SWidget::blkPush(unsigned long, unsigned long, SRowBlockingInfo*, int) ()#14 0x000000000081a383 in SWidget::blkPushDown(unsigned long, SRowBlockingInfo*, int) ()#15 0x000000000081a7c7 in SWidget::blkFormSegmentAndPushDown(unsigned long, SRowBlockingInfo*, int) ()#16 0x00000000007c53cc in TLeafExchangeWidget::PushSegment(TLeafExchangeWidget**, unsigned int, unsigned int, unsigned long&amp;) ()#17 0x0000000000799b37 in STransformationRunnable::processOneBlk() ()#18 0x000000000079966b in STransformationRunnable::run() ()#19 0x00000000007997f5 in STransformationRunnable::handleRequest(SManagerRequest const&amp;) ()#20 0x00000000006276b2 in SWorker::run() ()#21 0x0000000000602df1 in SDTMRunnable::MainEntryPoint() ()#22 0x00007f92e0a4efea in runit(void*) () from /informatica/10.2.0/server/bin/<a href="https://libpmcef.so/" target="_blank">libpmcef.so</a>#23 0x0000003db62079d1 in start_thread () from /lib64/libpthread.so.0#24 0x0000003db5ee89dd in clone () from /lib64/libc.so.6


---

# RHEL version compatibility with PC 10.2 HF2

**Case Number:** 4289521

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-03-08

**Description:**
Hi Team,

We have Informatica Power center version 10.2.0 HF2  running  on Red Hat Enterprise Linux Server release 6.6 . As per Unix admin , RHEL 6.6 is out of support so We 're planning to upgrade RHEL 6.10 or 7.x  so please let us know your recommendation and any known issue if any other customer has faced after RHEL upgrade.

Thanks,
Inderjeet Singh

**Closing Notes:**

For Informatica 10.2HF2, Below are the Linux-supported versions.
&quot;Redhat Enterprise Linux&quot;
<ul><li style="text-align: justify;"><b><i> 7.3 --&gt;&gt;&gt;&gt;&gt; Min Certified RHEL 7.3 and onward minor releases (7.x) like 7.4, 7.5 7.6 etc.. RHEL 8 is not supported</i></b></li></ul>
<ul><li style="text-align: justify;"><b><i> 6.7 --&gt;&gt;&gt;&gt;&gt; Min Certified RHEL 6.7 and onward minor releases (6.x) like 6.8,6.9, 6.10 etc.</i></b></li></ul>

You can refer to the below link for accessing 10.HF2 PAM document to check the OS versions that are compatible. You can refer worksheet &quot;OS &amp; DB Support&quot; for supported OS versions.
<a href="https://network.informatica.com/docs/DOC-18166" target="_blank"><b><i>https://network.informatica.com/docs/DOC-18166</i></b></a>


---

# RHEL version compatibility with PC 10.2 HF2

**Case Number:** 4280557

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-02-17

**Description:**
Hi Team,

We have Informatica Power center version 10.2.0 HF2  running  on Red Hat Enterprise Linux Server release 6.6 . As per Unix admin , RHEL 6.6 is out of support so We 're planning to upgrade RHEL 6.10 or 7.x  so please let us know your recommendation and any known issue if any other customer has faced after RHEL upgrade.

Thanks,
Inderjeet Singh

**Closing Notes:**
<b>Please note that 10.2HF2 has already been reached EOL and is not supported.</b> On other notes, you have an option to purchase &quot;Extended Support&quot; so that you could get support for EOL versions. Please refer to the link below for EOL information on all products and specifically 10.2HF2:
<a href="https://network.informatica.com/docs/DOC-1618" target="_blank"><b><i>https://network.informatica.com/docs/DOC-1618</i></b></a>
Please email our renewal department at <a href="mailto:support_renewals@informatica.com" target="_blank">support_renewals@informatica.com</a> for more details.
<b>Informatica v10.5.1 is the latest version and we recommend upgrading to 10.5.1.</b>
<b>Note: </b>If you have already availed of extended support for PowerCenter 10.2HF2, please let us know so we can check the same internally.


---

# Workflow running longer

**Case Number:** 4279730

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-02-16

**Description:**
Hi Team,

We have one workflow w_UC4_LOAD_DIM_COMPANIES_ORA which run every day .We observed that this workflow is taking longer time than normal ..Today it run for 2 hour then abort it .
Attaching session logs and SAR report .

Same time we look at server IO wait was quite high 

Could you please help us troubleshoot.

Thanks,
Inderjeet Singh

**Closing Notes:**
As there is no XS for 10.2 for this account marking this case for soft closure for now. Please feel free to reopen the same once you get XS.

---

# Log4j - CVE-2021-44832:

**Case Number:** 4272579

**Priority:** P2

**Environment:** Unknown

**Created Date:** 2022-02-02

**Description:**
Hi Team,

Vulnerability (CVE-2021-44832) - Does it have impact on PowerCenter or IICS?

Thanks

**Closing Notes:**
We haven’t received any update from you regarding this case. Hence under the assumption that the issue is resolved, marking this case for closure. If you feel that this issue is still outstanding or have any concerns on the way the issue was addressed, please re-open this Case.
Informatica has not identified any additional specific workarounds or mitigations with respect to CVE-2021-44832. Please follow the General Security Recommendation for this vulnerability as well, as per the below KB:
<a href="https://knowledge.informatica.com/s/article/Log4J-remediation-for-PowerCenter" target="_blank">https://knowledge.informatica.com/s/article/Log4J-remediation-for-PowerCenter</a>
Powercenter v10.2 is not impacted due to this vulnerability. Hence you can ignore it.
Apart from that, there is no specific action item for CVE-2021-44832.
Informatica cloud and cloud-hosted software customers can refer to the following Knowledge Base article for the latest status updates:<a href="https://knowledge.informatica.com/s/article/Apache-Zero-Day-log4j-RCE-Vulnerability-updates-for-Informatica-Cloud-and-Cloud-Hosted-Software?language=en_US" target="_blank">https://knowledge.informatica.com/s/article/Apache-Zero-Day-log4j-RCE-Vulnerability-updates-for-Informatica-Cloud-and-Cloud-Hosted-Software?language=en_US</a>
<h1>
</h1>


---

# Please confirm if SocketAppender.class and JMSAppender.class (part of log4j-1.2.x) are used in PC 10.2.HF2

**Case Number:** 4259394

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-01-06

**Description:**
For Informatica PC (v10.2.HF2), we are using log4j-1.2.12.jar which are not impacted by the latest log4j vulnerabilities, but there are some existing vulnerabilities (CVE-2020-9488 and CVE-2021-4104) which impact the log4j-1.x version as well. So, as a mitigation strategy for our version of log4j-1.2.12.jar in Informatica PC v10.2.HF2, can we remove SocketAppender.class and JMSAppender.class files from the log4j-1.2.12.jar file without affecting the application functionality? Please advise, if Informatica PC application uses these two class files (SocketAppender.class and JMSAppender.class) in any way, shape or form.

**Closing Notes:**
JMSAppender is not being used in Informatica and for other vulnerability mentioned in the <a href="https://nvd.nist.gov/vuln/detail/CVE-2020-9488" target="_blank"><u>CVE-2020-9488</u></a><u> </u>is rated as low. So, Informatica will address only critical vulnerabilities.
Please find the below document for your reference.<a href="https://nvd.nist.gov/vuln/detail/CVE-2020-9488" target="_blank">https://nvd.nist.gov/vuln/detail/CVE-2020-9488</a>
Also, since your environment has already reached EOL support and we can see that you don&#39;t have extended support. As per the internal policies from Informatica, we are not allowed to support this further.
Please note that, 9.x, 10.0, 10.1. and 10.2.x has already been reached EOL and is not supported. On other notes, you have an option to purchase &quot;Extended Support&quot; so that you could get support for EOL versions.
After reaching EOL, we will not be able to troubleshoot any issue apart from upgrade queries. If you are not planning to upgrade, then you can consider purchasing Extended support for 10.2 to get support for the existing version.
Please email our renewal department at <a href="mailto:support_renewals@informatica.com" target="_blank">support_renewals@informatica.com</a> for more details.
Informatica v10.5.1 is the latest version and we recommend upgrading to 10.5.1


---

# Impact on PC and Informatica cloud with CVE-2021-45105 

**Case Number:** 4257051

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2022-01-03

**Description:**
Hi Team,

Do you see any impact on PC 10.2.0 HF2 and informatica cloud with  CVE-2021-45105 . if yes please share remediation  plan .

Thanks
Inderjeet Singh

**Closing Notes:**
The case is being marked for closure on today as the case was inactive for some days and with the assumption that the provided solution has addressed the issue.

---

# Impact on PC and Informatica cloud with CVE-2021-45105 

**Case Number:** 4254513

**Priority:** P3

**Environment:** UAT

**Created Date:** 2021-12-22

**Description:**
Hi Team,

Do you see any impact on PC 10.2.0 HF2 and informatica cloud with  CVE-2021-45105 . if yes please share remediation  plan .

Thanks
Inderjeet Singh

**Closing Notes:**
Please note that, PowerCenter 10.2 HF2 is not impacted due to any of these vulnerability, hence you can ignore it.
Kindly refer below KB articles for more details and further updates.
<a href="https://knowledge.informatica.com/s/article/Apache-Zero-Day-log4j-RCE-Vulnerability-Updates-for-Informatica-On-premises-Products" target="_blank">https://knowledge.informatica.com/s/article/Apache-Zero-Day-log4j-RCE-Vulnerability-Updates-for-Informatica-On-premises-Products</a> <a href="https://knowledge.informatica.com/s/article/Log4J-remediation-for-PowerCenter" target="_blank">https://knowledge.informatica.com/s/article/Log4J-remediation-for-PowerCenter</a>


---

# Reg impact of recent discovered "vulnerability in the Log4j logging framework" on our on-prem Informatica Power Center 10.2.HF2 version of application

**Case Number:** 4246771

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2021-12-10

**Description:**
Hi,

We recently went through the article - (https://www.wired.com/story/log4j-flaw-hacking-internet/) , which is doing the rounds on internet regarding the potential vulnerabilities that are discovered recently with log4j (open source Apache logging framework that developers use to keep a record of activity within an application) and the impact on the applications using this log4j framework. We have Informatica Power Center v10.2.HF2 installed on on-prem Linux server, and the underlying application services running on the server are using log4j framework. The question that we want to ask through this case is - Are we impacted by this vulnerability in any way? If yes, what are the steps that we need to take to mitigate the potential risks?

Thanks,
Vineet

**Closing Notes:**
We are marking this case for closure as there is no update from your end and below is our response to the impact of log4jPlease note that PowerCenter 10.2hf2 is not impacted due to this vulnerability, hence you can ignore it. Please refer to the below KB article:
<a href="https://knowledge.informatica.com/s/article/Apache-Zero-Day-log4j-RCE-Vulnerability-Updates-for-Informatica-On-premises-Products" target="_blank">https://knowledge.informatica.com/s/article/Apache-Zero-Day-log4j-RCE-Vulnerability-Updates-for-Informatica-On-premises-Products</a>
For PowerCenter:
<a href="https://knowledge.informatica.com/s/article/Log4J-remediation-for-PowerCenter" target="_blank">https://knowledge.informatica.com/s/article/Log4J-remediation-for-PowerCenter</a>


---

# Not able to create Alert in Operation Insight

**Case Number:** 4018500

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-11-19

**Description:**
Hi Team,

We are trying to create Alert for data integration task in Operation insight but its failing .
Could you please check this feature .Attach logs .

Thanks,
Inderjeet Singh

**Closing Notes:**
As discussed over the zoom I confirmed with the team of engineers responsible for Operational Insights, below is the answer.

&quot;Confirmed with the R&amp;D team that the license that allows the creation of custom alerts for the DIS will only be available in 2021.

Currently Pod4 customers will have this license enabled in the Org in Jan2021&quot;

So for Pod4 this function will be available in January.

Also, as discussed obver the call, we will proceed with the closure of the case.
 

---

# Sync up persistent variables from one environment to another.

**Case Number:** 4018493

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2020-10-27

**Description:**
After environment refresh(e.g. PROD to QA), Informatica jobs runs with persistent variables set in QA itself although source and Target has data from PROD. Is there any way to sync up persistent variables from one environment to another in Informatica PC.

**Closing Notes:**
Persistent values are part of session/mapping which will be stored in the Repository database. It is not a recommended approach to sync up only persistent values from one environment to another.

- You can try taking Repository backup from PROD and restore in QA for the same.
- Also, you can use the deployment if persisted values needs to be retained in workflow/session level. With deployment you create a deployment group and deploy that group with all the objects in it.
In this case you would have the workflow with all dependencies in deployment group and deploy it to target repository.

However, I would recommend taking a Repository backup and restore the same in the QA environment and access the persistent values.

---

