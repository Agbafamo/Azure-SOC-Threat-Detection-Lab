# Azure infrastructure deployment

## Portal procedure
1. Create `rg-azure-soc-lab` in an eligible region.
2. Create `vnet-soc-lab` with the address space `10.0.0.0/16`. Add the application subnet `snet-application` (`10.0.1.0/24`) and monitoring subnet `snet-monitoring` (`10.0.2.0/24`).
3. Create and associate separate NSGs. Allow TCP 3000 only from the authorised private test source; allow SSH only from an authorised administrative path. Restrict mirrored UDP traffic to the documented TAP traffic path. Review default VNet allow rules and add appropriate deny rules where needed.
4. Deploy the initial application and monitoring virtual machines, `vm-juice-shop` and `vm-suricata-ids`, using Ubuntu Server 22.04 and SSH key authentication. The Juice Shop VM belongs in the application subnet, while the Suricata VM belongs in the monitoring subnet. A third virtual machine, `vm-soc-scanner`, was subsequently deployed in the monitoring subnet to provide a dedicated environment for authorised security testing.
5. Set private NIC IP allocation to static if stable addressing is required. Record actual IPs and NIC names.
6. Verify outbound connectivity for package downloads and AMA; do not open broad inbound rules.

## Validation

Confirm resource provisioning, NSG effective rules, SSH access, VM agent readiness and private connectivity between the authorised lab systems.

Verify the private IP addresses, network interfaces and routing configuration on all three virtual machines using `ip -br addr` and `ip route`.

Confirm that the application is accessible on TCP port 3000 from the authorised testing workstation. Capture portal and terminal screenshots after redacting sensitive information.

## Cleanup
After collecting evidence, remove TAP associations before deleting resources, then delete lab resources when no longer needed. Confirm billing and data retention implications.
