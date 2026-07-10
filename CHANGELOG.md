## 1.741.1 (2026-07-10)

- SMC-65583: Fix release commit message format
- Bump version to 1.741.1
- add_policy_examples
- SMC-64518 ipv6_access_list_entry subnet normalization
- fix_zod_underscore
- oneof_validation
- SMC-64619_mandatory_params
- SMC-65943: Publish SMC Terraform Provider to the OpenTofu Registry
- SMC-64621-validation-format
- SMC-64622-name-enum-validation
- SMC-64622 name length constraints
- SMC-64622-name-enum-validation fix examples
- SMC-65981 Suites to cover error/valid cases with added validation for some field (codegen/src/tfsmcgen/validator_utils.py)
- make terraform provider debuggable
- SMC-65865 Check with IA support of OpenTofu
- Fix issue with opentofu tests
- SMC-65988 Drop unused jfrog/artifactory provider from QA terraform configs
- SMC-65995 Resource 'http://demo.example.com:32801/7.4/elements/fw_policy/1000051' has dependencies and cannot be deleted now: delete fw_policy failed (policy upload task)
- SMC-65918-validation-anyof-contd
- SMC-65918-validation-anyof-contd
- SMC-66066-replace-provider
- SMC-66527 [BP: SMC-66510/7.4.2] Failed to upgrade modem interface in 7.6.0
- SMC-66571 [BP: SMC-66522/7.4.2] Other plugin-framework providers (e.g. `hashicorp/aws`) appear to tolerate unknown values in `Configure()`
- SMC-66708 example: disable all VPN endpoints using smc_internal_endpoint
- SMC-66673 Failed to search element (401) when using SMC in Cloud + HTTPS
- SMC-66726 Create examples of Custom Properties Profile elements
- SMC-67171 Publish to public repository without main branch or pull request

## 1.741.0 (2026-03-23)

Targets SMC API **7.4 / 7.4.1**. First production-ready release covering:

**Engines**
- `smc_single_fw` – single firewall with physical, VLAN, tunnel, layer-2, dynamic, modem, wireless, and VPN-broker interfaces; contact address; custom domain
- `smc_fw_cluster` – firewall cluster with CVI/NDI, layer-2, tunnel, and VPN-broker interfaces
- `smc_routing_node` / `smc_routing_node` with netlinks and tunnels
- `smc_location`

**Dynamic Routing**
- BGP: autonomous system, BGP profile, connection profile, peering, external BGP peers, AS-path / community / extended-community access lists
- OSPFv2: domain settings, areas, interface settings, key chain, profile
- PIM: profiles, IPv4 interface settings, IGMP querier settings
- Shared: IP / IPv6 access lists, IP / IPv6 prefix lists, route maps

**Network Elements**
- Host, network, address range, router, group, alias, domain name, expression, IP list, interface zone, netlink
- Servers: Active Directory, DHCP, Elasticsearch cluster, external DNS, ICAP, LDAP, NTP, proxy, RADIUS, SMTP, TACACS+

**Policies**
- `smc_fw_policy`, `smc_fw_template_policy`, `smc_sub_ipv4_fw_policy`
- IPv4 access rules (rank, sections), IPv4 NAT rules
- Policy options: logging, VPN, match expressions

**SD-WAN / VPN**
- External gateway, internal endpoint
- Policy-based VPN: central gateway, satellite gateway
- Route-based VPN: GRE (no-encryption, transport, tunnel mode), IP-IP, GENEVE, site mode, VPN mode

**Services**
- TCP, UDP, ICMP, IP-proto, SUN-RPC service objects and service groups

**Data Sources & Actions**
- `smc_href` / `smc_sub_href` – element lookup by type and name pattern
- `smc_command` – generic engine actions (initial contact, bind license, policy upload/refresh, backup, reboot, go offline/online/standby)
- `smc_initial_contact` – node bootstrapping (SSH, root password, timezone, keyboard layout)

---

## 0.0.3 (2026-03-18)
"development version"
- Terraform Provider 0.0.3 – version bump, self-contained examples, and version update script
- Fix copyright headers in internal packages

## 0.0.2

"development version"
fix new provider name reference in docs

## 0.0.1

"development version"
- Block syntax will evolve without backward compatibility in the future
- Internal ID/name/block will change (some will disappear, others may be added) without backward compatibility in the future
- State generated with this version will have to be deleted in the future to switch to a new version
