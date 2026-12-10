# UniFi Network logs in Wazuh

This repository provides a Wazuh ruleset for UniFi Network CEF and syslog events, including IDS/IPS, administrator access, Wi-Fi and wired client telemetry, DHCP, DNS, firewall events, and system errors.

## Install or upgrade on the Wazuh manager

1. Confirm that UniFi logs are reaching the Wazuh manager. The XML files parse and classify logs; they do not configure syslog transport.
2. Back up the existing UniFi rules and decoders **outside** `/var/ossec/etc/rules/` and `/var/ossec/etc/decoders/`.
3. Install `0010-unifi_decoders.xml` under `/var/ossec/etc/decoders/` and `unifi_rules.xml` under `/var/ossec/etc/rules/`. Keep the `0010-` prefix so the decoder loads early. If upgrading from the original `unifi_decoder.xml` or an older rules file that embeds decoders, replace the old copies rather than loading both versions. Check for collisions with other custom rules using IDs in the `100300`–`100422` range.
4. Run `sudo /var/ossec/bin/wazuh-analysisd -t` and use `sudo /var/ossec/bin/wazuh-logtest` with representative logs to check the decoded fields and matching rule IDs before restarting `wazuh-manager`.

Review dashboards and integrations that reference older `rule.id` values or decoded field names before upgrading.
