Key Takeaways
Issue: RestrictedAnonymousAccess policy in TeamsMeetingPolicy cannot be modified by admins due to a historical migration issue.
Root Cause: Assignments were made during a migration in 2019, affecting some tenants.
Solution: Admins can use batch policy assignments to reassign policies or wait for Microsoft to implement a fix.
Issue Summary
This article addresses the issue of users being assigned the RestrictedAnonymousAccess policy in TeamsMeetingPolicy, which cannot be modified by tenant admins. This problem stems from a migration issue during tenant provisioning in 2019. While the issue no longer affects new users, existing assignments may still need to be resolved.

Root Cause
During the migration of policy documents from the Settings Store to ACMS in 2019, some users were assigned the RestrictedAnonymousAccess policy. This issue only impacted TeamsMeetingPolicy and does not affect users created after January 2019. Additionally, some users may have custom policy assignments (e.g., RestrictedAnonymousAccess_BusinessEnterprise_Custom).

Audit Logs: These assignments will not appear in tenant audit logs as they were made over a year ago.
Resolution Steps
The steps to resolve this issue depend on the number of affected users:

For Tenants with < 100 Users
Use the admin portal to reassign policies.
Assign users a custom policy or the tenant global policy.
For Tenants with < 5,000 Users
Use single batch policy assignment.
Follow [Batch Policy Assignment Documentation](https://learn.microsoft.com/en-us/microsoftteams/batch-policy-assignment-edu#assign-a-policy-in-bulk) .
For Tenants with > 20,000 Users
Use multiple batch assignments to reassign policies.
Alternatively, wait for Microsoft to implement a fix (no ETA available).
PowerShell Commands
Identify Affected Users

Get-CsOnlineUser | Select-Object objectid, TeamsMeetingPolicy | Group-Object TeamsMeetingPolicy
Reassign Policies for Small Tenants (< 100 Users)

Get-CsOnlineUser | ? TeamsMeetingPolicy -eq "RestrictedAnonymousAccess" | Select-Object objectid | foreach {Grant-CsTeamsMeetingPolicy -Identity $_.ObjectId -PolicyName $null}
Batch Policy Assignment for Larger Tenants
Collect affected users:

$restrictedAnonymousUsers = @(Get-CsOnlineUser | ? TeamsMeetingPolicy -eq "RestrictedAnonymousAccess" | %{ $_.ObjectId })
Assign policies in batches (e.g., 1,000 users per batch):

New-CsBatchPolicyAssignmentOperation -PolicyType TeamsMeetingPolicy -PolicyName $null -Identity $restrictedAnonymousUsers[0..999] -OperationName "Batch unassign meeting policy"
Check operation status:

Get-CsBatchPolicyAssignmentOperation -OperationId <OperationId>
Ensure ErrorCount is 0 and OverallStatus is Completed.
Reference Links:
Batch Policy Assignment in Microsoft Teams
Summary: Provides detailed instructions on assigning policies in bulk for Microsoft Teams.
https://learn.microsoft.com/en-us/microsoftteams/batch-policy-assignment-edu#assign-a-policy-in-bulk 

Connect to Microsoft Teams PowerShell
Summary: Explains how to connect to Microsoft Teams PowerShell, a prerequisite for running commands.
https://learn.microsoft.com/en-us/powershell/module/teams/connect-microsoftteams?view=teams-ps 

Grant-CsTeamsMeetingPolicy
Summary: Documentation for the Grant-CsTeamsMeetingPolicy cmdlet, used to assign or modify Teams meeting policies.
https://learn.microsoft.com/en-us/powershell/module/teams/grant-csteamsmeetingpolicy?view=teams-ps 

Get-CsOnlineUser
Summary: Provides details on the Get-CsOnlineUser cmdlet, used to retrieve user information in Teams.
https://learn.microsoft.com/en-us/powershell/module/skype/get-csonlineuser?view=skype-ps 

New-CsBatchPolicyAssignmentOperation
Summary: Explains the batch policy assignment operation for managing large-scale policy changes.
https://learn.microsoft.com/en-us/powershell/module/teams/new-csbatchpolicyassignmentoperation?view=teams-ps 

Microsoft Teams Policies Overview
Summary: A general overview of Teams policies, including their purpose and management.
https://learn.microsoft.com/en-us/microsoftteams/teams-policies