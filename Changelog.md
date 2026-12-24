# Changelog — UBUNTU22-CIS

## CIS Benchmark 3.0.0

## December 2026 - QA fixes

- audit binary: syver 0.20.0
- audit: pre-audit run skipped in check mode, workstation flag passed to run_audit.sh
- audit_system_type default Server
- audit bridge: sshd_config_file, sshd_limited, gui, squashfs_required and min_int_uid
- audit bridge: allowusers passed as set, connecting user not prepended
- audit default now benchmark_v3.0.0 - old name willnot work
- ci: PR pipelines triggered by pull_request, not pull_request_target; fork and Dependabot PRs skipped
- ci: first-interaction welcome job removed
- ci: PR pipelines merged into lockdown_workflow.yml
- ci: each run publishes its result as a pipeline badge
- ci: test instance destroyed unless debug is enabled
- ci: Dependabot update target set to the 3.0.0 benchmark line
- ci: actions/checkout 7.0.1, aws-actions/configure-aws-credentials 6.3.2
- ci: actions.lock added
- ci: add-to-project action pinned to v2.0.1
- README rendered from the canonical template
- README: pipeline badges read the published results
- automated/manual classification tags on every control
- loop_control labels removed
- shell tasks: pipefail and bash, or command
- check mode: package gates on auditd, aide, cron, time sync, pwquality, rsyslog, sudo, systemd-journal-remote and ufw
- route flush handlers: sysctl -w, no write to sysctl.conf
- Audit_immutable_fact: changed_when true, gate on kernel immutable state
- auditd immutable check: auditctl -s enabled 2
- Restart auditd: container and check mode gates, runs for auditd.conf changes
- 98_auditd_exception: never rules match the listed auid
- 99_auditd.rules: auid>=UID_MIN, auid!=unset
- Grub update handler failure no longer hidden
- mount handlers: fstab source, options, dump and passno kept
- connecting user and grub user shadow lookup: exact name match, locked account asserted
- interactive user discovery: exact name exclusions, /usr/bin/false and /usr/sbin/false excluded
- UID 0 discovery: prints names, no exit count
- UID_MIN discovery: gate fixed, runs before the audit
- unused interactive UID and pam file discovery removed
- parse_etc_password: single set_fact, no loop
- handlers flushed after the 5.3.x pam-configs changes
- 1.1.1.x: module unload tolerates in-use and builtin modules, in-use flags reboot
- 1.1.1.x: install lines use /bin/false
- 1.1.1.7: snap/squashfs discovery gated on its own rule
- 1.1.1.10: fs_with_cves.sh exits 99 on findings, not run in check mode before it is copied
- 1.1.2.x.1: partition checks named AUDIT
- 1.1.2.1.1-4: tmp.mount drop-in options from ubtu22cis_tmp_partition_mount_options
- 1.1.2.1.2-4: options applied to tmpfs /tmp in fstab
- 1.3.1.2: only apparmor=0 removed, grub.d files included
- 1.3.1.3-4: aa-enforce/aa-complain shell layout
- 1.4.1: grub user file mode 0700, hash hidden from logs
- 1.5.4: hard core values above 0 commented out
- 1.5.6: rule tag corrected
- 1.5.6: apport defaults written only while apport is installed
- 1.6.1: pam_motd lines commented once, no repeated comment markers
- 1.6.4: skipped when /etc/motd absent
- 1.7.1: gdm3 purged
- 1.7.2-1.7.3: gdm dconf profile and database
- 1.7.4: user dconf profile
- 1.7.4, 1.7.5: lock-enabled set and locked
- 1.7.7, 1.7.9: lock file names per benchmark
- 1.7.10: Enable=true commented in xdmcp block only
- 1.7.11: WaylandEnable=false in gdm3 custom.conf daemon section
- 2.1.2: avahi-daemon package removed
- 2.1.6, 2.1.15: automated tag typo
- 2.1.15: snmp tag
- 2.1.18: nginx-plus removed
- 2.1.20: xserver-common removed, skipped on desktops
- 2.1.21: exim4 loop fixed, postfix regexp anchored
- 3.1.1: grub cmdline check anchored
- 3.1.1: sysctl method set through the post sysctl update
- 3.1.2: wireless driver modules in use discovered from sysfs
- 3.1.2: wireless driver search recursive
- 3.1.2: wireless modules set install /bin/false and blacklisted, loaded module flags a reboot
- 3.2.1-3.2.4: modules set install /bin/false
- 3.2.1-3.2.4: modules unloaded, in use flags a reboot
- 4.1.2: ufw service unmasked before start
- 5.1.x: sshd settings anchored to unindented keywords and inserted above Include/Match
- 5.1.6, 5.1.15: Ciphers and MACs use ubtu22cis_sshd_config_file
- 5.1.8: DisableForwarding single lineinfile with handler notify
- 5.1.16: rule tag corrected
- 5.2.2: !use_pty removed from sudoers files
- 5.2.4: NOPASSWD regexp character class replaced by lookahead
- 5.2.4: ubtu22cis_sudoers_exclude_nopasswd_list users keep NOPASSWD, connecting-user password check skipped for them
- 5.2.6: timestamp_timeout discovery anchored to Defaults, -1 and spaced values replaced
- 5.3.1.x: latest pam packages installed without version gate
- 5.3.3.1.x: faillock option removal regexps fixed, pam-auth-update notified
- 5.3.3.1.3: root_unlock_time under 60 commented out in faillock.conf
- 5.3.3.3.x: pwhistory options set in the pam-configs profile
- 5.3.3.3.x, 5.3.3.4.3-4: profile discovery runs whichever rule tag is selected
- 5.3.3.4.x: pam_unix nullok, remember, hash and use_authtok edits target the profile lines
- 5.4.1.x: connecting-user match by exact name
- 5.4.1.5: inactive lock applied when ubtu22cis_uses_root is true
- 5.4.2.1, 5.4.2.2: audit and warn only, no account locked or regrouped
- 5.4.2.3: tagged audit, awk anchored
- 5.4.2.5: root PATH check no longer compares the item to root
- 5.4.2.6: root umask tightened in /root/.profile and /root/.bashrc
- 5.4.2.7: system accounts selected by UID
- 5.4.2.8: interactive list matched by exact name, accounts set to nologin locked same run
- 5.4.3.1: nologin lines commented out in /etc/shells
- 5.4.3.3: umask regexp anchored
- 5.4.3.3: only umask values less restrictive than 027 changed, in profile, bash.bashrc, login.defs and profile.d
- 5.4.3.3: 50-umask.sh leaves a stricter umask in place
- 6.1.1.1.2: audit-only, checks /etc/tmpfiles.d override
- 6.1.1.1.3: journald rotation defaults valid values
- 6.1.1.1.4: journald path only, zz drop-in
- 6.1.2.2: rsyslog started
- 6.1.2.3: zz drop-in, journald restarted
- 6.1.2.5: rsyslog config file discovery
- 6.1.3.1: find -L, benchmark file classes
- 6.2.1.3: audit=1 in GRUB_CMDLINE_LINUX only
- 6.2.1.4: audit_backlog_limit in GRUB_CMDLINE_LINUX only
- 6.2.1.3, 6.2.1.4: GRUB_CMDLINE_LINUX with a trailing comment matched
- 6.2.3.21: audit-only, check mode false
- 6.2.4.1, 6.2.4.3: hidden audit log files
- 6.3.1: postfix pulled in by aide set to loopback-only
- 6.3.2: timer started, service not run every converge
- 6.3.2: aidecheck timer OnCalendar order, timers.target
- 7.1.x: file state checks are list tests, hard links accepted
- 7.1.11: benchmark mount filter and exclusions, no touch
- 7.1.12: unowned file find runs
- 7.2.2: empty-password accounts locked
- 7.2.3: group check without pwck
- 7.2.5-7.2.7: pwck pipe removed
- 7.2.8: checks group names
- 7.2.9: ACLs on existing homes only
- 7.2.10: dot file mode, owner and group per benchmark; .forward and .rhosts warned

