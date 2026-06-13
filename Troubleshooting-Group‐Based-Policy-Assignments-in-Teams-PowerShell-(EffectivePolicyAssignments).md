ssue Description
When using the Get-CsOnlineUser cmdlet, policies applied via groups may appear as blank or show no value. This issue arises because group-based policy assignments are not directly visible in the cmdlet's output.

Changes in Teams PowerShell Module 7.1.1 and Later
With Teams PowerShell Module version 7.1.1 Preview and later, the EffectivePolicyAssignments attribute has been added to the Get-CsOnlineUser cmdlet. This attribute provides detailed information about a user's effective policy assignments, including:

PolicyType: Specifies the type of policy assigned (e.g., TeamsMeetingPolicy, TeamsCallingPolicy).
PolicyAssignment: Includes the following details:
DisplayName: The display name of the assigned policy.
AssignmentType: Indicates whether the policy is direct or group-based.
PolicyId: The unique identifier of the policy (not currently supported).
GroupId: The group identifier, if applicable.
Prerequisites
Ensure you have Teams PowerShell Module version 7.1.1 Preview or later installed. To update, run:

Install-Module -Name PowerShellGet -Force -AllowClobber
Install-Module -Name MicrosoftTeams -Force -AllowClobber
Administrative permissions to run PowerShell cmdlets.
Troubleshooting Steps
Verify Policies with Get-CsOnlineUser:
Run the following command to check the effective policy assignments:


Get-CsOnlineUser -Identity "<UserPrincipalName>"
Look for the EffectivePolicyAssignments attribute in the output.
image.png
image.png

Check Group-Based Policies with Get-CsUserPolicyAssignment:
Use this cmdlet to verify policies applied via groups:


Get-CsUserPolicyAssignment -Identity "<UserPrincipalName>"
Compare Outputs:

If Get-CsOnlineUser shows blank values, refer to the Get-CsUserPolicyAssignment output to identify group-based assignments.
Verify whether the policy is global or applied via a group.
image.png
Common Errors and Resolutions
Error: Get-CsOnlineUser does not display EffectivePolicyAssignments.

Resolution: Ensure you are using Teams PowerShell Module version 7.1.1 or later.
Error: Policies still appear blank after using both cmdlets.

Resolution: Check if the user is part of the correct group and that the group has the appropriate policy assigned.
Additional Resources
[Microsoft Teams PowerShell Documentation](https://learn.microsoft.com/en-us/microsoftteams/) 
[EffectivePolicyAssignments Attribute Details](https://learn.microsoft.com/en-us/microsoftteams/effectivepolicyassignments)