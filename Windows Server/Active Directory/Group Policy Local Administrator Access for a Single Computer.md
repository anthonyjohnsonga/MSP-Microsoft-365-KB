# Group Policy Local Administrator Access for a Single Computer

**Applies to:** Windows Server 2016–2025 Active Directory Domain Services; domain-joined Windows 10/11 and Windows Server members  
**Scope:** Granting one Active Directory user (or group) membership in the local Administrators group on one specific domain-joined computer by using a Group Policy Preferences Local Group item, then removing that access cleanly. Does not cover Microsoft Entra-joined devices, Restricted Groups, or domain-wide local administrator baselines.  
**Last Updated:** December 2026

---

## Overview

Users sometimes need local administrator rights on a single workstation, for example to run a line-of-business application that will not work as a standard user. Adding them by hand in `lusrmgr.msc` works, but it leaves no central record and is easy to forget. This guide uses a Group Policy Preferences (GPP) **Local Group** item with the **Update** action, scoped to one computer, so the change is documented in Group Policy, adds only the specified member, and leaves every existing administrator in place.

---

## Prerequisites

| Requirement | Detail |
|---|---|
| Permissions | Rights to create, link, and edit GPOs on the target computer's OU (Group Policy Creator Owners plus delegated link rights, or Domain Admins) |
| Tools | Group Policy Management Console (`gpmc.msc`) from RSAT or a domain controller |
| Target computer | Domain-joined, with line-of-sight to a domain controller (on site or over VPN) to process Group Policy |
| Account to grant | A standard AD user account or, preferably, an AD security group. Never a Domain Admin account |
| Approval | Documented approval for the elevated access, per the customer's change process |

---

## 1. Decide the Design

Before building anything, choose how access will be granted. A one-off GPO per computer is easy to build but turns into GPO sprawl across a customer's domain.

| Approach | When to use it |
|---|---|
| **Per-computer AD group (recommended)** | Create a security group such as `LA-COMPUTERNAME` and add it to the computer's local Administrators group. Future access changes happen in AD group membership, with no GPO edits. |
| **One shared "exceptions" GPO** | Create a single GPO (for example `WIN - Security - Local Admin Exceptions`) and add one Local Group item per computer, each with its own item-level targeting. One GPO to audit instead of dozens. |
| **One GPO per computer** | Acceptable for a single, short-lived exception. Name it `WIN - Security - Local Admin - COMPUTERNAME` so it is easy to find and remove later. |

**MSP note:** The per-computer group and the shared exceptions GPO combine well: one shared GPO, one Local Group item per computer, each adding that computer's `LA-COMPUTERNAME` group.

The steps below build a per-computer GPO. For the shared GPO approach, repeat sections 3 and 4 inside the shared GPO for each computer and skip the security filtering in section 5.

---

## 2. Create the GPO

1. Open Group Policy Management (`gpmc.msc`).
2. Locate the OU containing the target computer.
3. Right-click the OU and select **Create a GPO in this domain, and Link it here**.
4. Name it `WIN - Security - Local Admin - COMPUTERNAME`.
5. Right-click the GPO and select **Edit**.

---

## 3. Configure Local Administrator Membership

Navigate to **Computer Configuration > Preferences > Control Panel Settings > Local Users and Groups**.

1. Right-click **Local Users and Groups** and select **New > Local Group**.
2. Configure the following:
   - **Action:** Update
   - **Group name:** Administrators (built-in)
   - **Delete all member users:** Unchecked
   - **Delete all member groups:** Unchecked
3. Under **Members**, click **Add**.
4. Click the **…** (browse) button next to **Name** and select the AD user or the `LA-COMPUTERNAME` group from the directory picker. Leave **Action** as **Add to this group**.
5. Click **OK**.

> **Update** preserves existing administrator memberships. **Replace** (or checking either **Delete all member** box) removes every member not listed in the item, which can lock out other administrators.

**Why browse instead of typing:** When you select the account with the **…** button, GPP stores the account's SID along with its name. The membership then survives a username change. A typed `DOMAIN\username` is stored by name only and is resolved on the client at each refresh.

---

## 4. Configure Item-Level Targeting

Item-level targeting is the primary control that limits this item to one computer.

1. Open the **Common** tab of the Local Group properties.
2. Check **Item-level targeting** and click **Targeting**.
3. Select **New Item > Computer Name**.
4. Enter the target computer's hostname (`COMPUTERNAME`) and select **NetBIOS computer name**.
5. Click **OK**, then **OK** again to close the Local Group properties.

Do **not** check **Remove this item when it is no longer applied**. That option forces the action to **Replace**, which would rewrite the whole Administrators group. Removal is handled in section 7 instead.

---

## 5. Configure Security Filtering (Per-Computer GPO Only)

Security filtering stops the GPO itself from being processed on any other computer. Combined with item-level targeting, it is defense in depth: if someone later links the GPO to a different OU or edits the targeting, the GPO still applies to only one machine.

1. Select the GPO in Group Policy Management.
2. On the **Scope** tab, under **Security Filtering**, remove **Authenticated Users**.
3. Click **Add**, click **Object Types**, enable **Computers**, and add the target computer account (`COMPUTERNAME$`).
4. On the **Delegation** tab, click **Add**, add **Authenticated Users**, and grant **Read** only (without **Apply group policy**).

Step 4 follows Microsoft's post-MS16-072 guidance. Computers read GPOs in their own security context, so removing Authenticated Users entirely can break processing and reporting. Read-only access keeps the GPO readable without applying it anywhere else.

