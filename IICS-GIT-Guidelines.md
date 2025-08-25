IICS GIT GUIDELINES

## Project Creation

Project name should use all lower-case kebab casing & should be of the following structure (wherever possible):-

[Source]-[SourceObject]-[Target]-[TargetObject]-[Action]

For e.g:-

lusf-asset-ukgsf-cpds-upsert

oracle-servicecontracts-ukgsf-contractlineitems-upsert

Else the name should be such that one can easily identify the integration.

For e.g.: -

d365-tm1-integration

ukgsf-lusf-account-sync

pluralsight-cornerstone-integration

dimensions-openair-timeoff-sync

Source/Target system names: -

The parent Taskflow/Process should be at project level inside the project & the dependent components should be inside folders in the project. This would help anyone identify the root/starting point of the integration as soon as one opens a project.

For e.g:-

Folders could be created based on user discretion & integration requirements. It doesn’t have to always be cdi-components & cai-components.

For e.g.: -

Folder names should use lower case kebab casing.

Example:
 account-balances-sch

## Repo Creation

Repos should be created with the same name as the project

Once a repo is created, 5 branches should be created inside it:-

main (created by default)

dev

qa

uat

pepm

A repo could have the following folders besides the “Explore” folder from IICS:-

DatabaseScripts

DDLs

DMLs

Views

StoredProcedures

ParameterFiles

UnixScripts

ConfigFiles

We should create only the folders which have components related to that integration. 

Example:

If an integration does not have any UnixScripts being used, we don’t have to create that folder in the repository.

Database Scripts should follow the following structure: -

[Database]_[Schema]_[TableName].sql

Example:
 iHUB_SRCSTG_JIRA_SERVICE_REQUEST_PRODUCT.sql

Database Scripts should be correctly placed into the respective subfolders: -

DDLs

DMLs

Views

StoredProcedures

Parameter Files – Update all entries for mappings which refer to specific project folders to the new project folder names

For example:

Change from:

[Integration].[Products].[mct_Product_Integration_EmailList]

$$emailToList=bey.calderon@ukg.com

$$emailCcList=ravinder.r.singh@ukg.com, vinay.hans@ukg.com

To:

[oracle-d365-product-integration].[oracle-ihub-staging].[mct_Product_Integration_EmailList]

$$emailToList=bey.calderon@ukg.com

$$emailCcList=ravinder.r.singh@ukg.com, vinay.hans@ukg.com

Any common component, be it any DataBaseScript, ParameterFile, UnixScript or Config File, should be placed in eai-common repository

For e.g:-

## Linking a Project to a Repo

While linking  the project to a repo, use the URL from the browser search bar, instead of the “Clone Repository” URL.

The “Clone Repository” URL can also link the repo. However, when one clicks on the Repo URL from IICS, the repository doesn’t open & the page appears blank.

For e.g:-

- Use this :-

Not this:-

## Pull Requests

- Pull Request names should start with Target Environment. For e.g:-

QA: Change in Error Strategy

UAT: BUG 12345

MAIN: PROD VERSION

This would enable us to see in which environments the code has been deployed to before the branch we’re on. 

Example:

The screenshot below tells me that the code was merged with QA, then UAT & then PROD.

No need to use underscores or dates in the PR name.

- PR names should reflect your change in that PR. You could provide more details about the change in the PR description.

Example:

QA: BUG-12345 Fix

QA: Added Another Target

QA: Optimized Source Query

It should not be: -

QA: Check-in

QA: Code Change

QA: Second Pull

- PR names should be the same for different branches, for the same change.

For example: If we’re taking a fix for Bug-12345 to the higher environments,

The PRs should look like the following:

QA: BUG-12345 Fix

UAT: BUG-12345 Fix

PEPM: BUG-12345 Fix

PROD: BUG-12345 Fix

The PR name for the same change should not be different for different branches:

QA: BUG-12345 Fix

UAT: First Pull

PEPM: Deploy

PROD: Prod Version

If we follow the above standards, it’ll make it super easy to track the changes & deployment paths the code went through, as you can see in this example below.

- When you complete your PR, make sure the Post completion options are unchecked.

Note:- “Delete [source branch] from Merging” checkbox is checked when you create your first PR in a repo. Once you uncheck it, it remains unchecked by default.

We can recover deleted branches. But in case you create a new branch with the same name before recovering it, the previous branch can't be recovered.

## Check-in/Check-out

- Use the following guidelines when you check in and check out assets:

- When you rename or move an asset, check out the asset's first-level dependent assets and include them in the same check-in.

