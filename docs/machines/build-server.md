# Build Server (GitLab Runner)

## Purpose
Windows build server for the GitLab pipelines of the .NET, UiPath, Perl and SQL projects
(shell executor, PowerShell 7). Replaces the Windows Server 2016 build server, which hosts the
runners `gitlab-runner-robotics (Host, RPA Build Server)` and `gitlab-runner-coretest`.

## Approach
- **New machine, not an in-place reinstall.** Nobody has a full picture of the old server, so it stays
  untouched as the fallback until the new one has proven itself.
- **Rebuilt from a profile, not copied.** The software list comes from the read-only capture
  (`scripts/build_server/capture-build-server.ps1`, run on the old server 2026-11-30).
- **Parallel run.** Both servers take jobs for a while; the old one is paused, then decommissioned.

## Software
| Item | Version | Source | Note |
|---|---|---|---|
| Git (+ LFS) | 2.45.2 | JFrog | + `core.longpaths=true` (gitlab_runner role) |
| .NET SDK | 5.0.408, 6.0.136, 8.0.134, 10.0.115, 11.0.100 | JFrog | 5/6 EOL, kept for the replica |
| .NET 10 Hosting Bundle | 10.0.15 | JFrog | |
| VS Build Tools 2022 | 17.x | local layout | replaces VS Professional 2022 (MSBuild 17, SqlPackage, targeting packs 4.6.1/4.7.2/4.8, wasm tools) |
| VS Build Tools 2026 | 18.x | local layout | OutSystems detached code; not on PATH |
| ODBC 17, OLE DB 18, sqlcmd/bcp 15, LocalDB 2019, CLR Types 2019, Native Client 2012 | as old | JFrog | came with the VS "Data" workload on the old server |
| JDK | 21.0.1 | JFrog | for SQLcl |
| Web Deploy | 4.0 | JFrog | |
| UiPath Studio | 24.10.13 | JFrog | |
| SSMS | 21 | local layout | only for manual DB checks, no build uses it |
| ActivePerl | 5.24.1 | JFrog (zip of old folder) | `D:\BuildEnvironments\Perl64`, ~250 modules, not downloadable any more |
| UiPath CLI | 20.11 | JFrog (zip of old folder) | `D:\CICD\UiPath.CLI` |
| nuget.exe | 6.0 | JFrog (zip of old folder) | `D:\CICD\NuGet` |
| Oracle SQLcl | as old | JFrog (zip of old folder) | `C:\Oracle\sqlcl` |
| Trivadis db*CODECOP | 5.0.1 | JFrog (zip of old folder) | `C:\Oracle\dbcodecop\tvdcc-5.0.1` |
| GitLab Runner | 17.10.1 | JFrog | `D:\CICD\Gitlab_Runner`, service as `MB-MAIN\sa_loitcr_cicd` |
| Build folder clean-up | - | Git (`roles/windows/build_folder_cleanup/files`) | weekly scheduled task |
| Dynatrace OneAgent | catalog | JFrog | |

**Windows team baseline (not ours):** PowerShell 7, 7-Zip, VC++ redistributables, Defender, Monitoring Agent,
NetBackup, NXLog, Nessus, NSClient++, VMware Tools, LAPS, Edge.

**Left out:** Visual Studio Professional 2022 IDE, Azure Data Studio (retired), VS Code, Notepad++, Far Manager.

## Decisions
- **Build Tools 2022 instead of VS Professional 2022.** Same MSBuild 17 / SqlPackage, on PATH at the same
  position, no per-user VS license on a server. Pipelines calling a full `...\Pro2022\...` path break and
  are fixed one by one during the parallel run. Components were mapped from the old instance (vswhere).
- **Replicate first, clean up later.** EOL SDKs (5, 6), 4.6.1 targeting pack, wasm tools, Native Client
  are kept because nobody knows which project uses them.
- **Sources:** JFrog for single files (exe/msi/zip); local folder only for offline layouts (VS Build Tools, SSMS).
  The existing Git / JDK / Hosting Bundle / Web Deploy entries were moved from `D:\ManualDrops` to JFrog.