---

## 6. Apply and Confirm

On the target computer, run the following in an elevated PowerShell window:

```powershell
gpupdate /force /target:computer
gpresult /r /scope computer
Get-LocalGroupMember -Group "Administrators"
```

Confirm that the GPO appears under **Applied Group Policy Objects** in the `gpresult` output and that the user or group is listed in the local Administrators group.

`Get-LocalGroupMember` throws an error when the group contains a member it cannot resolve, such as an orphaned SID from a deleted account or certain Microsoft Entra ID members. If that happens, use the built-in command instead:

```powershell
net localgroup Administrators
```

Have the user sign out and sign back in so their access token picks up the new group membership.

Spot-check one other computer in the same OU to confirm the user was **not** added there.

---

## 7. Remove Administrator Access

Unlinking or deleting the GPO alone does **not** remove a member added by a GPP Local Group item. Group Policy Preferences leave applied settings in place when a GPO goes out of scope. Remove the access explicitly:

1. Edit the GPO and open the Local Group item.
2. Select the member and change its action to **Remove from this group**.
3. On the target computer, run `gpupdate /force /target:computer`.
4. Confirm the user is no longer listed (`Get-LocalGroupMember` or `net localgroup Administrators`) and have them sign out and back in.
5. Keep the GPO linked with the **Remove** action until every targeted computer has refreshed policy. Laptops that are off the network or not on VPN will not process the change until they can reach a domain controller.
6. Once removal is confirmed, unlink and delete the GPO (or delete the item from a shared exceptions GPO).

**If you used a per-computer AD group:** remove the user from `LA-COMPUTERNAME` in AD instead. No GPO change is needed. The change takes effect at the user's next sign-in.

---

## Entra-Joined Devices

This GPO only applies to domain-joined computers that process Group Policy. For Microsoft Entra-joined devices, and as the cloud-native option for hybrid-joined devices managed by Intune, use the **Local user group membership** profile in **Microsoft Intune admin center > Endpoint security > Account protection**.

Its **Add (Update)** action matches the GPP **Update** behavior described here. Avoid **Add (Replace)** unless you intend to replace the group's entire membership. If both a Replace and an Update action target the same group, Replace wins.

Do not manage the same device's Administrators group with both this GPO and an Intune policy. Pick one source of truth.

---

## Security Notes

- Use a standard AD account, never a Domain Admin account, for day-to-day local admin access.
- Grant local administrator access only when required and approved, and set a review or expiry date for every exception.
- This policy adds access only. It does not remove other sources of administrative access already on the computer.
- **Auditing:** With **Audit Security Group Management** enabled (Advanced Audit Policy), the target computer logs **Event ID 4732** (*A member was added to a security-enabled local group*) when the member is added and **Event ID 4733** when it is removed. Forward these to your SIEM to catch unexpected changes.
- **Break-glass access:** Manage the built-in local Administrator account with **Windows LAPS** rather than sharing a static password. This guide is for named-user access, not for recovering a device.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| GPO missing from `gpresult` output | The computer isn't in the linked OU, the security filter doesn't include `COMPUTERNAME$`, or the computer can't reach a domain controller | Check the OU location and the **Scope** tab, then run `gpupdate /force` on the corporate network or over VPN |
| GPO listed under **Denied GPOs** as *Inaccessible* | The computer account lost **Read** on the GPO | Re-add Authenticated Users with **Read** on the **Delegation** tab (section 5) |
| GPO applied but user not in Administrators | Item-level targeting doesn't match (typo or DNS name instead of NetBIOS name), or the member name didn't resolve | Recheck the targeting value, then re-add the member with the **…** browse button so the SID is stored |
| User is in the group but still gets UAC denials | The user's access token predates the change | Sign out and back in (a lock and unlock is not enough) |
| User still an administrator after the GPO was deleted | GPP doesn't remove applied settings when the GPO goes out of scope | Recreate the item with **Remove from this group** (section 7), or remove the member manually |
| Other administrators disappeared from the group | The item was set to **Replace**, or a **Delete all member** box was checked | Set the action back to **Update**, clear both boxes, and restore the removed members |
| `Get-LocalGroupMember` throws an error | The group contains an unresolvable member, such as an orphaned SID | Use `net localgroup Administrators`, then remove the orphaned SID in `lusrmgr.msc` |

---

## Sources

- Microsoft Learn: [Group Policy preferences](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/group-policy/group-policy-preferences)
- Microsoft Learn: [Group Policy processing](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing)
- Microsoft Learn: [Group Policy scope](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/group-policy/group-policy-scope)
- Microsoft Learn: [Can't apply user Group Policy settings if computer objects don't have GPO Read permissions](https://learn.microsoft.com/troubleshoot/windows-server/group-policy/cannot-apply-user-gpo-when-computer-objects-dont-have-read-permissions)
- Microsoft Learn: [Get-LocalGroupMember](https://learn.microsoft.com/powershell/module/microsoft.powershell.localaccounts/get-localgroupmember)
- Microsoft Learn: [Appendix L: Events to monitor](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/appendix-l--events-to-monitor)
- Microsoft Learn: [Account protection policy for endpoint security in Intune](https://learn.microsoft.com/intune/device-configuration/endpoint-security/account-protection)
- Microsoft Learn: [What is Windows LAPS?](https://learn.microsoft.com/windows-server/identity/laps/laps-overview)
