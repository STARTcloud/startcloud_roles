# hostname

Ansible role `hostname` for the `startcloud.startcloud_roles` collection.

## What it does

- Sets the hostname to `settings.hostname`.`settings.domain` (Windows: `settings.hostname`, with a reboot when one is needed).
- On Linux and FreeBSD, outside containers, rewrites the loopback lines of `/etc/hosts`. The machine's own name must never be on a loopback address: `getaddrinfo` would then canonicalize it to `localhost`, which breaks daemons that resolve their own identity. Its real-IP entry comes from the `networking` role's managed block.

## /etc/hosts handling

| Lines | Treatment |
| --- | --- |
| `127.0.0.1` | The machine's own names (new and previous FQDN and short name) and the localhost names (`localhost`, `localhost.localdomain`, `localhost4`, `localhost4.localdomain4`) are removed. The first line that had any of them becomes `127.0.0.1   localhost`; other names on it, such as service aliases written by application roles, move to a `127.0.0.1` line of their own. A later line that held only removed names is dropped, so `localhost` is listed once. Lines with nothing to remove are left exactly as they are. |
| `127.0.1.1` | The first line becomes `127.0.1.1   localhost` and any later one is dropped. Debian reserves this address for the machine's own name. |
| `::1` and every other address, comments, blank lines | Unchanged. |

A second run leaves the file unchanged, so the role can run again on a live machine (a full playbook re-run, or as the `asterisk` role's dependency) without removing names other roles rely on.
