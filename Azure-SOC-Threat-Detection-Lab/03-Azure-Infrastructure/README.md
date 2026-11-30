# Azure infrastructure deployment

## Portal procedure
1. Create `rg-azure-soc-lab` in an eligible region.
2. Create `vnet-soc-lab` with 10.10.0.0/16; add application and monitoring /24 subnets described in architecture.
3. Create and associate separate NSGs. Allow TCP 3000 only from the authorised private test source; allow SSH only from an authorised administrative path. Restrict mirrored UDP traffic to the documented TAP traffic path. Review default VNet allow rules and add appropriate deny rules where needed.
4. Deploy `vm-juice-shop` and `vm-suricata-ids` using Ubuntu LTS and SSH keys. Choose supported VM SKUs after VTAP eligibility checks. Prefer no public IP on either VM and use Bastion, VPN or an approved private access path.
5. Set private NIC IP allocation to static if stable addressing is required. Record actual IPs and NIC names.
6. Verify outbound connectivity for package downloads and AMA; do not open broad inbound rules.

## Validation
Confirm resource provisioning, NSG effective rules, SSH access, VM agent readiness and private test connectivity. Record `ip -br addr` and `ip route` on both VMs. Capture portal screenshots after redaction.

## Cleanup
After collecting evidence, remove TAP associations before deleting resources, then delete lab resources when no longer needed. Confirm billing and data retention implications.
