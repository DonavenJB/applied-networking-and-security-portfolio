# Baseline Network-Security Policy

This sample policy outlines minimum security expectations for a small–to–mid-size organization with on-prem infrastructure, remote users, and cloud-hosted services.

## Scope

- Corporate LANs, WLANs, and VPNs.
- Servers and network appliances (on-prem and cloud).
- Employee-managed endpoints that access company resources.

## Key control areas

1. **Identity and access**

   - All access is tied to individual accounts; shared credentials are prohibited.
   - Strong authentication (MFA where supported) is required for administrative access and remote connectivity.
   - Least-privilege is the default: users receive only the rights needed for their role.

2. **Network perimeter and segmentation**

   - Internet access is mediated by stateful firewalls with explicit allow rules.
   - Critical systems (e.g., identity, finance, production databases) live in segmented network zones.
   - Administrative interfaces are reachable only from management networks or via VPN.

3. **Endpoint protection**

   - All endpoints run up-to-date anti-malware and host-based firewalls.
   - Operating systems and applications are patched on a regular schedule with emergency out-of-band patching for critical issues.
   - Device encryption is required for laptops and any system storing sensitive data.

4. **Data protection**

   - Sensitive data in transit uses TLS or IPSec VPNs.
   - Backups are encrypted, tested regularly, and stored with clear RPO/RTO objectives.
   - Access to high-sensitivity data is logged and reviewed.

5. **Monitoring and incident response**

   - Centralized logging (network, endpoint, identity) feeds into alerting and periodic review.
   - Incidents follow a defined playbook: detection → triage → containment → eradication → recovery → lessons learned.
   - Security events are retained long enough to support investigations and compliance needs.

## Usage

This policy is intentionally high-level and can be customized for a specific organization by tightening scope, specifying tools, and aligning with regulatory requirements.
