# Configuration files

The Wazuh rules this project runs on are in this folder as they are on the manager. The other files it needs hold live lab data or the MISP key, so they are copied off the machine by hand rather than committed. This note says which is which, and gives the commands.

## In this folder

- `local_rules.xml` - the Wazuh local rules for the project: the two carried over from the earlier lab, 100100 (brute-force correlation) and 100103 (successful login), and the four this project added, 100630 to 100632 and 100640. Copy it to `/var/ossec/etc/rules/local_rules.xml` on the manager.

The file holds two groups: `local,syslog,sshd,` with rule 100100 and rule 100103, and `misp,` with the enrichment rules 100630 to 100632 and the blocklist rule 100640.

The manager also carried rules 100650 (`lab_persistence`) and 100651 (`lab_credential_tampering`) for the persistence and tampering experiments. They are omitted here because those exercises were outside the brief and were dropped from the deliverables, so this file matches the project as submitted.

## Files to copy off the manager yourself

Four items. Run these from the workstation that can reach 192.168.20.20; the destination paths are relative to this folder.

**1. The integration script**

    scp wazuh-server:/var/ossec/integrations/custom-misp.py config/custom-misp.py

It must be owned by root, group wazuh, mode 750, or the manager refuses to run it:

    ssh wazuh-server 'sudo chown root:wazuh /var/ossec/integrations/custom-misp.py && sudo chmod 750 /var/ossec/integrations/custom-misp.py'

Before you commit it, read it through for a hardcoded address or key. It takes the API key from the integration block in `ossec.conf`, so it should not carry one itself.

**2. The exported blocklist**

    scp wazuh-server:/var/ossec/etc/lists/misp-iocs config/misp-iocs

This is the CDB list rule 100640 reads, written by the export script every six hours. It is lab data, so it is not committed; the export regenerates it.

**3. MISP event 2124, LAB-INTEL simulated attacker**

Set the key in your shell first, so it never lands in a file or in your shell history:

    export MISP_API_KEY='...'
    curl -sk -H "Authorization: $MISP_API_KEY" -H "Accept: application/json" \
      https://192.168.20.20:8443/events/view/2124 > config/event-2124.json

**4. MISP event 2125, LAB-INTEL payload hash**

    curl -sk -H "Authorization: $MISP_API_KEY" -H "Accept: application/json" \
      https://192.168.20.20:8443/events/view/2125 > config/event-2125.json

`-k` is there because the lab instance uses a self-signed certificate; on an instance with a real certificate drop it.

## Where the key lives on the manager

The API key is in the integration block in `/var/ossec/etc/ossec.conf`, not in the script and not in this folder. If you publish your own `ossec.conf`, replace that value with `<MISP_API_KEY>` and set it from the environment on the machine that runs the manager. The integration authenticates as the MISP administrator, which is finding 4 in D1: a read-only automation user restricted to the manager address is the fix.
