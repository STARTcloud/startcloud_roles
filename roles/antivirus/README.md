# Ansible Role: Antivirus

Installs and configures antivirus software on Linux and Windows guests. Four engines are
supported, each gated by its own variable: ClamAV (Debian/Ubuntu and RHEL-family packages,
ClamWin via Chocolatey on Windows), Sophos (vendor installer on Linux and Windows), the
Arctic Wolf Agent (vendor package on Linux, vendor installer and Sysmon Assistant on Windows)
and Cylance (CylancePROTECT on Linux and Windows, CylanceOPTICS on Windows). A fifth gate
installs the malware scan tool set on Debian.

## Requirements

- Windows ClamAV installs use Chocolatey (`chocolatey.chocolatey` collection).
- Sophos installs download the vendor setup executable/script at provision time, so the
  guest needs outbound HTTPS access to the configured URL.

## Role Variables

Available variables are listed below, along with default values (see `defaults/main.yml`
and the OS files under `vars/`):

    run_tasks: true

Master gate — when false the role loads its variables but runs no tasks.

    install_clamav: false
    install_sophos: false

Which engines to install. Both default to off; the vendor variable files
(`vars/STARTcloud.yml`, `vars/Prominic.yml`, loaded when `vendor` is set) enable ClamAV.

    sophos_linux_url: ''
    sophos_windows_url: ''

Override the Sophos installer download locations.

    clamav_daemon_localsocket: /var/run/clamav/clamd.ctl

Local socket path the ClamAV daemon listens on (RHEL systems override this in
`vars/RedHat.yml`).

    clamav_daemon_configuration_changes:
      - regexp: "^.*Example$"
        state: absent
      - regexp: "^.*LocalSocket .*$"
        line: "LocalSocket {{ clamav_daemon_localsocket }}"

Line edits applied to the ClamAV daemon configuration. At minimum the `Example` line must
be removed and a socket opened for the daemon to start.

    clamav_daemon_state: started
    clamav_daemon_enabled: true
    clamav_freshclam_daemon_state: started
    clamav_freshclam_daemon_enabled: true

Service state and boot-enablement for the ClamAV and freshclam daemons.

    antivirus_hide_tray: true

