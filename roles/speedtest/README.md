# speedtest

Ansible role `speedtest` for the `startcloud.startcloud_roles` collection.

## Role Variables

    speedtest_enabled: true

Whether the iperf3 listener service is started and enabled; false stops and disables it. OmniOS hosts take no listener, as the iperf package ships no service.

    speedtest_senders: "{{ ansible_play_hosts_all }}"

The hosts `tasks/test.yml` runs the test from.

    speedtest_listeners: every host of the play that carries speedtest_listening

The hosts each sender measures against, addressed by their `ansible_host`.
