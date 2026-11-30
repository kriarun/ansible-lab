# DB Server Machine

## Purpose
Shared database server for the RPA team and the .NET projects' local profile.
Replaces the old "toolbox" DB server (Windows Server 2016), which is decommissioned after the move.

## Software
| Product | Instance / Home | Port |
|---|---|---|
| SQL Server 2016 SP3 Developer | `MSSQLSERVER` (default), ID `RPA_MSSQL_TOOLBOX` | 1433 |
| SQL Server 2022 Developer | `MSSQLSERVER2022` (named), ID `RPA_MSSQL_TOOLBOX` | 1435 |
| Oracle AI Database 26ai Free | `D:\oracle-26AI\dbhomeFree`, SID `FREE` | 1521 |
| SSMS 21 | - | - |
| Dynatrace OneAgent | - | - |

Everything else seen in "Programs and Features" on the old server (Batch Parser, DMF, XEvent,
SMO, ODBC/OLE DB drivers, VSS Writer, Browser, VC++ runtimes...) is installed by SQL setup itself.
LAPS, Defender, NetBackup, NXLog, ConfigMgr, Nessus etc. come from the Windows team's baseline.

## Decisions
- **SQL Server 2016 on Windows Server 2025 is unsupported** (and SQL 2016 is out of extended
  support since 2026-07-14). Kept as a temporary fallback until the teams move to 2022.
  Accepted risk - owner: TODO, removal date: TODO. Removing it = delete one entry from
  `mssql_instances`.
- **Patching:** Ansible installs the build level (2016 SP3 from the SP3 ISO, 2022 RTM).
  Ongoing patching (GDR/CU) is done by central patching (SCCM), as on the old server.
  Setup runs with `UPDATEENABLED=False`.
- **Auth:** Windows authentication only. Sysadmins per environment in
  `inventories/<env>/group_vars/db_server.yml`. Service accounts = default virtual accounts.
- **Collation:** `SQL_Latin1_General_CP1_CI_AS` (same as old server). Cannot be changed after install.
- **Firewall:** was off on the old server. The roles still create inbound rules (Domain profile)
  so the server keeps working if the firewall is switched on.
- **Media:** local folder `D:\ManualDrops` is the source of truth (see below).

## Prerequisites on the new VM
1. D: drive.
2. Media extracted to:
   ```
   D:\ManualDrops\sql2016\      <- enu_sql_server_2016_developer_edition_with_service_pack_3_x64_dvd_ceaed495 (13.0.6300.2)
   D:\ManualDrops\sql2022\      <- SQL Server 2022 Developer ISO
   D:\ManualDrops\oracle-free\  <- oracle-ai-database-free-26ai-23.26 windows zip (setup.exe at root)
   D:\ManualDrops\ssms21\       <- offline layout: vs_SSMS.exe --layout <dir> --lang en-US
   ```
3. Vault: key `oracle_free_password` at `vault_secret_path`.
4. Request the VM into the SCCM patch collection (Windows team).

## Run
```
ansible-playbook playbooks/windows/platform/db_server.yml -i inventories/lab
```
The server reboots once after each fresh SQL Server install (setup returns 3010).

## Troubleshooting
- SQL setup log: `C:\Program Files\Microsoft SQL Server\<130|160>\Setup Bootstrap\Log\<date>\Summary.txt`
- Rendered setup config: `<installer_cache_dir>\mssql\<instance>.ini`
- Oracle setup log: `<installer_cache_dir>\oracle_free\setup.log`
- If SQL setup fails with "access denied" over SSH, run the role with
  `become: true` / `become_method: runas`.

## Open items
- [ ] Real inventory hostname, Vault path, Dynatrace values (placeholders in `inventories/lab`)
- [ ] Verify sysadmin account names (`sa_cicd` vs `sa_ci_cd`)
- [ ] Review with lead: `gg-app-rpa_mssql_prod-DBO` as sysadmin
- [ ] Verify SSMS 21 check path and Oracle response file keys against the real media
- [ ] Inventories for other environments (copy `inventories/lab/group_vars/db_server.yml`)
