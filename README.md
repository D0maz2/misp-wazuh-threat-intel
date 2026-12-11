# MISP and Wazuh threat intelligence lab

A threat intelligence platform and a SIEM built on three virtual machines, where MISP holds the intelligence and Wazuh does the detection. Alerts in the authentication, file integrity and sudo groups are enriched automatically against MISP, and MISP's IP indicators are exported to a constant database list on the manager so known-bad addresses are still caught when MISP is unreachable. This repository holds the configuration, the three submitted documents and the screenshots they cite, from Project 2 of the SOC Diploma: threat intelligence and response using MISP and MITRE ATT&CK.

## Lab architecture

Four machines on a host-only network (VMnet1):

| Host | Address | Memory | Runs |
| --- | --- | --- | --- |
| Windows host | 192.168.20.1 | host | VMware Workstation and the browser |
| wazuh-server | 192.168.20.20 | 10 GB | Wazuh manager, indexer and dashboard, plus the MISP Docker stack (MariaDB, Redis, core, modules, nginx). Ports: 443 dashboard, 55000 API, 8443 MISP HTTPS, 8080 MISP HTTP |
| victimubuntu | 192.168.20.10 | 2 GB | Ubuntu Server with the Wazuh agent; /opt/lab-downloads is monitored |
| kali | 192.168.20.30 | 2 GB | Attacker: hydra, python http server, ssh client |

## What each folder holds

- `config/` - the Wazuh local rules, and notes on the files that have to be copied off the manager by hand because they hold live lab data or the MISP key.
- `deliverables/` - the three documents submitted for the project: D1 the MISP configuration and ATT&CK mapping report, D2 the response playbooks, D3 the presentation.
- `evidence/` - the screenshots the documents cite, named by figure number.

## How the MISP to Wazuh integration is wired

Wazuh's integrator runs `/var/ossec/integrations/custom-misp.py` whenever an alert matches a named group, passes the alert to the script as JSON, and re-injects whatever the script returns as a new alert. The script takes the indicators out of the alert, queries MISP's restSearch endpoint for each one, and returns an enriched event that names the MISP event the indicator came from; local rules 100630 to 100632 turn that into a level 12 or 13 alert. In the other direction a cron job exports MISP's ip-src and ip-dst attributes into `/var/ossec/etc/lists/misp-iocs`, which rule 100640 reads, so blocklisting keeps working when the API is down.

## What the three incidents demonstrated

- **Password guessing.** Twelve failed SSH logins from 192.168.20.30 raised rule 5760 at level 5 per attempt, then rule 100640 at level 12 once the address was on the exported blocklist.
- **Use of a valid account.** The successful login after those failures, a level 3 event on its own, arrived at level 12 through rule 100630 naming the LAB-INTEL event the address belongs to.
- **Payload delivery.** The same download produced rule 554 at level 5 the first time and rule 100632 at level 13 the second time, after the file's hash was published to MISP. Nothing about the activity changed between the two runs; only the intelligence did.

## A note on the configuration

The rules and settings here are the ones actually built and run in the lab, not a cleaned-up example. Two of the findings in D1 are visible in them: rule 100640 replaces the sshd failure rule, so the failures it rewrites never reach the integration, and rule 100632 fires on the empty-string hash that public feeds carry. Both are recorded in D1 section 10 with the change each one calls for.
