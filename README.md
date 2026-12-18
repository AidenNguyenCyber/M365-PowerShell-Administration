# Microsoft 365 Administration with PowerShell

**Identity, Access, and Collaboration Administration Across Microsoft 365**  
Microsoft Software & Systems Academy (MSSA) | Server and Cloud Administration

![Illustrated fox-themed Microsoft 365 administration cover](images/m365-fox-cover.jpg)

## Overview

I used PowerShell to administer a simulated Microsoft 365 tenant across **Microsoft Entra ID, Exchange Online, SharePoint Online, and Microsoft Teams**. The lab followed a practical onboarding scenario: create and prepare employee identities, configure a shared meeting room, start a departmental SharePoint site, and establish a Teams workspace with defined membership.

### Lab scenario

A company has recently deployed Microsoft 365 and needs a repeatable way to support its Sales department. Employees require accounts and licenses, a conference room they can book, a shared document site, and a team for communication. Configuring these separately through multiple portals creates repetitive work and makes it harder to check permissions consistently.

I worked through each service separately and checked the resulting accounts, mailbox, site, and team. The commands are organized by service and remain separate exercises; a combined onboarding script was outside this project.

**Technologies:** PowerShell 7 · Microsoft Graph PowerShell SDK · Microsoft Entra ID · Exchange Online PowerShell · SharePoint Online Management Shell · Microsoft Teams PowerShell

---

## Administration Workflow

```mermaid
flowchart LR
    P[PowerShell administration] --> I[Entra ID: users, licenses, roles]
    P --> E[Exchange Online: room mailbox]
    P --> S[SharePoint Online: Sales site]
    P --> T[Microsoft Teams: Sales Team]
```

I began with identity and access setup because the other Microsoft 365 services depend on those users, groups, and permissions. Each service required its own PowerShell connection and commands. After making a change, I queried the resulting object or tested it from the user's account.

## 1. Entra ID: Identity and Access

The first requirement was to prepare an administrative account and an employee account for Microsoft 365 services.

I connected to Microsoft Graph with delegated scopes for user, group, and directory-role administration. I created **Noreen Riggs** as an administrative user, configured a password change at initial sign-in, and used the directory role object to assign the **Global Administrator** role in the training tenant.

```powershell
$role = Get-MgDirectoryRole |
    Where-Object { $_.DisplayName -eq 'Global Administrator' }

$odataId = 'https://graph.microsoft.com/v1.0/directoryObjects/' + $user.Id
New-MgDirectoryRoleMemberByRef -DirectoryRoleId $role.Id -OdataId $odataId
```

Here, `$user` holds the previously created administrative user object. Its `.Id` identifies the account being added to the directory role.

For the employee account, I created **Allan Yoo** as a standard user, configured the usage location, and looked up the available Office 365 E5 license SKU before assigning it:

```powershell
$skuId = (
    Get-MgSubscribedSku |
    Where-Object { $_.SkuPartNumber -eq 'Office_365_E5_(no_Teams)' }
).SkuId

Set-MgUserLicense `
    -UserId "Allan@$verifiedDomain" `
    -AddLicenses @{SkuId = $skuId} `
    -RemoveLicenses @()
```

`$skuId` comes from the tenant's subscribed licenses, while `$verifiedDomain` is the verified domain used in Allan's account name. I also created a Sales security group and practiced managing its membership through Microsoft Graph.

The later collaboration tasks reused these accounts and permissions. I kept track of the returned object IDs so each command updated the intended user or group.

The exercise used Global Administrator for the administrative account. A production assignment would be limited to the permissions needed for the task.

The account, license, and role changes are recorded in my lab notes; I did not save a separate screenshot of the final state.

## 2. Exchange Online: Automated Room Booking

The Sales department needed a meeting room that could handle normal reservation requests without an administrator approving each one manually.

Using Exchange Online PowerShell, I created a room mailbox called `BoardRoom` and enabled automatic calendar processing:

```powershell
New-Mailbox -Room -Name BoardRoom
Set-CalendarProcessing BoardRoom -AutomateProcessing AutoAccept
```

`AutoAccept` allows Exchange Online to process requests according to the room's availability and configured booking policies. I tested the configuration by signing in as **Allan Yoo**, scheduling a **Staff Meeting** in Outlook, and including BoardRoom in the invitation.

![Outlook response showing that BoardRoom accepted the meeting request](images/01-boardroom-accepted.png)

BoardRoom replied **“Your request was accepted.”** The room handled the reservation automatically. I did not document a separate test of conflicting bookings.

## 3. SharePoint Online: Sales Site Provisioning

The Sales department also needed a place for shared documents and collaboration. I connected to SharePoint Online administration, checked the available templates with `Get-SPOWebTemplate`, and started creating a departmental site.

```powershell
New-SPOSite `
    -Url "https://$verifiedDomainShort.sharepoint.com/sites/Sales" `
    -Owner "noreen@$verifiedDomain" `
    -StorageQuota 256 `
    -Template EHS#1 `
    -NoWait

