# File Ingestion error

**Case Number:** 4805566

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2025-03-24

**Description:**
I have a unix script that encrypts the files and am using the file Ingestion task to transfer the files to external system. 

File Ingestion task name: FI_SIEVO_SFTP

The file ingestion is working fine but sometimes failing with this error, attached the File ingestion log file, actual source file which has just 1 record and encrypted file which is failed to transfer.


 ERROR     com.didisoft.pgp.exceptions.NonPGPDataException: Unknown message format: null

**Closing Notes:**
<ul><li>Enabled the Curve Kex Algorithm to change the underlying library for establishing a successful SFTP connection.</li><li>Verified and updated permissions on source files and directories, granting full write access to all users and groups, which resolved archiving issues.</li><li>The customer confirmed that after these changes, file ingestion worked as expected.</li></ul>

---

# pgp encryption to SFTP the files using Data Ingestion

**Case Number:** 4802004

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2025-03-17

**Description:**
Hi,
We have multiple external systems that requires encryption. we want to setup a separate encryption for each application,  I think we already have one encryption key, it's not allowing me to create another, please advise how to create multiple encryption keys.



[rajasekharraju@dap-infocloud1 25.5.1]$ ./pgp_cli.sh -c createKeyRing
2025-03-17 14:44:13,966 INFO  messages.DXMessageProvider - Default system locale: English (United States)
2025-03-17 14:44:14,113 INFO  clitool.PGPCommandRunner - Create Key Ring.
2025-03-17 14:44:14,117 ERROR pgp.CreatePGPKeyRingAction - Specified public key ring '../data/pubring.pkr' already exists. Please specify a non-existent file.
2025-03-17 14:44:14,117 ERROR pgp.CreatePGPKeyRingAction - Specified secret key ring '../data/secring.skr' already exists. Please specify a non-existent file.
2025-03-17 14:44:14,117 ERROR clitool.PGPCommandRunner - Key ring creation failed.
[rajasekharraju@dap-infocloud1 25.5.1]$ ./pgp_cli.sh -c createKeyRing /infa1/infaagent/apps/MassIngestionRuntime/data/sievo
2025-03-17 14:45:42,268 INFO  messages.DXMessageProvider - Default system locale: English (United States)
2025-03-17 14:45:42,404 INFO  clitool.PGPCommandRunner - Create Key Ring.
2025-03-17 14:45:42,407 ERROR pgp.CreatePGPKeyRingAction - Specified public key ring '../data/pubring.pkr' already exists. Please specify a non-existent file.
2025-03-17 14:45:42,407 ERROR pgp.CreatePGPKeyRingAction - Specified secret key ring '../data/secring.skr' already exists. Please specify a non-existent file.
2025-03-17 14:45:42,407 ERROR clitool.PGPCommandRunner - Key ring creation failed.

**Closing Notes:**
<ul><li>It was advised to use a different command <code>pgp_cli.sh -c createKeyPair</code> to generate separate keys for each agent.</li><li>The customer was guided on how to create unique keys on both agents by specifying distinct names.</li><li>The external team provided encryption keys, resolving the customer&#39;s requirement without needing further assistance from iics.</li></ul>

---

# IICS_Mass_Ingestion_File_Encryption_encoding

**Case Number:** 4781096

**Priority:** P3

**Environment:** Unknown

**Created Date:** 2025-02-04

**Description:**
How to enable file encoding property while encrypting the files via IICS Mass ingestion?

**Closing Notes:**
<h2>Problem Statement:</h2>
The customer wanted to know how to enable file encoding property while encrypting files via IICS Mass Ingestion. Specifically, they were looking for a way to create and send UTF-8 encoded encrypted files.
<h2>Resolution:</h2>
<ul><li>It was clarified that there is no option in IICS Mass Ingestion to enable file encoding while encrypting the files. The encryption process changes the content into binary data, which does not follow typical text encoding formats like UTF-8 or ANSI.</li><li>To ensure an encrypted file is in UTF-8 format, it was advised to convert the file to UTF-8 before encryption.</li><li>When decrypted, the original encoding of the file (such as UTF-8) will be restored.</li></ul>

---

# Advanced SFTP V2 Connector

**Case Number:** 4733248

**Priority:** P3

**Environment:** PROD

**Created Date:** 2024-10-14

**Description:**
Hi Team

Not able to use SFTP connector and it says license expired. Can you please enable this if it is included in our License plan,

Thanks

**Closing Notes:**
<h2>Problem Statement:</h2>The customer was unable to use the Advanced SFTP V2 Connector due to a license expiration error. Additionally, the connector type was not showing up in the dropdown menu when attempting to create a new connection in Data Integration.<h2>Root Cause:</h2>The Mass Ingestion license required for enabling File Ingestion tasks, which is necessary for using the Advanced SFTP V2 Connector, is not included in the customer&#39;s current license plan.<h2>Resolution:</h2><ul><li>It was advised to enable the Advanced SFTP V2 connector by navigating to Administrator -&gt; Runtime Environments -&gt; Hover over Kronos IICS Agent and choose enable or disable Services, connectors -&gt; Enable Advanced SFTP V2.</li><li>The customer confirmed that they followed this approach but still faced issues (it is expected).</li><li>Advanced SFTP V2 connections will not be shown in the Data Integration mappings, this is the designed behavior.</li><li>It was clarified that using the connections with Advanced SFTP V2 requires a File Ingestion task.</li><li>The customer needs to contact their sales representative to include the Mass Ingestion license in their package for enabling File Ingestion tasks.</li></ul><h2>References:</h2><ul><li><a href="https://docs.informatica.com/integration-cloud/data-ingestion-and-replication/current-version/file-ingestion-and-replication/file-ingestion-and-replication.html" target="_blank">https://docs.informatica.com/integration-cloud/data-ingestion-and-replication/current-version/file-ingestion-and-replication/file-ingestion-and-replication.html</a></li><li><a href="https://docs.informatica.com/integration-cloud/b2b-gateway/current-version/advanced-sftp-v2-connector/introduction-to-advanced-sftp-v2-connector/advanced-sftp-v2-connector-overview.html" target="_blank">https://docs.informatica.com/integration-cloud/b2b-gateway/current-version/advanced-sftp-v2-connector/introduction-to-advanced-sftp-v2-connector/advanced-sftp-v2-connector-overview.html</a></li></ul>

---

