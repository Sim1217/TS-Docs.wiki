Issue Summary
A customer has configured one or more IDs under the DisabledInProductMessages parameter using the Set-CsTeamsUpdateManagementPolicy cmdlet and now wants to remove specific IDs.

image.png

Resolution
To remove one or more configured IDs from the DisabledInProductMessages parameter, use the following PowerShell syntax:

🔹 Remove a Single ID


Set-CsTeamsUpdateManagementPolicy -Identity global -DisabledInProductMessages @{Remove="91382d07-8b89-444c-bbcb-cfe43133af33"}
🔹 Remove Multiple IDs


Set-CsTeamsUpdateManagementPolicy -Identity global -DisabledInProductMessages @{Remove="91382d07-8b89-444c-bbcb-cfe43133af33","edf2633e-9827-44de-b34c-8b8b9717e84c"}
Verification
After executing the removal command, verify the update by running:


`Get-CsTeamsUpdateManagementPolicy -Identity global`
This will confirm that the specified IDs have been successfully removed.

Notes
The Remove operation is additive—it only removes the specified IDs and does not affect other existing entries.
If an invalid or non-existent ID is provided, the cmdlet may return an error. Ensure the ID is correctly formatted and currently configured.
For full syntax and parameter details, refer to the [Microsoft Learn documentation](https://learn.microsoft.com/en-us/powershell/module/microsoftteams/set-csteamsupdatemanagementpolicy?view=teams-ps)  [[3]](https://learn.microsoft.com/en-us/powershell/module/microsoftteams/set-csteamsupdatemanagementpolicy?view=teams-ps) .
Reference Links:
Set-CsTeamsUpdateManagementPolicy (MicrosoftTeams)
Comprehensive documentation on the Set-CsTeamsUpdateManagementPolicy cmdlet, including syntax, parameters, and examples for managing Teams update policies.
https://learn.microsoft.com/en-us/powershell/module/microsoftteams/set-csteamsupdatemanagementpolicy?view=teams-ps 

Teams settings and policies reference - Microsoft Teams
Overview of Teams settings and policies, including how to configure preview settings and client behavior using PowerShell.
https://learn.microsoft.com/en-us/microsoftteams/settings-policies-reference 

Remove-CsTeamsUpdateManagementPolicy (MicrosoftTeamsPowerShell)
Details on how to remove an entire Teams Update Management Policy using PowerShell.
https://learn.microsoft.com/en-us/powershell/module/teams/remove-csteamsupdatemanagementpolicy?view=teams-ps