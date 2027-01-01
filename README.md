# Connecting Two Azure Virtual Networks with Virtual Network Peering

## Objective

Create two isolated virtual networks with a Windows virtual machine in each, connect them with virtual network peering, and validate private connectivity between the virtual machines.

## Resources Created

- Virtual network `net1` in West Europe with address space `10.1.0.0/16` and subnet `subneta` (`10.1.0.0/24`)
- Virtual network `net2` in West Europe with address space `10.2.0.0/16` and subnet `subnetb` (`10.2.0.0/24`)
- Windows virtual machine `vm1`, Standard B2s, private IP address `10.1.0.4`
- Windows virtual machine `vm2`, Standard B2s, private IP address `10.2.0.4`
- Virtual network peering `net1-net2`
- Public IP addresses `vm1-ip` and `vm2-ip`, network interfaces `vm1359` and `vm2387`, and network security groups `vm1-nsg` and `vm2-nsg`

![Resource group resources](images/01-resource-group-resources.png)

## Implementation

### 1. Create the virtual networks

Created `net1` and `net2` with non-overlapping address spaces, each with one subnet and Azure provided DNS.

![Virtual network net1](images/02-virtual-network-net1.png)

![Virtual network net2](images/03-virtual-network-net2.png)

### 2. Deploy the virtual machines

Deployed `vm1` into `net1/subneta` with private IP address `10.1.0.4` and `vm2` into `net2/subnetb` with private IP address `10.2.0.4`. Both virtual machines run Windows on Standard B2s.

![Virtual machine vm1](images/04-virtual-machine-vm1.png)

![Virtual machine vm2](images/05-virtual-machine-vm2.png)

### 3. Create the virtual network peering

Created the peering `net1-net2` from `net1` to `net2`. The peering showed a Fully Synchronized sync status and a Connected peering state.

![Virtual network peering](images/06-virtual-network-peering.png)

### 4. Allow ICMP in Windows Firewall

Connected to `vm1` with Remote Desktop and added a Windows Defender Firewall rule with PowerShell to allow inbound ICMPv4 traffic.

![Allow ICMP firewall rule](images/07-allow-icmp-firewall-rule.png)

## Validation

From the Remote Desktop session on `vm1`, connected to `vm2` at its private IP address `10.2.0.4`. The nested Remote Desktop session opened successfully, confirming private connectivity across the peered virtual networks.

![Connect to vm2 private IP](images/08-connect-to-vm2-private-ip.png)

## Key Learnings

- Planning non-overlapping virtual network address spaces for peering
- Deploying virtual machines into separate virtual networks
- Creating virtual network peering and checking sync and connection state
- Windows Defender Firewall rules for ICMP traffic
- Validating private connectivity with Remote Desktop over private IP addresses
