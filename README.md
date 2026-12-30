
<div align="center">

<h1>permissionsMAX</h1>

<p>
developed and maintained by
<a href="https://www.initmax.com"><img alt="initMAX" src="./.readme/logo/initmax-logo-framed.svg" height="22" valign="middle"></a>
and community
</p>

<p><strong>Every user group permission in one grid, and everything one user can reach in one report.</strong><br>
Edit individual host group permissions in FREE. With PRO, check what each user can access, which notifications they can receive and which API tokens are active.</p>

<p>
<img src="./.readme/badge/zabbix.svg" alt="Zabbix 6.0-8.0">
<img src="./.readme/badge/version.svg" alt="version 2.0.1">
<img src="./.readme/badge/php.svg" alt="PHP 7.4+">
<img src="./.readme/badge/free.svg" alt="FREE AGPLv3">
<img src="./.readme/badge/pro.svg" alt="PRO commercial">
<img src="./.readme/badge/gpg.svg" alt="GPG signed">
</p>

<p>
<a href="#what-you-can-build"><strong>Features</strong></a> &nbsp;·&nbsp;
<a href="#examples"><strong>Examples</strong></a> &nbsp;·&nbsp;
<a href="#install"><strong>Install</strong></a> &nbsp;·&nbsp;
<a href="#free-vs-pro"><strong>FREE vs PRO</strong></a> &nbsp;·&nbsp;
<a href="https://portal.initmax.com"><strong>Portal</strong></a> &nbsp;·&nbsp;
<a href="https://www.initmax.com/wiki/permissionsmax/"><strong>Docs</strong></a>
</p>

<br>

<img src="./.readme/screen/01-overview.png" width="880" alt="Permission matrix: host groups as rows, user groups as columns, a Read, Read-write or Deny tile where a rule exists">

</div>

---

## Why permissionsMAX

Use **FREE** to compare host group permissions across user groups and change individual rules in the grid. **PRO** also shows how each user gets access, which notifications can reach them and when their API tokens were last used. A padlock indicates a PRO feature. Report previews in FREE use fixed examples and never query live token or audit records.

## What you can build

<table>
<tr>
<td width="50%" valign="top">

**One grid for every user group**
FREE lets a Super admin set None, Read, Read-write or Deny on a host group. PRO extends the grid to template groups, dashboards and maps. You can also create missing parent groups and copy permissions or problem tag filters to subgroups.

</td>
<td width="50%" valign="top">

**Problem tag filters you can read**
Each cell holds one user group's tag filter rows for a host group, edited in Zabbix's own dialogue. The grid marks the host groups whose problems a filter hides completely, and filters that still apply through another of a member's groups.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Proxy and APM filter lists**
On Zabbix 8.0: which proxy groups and proxies each user group may see, with its allow or deny list mode, and the APM resource attribute filters with their signal types.

</td>
<td width="50%" valign="top">

**Dozens of user groups on one screen**
The compact view shows each permission as a short tile (R, RW, D) and turns the column names, so thirty and more user groups fit side by side. Each user's choice is remembered.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Everything about one user**
How they sign in, which host groups they see and from which group each comes, what can notify them and what did, their recent activity, what their role allows and what deleting the account would affect. Contradictions in the setup are listed as findings.

</td>
<td width="50%" valign="top">

**Reports to keep**
Export the grid to CSV, print it or save it as PDF, and open a user's full report on one page for an audit or a ticket. The same report exists for a user group.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Every API token at a glance**
Each token with its owner, role, expiry and last use, whether the API accepts it and if not why, and the exact methods its role allows, worked out from the role's allow or deny list. Tokens that never expire, are not used or can call every method stand out.

</td>
<td width="50%" valign="top">

**How busy each token's owner is**
The owner's changes from the audit log in the last hour, 24 hours and 30 days, per minute and per day, the IP addresses they came from, and whether they can only have come from this token. Exported to CSV or printed like the other pages.

</td>
</tr>
</table>

## Examples

