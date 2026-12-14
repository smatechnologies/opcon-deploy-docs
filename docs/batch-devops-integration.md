---
title: DevOps integration
description: "Use the Devops.SMAOpConDeployClient.exe to export schedule and script definitions from OpCon and deploy them through DevOps release pipelines or directly from a repository branch."
tags:
  - Reference
  - Automation Engineer
  - System Configuration
---

# DevOps integration

**Theme:** Build  
**Who Is It For?** Automation Engineer

The Devops.SMAOpConDeployClient.exe provides integration possibilities with the Azure DevOps environment.

The concept is to create schedules and scripts within an OpCon system, export these created definitions (schedule and script version) and store them in a DevOps repository. 
These definitions can then be deployed to OpCon systems through Release Pipelines, or directly from a branch in a repository using Deploy.

![DevOps Extraction Process](../static/img/devops-extraction-process.png)

The extraction part of the integration is to export the schedule and script definitions from the development OpCon system and store them in a branch of a local DevOps repository. During this process, the extracted information is first saved into the Deploy repository, creating new versions of the schedule and script. If the schedule does not exist in Deploy repository, a new schedule definition is created. If the script does not exist, the script is inserted into the Deploy repository and all the script versions stored.

The schedule information is then written out into a file and the name of the file consists of the schedule name and a .json extension. The script version is written out into a file and the name of the file consists of the script name.

These files can then be included in a new branch of a local repository, committed and pushed up to the main DevOps repository where a 'pull-request' can be created to merge the new definition into the production branch.

![DevOps Deploy Process](../static/img/devops-deploy-process.png)

The deployment process uses Deploy to 'push' the definitions to the target system. During this process, the definitions are stored in the Deploy repository as new versions of existing schedules and scripts before they are sent to the target system. If a release tag is provided, the tag will be included in the description field of the Deploy records as well as the deployment information of the schedule and the description of the script version. The current DevOps release version is then visible on the OpCon system.

The schedule and script definitions are generated as artifacts during the release build process and can then be deployed to the required target OpCon system within a release pipeline. The release pipeline includes a trigger mechanism which consists of submitting a JOB ADD request to an OpCon system. The JOB ADD request is passed to the OpCon system through the OpCon REST-API passing parameters as instance properties. The JOB ADD request runs the Devops.SMAOpConDeployClient.exe program using the arguments, which defines the target OpCon system, the filename, an object type (SCHEDULE or SCRIPT) and optionally a release tag.

It is also possible to push a schedule or script definition from a repository branch to a target OpCon system. The Devops.SMAOpConDeployClient.exe program uses the DevOps REST-API to access the repository information (through the DevopsService), retrieves the schedule or script blob item, creates a temporary file and then completes the deployment process.

When deploying a script version, the script information must exist in the Deploy repository.

DevOps integration provides the following capabilities.

* Export a specific schedule from an OpCon System to a file, which can then be saved in the DevOps repository
* Export a specific script version from an OpCon System to a file, which can then be saved in the DevOps repository
* Deploy an artifact (schedule or script) provided as a file during a release pipeline process
* Deploy a schedule definition from a specific DevOps repository / branch
* Deploy a script definition from a specific DevOps repository / branch
 
DevOps integration is performed using a command-line interface (CLI). 

Devops.SMAOpConDeployClient.exe supports the following arguments:

**-a**

* Required argument that indicates the action to perform
    * DEPLOY   Deploy an artifact (schedule or script) to a target OpCon system
    * EXPORT   Export a schedule or a script version from a source OpCon system into files
    * REPO     Deploy a definition (schedule or script) from a repository branch to a target OpCon system

**-b**

* Optional argument required for REPO action. Defines the DevOps branch to retrieve schedule or script definition from (i.e `Azure Devops <organization>/<project>/Repos/Files/<repository>/<branch>`)

**-d**
    
* Optional argument that defines a description for the comment field
    * For a script DEPLOY or REPO action, the description defaults to `DevOps` when the argument is omitted

**-di**	

* Optional argument required for EXPORT action. Indicates the directory where the extracted definition will be placed

**-e**
   
* Optional argument for schedule DEPLOY action. It defines an environment transformation rule, which can be used to create a unique instance of the schedule in the target system

**-f**	

* Optional argument required for DEPLOY action. Indicates the full filename of the artifact to be deployed

**-i**

* Optional argument. The value is accepted, but no action uses it

**-ip**	

* Optional argument required for REPO action. Defines the path of the folder within the branch that contains the item to retrieve
    * The value is combined with the -tn value to locate the item. For example, `src/schedules` and `SCH001.json` locate `src/schedules/SCH001.json`

**-o**	

* Required argument that defines the OpCon system that the object must be extracted from or deployed to. The value is the name of a server definition in the Deploy database

**-p**	

* Required argument that consists of the password of the user that is defined in the -u argument
    * The password must be encrypted using the encryption tool provided by Enterprise Manager

