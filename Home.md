## Welcome to the 0071-Get-AzAdvisorReportRbk wiki!

### Disclaimers

#### _Fictional Futuristic Stories_

_The example companies, organizations, products, domain names, e-mail addresses, logos, people, places, and events depicted herein are fictitious. No association with any real company, organization, product, domain name, e-mail address, logo, person, places, or events is intended or should be inferred. Adapted from source:  [Disclaimer: Use of Fictitious Names (microsoft.com)](https://support.microsoft.com/en-us/topic/disclaimer-use-of-fictitious-names-945e77c3-2b98-4f03-9ea4-c2447ae1cb81)_

## Get-Advisor Report Runbook

## Synopsis

After a recent internal audit of cost accounting and architectural review of cloud servics for one of Adatums major clients - Fabrikam, Adatum must develop and provide an automated way to generate advisor recommendations.
 
### Company Profiles

### Adatum

Adatum Arc (A.Datum) founded in 2025, is a small 25 employee company, and is a global and remote-only employer cloud architecture firm that specializes in Infrastructure-as-a-Service(IaaS) and Platform-as-a-Service(PaaS) automation solutions for manufacturing customers.

### Fabrikam

Fabrikam Universal Shipbuilding Federation, located in Osaka, Japan is a 1.2 million BTC (Bitcoin) shipbuilding company and one of Adatum’s corporate clients. 

### Challenge

The team at Fabrikam have been exporting advisor results manually from the portal, but these must be generated for each subscription and since they have such a large volume of subscriptions, which is over 100, mostly categorized by applications and environments, this activity has proved too cumbersome to even attempt with this approach.

###  Meet the Team 

The scrum master Emma Kraus assigns the project to her DevOps Engineer Akiko Ishikawa, who must plan, develop and test the soluition fist in Adatum's development tenant before documenting and guiding the Fabrikam through the initial setup and delivery process.

### Project 0071-Get-AzAdvisorReportRbk

### Target State
[[https://github.com/autocloudarc/0071-Get-AzAdvisorReportRbk/blob/main/images/Get-AzAdvisorReportRbk.png|alt=advisor]]
_Figure 01: Deployment Diagram_

## Process

_NOTE: The numbers below represent the sequence numbers shown in the diagram above_

To prepare for the initial iteration review with Fabrikam, Akiko completes the script and documents the process as listed below:

01: Install VS Code if required, or use existing integrated development environment.

02: Install or update Git. This is for cloneing the public GitHub repo which contains this solution.

03: This PowerShell runbook uses the PowerShell Core (version 7+) powershell engine.

04: If you have an existing GitHub account, you can first fork the repo before cloning it locally.

05: Clone the repo to your local workstation

06: Customize the parameter block with any specific values such as subscription name, or tenant id, etc.

07: An automation account will be required to execute the runbook. Add the module assets; Az and AzApiCall.

08: The runbooks in this automation account will run under the context of a system assigned managed identity
- [ ] Create the system assigned managed identity for the automation account
- [ ] Grant this identity the reader role at the target management group, i.e. **mgr-01** in this example.

09: Create a storage account (for convenience, consider using the same resource group)
- [ ] Create a container named reports for the CSV reports that will be generated
- [ ] Create a container named transcripts that will host a copy of the runbook transcripts

10: Create a logic app with the following actions
- [ ] When a blob is added or modified (check using an hourly schedule)
- [ ] Get the blob content 
- [ ] Send an email (to a specified recipient) with the blob content as an attachment

11: Upload the runbook Get-AzAvisorReportRbk.ps1 to the automation account.
- [ ] Edit the runbook if necessary
- [ ] Test the runbook until it satisfy the reuqirements, otherwise troubleshoot it
- [ ] Publish the runbook when testing is completed successfully

12: Schedule the runbook for a desired frequency

13: The runbook will execute at the management group scope specified as the $managementGroupId parameter **mgr-01**

14: A copy of the transcript and CSV report will be copied to the storage account containers transcripts and reports 
respectively.

15: An email will be sent to the designated recipient specified in the logic app action with the latest report attached.

12: The runbook executes again based on the schedule specified in the automation account.

## Summary

The demonstration based on this outline of activities along with the deployment diagram as a visual aid, was effective in guiding the demonstration and the Fabrikam Cloud Solutions Architect, Ito made arrangements with the Adatum Client Success Manager Nicole Thomas, to have Akiko scheduled later in the month to guide Fabrika through the deployment. Ito also asked if the reporting can include a PowerBI report as well, but Emma suggested thats a feature that they will have to consdider for the next iteration or program increment.