- **Folders without installer** are zipped once from the old server into JFrog. The zip is the source of
  truth, so the server can be rebuilt without the old machine.
- **Runners are registered new, not copied.** `config.toml` from the old server is not reused: two servers
  with the same token would be indistinguishable in GitLab.
- **SSMS** is only for people checking databases by hand. Raise with the lead: production DB access from a
  shared build server.

## Prerequisites
1. New VM (Windows Server 2025) with a D: drive, PowerShell 7 from the Windows team.
2. JFrog uploads (`robotics-generic-ansible-local`): every `jfrog` URL in the catalog entries listed in
   `profiles/windows/machines/build_server.yml`. Zips from the old server (content only, no top-level folder):
   ```powershell
   Compress-Archive -Path 'D:\BuildEnvironments\Perl64\*'         -DestinationPath perl64-5.24.1.zip
   Compress-Archive -Path 'D:\CICD\UiPath.CLI\*'                  -DestinationPath uipath-cli-20.11.zip
   Compress-Archive -Path 'D:\CICD\NuGet\*'                       -DestinationPath nuget-6.0.0.zip
   Compress-Archive -Path 'C:\Oracle\sqlcl\*'                     -DestinationPath oracle-sqlcl.zip
   Compress-Archive -Path 'C:\Oracle\dbcodecop\tvdcc-5.0.1\*'     -DestinationPath dbcodecop-tvdcc-5.0.1.zip
   ```
3. Offline layouts on the new server:
   ```
   D:\ManualDrops\vs_buildtools_2022\   <- vs_buildtools.exe --layout ... (same --add list as the catalog entry)
   D:\ManualDrops\vs_buildtools_2026\   <- copy of D:\vs_buildtools_layout from the old server
   D:\ManualDrops\ssms21\               <- vs_SSMS.exe --layout ... --lang en-US
   ```
4. Clean-up script: copy `C:\MBServer\Delete_autom CICD_Build_Folder.cmd` from the old server into
   `roles/windows/build_folder_cleanup/files/` and commit it.
5. GitLab: create two new runners (`gitlab-runner-robotics-ws2025`, `gitlab-runner-coretest-ws2025`) in the
   same scope as the old ones, with a **test tag only** and the same "protected" / "run untagged" settings.
6. Vault (`vault_secret_path`): `gitlab_runner_service_password`, `gitlab_runner_token_robotics`,
   `gitlab_runner_token_coretest`.

## Run
```
ansible-playbook playbooks/windows/platform/build_server.yml -i inventories/lab
```
Build Tools setup may ask for a reboot (exit code 3010).

## Data folders (one-off, not Ansible)
Copied once from the old server (keeps domain ACLs):
```powershell
foreach ($f in 'ARTIFACTS','ci_cd','nupkg','Sources') {
  robocopy "\\<old-server>\D$\$f" "D:\$f" /E /COPY:DATSO /R:1 /W:1 /LOG+:D:\temp\robocopy_data.log
}
```

## Cutover
1. Test: point a few projects' pipelines (on a branch) to the test tag; fix what fails (missing tools, hardcoded paths).
2. Add the old tags to the new runners -> both servers take jobs.
3. Pause the old runners (rollback = unpause).
4. After a few quiet weeks: unregister the old runners, switch off the 2016 server.

## Open items
- [ ] Verify the JFrog folder of every URL (several are assumed).
- [ ] `build-tools-2026` component list from the old 2026 instance (vswhere).
- [ ] SqlPackage path under Build Tools 2022 (PATH entry marked TODO).
- [ ] UiPath Studio `ADDLOCAL` features vs. the old server.
- [ ] Clean-up task trigger (day/time) from the old server.
- [ ] Is `sa_loitcr_cicd` a local admin on the old server? (`net localgroup administrators`)
- [ ] Certificates missing on the new server (compare `certificates.csv` locally).
- [ ] Non-default machine environment variables (names from `env_variables.csv`).
- [ ] Dynatrace package/arguments for the build server.
- [ ] Search the builds folder for `Pro2022` paths, `v4.6.1`, Blazor WebAssembly -> clean-up later.
- [ ] Inventories for other environments (the real server is production).