<table>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/02-compact-view.png" alt="Compact view of the Permission matrix"><br><small><b>Compact view</b> - compare user groups side by side, with a short label for each rule</small></td>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/03-problem-tag-filters.png" alt="Problem tag filters in the Permission matrix"><br><small><b>Problem tag filters</b> - the filter rows of each user group, and the host groups whose problems stay hidden</small></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/04-user-overview.png" alt="User overview summary of one user"><br><small><b>User overview</b> - six answers about one account, each linked to how it was reached</small></td>
<td width="50%" align="center" valign="top"><img src="./.readme/screen/05-what-they-see.png" alt="What they see tab of the User overview"><br><small><b>What they see</b> - the effective permission per host group and the user group it comes from</small></td>
</tr>
</table>

### API token audit

<p align="center">
<img src="./.readme/screen/06-api-token-audit.png" width="880" alt="API token audit grouped by owner, showing token state, expiry, last access and changes by the owner">
</p>

Open **Reports → API token audit** as a Super admin. Check which tokens still work, why others are refused and which owners have changed settings. The change counts come from the audit log for the owner. An account with several tokens can use any of them.

<details>
<summary>Permission matrix in the dark theme</summary>
<img src="./.readme/screen/07-matrix-dark.png" width="880" alt="Permissions for four user groups in the Zabbix dark theme">
</details>

## Configuration

Open **Users** or, on Zabbix 6.0 and 6.2, **Administration**. **API token audit** is under **Reports**.

- **Permission matrix** is available to Admins and Super admins. Only Super admins can change rules. Filter on user groups or host groups and switch axes with **View focused on**.
- **Sharing in PRO** asks for confirmation before changing a dashboard or map between public and private. Write access is preserved when making an object public. Zabbix removes explicit read-only shares on a public map. The confirmation shows how many. Switching back to private does not restore removed shares. The grid updates from the saved rights across all affected groups.
- **Propagate in PRO** counts all subgroups, including ones hidden by filters. Select permissions, problem tag filters or both. Template groups only support permissions. A change to the set of subgroups requires a fresh preview.
- **User overview** and **API token audit** show live data to Super admins in PRO. The audit log records changes by owner. For a token used only for reads, check **Last accessed at**.

The module uses the signed-in user's permissions and the local Zabbix frontend services. You do not need an external API token. Zabbix stores each user's filters and view preferences in its database.

## Install

Both editions use signed packages from the initMAX repository. Install the DEB with `apt` or the RPM with `dnf` or `zypper`. For an Alpine-based Zabbix frontend in Docker, select **Docker** in the Portal. The installer generates a Dockerfile that installs the APK.

### Easiest way - the guided installer on the Portal

Select your operating system and edition. Sign in for PRO to have the Portal fill in your repository credentials.

<p align="center">
<a href="https://portal.initmax.com/catalog/zabbix-permissionsmax#how-to-install"><img src="./.readme/screen/portal-installer.png" width="100%" alt="permissionsMAX guided installer with Debian / Ubuntu and PRO selected"></a>
<br>
<a href="https://portal.initmax.com/catalog/zabbix-permissionsmax#how-to-install"><strong>Open the installer on the Portal</strong></a>
</p>

For a manual installation, download the ZIP for your edition and follow its `INSTALL.md`. Install one module tree per frontend.

After a new installation, verify that the module is enabled in **Administration → General → Modules**. If the installer could not reach the database, scan the directory and enable the module there.

### Replacing the Permission matrix module

1. Back up the module files and the Zabbix database. Record the enabled state and any module access exceptions on user roles. Leave the existing registration in place.
2. Install the same edition on each frontend, one node at a time. The installer needs the database client and the frontend's database configuration to migrate a manual copy. If it reports **DEFERRED**, correct the reported issue and run `/usr/libexec/initmax-widget-deploy-permissionsmax` as root. Check the result before scanning or enabling modules.
3. Check **Administration → General → Modules**, each role's access and a known permission in the matrix. A single previous registration keeps its ID, configuration and enabled or disabled state. If both products were registered, compare their settings and role exceptions before retiring any disabled registration.
4. Open **Permission matrix**. The first visit imports the user's saved filters from the previous PRO module unless permissionsMAX already has its own settings. **Reset** clears the current selection. The old profile stays available for rollback.