For example, if you want to rename a mapping that a mapping task uses, and the mapping task is used in a taskflow, check out the mapping and the mapping task. You don't need to check out the taskflow. After you rename the mapping, check in the mapping and the mapping task in one check-in action.

- Enter comments when you check in assets.

- When you check in assets, you might enter a release tag name in the Summary field and enter more descriptive comments in the Description field. When you do this, the Git Summary field in Informatica Intelligent Cloud Services shows the release tag that is associated with the asset.

- When you check in multiple assets at one time, limit the number of assets to 1000 or fewer.

- Checking in more than 1000 assets at one time can degrade performance between Informatica Intelligent Cloud Services and the Git repository service.

Source:-

## Managing dependencies

- Use the following guidelines to manage assets with dependencies:

- Create connections and runtime environments before you pull assets from the repository.

- When required connections and runtime environments exist in the target organization, you can run tasks immediately after you pull them from the repository.

- Ensure that reusable assets such as mappings and components are present in the repository before you use them.

Informatica Intelligent Cloud Services does not allow you to save an asset such as a mapping task when the dependent mapping does not exist in the organization.

Source:-

## Migrating an Integration involving CAI Processes & Connections

The first step in the migration is importing our code from PROD to DEV.

During this import, IICS expects the relevant Connections to be present in the same project we're importing into.

This means we cannot directly import CAI Processes into the new project (e.g., project-abc) because IICS will throw an error as the Connections folder is missing in the new project-abc.

As a workaround, we would need to:

Import CAI Processes into the existing Integrations project in DEV.

Then move those processes to the new project.

Even after moving, the connection references will continue to point to Integrations/Connections.

If there are CDI components being called from CAI Processes, we should do the same activity explained above. This will make sure that all the references to any asset location gets automatically updated to point to the new projects.

Note: The above steps are required only once and only in DEV.
Once done, we can PULL the code to higher environments without needing to adjust connection references, as the metadata in DEV will already be pointing to the connections in Integrations/Connections, which already exists in all the environments.

## GIT Migration Path

Successful testing in Dev -> PR DEV to QA -> Deploy to QA ->

Successful testing in QA -> PR QA to UAT -> Deploy to UAT ->

And/Or Successful testing in UAT-> PR UAT to MAIN-> Deploy to MAIN

Successful testing in UAT-> PR UAT to PEPM-> Deploy to PEPM

## Pre-Migration Checklist

- Ensure that we MOVE the CAI Processes & Advanced TF to the new project before PULLing in the higher environment. This is to ensure that the API names & URL are not changed. The move instructions can be given as Pre-Release Instructions.

- Check if there’s any impact on the Parameter File. Many Parameter files have mappings location which would need to be changed when we move the new project.

- Check if there’s any impact on any Script being used in the Integration due to migration to the new project.

- Check if there are any incremental date parameters that are updated with every run. We would need to take the last value from the old MCTs & Update them on the MCTs in the new project.

- Check if there’s any shared IICS asset (like a common process/mapping) that is being used by multiple integrations. We might need to rethink the strategy if the other integrations are not in

- Check if there are any incremental sequence generator values that are updated with every run. We would need to take the last value from the old one & Update them on the applicable assets in the new project.

## IICS GIT Workflow Diagram

## PR Checklist

- Check if the PR name starts with the Target Environment. For e.g.: -

QA: Source Query change

Source Query Change

- Check the PR’s source & target branch. For e.g.: -

dev to qa

dev to uat

dev to main

- Check all the changes in the PR and provide comments for anything that doesn’t seem right.

- Check the naming standards for all the components in the PR, such as folder names, DDL names, etc.

- Check that the PR doesn’t contain any files with sensitive information such as client Id, Client secret, Private Key files, etc.

## Deployment Steps

Once the project & connections are created or already exists in the higher environment, below steps can be followed for deployments:

The integration team will provide the commit hash & commit message for the project that needs to be pulled into the higher environment (as shown above).

The platform team would need to go to that project in the higher environment, click on options & click Pull.

The PULL screen would look something like the below screenshot. You would need to select the Pull Method & a Commit Hash (both of which would be provided by the integrations team) & hit Next.

- Pull Method:-

If we select Pull All Assets, all assets in that project would be shown on the next screen.

If we select Only pull modified assets, only the assets modified in the current commit will be shown on the next screen.

Note : - If you select Only pull modified assets, you won’t have the option to select the components out of the modified components. If you want to pull a particular component, you need to select the Pull Method as Pull All Assets & select the required component.

The next screen is exactly like the Import screen. It will show the Assets being pulled, Settings for In-Out Parameters, Connections etc.

If everything looks good, you just hit PULL & that’s it. The code will be pulled/deployed.