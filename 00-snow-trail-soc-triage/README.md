# Snow Trail: TBFC Office Breach Triage

## Case Metadata

- **Title:** Snow Trail (Introductory SOC Simulation)
- **Category:** SOC Triage / Incident Containment
- **Platform / Context:** TryHackMe Advent Event (Room `snowtrail`)
- **Tools & Concepts Used:** Endpoint Triage, Network Asset Inventory, Containment Isolation
- **Date:** December 2026

## Executive Summary

Conducted initial incident response triage following a simulated security breach at the TBFC offices in Wareville. Evaluated five sequential evidence artifacts across appropriate investigative endpoints, identified unauthorized IoT network connections maintaining active attacker persistence, and isolated compromised assets to support threat attribution.

## Indicators of Compromise (IoCs) & Artifacts

- **Compromised Asset Class:** Unauthorized IoT devices connected to the internal corporate network
- **Active Threat State:** Persistent adversary presence on the local network during initial triage
- **Evidence Collected:** Five sequential digital case file clues compiled to attribute the breach

## Investigation & Methodology

1. **Incident Briefing & Scope Assessment:** Reviewed the initial breach alert affecting TBFC offices and established an investigative workflow to process five incoming evidence artifacts from the SOC digital assistant.
2. **Endpoint & Environment Selection:** Matched each investigative task to the proper analysis environment (server, workstation, or laptop) based on artifact type and operational scope to preserve evidence integrity.

3. **Network Asset Discovery & Containment:** Audited devices connected to the internal network, identified rogue IoT endpoints leveraged by the threat actor, and isolated those connections to cut off active persistence.

4. **Evidence Compilation & Attribution:** Processed all five clues sequentially into the central case file to reconstruct the intrusion path and identify the individual responsible for the breach.

## Remediation & Defensive Takeaway

- **Network Segmentation:** Place IoT devices on an isolated VLAN separate from corporate workstations and production servers, restricting east-west lateral movement.
- **Network Access Control (NAC):** Enforce device authentication (such as 802.1X or MAC allowlisting) so unauthorized IoT hardware cannot connect to internal switches or wireless access points.
- **Playbook Standardization:** Maintain clear SOC triage runbooks mapping alert types to designated forensic workstations or jump hosts so analysts avoid contaminating production servers during live investigations.