## October 2026 - QA fixes

- 2.1.10 and 5.1.7 notify moved off the block (addresses https://github.com/ansible-lockdown/UBUNTU22-CIS/pull/346) - Thank you @Lacedaemon
- 5.1.7 both sshd lines notify Restart sshd
- pam-configs templates: managed-by-ansible header removed (same as https://github.com/ansible-lockdown/UBUNTU24-CIS/issues/188) - Thank you @golflimaechoecho
- unix.j2 Password line ends {% endif +%}
- pwquality.j2 Password-Initial module line added
- pwhistory.j2 hardcoded enforce_for_root and try_first_pass removed
- pam_unix profile renamed to unix, ubtu22cis_pam_pwunix_file default unix
- 6.2.4.1 to 6.2.4.4 skip when auditd is absent (same as https://github.com/ansible-lockdown/UBUNTU24-CIS/issues/183) - Thank you @zac90
- 6.2.4.x audit log path defaults to /var/log/audit
- prelim auditd install gate checks audispd-plugins
- 1.4.1 00_user readable and executable by all (same as https://github.com/ansible-lockdown/UBUNTU24-CIS/issues/178) - Thank you @alexmroke
- 6.1.3.1 tolerates log files rotated during the run (same as https://github.com/ansible-lockdown/UBUNTU24-CIS/issues/68) - Thank you @bvegso
- 6.1.3.1 btmp, utmp, wtmp, lastlog and sssd logs task can now run
- 3.2.1 to 3.2.4 modprobe loops converted to per-item regexp and line pairs
- 3.2.1 blacklist writes dccp instead of cramfs
- 5.4.1.3 existing users set with --warndays instead of --maxdays
- 5.4.1.5 existing users with an empty or excessive INACTIVE now found
- 2.1.1 autofs masked when the package is not installed
- 7.1.13 SUID/SGID find expression corrected
- 7.2.7 duplicate user warning register name corrected
- 7.2.9 home directories set to g-w,o-rwx
- 7.2.10 manual intervention warning only when not ansible managed
- 2.3.1.1 and 6.2.1.2 use ansible.builtin.systemd
- 2.2.1, 2.3.2.2 and 2.3.3.3 given the patch tag
- 6.1.1.1.1 and 6.1.1.1.2 given the patch tag beside audit
- UFW IPT_SYSCTL task moved out of tags: always into section 4
- 1.1.2.1.1 and 1.1.2.2.1 warning count no longer raised for a separate partition
- 6.1.1.2.2 journal-upload.conf changes restart systemd-journal-upload
- 5.1.1 task names carry PATCH
- 5.4.2.5 trailing colon check reads the PATH value instead of echoing the command
- level tags aligned with the benchmark for 29 controls
- 1.1.2.3.1 to 1.1.2.7.1 tagged level 2
- route table flush handlers notified from post, gated on their flush facts
- /tmp systemd handler gated on ubtu22cis_tmp_svc, reloads and enables tmp.mount
- ansible_local replaced with ansible_facts
- Company name updated to MindPoint Group - A Quantum Sky Company
- unreachable Update_Initramfs and iptables persistence handlers removed
- unused ubtu22cis_skip_for_test removed
- vars/is_container.yml rule IDs moved to v3.0.0 numbering
- defaults section comments aligned to v3.0.0 control IDs
- unused tmp.mount.j2 template removed
- 1.3.1.3 and 1.3.1.4 fail on aa-complain and aa-enforce errors
- ubtu22cis_disruption_high passed to the audit

## Based on CIS v3.0.0 - Branch [v3.00_aug26]

- aug26_updates branch
  - 3.1.2: prelim wireless discovery used command with a glob, never matched, control never ran
  - 3.1.2: blacklist gated on stdout of a find register, blacklist file was never written
  - 3.1.2: kernel module path used ansible_kernel dot notation and a doubled slash
  - blacklist-wireless.conf.j2: iterates the find files list instead of stdout_lines
  - 1.7.x: dconf db name taken from the overridable variable instead of the raw register
  - prelim: dconf systemdb discovery gated on desktop_required as well as gui
  - Bridge: dconf db name no longer hardcoded to local
  - 4.1.4: ufw_allow_out_ports set to all raised an invalid loop error, loop is templated before when is evaluated ([#328](https://github.com/ansible-lockdown/UBUNTU22-CIS/issues/328), [#342](https://github.com/ansible-lockdown/UBUNTU22-CIS/pull/342)) - Thank you @tmeckel
  - defaults: ufw outbound comment renumbered from 4.1.5 to 4.1.4
  - CONTRIBUTING.rst replaced with canonical CONTRIBUTING.md, README section added
  - README: goss link moved to the krameff fork, binary size corrected to 16MB

- v3.00_aug26 branch
  - 6.1.3.x tasks never imported, control 6.1.3.1 never ran
  - pam_unix.j2 rule toggles used dot notation, 5.3.3.4.3 and 5.3.3.4.4 did nothing
  - grub user assert regated on set_boot_pass, blocked the play at defaults
  - prelim: removed RHEL8 distribution version assert
  - 2.1.18: unit typo ngnix.service corrected
  - 2.3.3.3: package and unit ntpd corrected to ntp
  - 6.1.1.2.4: journal-remote mask given package presence ternary
  - 1.5.5 and 5.3.3.3.1: sub-task IDs and titles corrected
  - Audit template renamed to lockdown_audit.yml.j2
  - Bridge: remote log server boolean and warning banner mappings fixed
  - Container gating moved to is_container.yml, apparmor, ipv6, auditd, ptrace, timesync added
  - Molecule: rule overrides and grub stub removed, role referenced by path
  - Goss version updated to krameff v0.5.0, checksums verified
  - Audit variables moved from defaults to vars/audit.yml
  - Titles updated for alignment
  - Bracket notation applied, symbolic modes, failed_when before register
  - Orphan chrony.conf.j2 and ntp.conf.j2 removed
  - Public only workflows removed, actions/checkout bumped
  - README emoticons removed, badge updated to x.com
  - titles updated
  - audit variables moved from var/audit.yml to defaults/main/audit.yml for easier override of values

## Based on CIS v3.0.0 - Branch [2026_Community_Updates]

### Fixed

- **prelim.yml:** Fixed mount UUID/LABEL loss — added fstab source parsing so handlers preserve UUID/LABEL entries instead of replacing them with `/dev/sdX` device names
- **cis_2.1.x.yml:** Added ternary masking to 2.1.1 autofs service mask task — prevents failure when autofs package is not installed
- **templates/tmp.mount.j2:** Fixed `Options:` (colon) to `Options=` (equals) in systemd mount unit — colon syntax is invalid and silently ignored by systemd
- **defaults/main.yml:** Added `ubtu22cis_tmp_partition_mount_options` variable for tmp.mount template
- **vars/is_container.yml:** Added missing `ubtu22cis_rule_6_2_1_1` to container skip list — auditd package install requires kernel audit subsystem unavailable in containers
- **18 files:** Added `lock_timeout: "{{ ubtu22cis_apt_lock_timeout }}"` to all remaining `ansible.builtin.package` tasks across the role — prevents apt/dpkg frontend lock failures when unattended-upgrades or other apt processes are running (extends fix for [#330](https://github.com/ansible-lockdown/UBUNTU22-CIS/issues/330))

### Already Fixed (verified in this pass)

- **pwck/getent SIGPIPE rc=141:** All pwck and getent tasks already use `failed_when: false` — no changes needed
- **UFW "all" loop error** ([#328](https://github.com/ansible-lockdown/UBUNTU22-CIS/issues/328)): Rule 4.1.4 already has separate `when` conditions for string `"all"` vs list of port dicts — no changes needed

---

## Based on CIS v3.0.0 - Branch [2026_April_QA]

### Molecule Testing

**Test Results:** Converge PASSED (ok=249, changed=84, failed=0), Verify PASSED (audit score improved: 209 → 140 failures)

#### Fixed (Molecule Findings)

- **Rule 3.1.2:** Fixed broken conditional — `prelim_wireless_adapters_exist` (registered dict) used directly as bool in `when:` clause, fails on ansible-core 2.19+. Added `is not skipped` guard + `.stdout | length > 0` check
- **post.yml:** Added missing `reboot_warning_changed_when` variable to `vars/main.yml` — referenced at post.yml:38 but never defined, causing fatal error during post-remediation
- **tasks/main.yml:** Added `community.docker.docker` to container connection detection — FQCN connection plugin was not recognized, preventing container variable loading

#### Changed (Molecule Findings)

- **vars/is_container.yml:** Added 44 auditd rules to container skip list — auditd service (6.2.1.2-4), configuration (6.2.2.1-20), and audit rules (6.2.3.1-21) all require kernel audit subsystem unavailable in containers

#### Fixed (Duplicate Register Variables)

- **post_remediation_audit.yml:** Renamed duplicate `post_audit_summary` to `post_audit_summary_json` and `post_audit_summary_documentation` (aligned with UB20-CIS convention)
- **pre_remediation_audit.yml:** Renamed duplicate `pre_audit_summary` to `pre_audit_summary_json` and `pre_audit_summary_documentation`
- **cis_1.1.2.2.x.yml:** Renamed `discovered_tmp_mount` to `discovered_dev_shm_mount` for /dev/shm mount check (was colliding with /tmp mount in cis_1.1.2.1.x.yml)
- **cis_1.3.1.x.yml:** Renamed `discovered_apparmor_pre_count` / `discovered_apparmor_post_count` in rule 1.3.1.3 to `discovered_apparmor_complain_pre_count` / `discovered_apparmor_complain_post_count` (was colliding with 1.3.1.4 enforce counts)
- **cis_6.2.1.x.yml:** Renamed `discovered_grub_cmdline_settings` in rule 6.2.1.3 to `discovered_grub_cmdline_audit_settings` and in rule 6.2.1.4 to `discovered_grub_cmdline_backlog_settings` (was colliding with 3.1.1 IPv6 grub check)

#### Added (Molecule Findings)

- **molecule/default/:** Docker test scenario for Ubuntu 22.04 with audit verification (molecule.yml, prepare.yml, converge.yml, verify.yml)
- **molecule/localhost/:** Delegated local test scenario (molecule.yml, converge.yml, verify.yml)
- **molecule/wsl/:** WSL delegated test scenario (molecule.yml, converge.yml, verify.yml)

#### Changed (Defaults & Code Quality)

- **defaults/main.yml:** Aligned header comments with UB20-CIS structure — added role identification, variable precedence warning, `system_is_container`, UID discovery variables (`discover_int_uid`, `min_int_uid`, `max_int_uid`), `system_is_ec2`, `ubtu22cis_skip_for_test`
- **defaults/main.yml:** Removed duplicate variables (`system_is_ec2`, `discover_int_uid`, `min_int_uid`, `max_int_uid`) that appeared twice after restructuring
- **tasks/main.yml:213:** Fixed last remaining absolute mode notation (`u=rwx,go=rx` → `go-w`) — all mode directives now use relative/negative notation matching UB20-CIS
- **48 shell tasks:** Added `set -o pipefail` to all `ansible.builtin.shell` tasks with pipes across 17 files using Lockdown standard multiline block style (`shell: |\n  set -o pipefail\n  command`) with `args: executable: /bin/bash` — Ubuntu's `/bin/sh` is `dash` which doesn't support pipefail
- **prelim.yml, cis_5.4.2.x.yml:** Fixed 3 escaped quote issues (`\"` → `"`) that broke when converting from inline to block scalar YAML style

#### Fixed (Community-Reported Issues)

- **cis_4.1.x.yml:** Fixed `ubtu22cis_ufw_allow_out_ports: "all"` causing `Invalid data passed to 'loop'` error — task now handles both string `"all"` (allow all outbound) and list of port dicts (specific ports). (fixes [#328](https://github.com/ansible-lockdown/UBUNTU22-CIS/issues/328)) - Thank you @tmeckel
- **prelim.yml, cis_1.2.2.x.yml, cis_6.3.x.yml:** Replaced 7 hardcoded `lock_timeout: 180` with configurable `ubtu22cis_apt_lock_timeout` variable — prevents apt/dpkg lock failures when unattended-upgrades is running. (fixes [#330](https://github.com/ansible-lockdown/UBUNTU22-CIS/issues/330)) - Thank you @tmeckel
- **cis_5.3.3.4.x.yml:** Added file existence check before `replace` on `/usr/share/pam-configs/pam_unix` for rules 5.3.3.4.2 and 5.3.3.4.3 — prevents failure when pam_unix config file doesn't exist.  5.3.3.4.3 referencing wrong variable (`discovered_pam_remember` → `discovered_pam_pwhash`). Fixed 5.3.3.4.4 wrong `when` condition (`discovered_pam_authtok | length` → `discovered_pam_authtok.stdout | length`)

#### Security

- **main.yml, cis_5.4.1.x.yml, cis_7.2.x.yml:** Added `no_log: true` to 8 tasks that read `/etc/shadow` — prevents password hashes from being exposed in Ansible logs and stdout

#### Code Style

- **24 tasks:** Converted single-item `when:` lists to inline format across 12 files — matches Lockdown convention
- **68 loop tasks:** Added `loop_control: label` to all loop/with_items tasks — prevents verbose item dumps in Ansible output. Also fixed `fix_loop_control.py` script bug that placed loop_control at block level instead of inner task level

#### Standards Alignment

- **cis_2.1.x.yml:** Applied package-aware masking pattern to 19 systemd mask tasks — uses `ternary(false, omit)` to only stop/disable services when the packageFixed is installed, preventing failures on systems where the package was never installed (aligned with Lockdown standards)
- **cis_3.1.x.yml:** Applied same ternary pattern to bluetooth service masking
- **tasks/main.yml:** Simplified root password check — replaced complex grep pattern with `awk '{print $2}'` and direct status check `stdout not in ['P', 'L']` (aligned with Lockdown standards)
- **60 discovery tasks:** Added `check_mode: false` to all shell/command tasks with `register:` across 25 files — ensures discovery tasks run in `--check` mode so dependent tasks don't fail on undefined variables (aligned with Lockdown standards)
- **34 discovery tasks:** Replaced broad `failed_when: false` with specific `failed_when: <var>.rc not in [0, 1]` — catches real errors (rc=2+) while allowing "no matches" (rc=1). Kept `failed_when: false` on action commands (chage, passwd, useradd) and pwck tasks (SIGPIPE rc=141) (aligned with Lockdown standards)
- **cis_1.1.2.1.x.yml:** Refactored tmp mount from monolithic template (`tmp.mount.j2`) to systemd drop-in directory pattern (`/etc/systemd/system/tmp.mount.d/60-options.conf`) — more maintainable, doesn't override entire mount unit (aligned with Lockdown standards)
- **58 loop_control labels:** Fixed indentation — `label:` must be indented 2 spaces under `loop_control:`, not at the same level

#### QA Validation

- Main QA tool: PASS on Rule Coverage, File Mode Quoting, Company Naming, Audit Template, FQCN Usage, Spell Check, Grammar Check
- Standalone checks: 306/306 rule coverage, 0 duplicate registers, 0 duplicate defaults, 0 absolute/octal modes
- Cross-repo validator: Report generated, no critical failures between remediation and audit repos

#### Known Pre-Existing Issues (not addressed in this QA pass)

- 3 undefined chrony template variables (`ubtu22cis_time_synchronization_servers`, `ubtu22cis_chrony_server_options`, `ubtu22cis_chrony_user`)
- 1 dotted notation in `pam_unix.j2` (`ubtu22cis_rule_5.3.3.4.x` should use underscores)
- 27 manual warn count block-level vars (auto-fixable)
- 6 verify.yml register prefix warnings (cosmetic — `verify_` prefix instead of standard `discovered_`)

---

### Added
- Initial v3.0.0 CIS benchmark implementation (306 controls)
- New Section 4: Host Based Firewall (UFW) controls
- Ansible facts gathering, fetch option for apt cache
- APT lock_timeout option for package operations
- APT purge lockout capability (thanks to @tmeckel)
- Ability to change max-concurrent processes for audit
- Port 53 UDP to outbound firewall rules
- Firewall port variables and conditionals (4.1.4)
- Enhanced 7.1.12 filesystem type exclusion variable
- aarch64 support for pre-audit setup conditions
- Syscalls table for all architectures
- NIST 800-53 values to task tags
- issue_message as now required field
- Missing variable for issue #296 from public repo

### Changed
- Complete section renumbering for CIS v3.0.0 (Section 4 = Firewall, ~290 controls renumbered)
- Company name and date alignment across all files
- Separated 6.2.4.1/3 tasks into distinct files
- Moved default variables to vars/main rather than set_fact
- Updated service script
- Improved logic for 5.4.1.1, 5.4.2.5, log file permissions
- Updated ansible facts logic
- Aligned with coding standards (lint, FQCN, mode quoting)
- Updated pre-commit hooks (multiple autoupdates)
- Renamed register variables to isolate for tasks
- Updated copy loop logic
- Changed 6.3.2.1 to use path instead of dest in module

### Fixed
- Handler typos (thanks to @dderemiah)
- tmp mount handler logic (thanks to #304 @huntermccallum)
- 5.4.2.5 improved tests and conditionals (thanks to #303 @numericillustration)
- Fix for #280 (thanks to @omeravner)
- Issue #287 addressed
- Issue #270 addressed (thanks to @bgro)
- exec bits for 1.4.1 (thanks to @dderemiah)
- Typo in register value 5.3.3.3.2
- Quotes on mode for ansible facts and spacing
- Multiple typo fixes across task files
- Type fix for firewall_ports variable
- Arch name to match Ansible-provided arch
- Conflict resolution for multiple files (post_remediation_audit, section 5/6)

### Removed
- Legacy options cleaned up

### Security
- Updated permissions across role files
- 6.1.3 added conditional for log file access
- Added supported_syscalls variable for auditd

---

## Based on CIS v3.0.0 - Feb 2026

- 7.1.12 enhancement
- Company naming alignment
- Legacy options removed
- pre-commit update
- apt purge lockout variable and rule updates thanks to @tmeckel
- Fixed handler auditd rules reload referencing undefined variable (old v2.0.0 rule 4.1.3.21 naming)
- Fixed aidecheck.timer.j2 template variable references to match defaults (ubtu22cis_aide_cron dict to individual vars)
- Fixed variable name bug in prelim.yml: ubtu22_sshd_config_file corrected to ubtu22cis_sshd_config_file
- Fixed spelling: logiles, Noe, thier, maxx, dicover, foe, fate, choses, e.gf
- Fixed grammar: repeated words (to to, of of, the the), subject-verb disagreements (This are, This have), and typos (can must, Wait to do, and or)
- Fixed comment phrasing: hashed out, product so cannot, one to specify, Clients Services
- Fixed inconsistent comment in goss template (dovecot-pop3 corrected to cyrus-imap)
- Fixed multiple consecutive spaces in comments across defaults/main.yml, templates, and prelim.yml
- Corrected grub user password assertion message in tasks/main.yml

## Based on CIS v3.0.0 - Dec 2025

- pre-commit update
- 4.1.4 ufw updated to include ntp port and improved logic
- 6.2.4.1/2/3 tasks separated
- aide service script updated

## Based on CIS v3.0.0 - Oct 2025

- Numbering changed
- CCI added where required
- overlay kernel module added
- /tmp updated
- cis levels changed for partitions
- xwayland for gdm disabled
- ipv4 and ipv6 sysctl separated
- ssh config file options
- UFW Only firewall documented now rewritten - check ports allowed etc

## Based on CIS v2.0.0

### Oct 2025

- Readme and workflows updated

### Sept 2025

- 5.4.2.5 improved thanks to @numericillustration
- tmp handler logic improved thanks to @huntermccallum
- audit now had the ability to adjust concurrent processes
- pre-commit updates
- grub handler update perms thanks to @dderemiah
- fixed handler typos for systemd thanks to @dderemiah
- updated auditd template logic - thanks to @matt-j-griffin

### May 2025 QA Fixes

- Typo fixes

> **Note:** CIS v3.0.0 is a rewrite of approx 75% of controls including reordering, new sections, and controls in differing sections. Do not migrate from v2.0.0 — use a clean v3.0.0 base.

## Based on CIS V1.0.0

### 1.1.1

- Huge thanks to @rostskadat (#175 - SSH default variables) and @DianaMariaDDM (#200 - tmp mount options)

### 1.1.0

- #223 thanks to @txsastre
- Audit moved to run prior to changes, improvements to content methods
- lint and tidy up, ansible version update
- unused filesystem added to container skip list, unused vars removed

### 1.0.9

- Updated audit command for multiple groups
- #144 usb-blacklisting thanks to @paulquevedojdrf
- #152 and #170 SSH validate thanks to @dderemiah and @twadelij
- #180 and #181 password reuse thanks to @DianaMariaDDM
- #182 pwquality enhancement thanks to @ma3s7ro
- #184 container config thanks to @ipruteanu-sie
- #204 reboot idempotent fix thanks to @bhuddah

### 1.0.8

- Updated goss binary to 0.4.4, moved audit variables to vars/audit.yml
- New audit_only function, removed dupes in audit config

### 1.0.7

- Thanks to @loz for testing and feedback
- 1.7.1 dynamic check, 4.1.4.1/4.1.4.5 improved logic
- SSH defaults, bootloader password, audit updates
- sshd ciphers/macs/kex now lists, CIS level corrections
- Rule 5.4.2 logic improvements thanks to @Petri, @Loz, @bgro
- Issues: #131, #148, #123, #132, #135, #136, #138-#145, #146, #151, #153, #154, #158, #161, #164

### 1.0.6

- Collections links updated for galaxy-ng changes
- Issues: #120, #121, #124, #125, #126, #128 — thanks to @zac90, @ipruteanu-sie, @dderemiah

### 1.0.5

- Updated import_tasks to state file
- Issues: #79, #80, #81, #82 thanks to @bgro; PR #63 thanks to @andrejzverev

### 1.0.4

- Goss version updated, linting, pre-commit added
- Issues: #59, #61, #62, #64, #67, #69

### 1.0.3

- Issues: #53, #54, #55 thanks to @zac90; PR #50 thanks to @rspataru
- Workflow updates, lint file updates, readme tidy up

### 1.0.2

- Issues: #35-#45 thanks to @zac90
- Mount command improvements, section 5.4 tags, umask improvements

### 1.0.1

- Issues: #25 (@bgro), #27 (@FaisalAli92), #30, #31, #33 (@zac90), #32 (@twadelij)
- PR #29 thanks to @treyperonne
- Improvements to prelim checks (#13)

### 1.0 - Initial CIS v1.0.0 release

- Issues: #25, #27; PR #5
- Ansible 2.10.1 minimum, FQCNs, audit alignment
- Default firewall now UFW, sysctl/syslog options added

### 0.9 - April 2023

- Yamllint, ansible-lint, FQCN checks
- PRs: #21 thanks to @IdrisDose
- Issues: #13-#20 thanks to @vdmkenny, @bgro