## FREE vs PRO

Both editions use the same module ID. Install one edition per frontend and use the same edition on every node.

| Feature | FREE | PRO |
| ------------------------------------------------------------------------------------- | :----: | :----: |
| Host group permission matrix and individual rule changes | ✅ | ✅ |
| Filters, row and column limits, compact and transposed views | ✅ | ✅ |
| Print and save the matrix as PDF | ✅ | ✅ |
| Localised into all 27 Zabbix display languages | ✅ | ✅ |
| High availability ready | ✅ | ✅ |
| Template group permissions and dashboard and map sharing | ❌ | ✅ |
| Copy permissions or problem tag filters to subgroups and create missing parent groups | ❌ | ✅ |
| Problem tag filters per user group and host group | ❌ | ✅ |
| Proxy and APM filter lists on Zabbix 8.0 | ❌ | ✅ |
| Export the complete matrix to CSV | ❌ | ✅ |
| User and group overview with access and notification analysis | ❌ | ✅ |
| Live API token audit, owner activity and CSV export | ❌ | ✅ |
| Licence | AGPLv3 | [Commercial](./LICENSE-PRO.md) |

## Requirements

|              |                                                              |
| ------------ | ------------------------------------------------------------ |
| **Zabbix**   | 6.0 · 6.2 · 6.4 · 7.0 · 7.2 · 7.4 · 8.0 - one package covers all |
| **PHP**      | 7.4 or newer                                                 |
| **OS**       | Debian/Ubuntu · RHEL/Rocky/Alma/Oracle/Amazon · SUSE · Alpine Linux (Docker) |
| **Editions** | FREE (AGPLv3) and PRO (token required)            |
| **Permissions** | Admin or Super admin to read the Permission matrix, Super admin to change it and to open the User overview and the API token audit |
| **Languages** | All 27 Zabbix display languages - the module follows each user's own language setting |
| **High availability** | Ready. No server-side component; the per-user view settings live in the Zabbix database - install it on every frontend node of an HA cluster and any node can serve it |

### Across Zabbix versions

Zabbix changed its module API at 6.4, so the package carries two module trees and the installer deploys the one your frontend can load. The pages, the dialogues and the answers are the same on every line. What a line does not have is left out of the report rather than shown as switched off:

- **Zabbix 8.0** adds the Proxies and APM filters views of the matrix, the proxies, APM data and linked mobile devices in the User overview, and the role's device and redirect rules.
- **Zabbix 8.0** decides API methods differently: a role's empty allow list allows no method, where older lines allow every one, and some methods exist only while their feature is switched on. The API token audit counts the methods the way the running line decides.
- **Zabbix 7.0 and newer** show the second factor (MFA) of a user's sign-in.
- **Zabbix 6.2 and newer** have template group permissions; on 6.0 templates follow host groups, so the template group view is not offered there.
- On **Zabbix 6.4** media provisioned from an identity provider cannot be told apart from media added by hand, so the finding about them is not raised there.

## Support &amp; links

Select **Give us feedback** in the header of any permissionsMAX page. The Portal opens a feedback form with permissionsMAX already selected.

- **[Source code (FREE, AGPLv3)](https://repo.initmax.com/zabbix/free/zip/permissionsmax/)** - included in every FREE package and available as a ZIP archive.
- **[Documentation / Wiki](https://www.initmax.com/wiki/permissionsmax/)**
- **[Product page](https://www.initmax.com/product/permissionsmax/)**
- **[Portal](https://portal.initmax.com)** - downloads, tokens, support tickets
- **[support@initmax.com](mailto:support@initmax.com)**

---

<div align="center">
<sub>FREE <a href="./LICENSE.md">AGPLv3</a> &nbsp;·&nbsp; PRO <a href="./LICENSE-PRO.md">commercial</a> &nbsp;·&nbsp; © 2021-2026 initMAX s.r.o.</sub>
</div>
