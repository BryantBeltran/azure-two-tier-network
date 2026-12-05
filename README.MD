# Lab 02: Building a Secure Two Tier Network on Azure
 
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-green)
![Time](https://img.shields.io/badge/Time-60_min-blue)
![Model](https://img.shields.io/badge/Model-IaaS-orange)
 

 
I built a classic Infrastructure as a Service (IaaS) two tier architecture on Azure. A virtual network is split into a public web tier and a private database tier. Network Security Groups (NSGs) control which traffic can reach each tier, and the database server has no public IP address, so it can't be reached directly from the internet.
 
---
 

 
## Business Outcome
 
Most applications keep their data on a different tier from the part users interact with. Separating the tiers means a compromised web server does not automatically give an attacker the internet facing path to the database. This lab sets up that separation, which is the foundation for nearly every production network on Azure.
 
## Skills Demonstrated
 
| Skill | How it was applied |
|---|---|
| Virtual network design | /16 address space split into two /24 subnets by tier |
| Network segmentation | Public web tier and private data tier |
| Network Security Groups | Rule priority, service tags, and default rule behavior |
| Linux VM deployment | Ubuntu servers with SSH key authentication only |
| Secure remote access | Reaching a private server through a jump host without copying private keys |
| Validation | Connectivity tests and Network Watcher IP flow verify |
| Security review | Identified gaps in the original design and documented fixes |
 
---
 
## Architecture
 
### High level view
 
```mermaid
flowchart TB
    internet(("Internet"))
    admin["Administrator laptop<br/>SSH key: key-lab02"]
 
    subgraph azure["Azure Subscription: East US"]
        subgraph rg["Resource Group: rg-lab02-name"]
            subgraph vnet["VNet: vnet-lab02 (10.0.0.0/16)"]
                subgraph web["Subnet: snet-web (10.0.1.0/24) PUBLIC"]
                    pip["Public IP (Standard)"]
                    vmweb["vm-web-01<br/>Ubuntu, B1s<br/>10.0.1.4"]
                    pip --- vmweb
                end
                subgraph db["Subnet: snet-db (10.0.2.0/24) PRIVATE"]
                    vmdb["vm-db-01<br/>Ubuntu, B1s<br/>10.0.2.4<br/>No public IP"]
                end
            end
        end
    end
 
    internet -->|"HTTP 80"| pip
    admin -->|"SSH 22"| pip
    vmweb -->|"Private traffic"| vmdb
```
 
### Traffic flow: administrator access through the jump host
 
```mermaid
sequenceDiagram
    autonumber
    participant L as Admin laptop
    participant W as vm-web-01 (jump host)
    participant D as vm-db-01 (private)
 
    L->>W: SSH to public IP on port 22 (key auth)
    W-->>L: Session established
    Note over L,W: ProxyJump opens a tunnel through W.<br/>The private key never leaves the laptop.
    L->>D: SSH to 10.0.2.4 through the tunnel
    D-->>L: Session established
    L--xD: Direct SSH to 10.0.2.4 from the internet fails (no public IP, not routable)
```
 
### Security controls and trust boundaries
 
```mermaid
flowchart LR
    subgraph untrusted["Untrusted: Internet"]
        anyone["Any source"]
        myip["Admin IP only"]
    end
 
    subgraph webtier["Web tier: snet-web"]
        nsgweb["NSG: web<br/>Allow 80 from Internet<br/>Allow 22 from admin IP"]
        web["vm-web-01"]
    end
 
    subgraph datatier["Data tier: snet-db"]
        nsgdb["NSG: db<br/>Allow from 10.0.1.0/24<br/>Deny other VNet traffic"]
        db["vm-db-01"]
    end
 
    anyone -->|"HTTP 80"| nsgweb
    myip -->|"SSH 22"| nsgweb
    nsgweb --> web
    web -->|"Allowed"| nsgdb --> db
    anyone -.->|"No public IP: unreachable"| db
    anyone -.->|"SSH from other IPs: denied"| nsgweb
```
 
**Legend:** solid arrows are allowed traffic, dotted arrows are blocked traffic. The admin IP restriction and the deny rule on the data tier come from the [hardening phase](#phase-6-hardening).
 
---
 
## Prerequisites
 
* An active Azure subscription (the free account works)
* A terminal with an OpenSSH client (macOS, Linux, or Windows 10 and later)
 
## Naming Convention and Addressing
 
| Resource | Name | Address |
|---|---|---|
| Resource group | `rg-lab02-<yourname>` | |
| Virtual network | `vnet-lab02` | `10.0.0.0/16` |
| Web subnet (public) | `snet-web` | `10.0.1.0/24` |
| Database subnet (private) | `snet-db` | `10.0.2.0/24` |
| Web VM | `vm-web-01` | `10.0.1.4` plus a public IP |
| Database VM | `vm-db-01` | `10.0.2.4`, no public IP |
| SSH key | `key-lab02` | |
 
> Azure reserves the first four addresses in every subnet (.0 to .3), so the first VM in a subnet gets the .4 address.
 
---
 
## Deployment: Azure Portal
 
### Phase 1: Create the network
 
1. Search for **Virtual networks** and click **+ Create**.
2. **Basics:** create a new resource group named `rg-lab02-<yourname>`, set **Name** to `vnet-lab02` and **Region** to **East US**.
3. **IP addresses:**
   * Address space: `10.0.0.0/16`
   * Subnet 1: `snet-web`, `10.0.1.0/24`
   * Subnet 2: `snet-db`, `10.0.2.0/24`
4. Click **Review + create**, then **Create**.
 
### Phase 2: Deploy the web server
 
1. Search for **Virtual machines** and click **+ Create**.
2. **Basics:**
   * Resource group: `rg-lab02-<yourname>`
   * Name: `vm-web-01`
   * Region: East US
   * Image: **Ubuntu Server 22.04 LTS** or **24.04 LTS** (see [finding 4](#security-review))
   * Size: `Standard_B1s`
   * Authentication: SSH public key, new key pair named `key-lab02`
   * Public inbound ports: allow **HTTP (80)** and **SSH (22)**
3. **Networking:** subnet `snet-web`, public IP **Create new (Standard)**.
4. Click **Review + create**, then **Create**. Download the private key (`key-lab02.pem`) when prompted. Azure offers it only once.
5. Restrict the key file permissions so SSH will accept it:
 
```bash
chmod 600 key-lab02.pem
```

   On Windows (PowerShell), `chmod` has no effect. Remove inherited permissions and grant read access to your account only:

```powershell
icacls .\key-lab02.pem /inheritance:r
icacls .\key-lab02.pem /grant:r "$($env:USERNAME):(R)"
```
 
### Phase 3: Deploy the database server
 
1. Create a second virtual machine.
2. **Basics:**
   * Name: `vm-db-01`
   * Image and size: same as the web server
   * Authentication: use the existing key `key-lab02` stored in Azure
   * Public inbound ports: **None**
3. **Networking (critical):**
   * Virtual network: `vnet-lab02`
   * Subnet: change to `snet-db`
   * Public IP: **None**
4. Click **Review + create**, then **Create**.
 
### Phase 4: Validate private connectivity
 
1. Open `vm-db-01` and copy its **Private IP address** (expected `10.0.2.4`).
2. SSH into the web server using its public IP:
 
```bash
ssh -i key-lab02.pem azureuser@<web-public-ip>
```
 
3. From inside the web server, ping the database server:
 
```bash
ping -c 4 10.0.2.4
```
 
   Replies confirm private IP connectivity for ICMP. They do not show that a database service is listening or that the database tier is isolated; isolation is verified in [Validation](#validation).
 
### Phase 5: Configure the database NSG
 
1. Open `vm-db-01` → **Networking** and click its network security group (for example `vm-db-01-nsg`).
2. Go to **Inbound security rules** → **+ Add**:
 
   | Field | Value |
   |---|---|
   | Source | IP Addresses |
   | Source IP addresses/CIDR ranges | `10.0.1.0/24` |
   | Source port ranges | `*` |
   | Destination | Any |
   | Service | Custom |
   | Destination port ranges | `22` (add `5432` or `3306` once a database is installed) |
   | Protocol | Any |
   | Action | Allow |
   | Priority | `100` |
   | Name | `Allow-Web-Subnet` |
 
3. Click **Add**.
 
### Phase 6: Hardening
 
Phase 5 alone does **not** isolate the database. Every NSG includes a default rule, `AllowVnetInBound` (priority 65000), that allows all traffic from anywhere in the VNet. Your allow rule is redundant until something denies everything else. These steps close that gap and the other findings in the [security review](#security-review).
 
**6a. Deny all other VNet traffic to the database.** On the database NSG, add:
 
| Field | Value |
|---|---|
| Source | Service Tag → `VirtualNetwork` |
| Destination port ranges | `*` |
| Protocol | Any |
| Action | Deny |
| Priority | `4000` |
| Name | `Deny-VNet-Inbound` |
 
NSG rules are evaluated from the lowest priority number to the highest, and evaluation stops at the first match. Traffic from `snet-web` matches rule 100 and is allowed. Any other VNet source falls through to rule 4000 and is denied before it reaches the default allow rule at 65000.
 
```mermaid
flowchart LR
    pkt["Inbound packet to vm-db-01"] --> r100{"Priority 100<br/>Source in 10.0.1.0/24?"}
    r100 -->|"Yes"| allow["ALLOW"]
    r100 -->|"No"| r4000{"Priority 4000<br/>Source in VirtualNetwork?"}
    r4000 -->|"Yes"| deny["DENY"]
    r4000 -->|"No"| def["Default rules<br/>65000 and higher"]
    def --> deny2["DenyAllInBound"]
```
 
**6b. Restrict SSH on the web server to your IP.** Open the web server NSG, edit the SSH rule, and change **Source** from `Any` to **My IP address**.
 
**6c. Reach the database without copying your key.** Load the key into your local SSH agent and use the web server as a jump host.

Keep the key in your user's `.ssh` folder rather than `Downloads`. That folder is where OpenSSH looks for keys by default, and the path has no spaces, which avoids quoting problems on Windows.

**Windows (PowerShell):**

```powershell
chmod 600 "$env:USERPROFILE\.ssh\key-lab02.pem"
ssh -J azureuser@<web-public-ip> azureuser@10.0.2.4
```

**macOS or Linux:**

```bash
chmod 600 ~/.ssh/key-lab02.pem
ssh -J azureuser@<web-public-ip> azureuser@10.0.2.4
```
 
The private key is never copied to the web server, so a compromise of the web server does not expose it.
 
---
 

 
## Validation
 
| # | Test | Command | Expected result |
|---|---|---|---|
| 1 | Web server reachable over SSH | `ssh -i key-lab02.pem azureuser@<web-ip>` | Shell prompt on `vm-web-01` |
| 2 | Tiers can communicate | From the web server: `ping -c 4 10.0.2.4` | 4 replies |
| 3 | Database unreachable from internet | From your laptop: `ssh azureuser@10.0.2.4` | Times out; the address is not routable |
| 4 | Jump host access works | `ssh -J azureuser@<web-ip> azureuser@10.0.2.4` | Shell prompt on `vm-db-01` |
| 5 | Web subnet allowed by NSG | See IP flow verify below, remote `10.0.1.4` | `Access: Allow`, rule `Allow-Web-Subnet` |
| 6 | Other VNet sources denied | IP flow verify, remote `10.0.3.4` | `Access: Deny`, rule `Deny-VNet-Inbound` |
| 7 | Internet sources denied | IP flow verify, remote `203.0.113.10` | `Access: Deny`, rule `DenyAllInBound` |
 
Network Watcher IP flow verify tests NSG decisions without needing a third machine:
 
```bash
az network watcher test-ip-flow \
  -g "rg-lab02-<yourname>" --vm vm-db-01 \
  --direction Inbound --protocol TCP \
  --local 10.0.2.4:22 --remote 10.0.3.4:50000
```
 
To review every rule that applies to the database NIC, combining subnet and NIC NSGs:
 
```bash
az network nic list-effective-nsg -g "rg-lab02-<yourname>" -n <vm-db-01-nic-name> -o table
```
 
### Proof of completion
 
<!-- Replace these with your own screenshots -->
| Successful ping from web tier | SSH successfully connected through terminal |
|---|---|
| ![Ping test](images/ping_test.png) | ![SSH session to vm-web-01](images/ssh_session.png) |
 
---
 
## Security Review
 
I reviewed the original lab design as I would a production change request. Each finding and its fix:
 
| # | Finding | Risk | Fix |
|---|---|---|---|
| 1 | SSH (22) on the web server open to `Any` source | **High.** Internet exposed SSH is scanned and brute forced within minutes of deployment. | Restrict to your IP (Phase 6b). In production use Azure Bastion or just in time VM access. |
| 2 | `Allow-Web-Subnet` rule does not enforce isolation | **Medium.** The default `AllowVnetInBound` rule already permits all VNet traffic, so any future subnet could reach the database. | Add `Deny-VNet-Inbound` at priority 4000 (Phase 6a). |
| 3 | Allow rule permits every port and protocol | **Medium.** Violates least privilege. A compromised web server can probe every service on the database. | Allow only the ports needed: 22 for admin, plus 5432 or 3306 for the database engine. |
| 4 | Original lab specified Ubuntu 20.04 LTS | **Medium.** Standard support for 20.04 ended in May 2025, so it no longer receives regular security updates. | Use Ubuntu 22.04 or 24.04 LTS. |
| 5 | Original guidance suggested copying the `.pem` key to the web server | **High** if followed. The internet facing server would hold the key that unlocks the database tier. | Use `ssh -J` with an SSH agent (Phase 6c). The key stays on your laptop. |
| 6 | NSGs attached per NIC instead of per subnet | **Low.** New VMs in the subnet would not inherit tier rules. | Attach NSGs at the subnet level (CLI path). |
| 7 | Web traffic is plain HTTP | **Low** for a lab. Traffic is unencrypted. | In production, terminate TLS at Application Gateway or Front Door with a WAF. |
| 8 | Database tier keeps outbound internet access | **Low.** The default `AllowInternetOutBound` rule lets a compromised database server send data out. | Add outbound deny rules, or route egress through a NAT Gateway or Azure Firewall with allow lists. |
 
---
 
## Troubleshooting
 
| Symptom | Cause | Fix |
|---|---|---|
| Ping from web to database fails | `vm-db-01` is in the wrong subnet or VNet | Confirm the NIC is in `vnet-lab02` / `snet-db` |
| Ping fails after hardening | Deny rule priority is lower than the allow rule | The allow rule must have a smaller number (100) than the deny rule (4000) |
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` | Key file permissions too open | `chmod 600 key-lab02.pem` |
| `Permission denied (publickey)` | Wrong key or user name | Use `-i key-lab02.pem` and user `azureuser` |
| Can't SSH to `vm-db-01` from your laptop | Expected. It has no public IP. | Use the jump host method in Phase 6c |
| `ssh -J` fails on the second hop | Key not loaded in the agent | Run `ssh-add key-lab02.pem` and check with `ssh-add -l` |
| SSH to web server stops working | Your public IP changed after restricting the rule | Update the NSG rule source with your new IP |
 
---
 
## Cleanup
 
Delete the resource group to remove the VMs, disks, public IP, NSGs, and VNet together.
 
**Portal:** Resource groups → `rg-lab02-<yourname>` → **Delete resource group** → type the name → **Delete**
 
 
> **Warning:** Deleting a resource group cannot be undone. VMs and public IPs keep billing until they are deleted, so don't skip this step.

--- 

## Lessons Learned
 
* **Removing a public IP is not the same as isolating a server.** The default NSG rules allow all traffic inside a VNet. Real segmentation needs an explicit deny rule.
* **NSG priority order matters.** Rules are evaluated from the lowest number up, and the first match wins. A deny rule only helps if nothing before it already allows the traffic.
* **Credentials should not live on internet facing hosts.** SSH agent forwarding through `ProxyJump` gives the same access without exposing the key.
* **Subnet level NSGs scale better.** Security follows the tier, not the individual VM.
* **Validate with tools, not assumptions.** IP flow verify shows exactly which rule allowed or denied a packet.

 
---
 
## References
 
* [Network security groups overview](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview)
* [How NSGs filter network traffic](https://learn.microsoft.com/azure/virtual-network/network-security-group-how-it-works)
* [IP flow verify](https://learn.microsoft.com/azure/network-watcher/ip-flow-verify-overview)
* [Azure Bastion](https://learn.microsoft.com/azure/bastion/bastion-overview)
* [Ubuntu release cycle](https://ubuntu.com/about/release-cycle)
 