<h1>Active Directory Home Lab</h1>

 

<h2>Description</h2>
In this project, I built a Windows Server 2022 homelab using VirtualBox/VMware to simulate a real-world Active Directory environment. The lab includes AD DS, DHCP, DNS, NAT/RRAS, and PowerShell automation for bulk user creation, along with a Windows 11 client connected through an internal virtual network for hands-on sysadmin and cybersecurity practice.
<br />


<h2>Languages and Utilities Used</h2>

- <b>PowerShell — automation, bulk user creation, and server configuration <b>
- <b>Windows Server 2022 — Active Directory, DNS, DHCP, and RRAS/NAT services <b>
- <b>Windows 11 — domain-connected client machine <b>
- <b>VirtualBox/VMware — virtualization and internal network configuration <b>
- <b>Active Directory Domain Services (AD DS) — domain management and authentication <b>
- <b>DHCP & DNS — automatic IP assignment and internal name resolution <b>
- <b>RRAS/NAT — internal network routing and internet access for lab clients <b>
- <b>Command Line / Windows Admin Tools — server and network administration <b>


<h2>Network Topology walkthrough:</h2>

<p align="center">
Network Topology Diagram: <br/>
<img width="1629" height="965" alt="network diagram virtualbox" src="https://github.com/user-attachments/assets/65d8909d-6b8b-4bec-8afe-1918bd647a47" />


<p>This diagram shows the setup of my Active Directory homelab built in VirtualBox. The environment consists of a Windows Server 2022 Domain Controller and a Windows 11 client connected through an isolated internal network.

The Domain Controller has two network adapters: one connected to my home router for internet access via DHCP, and another connected to the internal VirtualBox network. The internal interface is configured with a static IP (172.16.0.1) and provides core services such as Active Directory Domain Services, DNS, DHCP, and NAT routing.

The Windows 11 client sits on the internal network and receives its IP configuration from the Domain Controller via DHCP. It also uses the Domain Controller for DNS and internet access, simulating a basic enterprise network setup.

To make the environment more realistic, I used PowerShell to automatically create over 1,000 Active Directory user accounts, demonstrating scalable user provisioning in a domain environment. </p>
<h2>Virtual machine configurating:</h2>

<h2>Virtual Machine Configuration</h2>

<h3 align="center">Windows Server 2022</h3>

<p align="center">
  <img width="1011" height="533" alt="image"
       <img width="1013" height="534" alt="image" src="https://github.com/user-attachments/assets/3c1fc683-7f15-4704-9588-771ec6c48343" />
 
</p>

<h3 align="center">Windows 11 Pro</h3>

<p align="center">
<img width="1015" height="539" alt="image" src="https://github.com/user-attachments/assets/291ed2d3-4daa-4179-b4b1-1b9e835dc9a7" />

</p>

<h3>VM Configuration</h3>

<ul>
  <li>Windows Server 2022: 6 GB RAM, 2 CPUs, 60 GB virtual disk, NAT + Internal Network adapter</li>
  <li>Windows 11 Pro: 6 GB RAM, 2 CPUs, 60 GB virtual disk, NAT adapter</li>
</ul>

<h3>VM Troubleshooting</h3>

<p>
During the Windows Server 2022 setup process, the virtual machine initially failed to boot into the installation environment correctly. To resolve the issue, the floppy disk was removed from the boot order and unattended installation was disabled in VirtualBox. After modifying these settings, the installer booted successfully.
</p>



<br />
Enter the number of passes: <br/>
<img src="https://i.imgur.com/nCIbXbg.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Confirm your selection:  <br/>
<img src="https://i.imgur.com/cdFHBiU.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Wait for process to complete (may take some time):  <br/>
<img src="https://i.imgur.com/JL945Ga.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Sanitization complete:  <br/>
<img src="https://i.imgur.com/K71yaM2.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
<br />
<br />
Observe the wiped disk:  <br/>
<img src="https://i.imgur.com/AeZkvFQ.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>
</p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
