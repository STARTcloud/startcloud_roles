# Changelog

All notable changes to the `startcloud.startcloud_roles` collection are
documented here.

## [0.6.0](https://github.com/STARTcloud/startcloud_roles/compare/v0.5.0...v0.6.0) (2026-12-19)


### Features

* an audit role records every program start and login and hands the records to syslog ([155f01e](https://github.com/STARTcloud/startcloud_roles/commit/155f01e87d7c67fd5624cf9af921da4c71bce0c8))
* dependencies removes no longer needed packages by default ([2800ed1](https://github.com/STARTcloud/startcloud_roles/commit/2800ed11cbd376fe1cba709ef8dae2abeffe64c7))
* gate SSH logins on pam-ciba push approval in lockdown ([bf64f4b](https://github.com/STARTcloud/startcloud_roles/commit/bf64f4bacc5969b4d46f7d0fdce77b507dfea6cf))
* lockdown key-only accounts for pam-ciba and silent interpreter discovery ([6b90f9b](https://github.com/STARTcloud/startcloud_roles/commit/6b90f9b97df2d3f463a866ba4434aefd1b9d9340))
* mirror sources, Proxmox repositories, reboot and Galera gates in dependencies ([19d8dff](https://github.com/STARTcloud/startcloud_roles/commit/19d8dff6078dd56f26cf1ae63c95da0971c71721))
* ntp engine choice with OmniOS and chrony lanes, ntp and openwrt playbooks ([8e40b04](https://github.com/STARTcloud/startcloud_roles/commit/8e40b04ca3db54fa0f9318c225d9b5a96615e18d))
* OpenWrt and Cisco IOS lanes for time servers, logs, SNMP and the access point upgrade, chosen by the inventory's ansible_os_family with no facts gathered ([352c2f7](https://github.com/STARTcloud/startcloud_roles/commit/352c2f7d8f08d6b8cfb27dfd73b087ba2858261f))
* OPNsense plugin that signs web GUI users in through an OpenID Provider ([b82ddc7](https://github.com/STARTcloud/startcloud_roles/commit/b82ddc7c978394d5bbfd1f2f2e60b2fa2d2e8046))
* pam-ciba trusts the key addresses and gates sudo for the accounts named in lockdown_pam_ciba_sudo_users ([543b502](https://github.com/STARTcloud/startcloud_roles/commit/543b502d8d9cb7acf0a11159e9ec124a1332482d))
* playbooks README that says how to run every playbook ([335ba54](https://github.com/STARTcloud/startcloud_roles/commit/335ba54b00761a6e13f2ceba1be50d8a4c229ba9))
* push a certbot lineage to FortiGate, NetScaler, Galera, UDS and VDI Health from ssl ([451a1f7](https://github.com/STARTcloud/startcloud_roles/commit/451a1f7f7529b8c0f6cc1646704b0ab262f7d14f))
* ssl role issues and renews an OPNsense firewall's web GUI certificate through its ACME client ([11e2e29](https://github.com/STARTcloud/startcloud_roles/commit/11e2e291e11b9da5518eb6e32be55b1f0495b0f4))
* ssl role issues and renews an OPNsense firewall's web GUI certificate through its ACME client ([20a9677](https://github.com/STARTcloud/startcloud_roles/commit/20a9677fe7a9556622d2f2e116543b8f9a855c71))
* syslog role sends and receives over TLS; ssl role enables certbot renewal and renders renewal hooks; snmp handlers skip in check mode on hosts without snmpd; monitoring play issues the collector certificate and covers outside hosts; openwrt play points logd at the collector ([a72143e](https://github.com/STARTcloud/startcloud_roles/commit/a72143e65f59830d3d8d8170aca4d62c72258fa0))
* syslog senders use TCP with a disk-backed queue and the collector listens on TCP; OmniOS rsyslog gets a work directory; openwrt play sets logd's transport from syslog_protocol ([01f38b0](https://github.com/STARTcloud/startcloud_roles/commit/01f38b0ec3efa49a81d787ebb101e3b0aaa92672))
* the antivirus role installs the Arctic Wolf Agent, Cylance and the malware scan tools, and site.yml gains the antivirus plays ([d5b09b7](https://github.com/STARTcloud/startcloud_roles/commit/d5b09b7a97c7660cbd0b943434bafe6503b94463))
* the dependencies and lockdown roles gain their OmniOS lanes ([d4ef62d](https://github.com/STARTcloud/startcloud_roles/commit/d4ef62def69b58ed7d5dec3539e782d6a6b28645))
* the motd role brands the home environment and OmniOS, and the hosts file reaches the Pis ([5099e28](https://github.com/STARTcloud/startcloud_roles/commit/5099e28bf865c331d5e83892bb4a1bb4de169e1f))
* the motd role brands the home environment and OmniOS, and the hosts file reaches the Pis ([0dc57e0](https://github.com/STARTcloud/startcloud_roles/commit/0dc57e047ed34fd500cc20a1f37b80c5ce578e30))
* the snmp role renders an extend line the host already holds and a read-write community ([debf6be](https://github.com/STARTcloud/startcloud_roles/commit/debf6be000b6dbd8e17c96dcac85ddb459d19b74))
* the update play passes the node's own extra_packages beside its extra_repos ([4e41d3f](https://github.com/STARTcloud/startcloud_roles/commit/4e41d3fc2f11d16bf2dbe3f1e45bf1e5332844d8))
* update for uds/ha environment work ([b168094](https://github.com/STARTcloud/startcloud_roles/commit/b168094b9a4353c91e020f79c66309d291c1cd57))
* update plays for the OPNsense firewall and the OpenWrt access points ([d14a708](https://github.com/STARTcloud/startcloud_roles/commit/d14a708b38ea76eca76193411377d989a43a3055))
* update, pam-ciba, hosts file and controller key playbooks ([e7c4693](https://github.com/STARTcloud/startcloud_roles/commit/e7c4693268ada599184dfa779f5c26dde58bec30))


### Bug Fixes

* a Windows node whose update fails is passed over and the window goes on ([7f2e683](https://github.com/STARTcloud/startcloud_roles/commit/7f2e6836f0b9b9a9eb4061a907deeed62b326db0))
* adding proxy to root user accounts using sudo ([f289c61](https://github.com/STARTcloud/startcloud_roles/commit/f289c611297882d122abf07adf2101781fd39b05))
* adding proxy to root user accounts using sudo ([e998f12](https://github.com/STARTcloud/startcloud_roles/commit/e998f121cd8213cd3dcb8a7a50e5335ad19d58bd))
* av ([3190402](https://github.com/STARTcloud/startcloud_roles/commit/319040265e45742aedbe3a6a0227c45680526b21))
* av ([1f3e5c6](https://github.com/STARTcloud/startcloud_roles/commit/1f3e5c6c00aa1b4f95f761d65dc104c41159b70b))
* av ([ccdb119](https://github.com/STARTcloud/startcloud_roles/commit/ccdb119e4ff244385dfe802202b2f9dbdc2694eb))
* ciba module work ([406a5ab](https://github.com/STARTcloud/startcloud_roles/commit/406a5ab4733011408c89ad93d7f964cd7103b46d))
* FreeBSD repository key download waits for its folder in a check run ([a1a5e95](https://github.com/STARTcloud/startcloud_roles/commit/a1a5e9549b182151afd81a52d17114c5b4da153b))
* let lockdown leave the startcloud account untouched ([a4a8d02](https://github.com/STARTcloud/startcloud_roles/commit/a4a8d02825bf565ffcf4d482f95079905f2e6448))
* lockdown no longer resets the ssh connection after the account rotation ([a3f1768](https://github.com/STARTcloud/startcloud_roles/commit/a3f17684a1cc3318baeb008df6510c56390063cf))
* lockdown replaces hand-placed pam-ciba lines and sshd drop-ins instead of adding beside them ([93f3352](https://github.com/STARTcloud/startcloud_roles/commit/93f3352e48b06683cce6a27b63c371d0e9667873))
* OmniOS lane skips a host whose update waits on a reboot, updates linked zones and polls the long upgrade ([1733d1f](https://github.com/STARTcloud/startcloud_roles/commit/1733d1ffbf77eb3ba5166827f4ec2765a5652bd2))
* opnsense play applies packages by default and reboots only when allowed after base and kernel; networking hostname read runs in check mode ([cb4236d](https://github.com/STARTcloud/startcloud_roles/commit/cb4236dcc48a16034d2c4a89555633ab22d86b01))
* pam-ciba health user keeps password login beside its key ([5314815](https://github.com/STARTcloud/startcloud_roles/commit/5314815824bec9a5aa585ed790c728ddb78f5695))
* pick the newest installed kernel by file time ([cc1bfdc](https://github.com/STARTcloud/startcloud_roles/commit/cc1bfdc95cc701e02401f8bcc643cfd05755b3dc))
* pin the mirror sources to the native architecture ([247ca4e](https://github.com/STARTcloud/startcloud_roles/commit/247ca4e465345639e0ae1a7fb68621d7afd1e8f6))
* proxy the repository key downloads and quote the Proxmox subscription check ([e8d3b01](https://github.com/STARTcloud/startcloud_roles/commit/e8d3b0165ac93af7d3896223ca047727336ba6cf))
* read-only command tasks run in check mode and nodejs installs its dependencies after the stale list is removed ([6c05656](https://github.com/STARTcloud/startcloud_roles/commit/6c056560790b4974681f07afdebe86052b48a0ba))
* some stuff ([5b2ccaa](https://github.com/STARTcloud/startcloud_roles/commit/5b2ccaa9c9f26fc5ea134633cc8da332461120c5))
* STARTcloud public pkg repository for OPNsense is the path-based address ([bf688f2](https://github.com/STARTcloud/startcloud_roles/commit/bf688f22bac7308315b75f0e78fa7f51f5cec2ab))
* the antivirus role loads its OS variables by the family name as the files are named ([b91c90f](https://github.com/STARTcloud/startcloud_roles/commit/b91c90f7a919a8f6874c1167893c966ee401b531))
* the dependencies role downloads a repository key only when its keyring is missing ([30ca070](https://github.com/STARTcloud/startcloud_roles/commit/30ca070ed4173020e76207e51bea29673037877b))
* the hosts file check and the syslog lane fit OmniOS ([cdce4f1](https://github.com/STARTcloud/startcloud_roles/commit/cdce4f1ffdc74a03ec6763e3148f6adb073bb544))
* the keepalived role installs the tools its check and tasks call ([1607bbc](https://github.com/STARTcloud/startcloud_roles/commit/1607bbce229981b1f1c1d5f29e60d99ab5433a4d))
* the NetScaler carries its name in the inventory ([32a6445](https://github.com/STARTcloud/startcloud_roles/commit/32a6445db14f7da4dcc5bd01b392cb8d53f74224))
* the NetScaler push reads the chain names the way the appliance run always did ([9343439](https://github.com/STARTcloud/startcloud_roles/commit/934343953e2c8a115229fea95c14ef490677590d))
* the ntp role drives ntpsec on Debian 12 and later ([7474c1f](https://github.com/STARTcloud/startcloud_roles/commit/7474c1f0ec3bac4deaaf1663e8c53a1fbb3e55f7))
* the ntp role skips its service steps in a check run that did not install the package ([b83d5bc](https://github.com/STARTcloud/startcloud_roles/commit/b83d5bc9bcefdc13754dc603852b857e433324ad))
* the pam-ciba play runs after the update plays, so a fresh node has its repositories before the package ([4875176](https://github.com/STARTcloud/startcloud_roles/commit/4875176f21e6fd35db29d59d59e2715752709e43))
* the playbooks find the collection from their own checkout and name no path ([bfa7312](https://github.com/STARTcloud/startcloud_roles/commit/bfa7312c40d2fabb2693388fdaa02b92492e9c53))
* the s2 controller holds the prominic.world lineage and pushes it to the staff VPN FortiGates ([1ebf5a0](https://github.com/STARTcloud/startcloud_roles/commit/1ebf5a04b7def1326c8863e172118ec59b239698))
* the ssl role pushes a lineage one way, through the node's own renewal hooks ([637404f](https://github.com/STARTcloud/startcloud_roles/commit/637404fcbb59874c86c491dcdaf1e7b022ad1634))
* the unreached check counts only the nodes inside the run's limit ([94e0477](https://github.com/STARTcloud/startcloud_roles/commit/94e0477f0c65480ac5a24828c2fe4f8be3e17b0d))
* the VCC root CA is committed and pushed to the proxies ([d2f9939](https://github.com/STARTcloud/startcloud_roles/commit/d2f99395b53a049dcec26e8da7ca38ba1c0219b2))
* the VCC root CA is committed and pushed to the proxies ([17c20c8](https://github.com/STARTcloud/startcloud_roles/commit/17c20c82dc6519fd644ae1b67892c6fa0428e483))
* the VCC root CA is committed and pushed to the proxies ([5cc324e](https://github.com/STARTcloud/startcloud_roles/commit/5cc324e80d3c11409cd989a04b223ffdc2781087))
* the VCC site runs from its VDI health VM as controller ([8192c71](https://github.com/STARTcloud/startcloud_roles/commit/8192c71ed32a74d0960a073dd23bf7630ed0a9d7))
* the VCC site runs from its VDI health VM as controller ([0a3bd36](https://github.com/STARTcloud/startcloud_roles/commit/0a3bd3688d36ccf9feaa57dce15c932c12fb320a))
* the window logs one file per run, pushes the certificates it renews and passes over what it cannot reach ([a3d9e71](https://github.com/STARTcloud/startcloud_roles/commit/a3d9e71c56af4cbc1f21f2d1970a011f0f94e5e7))
* the window updates Windows guests before their host, waits for a rebooted host's guests and fails on any node it never reached ([a3b6b22](https://github.com/STARTcloud/startcloud_roles/commit/a3b6b22491e81536f22092d8aab0ffa7b133c5ad))
* update the Raspberry Pis with the virtual machines ([86bfd86](https://github.com/STARTcloud/startcloud_roles/commit/86bfd86fbf8bfb251a08d9b5bfb351013509bcc3))

## [0.5.0](https://github.com/STARTcloud/startcloud_roles/compare/v0.4.4...v0.5.0) (2026-11-16)


### Features

* rename the docker role to container ([1114a10](https://github.com/STARTcloud/startcloud_roles/commit/1114a1027364208dd24aa2bff67407a2db4922e9))

## [0.4.4](https://github.com/STARTcloud/startcloud_roles/compare/v0.4.3...v0.4.4) (2026-11-04)


### Bug Fixes

* **guacamole:** make the guacamole-server and guacamole-client git refs configurable ([0b1650e](https://github.com/STARTcloud/startcloud_roles/commit/0b1650e08bfd048646c5a5f74f908ef37dabaea5))
* **guacamole:** make the guacamole-server and guacamole-client git refs configurable [#42](https://github.com/STARTcloud/startcloud_roles/issues/42) ([e3f7660](https://github.com/STARTcloud/startcloud_roles/commit/e3f7660b94c949409f3704708634d30b3a7a5f90))
* restart PostgreSQL for new locales after a scrubbed cluster is rebuilt ([5219a3b](https://github.com/STARTcloud/startcloud_roles/commit/5219a3b3642dcba19ed8203153fab74bb7145a22))
* restart PostgreSQL for new locales after a scrubbed cluster is rebuilt [#40](https://github.com/STARTcloud/startcloud_roles/issues/40) ([f2f5ee9](https://github.com/STARTcloud/startcloud_roles/commit/f2f5ee97a1cf4925e4d0e40da68a043cfa43bddd))

## [0.4.3](https://github.com/STARTcloud/startcloud_roles/compare/v0.4.2...v0.4.3) (2026-10-29)


### Bug Fixes

* **asterisk:** create the run directory on every start ([26c5526](https://github.com/STARTcloud/startcloud_roles/commit/26c55268bcc36b83cba8953876af59a9d8970133))
* create the Asterisk run directory on every start [#35](https://github.com/STARTcloud/startcloud_roles/issues/35) ([0960a03](https://github.com/STARTcloud/startcloud_roles/commit/0960a03fddad4d810a99c5b6ea0bad43fb2dcbe3))
* grow the root partition on NVMe and MMC disks ([c7dec02](https://github.com/STARTcloud/startcloud_roles/commit/c7dec02b09a0084b600ce2560f08b77fc774e526))
* grow the root partition on NVMe and MMC disks [#27](https://github.com/STARTcloud/startcloud_roles/issues/27) ([dfed267](https://github.com/STARTcloud/startcloud_roles/commit/dfed267ef18f3a7c04303e6d843c96f9900c45be))
* keep the Asterisk run directory across service stops [#35](https://github.com/STARTcloud/startcloud_roles/issues/35) ([eab9d8a](https://github.com/STARTcloud/startcloud_roles/commit/eab9d8aee5a61749a60ff5e7898adea38e39527a))
* restart PostgreSQL as soon as new locales are generated ([de3bf3c](https://github.com/STARTcloud/startcloud_roles/commit/de3bf3c81ad6a5ea12d15472b19934ea0b05df00))
* restart PostgreSQL as soon as new locales are generated [#29](https://github.com/STARTcloud/startcloud_roles/issues/29) ([a5f89b9](https://github.com/STARTcloud/startcloud_roles/commit/a5f89b99efd40e47bc6ab87e85ff5ee8cbb07c13))
* save port 80 stop/start hooks for standalone renewals [#37](https://github.com/STARTcloud/startcloud_roles/issues/37) ([023d5d4](https://github.com/STARTcloud/startcloud_roles/commit/023d5d4760f4300b9e881e45641f6ecee92ad74e))
* sdkman_java LATEST extractor reads the SDKMAN versions API ([900311c](https://github.com/STARTcloud/startcloud_roles/commit/900311c06667a9ed7d0539c961cc2047f7834719))
* some things not synced ([37325bc](https://github.com/STARTcloud/startcloud_roles/commit/37325bcae0bb1d793fb6968e32d34694b304476d))
* **ssl:** save port 80 stop/start hooks for standalone renewals ([6239c48](https://github.com/STARTcloud/startcloud_roles/commit/6239c48ec0437db3da98bbc0fbd364b7dfed6b33))
* switch the swap file on during the play ([ab8a8d8](https://github.com/STARTcloud/startcloud_roles/commit/ab8a8d8b86ec5eafcec3341a7922953d1670a55a))
* switch the swap file on during the play [#30](https://github.com/STARTcloud/startcloud_roles/issues/30) ([ec754f5](https://github.com/STARTcloud/startcloud_roles/commit/ec754f570cc64f40f6657dae993d727c0f2f213b))
* teams ([227e055](https://github.com/STARTcloud/startcloud_roles/commit/227e0552eae5b633bf8857a5919b759a544a3110))
* teams ([8d5abde](https://github.com/STARTcloud/startcloud_roles/commit/8d5abde7b89524dc5dae7a45704edd7139057dda))

## [0.4.2](https://github.com/STARTcloud/startcloud_roles/compare/v0.4.1...v0.4.2) (2026-10-08)


### Bug Fixes

* issue Cloudflare DNS-01 certificates with the same names as HTTP-01 ([2726f69](https://github.com/STARTcloud/startcloud_roles/commit/2726f696792e321015f0c2a8274d029fd61f09ac))

## [0.4.1](https://github.com/STARTcloud/startcloud_roles/compare/v0.4.0...v0.4.1) (2026-10-07)


### Bug Fixes

* issue Cloudflare DNS-01 certificates through the certbot Cloudflare plugin ([a4e0df0](https://github.com/STARTcloud/startcloud_roles/commit/a4e0df09cedf32b6b6f48880742d677fa8a44255))

## [0.4.0](https://github.com/STARTcloud/startcloud_roles/compare/v0.3.4...v0.4.0) (2026-10-07)


### Features

* issue DNS-01 certificates through the Cloudflare API ([45de02f](https://github.com/STARTcloud/startcloud_roles/commit/45de02fbbec8b82d7d8553c27457499a1008bd2f))

## [0.3.4](https://github.com/STARTcloud/startcloud_roles/compare/v0.3.3...v0.3.4) (2026-10-07)


### Bug Fixes

* dispatch collection releases to the VoltMX Go and Windows provisioners ([dc8092c](https://github.com/STARTcloud/startcloud_roles/commit/dc8092cf0663022d30ea7991f4ef29738c34758c))
* installer url changes ([0c0cee3](https://github.com/STARTcloud/startcloud_roles/commit/0c0cee3d33290dd75f6660a66b635af3a7d60957))
* let installer_url render before any role sets installer_file ([1a98ec4](https://github.com/STARTcloud/startcloud_roles/commit/1a98ec47b87a0878ede7dcc84f056ec31ebe92b3))
* pass repository secrets to molecule on release pushes ([8b86d25](https://github.com/STARTcloud/startcloud_roles/commit/8b86d252dad46c04dc0878628b1fe82b39d1dc07))
* updating specs and workflows ([aaf891e](https://github.com/STARTcloud/startcloud_roles/commit/aaf891e375dc92bdf864faa585ca34b5d81fdf1f))

## [0.3.3](https://github.com/STARTcloud/startcloud_roles/compare/v0.3.2...v0.3.3) (2026-09-10)


### Bug Fixes

* random stuff ([4fdad52](https://github.com/STARTcloud/startcloud_roles/commit/4fdad52f970401e918c98eeba3916f66c3c91041))
* read the release sha with the repo token so private dispatch works ([dc74049](https://github.com/STARTcloud/startcloud_roles/commit/dc74049bc473387bfd13a1a01a014f4549fa75cb))
* readme linting ([43c61a7](https://github.com/STARTcloud/startcloud_roles/commit/43c61a7f0f814e1accf4b72b7fb1169cc44a2184))
* sdkman updates ([8ce1681](https://github.com/STARTcloud/startcloud_roles/commit/8ce1681ca46e39d1afc63b2cb4d31383c3f15ba1))

## [0.3.2](https://github.com/STARTcloud/startcloud_roles/compare/v0.3.1...v0.3.2) (2026-09-02)


### Bug Fixes

* point the switchboard consumer at its PhoneSwitchBoard repo ([05c59dd](https://github.com/STARTcloud/startcloud_roles/commit/05c59dd4a9b31c11b8da569a519218c75fc8de86))

## [0.3.1](https://github.com/STARTcloud/startcloud_roles/compare/v0.3.0...v0.3.1) (2026-09-01)


### Bug Fixes

* updating logos and adding notifications to othe consumers ([6551fe1](https://github.com/STARTcloud/startcloud_roles/commit/6551fe11736270c91d51a6da389b666f4fd83563))

## [0.3.0](https://github.com/STARTcloud/startcloud_roles/compare/v0.2.1...v0.3.0) (2026-09-01)


### Features

* now watchdog service for clusters ([d253e52](https://github.com/STARTcloud/startcloud_roles/commit/d253e52b5f5fad77733e48d40fd2deab589a5fd9))


### Bug Fixes

* adding managed dirs for NFS shares ([cf2c903](https://github.com/STARTcloud/startcloud_roles/commit/cf2c90307c06ad922bc05b4fee754d63a73382f1))
* Adding Updates for VMs at DigitalOcean ([e7f04e4](https://github.com/STARTcloud/startcloud_roles/commit/e7f04e4144b3937c568aeff99f27a5c0064deba2))
* linting issues ([7206480](https://github.com/STARTcloud/startcloud_roles/commit/720648029000fb9e15ec93f854ff5cb1be44e9d7))
* SSL DNs challenges and java ([ad23941](https://github.com/STARTcloud/startcloud_roles/commit/ad23941c4eb109875c21bb2da87c8d857836e4f4))
* Type ([5dba02d](https://github.com/STARTcloud/startcloud_roles/commit/5dba02d8ca2a66db17e686bdfb820b9df7b38e76))
* updating NFS roles and Client for Support with Digital Ocean Workflows ([274d089](https://github.com/STARTcloud/startcloud_roles/commit/274d089b0baebf1e6688f6fff1fe790b38288802))
* updating to support some switchboard changes ([0e5aae9](https://github.com/STARTcloud/startcloud_roles/commit/0e5aae972a65714a459e1957538f4d2754d882c0))
* updating watchdog service ([3960df8](https://github.com/STARTcloud/startcloud_roles/commit/3960df8cfcceb685c1c83845c0b7a0d4b2149330))

## [0.2.1](https://github.com/STARTcloud/startcloud_roles/compare/v0.2.0...v0.2.1) (2026-08-10)


### Bug Fixes

* name deprecatitons ([fc48e2d](https://github.com/STARTcloud/startcloud_roles/commit/fc48e2d028c91d97e66387f4ed20c34d7aa519c2))

## [0.2.0](https://github.com/STARTcloud/startcloud_roles/compare/v0.1.2...v0.2.0) (2026-08-09)


### Features

* harden roles for per-service coordination and idempotent reruns ([c9ea8d4](https://github.com/STARTcloud/startcloud_roles/commit/c9ea8d41987af98733dbfd831c88857f066fdca8))
* support fixed uid and gid for the service account ([75f95b9](https://github.com/STARTcloud/startcloud_roles/commit/75f95b92fdbe2fdf42fd7cdfeae679371e995282))


### Bug Fixes

* adding cloud-init support for Digitial Ocean VMs ([6dac5e5](https://github.com/STARTcloud/startcloud_roles/commit/6dac5e5c690f33ec92f184190395e2400bddabca))
* adding more cloud providers to amazon ([9bb94ec](https://github.com/STARTcloud/startcloud_roles/commit/9bb94ec6ec802529707e644608810037c9296b52))
* adding more swithcboard updates ([2051ac4](https://github.com/STARTcloud/startcloud_roles/commit/2051ac4b1d45ea4cbb68877c6671e76f813d3226))
* adding some switchboard related vars to the base roels ([9c253e9](https://github.com/STARTcloud/startcloud_roles/commit/9c253e9c13506b7d40d45464c8dc922623b94b8b))
* Cleaning up Roles and adding molecule tests ([c861f8c](https://github.com/STARTcloud/startcloud_roles/commit/c861f8cc12d707dbffca6eaaeffdd445bfa72d34))
* make CI resolve collections from the workspace tree and drop the empty-vars include ([164d8b0](https://github.com/STARTcloud/startcloud_roles/commit/164d8b056b4553e5aab04eaf01d235da9bc63447))
* MPP Digital Ocean based Wix DNS'd stie changes and Switchboard changes ([4c1e806](https://github.com/STARTcloud/startcloud_roles/commit/4c1e8062cb5ba28bcebdd4b6c6edce5bc14c5916))
* startcloud DNS role ([fc318cd](https://github.com/STARTcloud/startcloud_roles/commit/fc318cde7b61e332e8216cbc42b65dcc0abd13c4))

## [0.1.2](https://github.com/STARTcloud/startcloud_roles/compare/v0.1.1...v0.1.2) (2026-07-28)


### Bug Fixes

* update provisioner system ([0437fdd](https://github.com/STARTcloud/startcloud_roles/commit/0437fddc4ca1eab9064eb135f6f5c006986ab1d4))

## [0.1.1](https://github.com/STARTcloud/startcloud_roles/compare/v0.1.0...v0.1.1) (2026-07-28)


### Bug Fixes

* asterisk role ([c168a2b](https://github.com/STARTcloud/startcloud_roles/commit/c168a2bf7b5b961cf07941e8e1ee86c0172bfbe4))
* CI/CD ([694e183](https://github.com/STARTcloud/startcloud_roles/commit/694e1838c41de2ca95a04efc96b60fab698b0c1f))
* haxe role ([092490d](https://github.com/STARTcloud/startcloud_roles/commit/092490decd58d5136f376c31631e939ae64aad80))
* networking for domino ([97ee290](https://github.com/STARTcloud/startcloud_roles/commit/97ee2903e86631b442c98b5563ab74d6e3b6c70f))
* networking for domino ([5c6c0d3](https://github.com/STARTcloud/startcloud_roles/commit/5c6c0d3cf5190aa126a0fb811d4857a8c787b89d))
* networking for domino ([97c924d](https://github.com/STARTcloud/startcloud_roles/commit/97c924db13597510ba1cdebc45baeb7fd873a243))
* updating sdkman role ([9381be5](https://github.com/STARTcloud/startcloud_roles/commit/9381be58ef13d668200dc64f8d3fd4a8be20f676))
* wrap overlong enabled_roles expression for ansible-lint ([55e5299](https://github.com/STARTcloud/startcloud_roles/commit/55e5299b37b787ef4707a21f463d810a523aa85d))

## [0.1.0](https://github.com/STARTcloud/startcloud_roles/compare/v0.0.1...v0.1.0) (2026-07-26)


### Features

* adding UDS Actor Role ([311363b](https://github.com/STARTcloud/startcloud_roles/commit/311363b206dbd2f1034c9a3111ef8a98d3e40e1e))
* fixing up the roles ([1dd4569](https://github.com/STARTcloud/startcloud_roles/commit/1dd45699815b5ca2b1e99d3475c14e6ec738225c))
* new role split quick start with Support bundle ([9ef5d5b](https://github.com/STARTcloud/startcloud_roles/commit/9ef5d5bfc973681e2ae27c37b4168cb34a18ac39))
* updating SSL cahin ([e89ea02](https://github.com/STARTcloud/startcloud_roles/commit/e89ea02209dbe70f44f98e1f4ebc92d2b3e0801c))
* Updating Windows Template ([015eb10](https://github.com/STARTcloud/startcloud_roles/commit/015eb10727585d4de17363b3832fd75c2ef307f8))
* windows setup ([16b488e](https://github.com/STARTcloud/startcloud_roles/commit/16b488ef18b80071ed04a5896be13a788cc024d3))
* windows setup ([bfb0439](https://github.com/STARTcloud/startcloud_roles/commit/bfb0439edcb8e9821681b66f76bc0cce9b1620ea))
* windows setup - Hostname ([e24b3a9](https://github.com/STARTcloud/startcloud_roles/commit/e24b3a959747423ecea4bfde90d07a91f26bfcb4))
* windows setup - Hostname ([1210244](https://github.com/STARTcloud/startcloud_roles/commit/121024489c1f07a7718f6fe11b9e1f79fecd5d17))
* windows setup - Hostname ([7b88ecc](https://github.com/STARTcloud/startcloud_roles/commit/7b88ecc03a2c761a1eee277776b81e8a3ad32cd2))
* windows setup - Hostname ([9de8909](https://github.com/STARTcloud/startcloud_roles/commit/9de89094820b674d6fb23e49243e45dca88051b6))
* windows setup - Hostname ([b097b04](https://github.com/STARTcloud/startcloud_roles/commit/b097b04c74132b0cb89e1a3d48a14cb8ee93388a))
* windows setup - Hostname ([2a47da9](https://github.com/STARTcloud/startcloud_roles/commit/2a47da995d3e3d28dee6421745f3c8482baaf7e4))
* windows setup - Hostname ([583998b](https://github.com/STARTcloud/startcloud_roles/commit/583998b03239ec902ee7fae1f1cda3a20bfa1a7a))
* windows setup - Hostname ([7464259](https://github.com/STARTcloud/startcloud_roles/commit/74642591c16bef71e6776c3322c77529d46b6416))
* windows setup - vendorizing -  antivirus ([2f07056](https://github.com/STARTcloud/startcloud_roles/commit/2f07056e8c136b1526225d8ce4ad0732a2eb966b))
* windows setup - vendorizing -  antivirus ([d25a218](https://github.com/STARTcloud/startcloud_roles/commit/d25a218ab2224598eb33d9fa7cea1e6ce9d4dc71))
* windows setup - vendorizing -  antivirus ([291feee](https://github.com/STARTcloud/startcloud_roles/commit/291feee15f5f159e2482df16616dff3bc51f54c7))
* windows setup - vendorizing -  antivirus ([5c735b3](https://github.com/STARTcloud/startcloud_roles/commit/5c735b379c74ff87ecda8c04eee335057b3c261c))
* windows setup - vendorizing -  antivirus ([7be4b57](https://github.com/STARTcloud/startcloud_roles/commit/7be4b5772378b8959b5268034821cd629499495a))
* windows setup - vendorizing -  antivirus ([bc4e4d5](https://github.com/STARTcloud/startcloud_roles/commit/bc4e4d5f0895826120d8239c182684ed4ad24ba7))
* windows setup - vendorizing -  antivirus ([1ed5b73](https://github.com/STARTcloud/startcloud_roles/commit/1ed5b73cd530c3da887ee7aab511e9692e5723b3))
* windows setup - vendorizing -  antivirus ([fbf80aa](https://github.com/STARTcloud/startcloud_roles/commit/fbf80aa9c2f14232862dc64b3d3cd6e5adf5c900))
* windows setup - vendorizing -  antivirus ([6bc8de9](https://github.com/STARTcloud/startcloud_roles/commit/6bc8de9a6fbde43b02b83fd191ee36536c7b81ae))
* windows setup - vendorizing -  antivirus ([1dcfc4f](https://github.com/STARTcloud/startcloud_roles/commit/1dcfc4f68d933eae87ba91b9e6092d4013b11097))
* windows setup - vendorizing -  antivirus ([2c72b11](https://github.com/STARTcloud/startcloud_roles/commit/2c72b11b1334b8b08ddf08fc0d7d08a5bfcd5dbf))
* windows setup - vendorizing -  antivirus ([f01392f](https://github.com/STARTcloud/startcloud_roles/commit/f01392fd334aa4f5798d6d6b1a025bfef3096b02))
* windows setup - vendorizing -  antivirus ([c55533b](https://github.com/STARTcloud/startcloud_roles/commit/c55533b3fe86689170058e6b07d7d5d3af2e1c37))
* windows setup - vendorizing -  antivirus ([45ebe8c](https://github.com/STARTcloud/startcloud_roles/commit/45ebe8c52eb75a446dbab47f2280fe8be6d96109))
* windows setup - vendorizing - choco ([633034c](https://github.com/STARTcloud/startcloud_roles/commit/633034cfad3c482dae8ee7836c79f536f19b363f))
* windows setup - vendorizing - choco ([10d2017](https://github.com/STARTcloud/startcloud_roles/commit/10d2017f6fc12b044f3a75a2a365c43d180ddc16))


### Bug Fixes

* adding agents API to haproxy default installs, adding api to ssl list ([5e8bc79](https://github.com/STARTcloud/startcloud_roles/commit/5e8bc79eae5b036290f4f81d9611478f3d95d09b))
* adding agents API to haproxy default installs, adding api to ssl list ([4cb3dd4](https://github.com/STARTcloud/startcloud_roles/commit/4cb3dd4c95c463636ec441382c09a3fdaca6d441))
* adding agents API to haproxy default installs, adding api to ssl list ([00a4d6c](https://github.com/STARTcloud/startcloud_roles/commit/00a4d6c1e39586b02e1ad91889308c1cedd5999d))
* adding environments file to runner service ([9d0b3bb](https://github.com/STARTcloud/startcloud_roles/commit/9d0b3bb08a74e7ac7a7efa60dcf5b1629edd6a57))
* adding environments file to runner service ([f0d2f5d](https://github.com/STARTcloud/startcloud_roles/commit/f0d2f5d2b758742c8520fde314e6d0e0ec5f18e9))
* adding new variable to allow secure deletion of files from other roles ([bc59462](https://github.com/STARTcloud/startcloud_roles/commit/bc59462b352325de1c3a4cfedef0fa3dc23c2ced))
* adding progress indicators to more roles and cleaning up ([be27de7](https://github.com/STARTcloud/startcloud_roles/commit/be27de75f63ae6a59103326989a0399ad44505e0))
* adding UTM Networking configs to networking role ([0a5a587](https://github.com/STARTcloud/startcloud_roles/commit/0a5a587e9cb5e5759bd8119956bc3d423295e5e8))
* adding xmlstarlet to dependencies ([4ce5d4c](https://github.com/STARTcloud/startcloud_roles/commit/4ce5d4c3a5ed78a9964cd82a1e369c061c279a97))
* adopt STARTcloud dev PKI - root CA trust anchor, chain serving, welcome-page root download, dead .pem references ([5e5705f](https://github.com/STARTcloud/startcloud_roles/commit/5e5705f199b467368a085fc46a425ff5476ac808))
* AI SLOP, used domino_organization instead of organization, making this SSL role depending on fucking domino. . ([91f6112](https://github.com/STARTcloud/startcloud_roles/commit/91f611285b1e4b32b34282cba725691df73bdea8))
* ai'S FUCKING BULLSHIT ([8379a07](https://github.com/STARTcloud/startcloud_roles/commit/8379a0778749d93cbdc08023560a144e9a9b3e87))
* allow_duplicates: false ([1094209](https://github.com/STARTcloud/startcloud_roles/commit/109420979b6d4e216c37fca08b2b12de321a6841))
* ansible deprecations ([ba2f723](https://github.com/STARTcloud/startcloud_roles/commit/ba2f723f9a522fab6f592f06bf8cfad9397a7891))
* ansible linting ([d9625d7](https://github.com/STARTcloud/startcloud_roles/commit/d9625d738f19eb4cc864bd9ab799356e2c16026d))
* ansible linting ([4e97b74](https://github.com/STARTcloud/startcloud_roles/commit/4e97b7438ee4ce678a0d7f1b8c20a886372790a9))
* auditing more linux roles 92 roles ran and tested ([3eba0a6](https://github.com/STARTcloud/startcloud_roles/commit/3eba0a6f4c6b681b76105c78103d6e717c8acf4b))
* auditing more linux roles 94 roles ran and tested and full delete/build cycle ([07c7c4a](https://github.com/STARTcloud/startcloud_roles/commit/07c7c4a461a0d3af4cb137a2ad4c619b4dbbca77))
* auditing more linux roles 94 roles ran and tested and full delete/build cycle ([c116ad4](https://github.com/STARTcloud/startcloud_roles/commit/c116ad444a94bf5126580b54d936c6758fa514b4))
* av defaults for Jinja2 Ansible changes ([83e70f7](https://github.com/STARTcloud/startcloud_roles/commit/83e70f7fd07e360a849acf42c0d44fab95914f9c))
* db2 and package repo updates ([9df3cae](https://github.com/STARTcloud/startcloud_roles/commit/9df3caee283f9870bb7517d9e94e8961dcf382fc))
* debian LE haproxy ansible host service not found ([988dd39](https://github.com/STARTcloud/startcloud_roles/commit/988dd3950130ea91c2ad02701b62a293233dacda))
* debian LE haproxy ansible host service not found ([cb6a7ac](https://github.com/STARTcloud/startcloud_roles/commit/cb6a7ac6256366cdc2a7c3a9879ce32c1be96067))
* debian LE haproxy ansible host service not found ([21084ce](https://github.com/STARTcloud/startcloud_roles/commit/21084ce8d47c454324824d4952a53768f8c4ba96))
* debian LE haproxy ansible host service not found ([95971d3](https://github.com/STARTcloud/startcloud_roles/commit/95971d38b575bd00d6fa2402dccbe3c872c1fad0))
* debian LE haproxy ansible host service not found ([0a7c1b8](https://github.com/STARTcloud/startcloud_roles/commit/0a7c1b8e9bfc125a39581d85bc223ef39a0cdbc8))
* disable sac profile loading ([893f214](https://github.com/STARTcloud/startcloud_roles/commit/893f2144958f9357fad2e8631158d8174a61c1c4))
* disable sac profile loading ([b605991](https://github.com/STARTcloud/startcloud_roles/commit/b605991830e54489f7a22c247a758d063475f191))
* disable sac profile loading ([2df2224](https://github.com/STARTcloud/startcloud_roles/commit/2df2224132ebe8438dda045ad7f73c253947264a))
* disks ansible new reqs ([e40d9cf](https://github.com/STARTcloud/startcloud_roles/commit/e40d9cf11e5325f709f641348fa99c2d6520f482))
* email variables reuse ([ad0a4b8](https://github.com/STARTcloud/startcloud_roles/commit/ad0a4b8a0e97ab11165ced6755c5799730038542))
* Fixing Licensing files and more linting ([e9b2855](https://github.com/STARTcloud/startcloud_roles/commit/e9b28550acfeac162093ca8626a0c50607a87700))
* Fixing Licensing files and more linting ([35377ff](https://github.com/STARTcloud/startcloud_roles/commit/35377ffb80bfcb1ee3e4e897fa69b22f9f24a8f5))
* fixing release please again because AI is fucking stupid ([30df8dc](https://github.com/STARTcloud/startcloud_roles/commit/30df8dc235990623f2ddb61bf162b309f1605dde))
* fixing release please again because AI is fucking stupid ([bb654ca](https://github.com/STARTcloud/startcloud_roles/commit/bb654caecffde9ae10ac6b7e3266c7344e8dfc35))
* for Lucians Template that lacks NetworkManager ([fb6514f](https://github.com/STARTcloud/startcloud_roles/commit/fb6514f5f845f85ba4888fe890ba0d51f39dea09))
* gate xen drivers ([88d18ad](https://github.com/STARTcloud/startcloud_roles/commit/88d18adb77fdcb41b2688ab2a9a626051c54fe01))
* haproxy fails when quick start is disabled on prod machines ([0b2c885](https://github.com/STARTcloud/startcloud_roles/commit/0b2c8858de6fc79dbb6c8bb22c793ac557b90d47))
* hostname on Windows ([ec221c5](https://github.com/STARTcloud/startcloud_roles/commit/ec221c500fb84a9113c4171d7a081f8362dd9900))
* include git by default for its openssl and update ssl role ([f971abc](https://github.com/STARTcloud/startcloud_roles/commit/f971abcb0432247cd5ba67d7ca456150e3f56a02))
* including new nfs client role ([1bdb619](https://github.com/STARTcloud/startcloud_roles/commit/1bdb6198b7e2f4485e8789ef2d3dfb9b56690280))
* increasing domino timeout for slower machines ([eb47679](https://github.com/STARTcloud/startcloud_roles/commit/eb47679f55b6038370184fce13a6f34fc627cb3d))
* indentiation on disable networkManger ([3a3ef72](https://github.com/STARTcloud/startcloud_roles/commit/3a3ef725dbe842e10b59f61cc30843e71e2f4782))
* initial pass on fixing up roles ([d9b9e86](https://github.com/STARTcloud/startcloud_roles/commit/d9b9e86ba2f469c3eefbfad7fcba11a523151c46))
* LetsEncrypt chain added to combined cert ([931fa43](https://github.com/STARTcloud/startcloud_roles/commit/931fa4348fd9e238c6f61944d618ae7e8be3a8cb))
* linting cleanup scripts and adding additional image to theme ([f6d7476](https://github.com/STARTcloud/startcloud_roles/commit/f6d7476d72dfd9a08b6e5dadadd321179dfef786))
* linting more roles ([039898c](https://github.com/STARTcloud/startcloud_roles/commit/039898ce558f63ea116cf7b9e6da5c168d79179a))
* linting more roles ([2d3095c](https://github.com/STARTcloud/startcloud_roles/commit/2d3095cff3d0b4fb023ad0bc08fd6b587090c18d))
* lockdown role ([a8bc41c](https://github.com/STARTcloud/startcloud_roles/commit/a8bc41ce405a7d6c874582aac347346eaa9bf4aa))
* Lockdown role ([2e0ea2f](https://github.com/STARTcloud/startcloud_roles/commit/2e0ea2fec38c45555aa190ff4d0c66417dc56006))
* more role cleanup ([7eda64d](https://github.com/STARTcloud/startcloud_roles/commit/7eda64dc8a540701eb84c09b3e0c47882473a949))
* motd ([3ddb458](https://github.com/STARTcloud/startcloud_roles/commit/3ddb458782540ee54831037d2a11f1b3f4d36517))
* motd ([5538c40](https://github.com/STARTcloud/startcloud_roles/commit/5538c4066b091bc9f3503708460cd5b96d6f1d50))
* motd ([0206b3d](https://github.com/STARTcloud/startcloud_roles/commit/0206b3dd8f6cff45342b55a38605e2701d2b2c3e))
* motd ([55bee61](https://github.com/STARTcloud/startcloud_roles/commit/55bee61d3ce83208d8d14dc80ed0699e467bac5b))
* moving and renaming domino_intaller_base_url to generic intaller_base_url(and related vars) ([72981f1](https://github.com/STARTcloud/startcloud_roles/commit/72981f17a2a489d69f1a638b700eb678d657f4af))
* mysql linting roles ([855d9f0](https://github.com/STARTcloud/startcloud_roles/commit/855d9f05d4fbced8ce305dcdc102f2b1dd4893b2))
* no more progress role! ([84e00e1](https://github.com/STARTcloud/startcloud_roles/commit/84e00e14675c55f06c2d958f1db54fdcff60a14a))
* ntp for debian 13 build ([f1ab8d1](https://github.com/STARTcloud/startcloud_roles/commit/f1ab8d1b487b787c4cdab281bc15c677b09d632e))
* ntp for debian 13 build ([c2f6f02](https://github.com/STARTcloud/startcloud_roles/commit/c2f6f0297f55017c23d13ddac9be533ba828a8f0))
* opensense roles ([b023706](https://github.com/STARTcloud/startcloud_roles/commit/b023706ad4b24c2e81a5d7386c5200871020445c))
* opensense roles ([47313ed](https://github.com/STARTcloud/startcloud_roles/commit/47313edf59d0e4dc98374a75b707bb75bcfca50f))
* opensense roles ([2723fe9](https://github.com/STARTcloud/startcloud_roles/commit/2723fe9dd9a79efd1c24d3a03217d410ad0604c1))
* opensense roles ([37c07ef](https://github.com/STARTcloud/startcloud_roles/commit/37c07ef1fa7371db32e1a544f1ed2592a4932f47))
* opensense roles ([fdd8fc0](https://github.com/STARTcloud/startcloud_roles/commit/fdd8fc02116f652ecf74f09f33902904a2966e15))
* opensense roles ([993cd39](https://github.com/STARTcloud/startcloud_roles/commit/993cd3937db48fd95b778c87bd0d91cd20af4af1))
* opensense roles ([15c0222](https://github.com/STARTcloud/startcloud_roles/commit/15c0222598f159a860d37cab2e79ae371a24f747))
* path to SHI ([8e94d73](https://github.com/STARTcloud/startcloud_roles/commit/8e94d73749be06880123da863b5eba1b7f7fcf80))
* preparing ansible tasks for new standards ([0373c1d](https://github.com/STARTcloud/startcloud_roles/commit/0373c1d5c1c757d4ed5a75707303f62abeaffc8f))
* preparing voltmx go role ([17b405e](https://github.com/STARTcloud/startcloud_roles/commit/17b405e660adf04d17d69d3c1b9b116d2353db6e))
* Prominic specific packages ([354c99b](https://github.com/STARTcloud/startcloud_roles/commit/354c99bc706c8be72c14186eda460d8e0e411b4a))
* Prominic specific packages ([607af74](https://github.com/STARTcloud/startcloud_roles/commit/607af741d695e3c6540f4a1d7c6b62cd7403ca81))
* Prominic specific packages ([dc5b4f3](https://github.com/STARTcloud/startcloud_roles/commit/dc5b4f3b8810f280de348d39ff000280ae2d82c9))
* Prominic specific packages ([342f98d](https://github.com/STARTcloud/startcloud_roles/commit/342f98dd687c220a97c844ea0145f3651de23315))
* Prominic specific packages ([7823ec4](https://github.com/STARTcloud/startcloud_roles/commit/7823ec4919266d2b68e20296c608093e42c42b6c))
* Prominic specific packages ([41387e6](https://github.com/STARTcloud/startcloud_roles/commit/41387e66572d14b626ca0f61387e10462543a51a))
* Prominic specific packages ([d90d7e4](https://github.com/STARTcloud/startcloud_roles/commit/d90d7e4664c87c1903823c15b7b9c68ffc31e8b8))
* Prominic specific packages ([5db03e4](https://github.com/STARTcloud/startcloud_roles/commit/5db03e46d974abca398c472cbb073fb9597a42b7))
* Prominic specific packages ([f44994f](https://github.com/STARTcloud/startcloud_roles/commit/f44994f058f9cf84e2cbbb6785fa1da5cf10b72b))
* Prominic specific packages ([e795177](https://github.com/STARTcloud/startcloud_roles/commit/e79517781f4a0ecf91b02dad1b840612beee5b19))
* Prominic specific packages ([b1ac3ed](https://github.com/STARTcloud/startcloud_roles/commit/b1ac3edac5ee83106cf7249789db079df1080554))
* Prominic specific packages ([f511cad](https://github.com/STARTcloud/startcloud_roles/commit/f511cad6a3e86fac8baa0a031abd750678895983))
* Prominic specific packages ([f5f298a](https://github.com/STARTcloud/startcloud_roles/commit/f5f298a10fb7c5e51de1b52419783a911f65f974))
* Prominic specific packages ([a6f80b3](https://github.com/STARTcloud/startcloud_roles/commit/a6f80b3005a9f681a3da3607160573da385a222a))
* Prominic specific packages ([8d156b4](https://github.com/STARTcloud/startcloud_roles/commit/8d156b460a3c6c9e47225f739ad2e0db11a08383))
* Prominic specific packages ([03c95f3](https://github.com/STARTcloud/startcloud_roles/commit/03c95f3aa5559906cdb7e3a7629ab08132530fdc))
* Prominic specific packages ([12aedf2](https://github.com/STARTcloud/startcloud_roles/commit/12aedf2cb619d687cd65d1b1ea13a25d4f17d4c6))
* Prominic specific packages ([39e2a95](https://github.com/STARTcloud/startcloud_roles/commit/39e2a95e8f64fdcdb4c51886d804275bd922c077))
* Prominic specific packages ([c58174e](https://github.com/STARTcloud/startcloud_roles/commit/c58174ed20179234b9be479893ca91983f8ff2b4))
* Prominic specific packages ([1549d17](https://github.com/STARTcloud/startcloud_roles/commit/1549d17c181477933da89778ad0bd3c5c81c2474))
* Prominic specific packages ([695d961](https://github.com/STARTcloud/startcloud_roles/commit/695d961b8e4eac67adae778f3ea24be028cf4e1d))
* Prominic specific packages ([8be4833](https://github.com/STARTcloud/startcloud_roles/commit/8be48333e34a2951852ffc8a385fa220dd48a1e2))
* Prominic specific packages ([457583f](https://github.com/STARTcloud/startcloud_roles/commit/457583f868077f08d9c40d2b2896d50393d6e7d9))
* Prominic specific packages ([97f9cb7](https://github.com/STARTcloud/startcloud_roles/commit/97f9cb72b695a7bc3d77ad6fdcf0e300604c592c))
* Prominic specific packages ([d37995b](https://github.com/STARTcloud/startcloud_roles/commit/d37995b55fc09e6b328b5fc3c344d4a4f0627d41))
* readding haproxy html template files ([784f7fd](https://github.com/STARTcloud/startcloud_roles/commit/784f7fda1620631e0eec5a73f49433611435ee5c))
* removing handler ([d40aa5c](https://github.com/STARTcloud/startcloud_roles/commit/d40aa5cfc75b04bb01c65c8933fe49be50cc0f91))
* removing handler ([3653116](https://github.com/STARTcloud/startcloud_roles/commit/365311667001ed1f8030853c5356d8a13b9cc2ad))
* removing port 80 backup servers and updating the quick start to be more secure ([e0eb4cf](https://github.com/STARTcloud/startcloud_roles/commit/e0eb4cffc65780e5dafe8539cc8802a402862b30))
* removing unused roles and more linting ([2681237](https://github.com/STARTcloud/startcloud_roles/commit/2681237b9d0d1801935261fbe23277a4fe488dc3))
* RP ([eac4c34](https://github.com/STARTcloud/startcloud_roles/commit/eac4c341f9a95da8b072c09980367f5062b6026a))
* runner handlers and start post install ([ed8021b](https://github.com/STARTcloud/startcloud_roles/commit/ed8021bdf703a8c5b747480f02e2033eb42f24e3))
* runner to be able to clean up previously named instances ([1484603](https://github.com/STARTcloud/startcloud_roles/commit/1484603fbe29b879b0374692cb31e6041b993ae2))
* runner to be able to clean up previously named instances ([21222d5](https://github.com/STARTcloud/startcloud_roles/commit/21222d5fac527bc2b2541922737a1558508f9f77))
* setup roles ([b585597](https://github.com/STARTcloud/startcloud_roles/commit/b585597986096a790636bbb761e9a99baa0f607f))
* slurp instead of lookup? ([461a803](https://github.com/STARTcloud/startcloud_roles/commit/461a803110dbf6fb762d7e1f9b440a975a97b40d))
* snmp for debian 13 build ([e285af4](https://github.com/STARTcloud/startcloud_roles/commit/e285af4a18862610d8bade90d11e3c47b4304225))
* snmp for debian 13 build ([5421451](https://github.com/STARTcloud/startcloud_roles/commit/5421451fe20757641fd52ef6471a17b6f1437f11))
* snmp for debian 13 build ([2d5a74e](https://github.com/STARTcloud/startcloud_roles/commit/2d5a74eb87d337150591efd41c03b5a5874cc3e2))
* snmp for debian 13 build ([92b3540](https://github.com/STARTcloud/startcloud_roles/commit/92b3540ace0e1fb12d39192aa0f760294d7b9a69))
* snmp for debian 13 build ([8e46d11](https://github.com/STARTcloud/startcloud_roles/commit/8e46d11fe62030cad215264bcea633b79e741096))
* ssl renewals ([27b83b5](https://github.com/STARTcloud/startcloud_roles/commit/27b83b55a22ab6d76d0465a92b252de691fd11ca))
* ssls on debian, dns entries list was empty, add github runner role ([9e96d53](https://github.com/STARTcloud/startcloud_roles/commit/9e96d53c10bd381fbedb7f4e3d1149757f75046f))
* ssls on debian, dns entries list was empty, add github runner role ([96cfebf](https://github.com/STARTcloud/startcloud_roles/commit/96cfebf5c4eaba622f59e1e37ff8976c08bd96ad))
* startcloud bgi ([8a957d5](https://github.com/STARTcloud/startcloud_roles/commit/8a957d52088f97d1ef1f5ca0e28f744fcf4df867))
* startcloud_theme ([22246d1](https://github.com/STARTcloud/startcloud_roles/commit/22246d1bdddfa800e80f24eda6633cb235b5c2c4))
* submodules ([e3a4617](https://github.com/STARTcloud/startcloud_roles/commit/e3a4617672cf89ad5341e174f71c2db0e3575638))
* Supposedly safe changes to make the lint happy but also maintain functionality ([cb981ab](https://github.com/STARTcloud/startcloud_roles/commit/cb981abd0a5b0ea4e9dbc06f4cb19926995dd531))
* uds actor win_stat module ([f602f83](https://github.com/STARTcloud/startcloud_roles/commit/f602f8353e0701a8b3c0c5ccc55c599c62edf9e5))
* uds actor win_stat module ([60943a0](https://github.com/STARTcloud/startcloud_roles/commit/60943a08e2fc7b0d74610b98ab414b9c01fa5690))
* update grub installation commands to use detected boot disk ([18e4ecf](https://github.com/STARTcloud/startcloud_roles/commit/18e4ecfe6f1388537aa2d911f82b21f4b4f7bdd0))
* update VBTC ([9210d19](https://github.com/STARTcloud/startcloud_roles/commit/9210d199cd1a7cf44b9f2b7986f817dcd671f744))
* update web-terminal permissions ([ef9a229](https://github.com/STARTcloud/startcloud_roles/commit/ef9a2295331e190730f60d5fa2ff47d0476fac92))
* update web-terminal permissions ([cf34cb7](https://github.com/STARTcloud/startcloud_roles/commit/cf34cb76d3cda54775ff0dc2d74f13cec2dc01ab))
* update web-terminal permissions ([2667cc3](https://github.com/STARTcloud/startcloud_roles/commit/2667cc32f0b79b19c447739c2a15c447f0709968))
* update web-terminal permissions ([6341c9b](https://github.com/STARTcloud/startcloud_roles/commit/6341c9b05dc1577057297b014a7125dade3bf0b5))
* update web-terminal permissions ([9e9e456](https://github.com/STARTcloud/startcloud_roles/commit/9e9e45628e6c5123e97ca0a9b8fd398857fde9f9))
* updating ansible deprecations ([cf052eb](https://github.com/STARTcloud/startcloud_roles/commit/cf052eb557ffd80782f32a3249c467f47d0cae8d))
* updating default password ([5bdf52b](https://github.com/STARTcloud/startcloud_roles/commit/5bdf52bb4e33f5fd7caa2846b22fc190230ad7cf))
* updating lock screens ([9be4192](https://github.com/STARTcloud/startcloud_roles/commit/9be4192458bab907ae2fd5a08de0eff99249dce1))
* updating lock screens ([5ec0499](https://github.com/STARTcloud/startcloud_roles/commit/5ec049957b2a9986c33872dc1b9b00998b1a0908))
* Updating MySQL Role ([3eb947c](https://github.com/STARTcloud/startcloud_roles/commit/3eb947c38b50db2e67d7b6425f8abc9b246d2067))
* Updating MySQL Role ([6d49af8](https://github.com/STARTcloud/startcloud_roles/commit/6d49af810c827a5b2b9c400ecaea0a02188f6e43))
* Updating MySQL Role ([5e1eaa8](https://github.com/STARTcloud/startcloud_roles/commit/5e1eaa81525d289d98b50b7ec1e411d7236a067a))
* Updating MySQL Role ([e0e323a](https://github.com/STARTcloud/startcloud_roles/commit/e0e323a117e45be8f6a6c20d49286a70d08de103))
* Updating MySQL Role ([249d5d7](https://github.com/STARTcloud/startcloud_roles/commit/249d5d7511331cc6e1ee2ffa8ec9de62b99efd9b))
* Updating MySQL Role ([5a5a5f8](https://github.com/STARTcloud/startcloud_roles/commit/5a5a5f865d843e35bfc122edcfdb6ad4df28ae0e))
* Updating MySQL Role ([06bcd9a](https://github.com/STARTcloud/startcloud_roles/commit/06bcd9a346908c993d00e0346cc24595d96f5adf))
* updating netplan to fix hostname during builds ([7e573ee](https://github.com/STARTcloud/startcloud_roles/commit/7e573ee1fc75418d8f07cf3b5ee95197c238fbf4))
* updating NodeJS role and fixing usernames for Web-terminal via config.yml.j2 ([d2506a6](https://github.com/STARTcloud/startcloud_roles/commit/d2506a68b6538fda2296942a31e186de24160b35))
* Updating Packer build scripts for themeing (to hide certain errors on non devs machines when booting) ([793f638](https://github.com/STARTcloud/startcloud_roles/commit/793f6388ab79cf00d0b9d28b7cda452056b3dad0))
* updating web-terminal ([aff16a4](https://github.com/STARTcloud/startcloud_roles/commit/aff16a47f1b3105b6304e33c571e07dc3e7ae1e1))
* updating windows disk role ([076f321](https://github.com/STARTcloud/startcloud_roles/commit/076f321d67637a9ca3511cb7bd6e9b04ac7c70d0))
* updating windows lockdown role ([e50bcd5](https://github.com/STARTcloud/startcloud_roles/commit/e50bcd505ab8d46f7ce17f06151328842dd88b17))
* updating windows lockdown role ([a78cd96](https://github.com/STARTcloud/startcloud_roles/commit/a78cd963af862cd317a54cf0c954cc89889e746a))
* updating windows lockdown role ([d648532](https://github.com/STARTcloud/startcloud_roles/commit/d64853230b0f6b65692866b01b3d73a654377cf2))
* updating windows lockdown role ([3f13218](https://github.com/STARTcloud/startcloud_roles/commit/3f132181c2f3ac16656b545653d589ca3536685e))
* updating windows lockdown role ([ad6a41f](https://github.com/STARTcloud/startcloud_roles/commit/ad6a41ff0a780fa72f1d4386d6056b45e0b54fca))
* updating windows lockdown role ([c53c0e0](https://github.com/STARTcloud/startcloud_roles/commit/c53c0e0595fadc21d7fa0db3169515211116980a))
* updating windows lockdown role ([d7046c0](https://github.com/STARTcloud/startcloud_roles/commit/d7046c0101b269e44183f1be83e5d4611b84b579))
* updating windows lockdown role ([4688910](https://github.com/STARTcloud/startcloud_roles/commit/46889102a2a74e2bd4be331f6338a732476fd3fa))
* updating windows lockdown role ([9b10371](https://github.com/STARTcloud/startcloud_roles/commit/9b10371c74d0112cc62994f6d659b9b4d19d9f3c))
* updating windows lockdown role ([e7b6806](https://github.com/STARTcloud/startcloud_roles/commit/e7b6806b1f635658d5cffb446a5a7c997d9cf667))
* updating windows lockdown role ([acd1f5e](https://github.com/STARTcloud/startcloud_roles/commit/acd1f5e27e4f79768926f60b3129a45d3cbe874c))
* updating windows lockdown role ([30f5153](https://github.com/STARTcloud/startcloud_roles/commit/30f51538bfbb126975d8a0fa4065140179a6e55e))
* updating windows lockdown role ([5ae0ae2](https://github.com/STARTcloud/startcloud_roles/commit/5ae0ae29bbc28af91c872eecdc76b7315ece0a81))
* updating windows lockdown role ([7071291](https://github.com/STARTcloud/startcloud_roles/commit/7071291f1e2939ab19cc086db86ec91bc1a08024))
* updating windows lockdown role ([6850f4d](https://github.com/STARTcloud/startcloud_roles/commit/6850f4dd78fed350a95c3b33cb64925c8d64363c))
* updating windows lockdown role ([18a6a8b](https://github.com/STARTcloud/startcloud_roles/commit/18a6a8bca4a1c7a5df269e4bd905e441dcc20c0c))
* updating windows lockdown role ([1dd4fcc](https://github.com/STARTcloud/startcloud_roles/commit/1dd4fccc947b5f895e0129408d40689e50def7eb))
* updating windows lockdown role ([c3619a5](https://github.com/STARTcloud/startcloud_roles/commit/c3619a5d7479752a21f726a7cabb17e8310ff187))
* updating windows lockdown role ([03734a4](https://github.com/STARTcloud/startcloud_roles/commit/03734a4f31761d28df7c2a0d0d9289069f27f225))
* updating windows lockdown role ([e11b70c](https://github.com/STARTcloud/startcloud_roles/commit/e11b70cd8e2e4a0aabbb9b177983fadb7843034e))
* updating windows lockdown role ([dd0dbfc](https://github.com/STARTcloud/startcloud_roles/commit/dd0dbfc8a63f17ceea0a8db56412076d8444da33))
* updating windows lockdown role ([71e8366](https://github.com/STARTcloud/startcloud_roles/commit/71e8366648fab91b2eef07633a8370ec32f8c7c0))
* updating windows lockdown role ([e4e9ed9](https://github.com/STARTcloud/startcloud_roles/commit/e4e9ed9424e3361939af70012a42fd18d3077c2a))
* updating windows lockdown role ([e4c0428](https://github.com/STARTcloud/startcloud_roles/commit/e4c0428ee4ad084893532c0354fbd5c99dcfe60d))
* updating windows lockdown role ([574841b](https://github.com/STARTcloud/startcloud_roles/commit/574841ba005c0796c640be8f29e20d005eafd857))
* updating windows lockdown role ([4a2e7b1](https://github.com/STARTcloud/startcloud_roles/commit/4a2e7b144eb5f21e69eadf650c404cbce3d03c61))
* updating windows lockdown role ([79df7e9](https://github.com/STARTcloud/startcloud_roles/commit/79df7e9846a58bd356f29e359bb3b679978032c5))
* updating windows lockdown role ([49f482e](https://github.com/STARTcloud/startcloud_roles/commit/49f482e49699587e6f3b306e589e9f3964e9d362))
* updating windows lockdown role ([d57bb96](https://github.com/STARTcloud/startcloud_roles/commit/d57bb96e9346531f035caa8005a9bf20b90573e8))
* updating windows lockdown role ([7017421](https://github.com/STARTcloud/startcloud_roles/commit/7017421a0b2944143543ef32d5d53b684d38691c))
* updating windows lockdown role ([0cecdca](https://github.com/STARTcloud/startcloud_roles/commit/0cecdcad115b8a5e7d05c69d107a39b6aa6edc5b))
* updating windows lockdown role ([c279418](https://github.com/STARTcloud/startcloud_roles/commit/c279418a66ace3ae678bf7342ad0ebeecab6e6b7))
* updating windows lockdown role ([b4a8403](https://github.com/STARTcloud/startcloud_roles/commit/b4a8403038c2d85fbdefc0054258a3384165963c))
* updating windows lockdown role ([6cc6ad7](https://github.com/STARTcloud/startcloud_roles/commit/6cc6ad7abb6ab6f2c95c264c7b2bc10c6408f1d3))
* updating windows lockdown role ([b8cefa5](https://github.com/STARTcloud/startcloud_roles/commit/b8cefa5942c379e44b5459bbaaa73adec8b63ecb))
* updating windows lockdown role ([a92b91a](https://github.com/STARTcloud/startcloud_roles/commit/a92b91aa6c31dcad0190fb0d46ff5df876d593a5))
* updating windows lockdown role ([a4a73fb](https://github.com/STARTcloud/startcloud_roles/commit/a4a73fbd9bcbd097906ae233e804a736f9e99568))
* updating windows lockdown role ([801bfb9](https://github.com/STARTcloud/startcloud_roles/commit/801bfb9d3685f7ec86b5cbd147d3edf855db10a7))
* updating windows lockdown role ([20027cb](https://github.com/STARTcloud/startcloud_roles/commit/20027cb2eac82af9b4664640e29c348130d06d31))
* updating windows lockdown role ([eba5cbd](https://github.com/STARTcloud/startcloud_roles/commit/eba5cbdc8ed99b74cb15328eb244a515c50e1886))
* updating windows lockdown role ([f8c967f](https://github.com/STARTcloud/startcloud_roles/commit/f8c967f62a1aa0b9f6ae1d47a3ac96a42cded168))
* updating windows lockdown role ([9d57fae](https://github.com/STARTcloud/startcloud_roles/commit/9d57fae977d459e998bed38f147de6eb18409757))
* updating windows lockdown role ([0f56741](https://github.com/STARTcloud/startcloud_roles/commit/0f56741c024289d23adca2b57744bb14d2ecb6c8))
* updating windows lockdown role ([2aee13f](https://github.com/STARTcloud/startcloud_roles/commit/2aee13fdc074964a989c448a6b31ded17a106723))
* updating windows lockdown role ([40552dc](https://github.com/STARTcloud/startcloud_roles/commit/40552dc1c96c385f9ca174daa66398d1fec7d166))
* updating windows templates ([c990b68](https://github.com/STARTcloud/startcloud_roles/commit/c990b68531f1610c70c3df16b5ea9cda3eb45d8f))
* updating windows templates ([11c35ad](https://github.com/STARTcloud/startcloud_roles/commit/11c35ad617e9614d7460406695672b7a0ac13eb7))
* updating windows templates ([3cbbb91](https://github.com/STARTcloud/startcloud_roles/commit/3cbbb91f4784ab765779322ef2f37e2ccb19a737))
* updating windows templates ([f10a043](https://github.com/STARTcloud/startcloud_roles/commit/f10a04373e306188e06d9aafcb708f46d14db3df))
* updating windows templates ([30e26b7](https://github.com/STARTcloud/startcloud_roles/commit/30e26b7f8315dcbcbe13230ce6cd5fafb12f895a))
* updating windows templates aws ([7bbb25c](https://github.com/STARTcloud/startcloud_roles/commit/7bbb25c1642370f010159dff604a0e57996e6df2))
* updating windows templates aws ([8e183e7](https://github.com/STARTcloud/startcloud_roles/commit/8e183e70ad2d2fe5a42aadf002d5429a9139018c))
* updating windows templates aws ([4002931](https://github.com/STARTcloud/startcloud_roles/commit/40029316ca34dc7de39d9f8c8ba9871e7fee0070))
* updating windows templates aws ([f393ca1](https://github.com/STARTcloud/startcloud_roles/commit/f393ca1183a786646f80b02f7b63468607c93e9d))
* updating windows templates aws ([d565cde](https://github.com/STARTcloud/startcloud_roles/commit/d565cdebb9215efe3e8a7be8bce6b5ed4c7d0320))
* updating windows templates aws ([cc4276e](https://github.com/STARTcloud/startcloud_roles/commit/cc4276e7ae83f52d6410b24b2966d25c36f5c33d))
* updating windows templates aws ([63a0c68](https://github.com/STARTcloud/startcloud_roles/commit/63a0c684fd485861ec45749c3875b7d011afc3dc))
* updating windows templates aws ([4e74815](https://github.com/STARTcloud/startcloud_roles/commit/4e74815703fe12fcbda93b541909ff944eaa6fb0))
* updating windows templates aws ([94159fc](https://github.com/STARTcloud/startcloud_roles/commit/94159fc1c723f2b4e361444b74162064ea92ed3c))
* updating windows templates aws ([5e5a2cd](https://github.com/STARTcloud/startcloud_roles/commit/5e5a2cdecba2768fab4baf6d13a15f0d60737212))
* updating windows updates ([d2f5080](https://github.com/STARTcloud/startcloud_roles/commit/d2f50803c430f0526d7e54a5de5c6507a2e6ab17))
* updating windows updates ([e7aaf93](https://github.com/STARTcloud/startcloud_roles/commit/e7aaf932bdfa4188e130daab1f1e0d93e4456c40))
* utm (qemu/kvm) networking role ([27c92d5](https://github.com/STARTcloud/startcloud_roles/commit/27c92d555d79b5754995b022e7c7c069fea4c709))
* virtio driver installs ([39fbb41](https://github.com/STARTcloud/startcloud_roles/commit/39fbb416bb47793b1ef62cb16f4c32255b969a28))
* virtio no cd auto attach ([43bc19e](https://github.com/STARTcloud/startcloud_roles/commit/43bc19ed4a2a2d11d9b1871833263e18f9bc44d8))
* virtio no cd auto attach ([7f22efe](https://github.com/STARTcloud/startcloud_roles/commit/7f22efea1ac7ae37bcd018cdc907f14f4547b201))
* virtio no cd auto attach ([62fe053](https://github.com/STARTcloud/startcloud_roles/commit/62fe053e5748f5324c9166e6df7cc8ddef4147b2))
* voltmx url ([7c299c0](https://github.com/STARTcloud/startcloud_roles/commit/7c299c05b36825a31875ee877db96f7fd0d5020c))
* voltmx url ([d3bdea6](https://github.com/STARTcloud/startcloud_roles/commit/d3bdea6ad2623f97e5789e94aecf86809ceeee1d))
* web terminal ([67c04db](https://github.com/STARTcloud/startcloud_roles/commit/67c04db3a724811adf3ae6a2c8a1dc84e62658ee))
* web terminal ([41499ef](https://github.com/STARTcloud/startcloud_roles/commit/41499efcc159e4cf294b2185e374611686a7a983))
* web terminal in docker images ([f1d4251](https://github.com/STARTcloud/startcloud_roles/commit/f1d425100ee1c471cfc603265a6aeb99a89654ca))
* web-terminal ([2a2c240](https://github.com/STARTcloud/startcloud_roles/commit/2a2c240c8978f95788e5a1ba0b29810e7624df14))
* web-terminal ([a766d36](https://github.com/STARTcloud/startcloud_roles/commit/a766d3694c1bb9c720ff92fff5c296fea652f1fa))
* web-terminal ([4a43448](https://github.com/STARTcloud/startcloud_roles/commit/4a434487b06c6795755b8706f3a45a65759fc082))
* windows ([1e83813](https://github.com/STARTcloud/startcloud_roles/commit/1e838131fa484f0e7a4a8e23924080b80cd5ef59))
* windows ([683e3d0](https://github.com/STARTcloud/startcloud_roles/commit/683e3d04356e077b4ac9a7538dd2de78359ea4dc))
* windows ([3597b0f](https://github.com/STARTcloud/startcloud_roles/commit/3597b0f61246b36b2840b8c279e8835cec57a20a))
* Windows 10 Template ([2b97648](https://github.com/STARTcloud/startcloud_roles/commit/2b976487445b28dab64d98dbced2a15ac3070e87))
* Windows 10 Template ([dcdbe84](https://github.com/STARTcloud/startcloud_roles/commit/dcdbe84b443f905085bfe6bee88af2b5d9c074ce))
* Windows 10 Template ([5e07915](https://github.com/STARTcloud/startcloud_roles/commit/5e079157d63f4faf2b723b4ea23048710be528fd))
* Windows 10 Template ([5ed6bb0](https://github.com/STARTcloud/startcloud_roles/commit/5ed6bb05c657f1f896eed3f6270dc66312b38246))
* Windows 10 Template ([9660569](https://github.com/STARTcloud/startcloud_roles/commit/96605699517d1e3c532ee58d646355c89ae4501e))
* Windows 10 Template ([0f88604](https://github.com/STARTcloud/startcloud_roles/commit/0f88604017b5c9ebc04997522e3d18e475e79884))
* Windows 10 Template ([fb92dbe](https://github.com/STARTcloud/startcloud_roles/commit/fb92dbee8997825f450014439350d00ec43c3961))
* Windows 10 Template ([4d9a958](https://github.com/STARTcloud/startcloud_roles/commit/4d9a9588409583b6cd2d53be095725f8b64a2ae0))
* Windows 10 Template ([8d45e1a](https://github.com/STARTcloud/startcloud_roles/commit/8d45e1a2199f0649cea3483269011f0b115c4adc))
* Windows 10 Template ([a3d9d83](https://github.com/STARTcloud/startcloud_roles/commit/a3d9d8320b090d6584e02684e4a683fcfc5c7eee))
* windows 11 provisioning for startcloud tempaltes ([95aa367](https://github.com/STARTcloud/startcloud_roles/commit/95aa36776626a75923ca1d94f4ab204376f2afa2))
* windows 2025 ([1a91f8f](https://github.com/STARTcloud/startcloud_roles/commit/1a91f8f0bb97e23cc4c4fc7b5c0afe96fe9dd44c))
* windows disk sizes on Bhyve ([516b482](https://github.com/STARTcloud/startcloud_roles/commit/516b482fede400cc353be1bf774b56b1ca77ac57))
* windows dns ([c46389c](https://github.com/STARTcloud/startcloud_roles/commit/c46389c9136829205168e330ddbc9208dcd5a39b))
* windows hostname ([5d9fe05](https://github.com/STARTcloud/startcloud_roles/commit/5d9fe05fd63b83d0c4b4da37614b8043d2bcd3fb))
* windows MOTD partial implementation ([f2a3fc4](https://github.com/STARTcloud/startcloud_roles/commit/f2a3fc4160f8348a3a88057f504f8021dbab1d8e))
* windows networking ([00ee5d2](https://github.com/STARTcloud/startcloud_roles/commit/00ee5d2a05c8a93e633589eb92d785c51ef39e43))
* windows notes installs ([7ad1e3a](https://github.com/STARTcloud/startcloud_roles/commit/7ad1e3a1668ae1f7d5cb52de0d447016938abb07))
* windows notes installs ([d269cea](https://github.com/STARTcloud/startcloud_roles/commit/d269cea351ffb6759928ca4fb68764a908ed64f4))
* windows notes installs ([8ee54d5](https://github.com/STARTcloud/startcloud_roles/commit/8ee54d577fe69b2f293c2309059dc0bd3a764935))
* windows provisioning ([c17e238](https://github.com/STARTcloud/startcloud_roles/commit/c17e238d5d8037e8d363eaac02ab5c8229cf99ce))
* windows provisioning ([5da867c](https://github.com/STARTcloud/startcloud_roles/commit/5da867c5f54a448910d26b9cbc8d11faf7dccae9))
* windows provisioning ([2e5e3ee](https://github.com/STARTcloud/startcloud_roles/commit/2e5e3ee462c6fde58116cc71d8787c59ad351a50))
* windows provisioning ([776304d](https://github.com/STARTcloud/startcloud_roles/commit/776304d97ec61cfda286846d2c89f13d29c91685))
* windows provisioning ([8785c9d](https://github.com/STARTcloud/startcloud_roles/commit/8785c9d73ea6176d778a379f3ad808fe6ee6c04f))
* windows provisioning ([1a3df6e](https://github.com/STARTcloud/startcloud_roles/commit/1a3df6e2b660963d99e117d3ee502b3e4a0e6157))
* windows qemu agent install ([e5e0d98](https://github.com/STARTcloud/startcloud_roles/commit/e5e0d986f759983b0a9b5da35729d16173aca13e))
* windows sysprep on proxmox ([bdc5be8](https://github.com/STARTcloud/startcloud_roles/commit/bdc5be8bee72e587a57ae35713d03b1dc06f4cde))
* windows sysprep on proxmox ([4d96a27](https://github.com/STARTcloud/startcloud_roles/commit/4d96a272d5cbfdf30addbbb5b0897338c8846393))
* windows updates ([e157cc5](https://github.com/STARTcloud/startcloud_roles/commit/e157cc55b679bdca08f775dadffdf185ce9c0dda))
* work on slightly sensitive roles ([f896e98](https://github.com/STARTcloud/startcloud_roles/commit/f896e98feae9498e4ded8161fbb54530933a33ed))

## [Unreleased]

### Added

- FreeBSD firewall-appliance lanes, absorbed from Prominic's standalone
  pfSense-Configurator playbook (generic capability here; org policy data
  stays in consuming playbooks):
  - `firewall/tasks/freebsd.yml` — CGNAT bogon exclusions and CA-bundle
    refresh on pfSense (`firewall_bogon_exclusions`).
  - `ssl/tasks/freebsd.yml` — appliance certificate lifecycle: existing-cert
    deployment from vaulted content vars with webConfigurator refid wiring,
    acme-package provisioning/cleanup, and the refid/acme XML helper tools.
  - New `firewall_notifications` role — SMTP notification configuration.
  - New `firewall_watchdog` role — pfSense Service_Watchdog entries from a
    list variable.
  - `dependencies` role now routes pfSense appliances to their own package
    vars (`vars/pfsense.yml`) — the OPNsense `os-*` plugin set does not exist
    in the pfSense repo.
- Appliance fleet constraint documented throughout: targets run Python 3.7,
  keep the controller on ansible-core 2.16.