Removes the antivirus tray icon from Windows startup (ClamWin's Run entry).

    install_arcticwolf: false

Installs the Arctic Wolf Agent, and on Windows the Sysmon Assistant beside it. Off by
default.

    arcticwolf_agent_version: "2026-01_47"
    arcticwolf_windows_installer: "arcticwolfagent-{{ arcticwolf_agent_version }}.msi"
    arcticwolf_customer_file: customer.json

The Windows Agent installer and the customer file Arctic Wolf ships with it. Both are
downloaded into one folder, because the installer reads the customer file beside it. The
customer file is never edited.

    arcticwolf_install_sysmon: true
    arcticwolf_sysmon_assistant_version: "1.0.6"
    arcticwolf_sysmon_binary_path: 'C:\Windows\System32\Sysmon64.exe'

The Sysmon Assistant on Windows. Its installer looks for `Sysmon64.exe` in its working
directory or in `System32`, so the binary is placed in `System32` first. The install is
retried (`arcticwolf_sysmon_retries`, `arcticwolf_sysmon_delay`) because Windows Installer
refuses it while the Agent installs its own modules.

    arcticwolf_linux_version: "2026-04_96"
    arcticwolf_linux_archive: ""
    arcticwolf_disable_agent_desktop: true

The Linux Agent zip of the node's distribution family; the calling play names it. It holds
one `.deb` or `.rpm` package and the customer file, which is placed at
`arcticwolf_customer_json_path` (`/tmp/customer.json`, the path Arctic Wolf requires) for the
install and removed after it. On Debian `rsyslog` is installed and started first.

    use_proxy: false

When true the downloads go through `http://{{ proxy_server }}:{{ proxy_port }}`.

Every Arctic Wolf file is fetched through the collection's shared `installer_url` pattern
(`installer_base_url`, `installer_org`, `installer_url_user`, `installer_url_pass` from the
`setup` role), with the product `arcticwolf_product` or `arcticwolf_sysmon_product`, the
release, the variant `arcticwolf_variant` and the file name. The play loads the `setup` role
before this one, with `run_tasks: false` where only its variables are wanted. A store that
takes a bearer token, such as a raw service-account key, gets it from `installer_url_bearer`
in `secrets`; it is then sent in place of the user and password. The Agent needs
outbound TCP 443 and 1514 to Arctic Wolf; a node that holds the Agent already is left as it
is.

    install_cylance: false

Installs CylancePROTECT, and on Windows CylanceOPTICS after it. Off by default.

    cylance_install_token: "{{ secrets.cylance_install_token }}"
    cylance_install_optics: true
    cylance_windows_legacy_max_build: 14393

The installation token comes from the Cylance console (Settings > Application) and is read
from the inventory's `secrets`. A Windows build above `cylance_windows_legacy_max_build`
takes `cylance_protect_version` and `cylance_optics_version`; an older one (Windows Server
2016 and before) takes the legacy pair `cylance_protect_legacy_version` and
`cylance_optics_legacy_version`. With `use_proxy` the agent's `ProxyServer` registry value
is written before the install and CylanceOPTICS is installed with `HYBRID=True`. Each
install is retried (`cylance_install_retries`, `cylance_install_delay`) because Windows
Installer refuses it while another install runs.

    cylance_linux_version: ""
    cylance_linux_archive: ""
    cylance_linux_zone: ""
    cylance_linux_install_ui: false

The Linux CylancePROTECT `.tgz` of the node's distribution; the calling play names it.
`config_defaults.txt` is written to `/opt/cylance` first, from `cylance_linux_config`; the
installer reads it and removes it. The open driver, the driver and the agent are installed
in that order, then the UI when `cylance_linux_install_ui` is true. The Cylance files are
fetched through the shared `installer_url` pattern, as the Arctic Wolf files are.

    install_scan_tools: false

Installs the malware scan tool set on Debian. Off by default. Each tool has its own switch,
so a play takes the tools it wants and leaves the rest out:

    scantools_packages: [chkrootkit, rkhunter, yara, unhide, lynis, curl, unzip]
    scantools_install_loki: true
    scantools_install_yara_rules: true
    scantools_install_thor: true
    scantools_install_script: true

`scantools_packages` is the list of distribution packages; a name removed from it is a tool
left out. Loki-RS lands in `/opt/loki` and is passed over on a node whose C library is older
than `scantools_loki_min_glibc`. The YARA Forge core rules land in `/opt/yara`. THOR Lite
lands in `/opt/thor`; its archive and its licence `scantools_thor_licence` are fetched
through the shared `installer_url` pattern with the product `scantools_thor_product`. The
script `scan`, a menu that mounts another machine's file systems read-only and runs the
tools against them, is placed at `scantools_script_path`. ClamAV stays under
`install_clamav`.

    scantools_loki_update: true
    scantools_thor_update: true

Run `loki-util update` and `thor-lite-util update` after the install. `thor-lite-util` reads
the proxy only from `HTTPS_PROXY` in its environment, which `use_proxy` supplies.

The lane installs the tools; it runs no scan.

Package lists, daemon names, and configuration paths are resolved per OS family from
`vars/Debian.yml` and `vars/RedHat.yml` (`clamav_packages`, `clamav_daemon`,
`clamav_freshclam_daemon`, `clamav_daemon_config_path`,
`clamav_freshclam_daemon_config_path`) and can be overridden by the calling play.

After ClamAV package changes, freshclam runs immediately (via handler flush) so virus
definitions exist before the daemons are started. On RHEL systems a
`clamd-freshclam.service` unit is templated in to run freshclam as a daemon.

## Dependencies

None.

## Example Playbook

    - hosts: all
      become: true
      vars:
        vendor: STARTcloud
      roles:
        - startcloud.startcloud_roles.antivirus

## License

GPL-2.0-or-later
