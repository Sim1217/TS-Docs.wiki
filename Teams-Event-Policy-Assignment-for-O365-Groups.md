Issue Summary:
Administrators may face challenges assigning Teams Event Policies to O365 Groups due to limitations in PowerShell cmdlets, such as Get-CsOnlineUser, which does not display group policy assignments. This article provides solutions to ensure effective policy assignment and verification.

Root Cause:
The Get-CsOnlineUser cmdlet only shows direct policy assignments and does not account for group policy assignments. This behavior is by design.
Effective policy visibility requires the use of the Get-CsUserPolicyAssignment cmdlet.
Resolution Steps:
Assigning Teams Event Policy to O365 Groups
Use the Grant-Cs*Policy -Group cmdlet (preferred).
Alternatively, use the New-CsGroupPolicyAssignment cmdlet.
Refer to the official documentation for detailed usage:

[Grant-CsTeamsEventsPolicy](https://learn.microsoft.com/en-us/powershell/module/teams/grant-csteamseventspolicy?view=teams-ps) 
[New-CsGroupPolicyAssignment](https://learn.microsoft.com/en-us/powershell/module/teams/new-csgrouppolicyassignment?view=teams-ps) 
Verifying Policy Assignment
To verify the policy assignment for specific users, use the following cmdlet:


Get-CsUserPolicyAssignment -Identity <UserIdentity> -PolicyType <PolicyType> | Select-ExpandProperty PolicySource
Refer to the official documentation for more details:

[Get-CsUserPolicyAssignment](https://learn.microsoft.com/en-us/powershell/module/teams/get-csuserpolicyassignment?view=teams-ps) 
Investigation Guidance:
Ensure the Teams PowerShell module is updated to the latest version.
Use Get-CsUserPolicyAssignment to confirm effective policies for individual users.
Prefer Grant-Cs*Policy -Group for reliability and support.
Check the official documentation for any updates or changes to cmdlet behavior.