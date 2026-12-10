# Omada client isolation test build for Home Assistant 2026.12.1

Custom version: 0.3.5. Dependency: tplink-omada-client==1.5.14.

This branch is based on official Core tag 2026.12.1. It includes the adopted-device option and controller update availability fix from PR 191160, plus the reviewed client coordinator isolation follow-up. Client coordinators are created and refreshed only when client tracking is enabled. Client fetch failures use platform retries and do not block equipment setup.

The custom baseline comes from tester commit 372cd0e1c41471aef8c95ecc54cc5a5f205ddd4f. switch.py retains the Undefined spelling supported by Core 2026.12.1. services.py retains the compatible ATTR_* constants. No LAN/VLAN or OC200 polling-interval changes are included.

Deploy only from a clean checkout of the published commit. Preserve the full previous component and registry snapshots under /config/quarantine/tplink_omada/<timestamp> before copying. Copy the complete tracked homeassistant/components/tplink_omada tree, including translations/en.json, to /config/custom_components/tplink_omada. Run ha core check, restart only with user authorization, verify file hashes, loaded custom version, config entry state, equipment entities and logs. With the adopted-device option enabled, clients should not be queried or recreated.

Rollback: restore the quarantined previous component, run ha core check, and restart with authorization. Restoring component files does not reverse registry changes; inspect any registry delta separately.