Get-SPOSite | Format-List Url, Status
```

`$verifiedDomainShort` represents the tenant prefix used for its SharePoint address.

| Setting | Value |
|---|---|
| Site | Sales |
| Owner | Noreen Riggs |
| Template | `EHS#1` |
| Storage quota | 256 MB |
| Provisioning | Asynchronous (`-NoWait`) |

The `-NoWait` switch returns while site creation is still running. I queried the site afterward to check its provisioning status.

![SharePoint PowerShell output showing the Sales site with Creating status](images/02-sharepoint-creating.png)

The saved output showed the Sales site in **`Creating`** status. An Active status, working document library, and completed permissions remained unconfirmed.

## 4. Microsoft Teams: Workspace and Membership

The final requirement was a dedicated Sales collaboration workspace with appropriate team membership.

I created a private **Sales Team**, retrieved its Microsoft 365 Group ID, and added Allan Yoo as a member:

```powershell
New-Team -DisplayName 'Sales Team' -MailNickName 'SalesTeam'
$team = Get-Team -DisplayName 'Sales Team'
Add-TeamUser -GroupId $team.GroupId -User "Allan@$verifiedDomain" -Role Member

Get-TeamUser -GroupId $team.GroupId
```

The Group ID identified the exact team to update, avoiding reliance on a display name when performing membership operations. I then retrieved the membership list to check the roles.

![PowerShell verification of Noreen Riggs as Sales Team owner and Allan Yoo as member](images/03-teams-membership.png)

The output listed **Noreen Riggs as Owner** and **Allan Yoo as Member**. These checks covered team membership; channel creation and channel permissions remained unverified.

---

## Troubleshooting

The main issues involved module compatibility, missing object IDs, and service provisioning.

| Issue | Investigation and result |
|---|---|
| **SharePoint module did not load** | `Connect-SPOService` was not recognized after installation. Importing `Microsoft.Online.SharePoint.PowerShell` with `-SkipEditionCheck` allowed the workflow to continue under the PowerShell environment used in the lab. |
| **Microsoft Graph group lookup returned no ID** | A membership operation failed because the expected Group ID variable was empty. Check the returned object and validate its `.Id` before retrying the membership command. |
| **Exchange could not initially resolve BoardRoom** | The room mailbox was not resolved during an earlier configuration attempt. The later Outlook acceptance confirmed that the room-booking workflow was completed, although the exact initial cause was not established. |

Before retrying a dependent command, check the PowerShell edition, inspect the returned object IDs, and confirm that the service has finished provisioning the required object.

## Results

| Area | Result |
|---|---|
| Entra ID | Microsoft Graph administration of users, roles, groups, and licenses recorded in the lab notes; no separate final-state screenshot |
| Exchange Online | BoardRoom automatically accepted a test meeting |
| SharePoint Online | Sales site creation initiated; last captured status was `Creating` |
| Microsoft Teams | Sales Team created; owner and member roles verified |

BoardRoom accepted the reservation, and the Teams membership query returned the intended owner and member. SharePoint still needed another check after provisioning. The service commands remain separate exercises rather than a combined onboarding script.

## Operational impact

The Sales setup connects employee accounts to the services they need for daily work. Entra ID supplies identities and permissions, Exchange handles meeting-room reservations, SharePoint provides a departmental site, and Teams defines collaboration membership. PowerShell makes the objects and their settings available for repeatable administration and status checks.

The SharePoint operation also shows where that process needs a later check: the creation command can return before a site is ready for its users.

**Administration covered:** Microsoft Graph PowerShell · Microsoft Entra ID · User Provisioning · Licensing · Directory Roles · Exchange Online · Resource Mailboxes · SharePoint Online · Teams PowerShell · Access Management · PowerShell Troubleshooting
