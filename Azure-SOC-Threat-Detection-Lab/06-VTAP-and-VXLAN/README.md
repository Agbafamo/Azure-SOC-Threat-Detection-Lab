# Virtual Network TAP and VXLAN

## Deployment gate
Check official VTAP regional and subscription support, eligible source NIC/VM, destination compatibility and any required restart. If unsupported, document the blocker and consider host-side capture in a separately described alternative design; do not claim equivalent VTAP coverage.

## Portal configuration
Create the TAP resource using the supported deployment interface in the selected region. Select the Suricata NIC/IP configuration as destination if supported, configure the documented VXLAN UDP port, and associate the Juice Shop NIC as source. Follow any required source VM deallocation/start steps. Check that the source remains reachable.

## Decapsulation and persistence
Inspect the physical interface (`ip -br link`) and capture outer VXLAN packets (`sudo tcpdump -ni <underlay-interface> udp port 4789`). Confirm the actual VNI from the capture. VNI 27 is a lab assumption, not a universal Azure value. Adapt `vxlan0.service` to the actual NIC and VNI; test it manually before installing in `/etc/systemd/system/`.

Run `sudo systemctl daemon-reload`, `sudo systemctl enable --now vxlan0.service`, `ip -d link show vxlan0` and `sudo tcpdump -ni vxlan0`. Generate an authorised HTTP request and verify the inner packet. Add a Suricata service dependency on vxlan0.service if necessary, then reboot and verify both services. If decapsulation fails, inspect encapsulation, destination, port, VNI and platform compatibility rather than guessing.
