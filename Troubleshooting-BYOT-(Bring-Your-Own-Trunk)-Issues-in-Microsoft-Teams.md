Troubleshooting BYOT (Bring Your Own Trunk) Issues in Microsoft Teams
Issue Summary:
Users may encounter issues where the BYOT flag is not enabled in Microsoft Teams, preventing the use of Bring Your Own Trunk functionality.

Root Cause:
The BYOT flag (IsByotEnabled) is computed based on the VoicePolicy and OnlineVoiceRoutingPolicy assigned to the user. If these policies do not meet specific conditions, the flag is set to False.

If BYOT is null in MT logs, that means it was computed as False within MT.

If [VoicePolicy](https://docs.microsoft.com/en-us/powershell/module/skype/set-csvoicepolicy?view=skype-ps)  does not have VoiceDeploymentMode with hybrid voice or online, then IsByotEnabled = False

If [OnlineVoiceRoutingPolicy](https://docs.microsoft.com/en-us/powershell/module/skype/set-csonlinevoiceroutingpolicy?view=skype-ps)  has no OnlinePstnUsages (or empty PSTN usages) or does not specify BYOT RouteType, then IsByotEnabled = false

Resolution Steps:
Check MT Logs for BYOT Status:

Open the [Kusto Web Explorer](https://dataexplorer.azure.com/clusters/msteams/databases/TeamsGraniteFabric) .
Run the following query, replacing userObjectId with the user’s Object ID:

database("TeamsGraniteFabric").mtrootrequestv1
| where TIMESTAMP > ago(7d)
| where apiname == "UserController_GetUserSettings"
| where userObjectId == "<userObjectId>"
| project TIMESTAMP, PoliciesResponse = parse_json(data_bag).userPoliciesResponse, PoliciesResponseV2 = parse_json(data_bag).userPoliciesResponseV2, PolicyAssignmentStrings = parse_json(data_bag).PolicyAssignmentStrings
| where PoliciesResponseV2 != ""
Review the PoliciesResponseV2 field to determine the BYOT flag status.
Update User Policies:

Identify the VoicePolicy and OnlineVoiceRoutingPolicy assigned to the user from the PolicyAssignmentStrings column.
Update the policies to meet the following conditions:
VoicePolicy must have VoiceDeploymentMode set to hybrid voice or online.
OnlineVoiceRoutingPolicy must specify BYOT RouteType and include PSTN usages.
Use the following PowerShell cmdlets:
[Set-CsVoicePolicy](https://docs.microsoft.com/en-us/powershell/module/skype/set-csvoicepolicy?view=skype-ps) 
[Set-CsOnlineVoiceRoutingPolicy](https://docs.microsoft.com/en-us/powershell/module/skype/set-csonlinevoiceroutingpolicy?view=skype-ps) 
Refresh Caches:

Allow a few hours for the MT cache to refresh.
Clear the client cache by testing in an incognito browser window.
Investigation Guidance:
Use the PolicyAssignmentStrings column in the Kusto query results to verify the current policies assigned to the user.
Check for missing conditions in the policies and update them accordingly.
BYOT is part of MT's userAggregateSettings.PolicySettings response.


**policySettings**": {
        "value": {
            **"byot": {"isByotEnabled": true}**,
            "callingLineIdentityPolicy": {},
            "dialPlanPolicy": {},
            "locationPolicy": {
                "locationRefreshInterval": 4,
                "conferenceMode": "",
                "emergencyNumbers": [],
                "policyDocument": "Default"
            }
        }
Additional Information:
Ensure you have the necessary permissions to access Kusto Explorer and modify user policies.
Policy updates may take time to propagate across the system.
Reference Links:
Set-CsVoicePolicy
Overview of the PowerShell cmdlet for managing voice policies in Skype for Business.
https://docs.microsoft.com/en-us/powershell/module/skype/set-csvoicepolicy?view=skype-ps 

Set-CsOnlineVoiceRoutingPolicy
Overview of the PowerShell cmdlet for managing online voice routing policies.
https://docs.microsoft.com/en-us/powershell/module/skype/set-csonlinevoiceroutingpolicy?view=skype-ps