**-pj**	

* Optional argument required for REPO action. Defines the name of the project that contains the repository that contains the workflow definition (i.e `Azure Devops <organization>/<project>/<repository>`)

**-r**	

* Optional argument required for REPO action. Defines the name of the repository that contains the workflow definition (i.e `Azure Devops <organization>/<project>/Repos/Files/<repository>`)


**-t**	

* Required argument that indicates the object type associated with the action
    * SCHEDULE
    * SCRIPT
	
**-tn**	

* Required argument that indicates the name of the schedule or script associated with the action
    * schedule EXPORT       Name of the schedule to export. The value is used to create the filename along with a .json extension
    * script EXPORT         Name of the script to export. The value is used to create the filename
    * schedule DEPLOY       Name of the schedule to deploy
    * schedule REPO         File name of the item in the folder defined by the -ip argument (for example, `SCH001.json`). The schedule name is read from the definition in the file
    * script DEPLOY         Name of the script to deploy. The script must exist in the Deploy repository
    * script REPO           Name of the script to deploy. The value is also the file name of the item in the folder defined by the -ip argument, so the file name must match the script name. The script must exist in the Deploy repository

**-tr**	

* Optional argument for schedule DEPLOY and REPO actions. Defines any deployment level transformation rules to be included in the deployment
    * The value consists of the record IDs separated by commas (e.g., 5,10,15)

**-u**	

* Required argument that defines the user that will perform the action
* It must be a registered user in the Deploy repository
* During the deploy process, a check is made to determine if the user has the appropriate role to access the server defined in the -o argument

**-v**	

* Optional argument required for script EXPORT action. Defines the version of the script to export

**-iss**	

* Optional argument for schedule EXPORT action. Extracts all sub-schedules associated with the named schedule and creates a single definition file containing all schedule definitions

**-noi**	

* Optional argument for schedule and script EXPORT action. When present does not insert the exported definition into the Deploy database

## REPO action configuration

The REPO action retrieves definitions from Azure DevOps Services at `https://dev.azure.com`. The address is not configurable.

The REPO action requires the following settings in the Deploy client config.ini file. For the file location and the other settings, refer to [Deploy client configuration](installation#deploy-client-configuration).

| Setting | Description |
|---|---|
| `devOpsOrganization` | The name of the Azure DevOps organization. This is the `<organization>` portion of `https://dev.azure.com/<organization>` |
| `devOpsToken` | The Personal Access Token (PAT) of an Azure DevOps user who is allowed to read the repository. Enter the token as issued by Azure DevOps. Unlike the `-p` argument, the token is not encrypted with the Enterprise Manager encryption tool |

The REPO action locates the item to deploy from the following values.

| Azure DevOps element | Defined by |
|---|---|
| Organization | `devOpsOrganization` setting in config.ini |
| Project | `-pj` argument |
| Repository | `-r` argument |
| Branch | `-b` argument |
| Item path | `-ip` argument, followed by `/` and the `-tn` argument |

## Examples

```
C:\test\Deploy\Client\Devops.SMAOpConDeployClient.exe -a "EXPORT" -t "SCHEDULE" -tn "SCH001" -o "OPCONDEV" -di "c:\test\data" -u admin -p lBsC5ohnSf2P7/Ku81FiGw==
```
In the above example, schedule SCH001 is extracted from OpCon system OPCONDEV, inserted into the Deploy repository and written into file c:\test\data\SCH001.json. For schedule definitions, the .json extension is added to the schedule name.

```
C:\test\Deploy\Client\Devops.SMAOpConDeployClient.exe -a "EXPORT" -t "SCRIPT" -tn "scripta" -v 5 -o "OPCONDEV" -di "c:\test\data" -u admin -p lBsC5ohnSf2P7/Ku81FiGw==
``` 
In the above example, version 5 of script scripta is extracted from OpCon system OPCONDEV, inserted into the Deploy repository (if script record not found, a script record is created) and written into file c:\test\data\scripta. 

```
C:\test\Deploy\Client\Devops.SMAOpConDeployClient.exe -a "DEPLOY" -t "SCHEDULE" -tn "SCH001" -f "c:\test\data\SCH001.json" -o "OPCONTST" -d "REL 22.0.1" -u admin -p lBsC5ohnSf2P7/Ku81FiGw==
```
In the above example, the schedule definition in the file c:\test\data\SCH001.json is deployed to the OpCon System OPCONTST. Before deploying the schedule to the OpCon system OPCONTST, the schedule definition is first saved in the Deploy repository and the description "REL 22.0.1" is inserted as a comment. When deploying the schedule definition, the comment "REL 22.0.1" is attached to the Deployment record as well as the Deployment Information of the schedule.

```
C:\test\Deploy\Client\Devops.SMAOpConDeployClient.exe -a "DEPLOY" -t "SCRIPT" -tn "scripta" -f "c:\test\data\scripta" -o "OPCONTST" -d "REL 22.0.1" -u admin -p lBsC5ohnSf2P7/Ku81FiGw==
```
In the above example, the script definition in the file c:\test\data\scripta is deployed to the OpCon System OPCONTST as a new version of script scripta. This means that a script definition for scripta must exist in the Deploy environment.
Before deploying the script version to the OpCon system OPCONTST, the script version is first saved in the Deploy repository and the description "REL 22.0.1" is inserted as a comment.  

```
C:\test\Deploy\Client\Devops.SMAOpConDeployClient.exe -a "REPO" -t "SCHEDULE" -tn "SCH001.json" -pj "TSG" -r "SCHEDULE_DEF" -b "develop" -ip "src/schedules" -o "OPCONTST" -d "DEVTEST 1.0" -u admin -p lBsC5ohnSf2P7/Ku81FiGw==
``` 
In the above example, the schedule definition in the file SCH001.json in the /src/schedules location of the develop branch of the SCHEDULE_DEF repository in the TSG project is deployed to the OpCon System OPCONTST. Before deploying the schedule to the OpCon system OPCONTST,
the schedule definition is first saved in the Deploy repository and the description "DEVTEST 1.0" is inserted as a comment. When deploying the schedule definition, the comment "DEVTEST 1.0" is attached to the Deployment record as well as the Deployment Information of the schedule. The REPO action requires the settings described in [REPO action configuration](#repo-action-configuration).

```
C:\test\Deploy\Client\Devops.SMAOpConDeployClient.exe -a "REPO" -t "SCRIPT" -tn "scripta" -pj "TSG" -r "SCHEDULE_DEF" -b "develop" -ip "src/scripts" -o "OPCONTST" -d "DEVTEST 1.0" -u admin -p lBsC5ohnSf2P7/Ku81FiGw==
``` 
In the above example, the script definition in the file scripta in the /src/scripts location of the develop branch of the SCHEDULE_DEF repository in the TSG project is deployed to the OpCon System OPCONTST as new script version for scripta. Before deploying the script version to the OpCon system OPCONTST, the definition is first saved in the Deploy repository as a new script version for the script scripta. The description "DEVTEST 1.0" is inserted as a comment. The REPO action requires the settings described in [REPO action configuration](#repo-action-configuration).

## Exit codes

Devops.SMAOpConDeployClient.exe returns one of the following exit codes. Use the exit code to determine the result of a pipeline step.

| Exit code | Meaning |
|---|---|
| 0 | The action completed successfully |
| 1 | The action failed. This code is returned for a missing or invalid argument, a failed user login, an item that cannot be retrieved from the repository, and a failed save or deployment |
| 3 | The config.ini file could not be read |
| 6 | Logging could not be initialized |

## Exception handling

| Error or symptom | Meaning | How to fix it |
|---|---|---|
| `Missing arguments for REPO ACTION request` | The `-r`, `-pj`, `-b`, or `-ip` argument was not supplied. The message names the missing argument | Supply all four arguments with the REPO action |
| `The item (...) could not be found in the repository (...) in Branch (...)` | Azure DevOps reported that the item was not found | Verify the `-pj`, `-r`, and `-b` values, and verify that the `-ip` and `-tn` values combine to the path of an item that exists in the branch |
| `Step Completion Code (200) does not match return code (...)` | Azure DevOps returned a response other than success or not found. The return code in the message is the HTTP status code that Azure DevOps returned | Verify the `devOpsOrganization` and `devOpsToken` settings in config.ini, and verify that the token is valid and allowed to read the repository |
| `Schedule export failed` or `Script export failed` | The EXPORT action could not extract the schedule or script from the OpCon system defined in `-o`, or could not save it. The message includes the reason | Confirm that the name in `-tn` exists on the source OpCon system and, for a script, that the version in `-v` exists |
| `Script deploy failed` | A script DEPLOY or REPO action could not complete. The message includes the reason. One cause is that the script named in `-tn` does not exist in the Deploy repository | Confirm that the script exists in the Deploy repository before deploying a new version of it |

## Key terms

**EXPORT action** — the `Devops.SMAOpConDeployClient.exe` action that extracts a schedule or script version from a source OpCon system, saves it into the Deploy repository, and writes it to a file in the specified directory so it can be committed to a DevOps repository branch.

**DEPLOY action** — the `Devops.SMAOpConDeployClient.exe` action that reads a schedule or script artifact file produced during a release pipeline build, saves it as a new version in the Deploy repository, and then deploys it to the specified target OpCon system; an optional release tag can be recorded in the deployment record and schedule documentation.

**REPO action** — the `Devops.SMAOpConDeployClient.exe` action that retrieves a schedule or script definition directly from a specified branch and path in an Azure DevOps repository using the Azure DevOps REST API, saves it as a new version in the Deploy repository, and deploys it to the target OpCon system.

**Related topics:**

- [Batch processing](batch-processing)
- [Batch file integration](batch-file-integration)
