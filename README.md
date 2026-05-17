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

<h2>Virtual Machine Configuration</h2>

<h3 align="center">Windows Server 2022</h3>

<p align="center">
  <img width="690" height="533" alt="image"
       <img width="1013" height="534" alt="image" src="https://github.com/user-attachments/assets/3c1fc683-7f15-4704-9588-771ec6c48343" />
 
</p>

<h3 align="center">Windows 11 Pro</h3>

<p align="center">
<img width="690" height="540" alt="image" src="https://github.com/user-attachments/assets/291ed2d3-4daa-4179-b4b1-1b9e835dc9a7" />

</p>

<h3>VM Configuration</h3>

<ul>
  <li>Windows Server 2022: 6 GB RAM, 2 CPUs, 60 GB virtual disk, NAT + Internal Network adapter</li>
  <li>Windows 11 Pro: 6 GB RAM, 2 CPUs, 80 GB virtual disk, internal Network adapter</li>
</ul>

<h3>VM Troubleshooting</h3>

<p>
During the Windows Server 2022 setup process, the virtual machine initially failed to boot into the installation environment correctly. To resolve the issue, the floppy disk was removed from the boot order and unattended installation was disabled in VirtualBox. After modifying these settings, the installer booted successfully.
</p>


<h2>Setup Process</h2>

<hr>

<h3>1. Network Adapter Configuration</h3>

<p align="center">
  <img width="690" height="540" alt="Network Adapter Configuration"
       src="https://github.com/user-attachments/assets/b258830e-ac0c-4356-be71-41b59cfcf649" />
</p>

<p>
After configuring both virtual machines with the specifications shown earlier, the next step was configuring the network adapters on the Windows Server 2022 virtual machine. Each network adapter was labeled appropriately to distinguish between the external and internal connections.
</p>

<p>
The external network adapter was left unconfigured because it automatically receives IP configuration settings from my home router through NAT. The internal network adapter, however, was manually configured with a static IP address of <code>172.16.0.1</code> and a subnet mask of <code>255.255.255.0</code>.
</p>

<p>
The preferred DNS server was configured as <code>127.0.0.1</code>, which is the loopback address. This allows the Windows Server machine to use itself for DNS resolution after the DNS Server role is installed and configured.
</p>

<p>
The <code>172.16.x.x</code> private IP range was intentionally selected instead of the more commonly used <code>192.168.x.x</code> range typically found in home networks. Using a separate private subnet helps isolate the lab environment from my home Wi-Fi network and prevents services such as DHCP and DNS from interfering with devices on my home network.
</p>

<hr>

<h3>2. Installing Active Directory Domain Services (AD DS)</h3>

<p>
After configuring the network settings, the next step was installing Active Directory Domain Services (AD DS) on the Windows Server 2022 virtual machine. This was completed through the <strong>Server Manager</strong> dashboard by selecting the <strong>Add Roles and Features</strong> option.
</p>

<p>
Within the installation wizard, the target server was selected before choosing the <strong>Active Directory Domain Services</strong> server role. The required features and management tools associated with AD DS were then added and installed automatically.
</p>

<p>
Once the installation completed, a notification flag containing a yellow warning symbol appeared in the top-right corner of Server Manager. This notification provided the option to promote the server to a domain controller and begin configuring the Active Directory environment.
</p>

<br>

<p align="center">
  <img width="690" height="540" alt="AD DS Installation Step 1"
       src="https://github.com/user-attachments/assets/b407522c-5583-404a-9005-dd843f964de1" />
</p>

<p align="center">
  <img width="690" height="540" alt="AD DS Installation Step 2"
       src="https://github.com/user-attachments/assets/63c2a78b-28a0-4e83-8620-3be87a3480ea" />
</p>

<p align="center">
  <img width="690" height="540" alt="AD DS Installation Step 3"
       src="https://github.com/user-attachments/assets/e270b317-6a19-409a-adb5-e93708f2ca2a" />
</p>

<p align="center">
  <img width="690" height="540" alt="AD DS Installation Step 4"
       src="https://github.com/user-attachments/assets/2b741ebd-5a82-4d95-8dfb-926ba7054107" />
</p>

<h2>3. Installing and Configuring RRAS/NAT</h2>

<p>
After setting up the Domain Controller, the next step was installing <strong>Routing and Remote Access Service (RRAS)</strong> with <strong>Network Address Translation (NAT)</strong>. This allowed devices on the internal network to access the internet through the Windows Server machine.
</p>

<h3>Installing the Remote Access Role</h3>

<p>
The RRAS role was installed through <strong>Server Manager</strong> by selecting <strong>Add Roles and Features</strong>. Under the <strong>Remote Access</strong> server role, the <strong>Routing</strong> feature was selected and installed.
</p>

<p align="center">
  <img width="690" height="540" alt="image" src="https://github.com/user-attachments/assets/7ea9af7e-ed1f-4fbf-9291-6a24f9d711ff" />
 <img width="690" height="540" alt="image" src="https://github.com/user-attachments/assets/ed840120-84a1-4398-8c8a-c2541b79a7e5" />
</p>

<p>
After the installation finished, the <strong>Routing and Remote Access</strong> console was opened from the <strong>Tools</strong> menu in Server Manager. The server was then configured using the setup wizard.
</p>

<p>
Inside the setup wizard, the <strong>NAT</strong> option was selected. The external network adapter was used for internet access, while the internal adapter was used for the lab network.
</p>

<p align="center">

  <img width="690" height="540" alt="image" src="https://github.com/user-attachments/assets/9c6d43eb-6dc4-4429-b8e7-a09444d0600d" />

  <img width="690" height="540" alt="image" src="https://github.com/user-attachments/assets/8af12385-d0af-45f8-ad9a-45173f8e43cf" />


</p>

<p>
After RRAS and NAT were enabled, devices connected to the internal network were able to access the internet through the Windows Server machine.
</p>

<p>
This also allowed the Windows 11 client machine to download updates and access online resources while remaining connected to the domain environment.
</p>



<h2>4. Installing and Configuring DHCP</h2>
<p> The next step was installing <strong>DHCP</strong> on the Windows Server 2022 machine to
automatically assign IP addresses to devices on the internal network. </p>
<p> The <strong>DHCP Server</strong> role was installed through <strong>Server Manager</strong>
using the <strong>Add Roles and Features</strong> wizard. </p>

<p align="center"><img width="690" height="540" alt="image" src="https://github.com/user-attachments/assets/5f3bf254-b46b-47c4-a3e5-c315227bb252" />

<p> After installation, a new DHCP scope was created for the <code>172.16.0.x</code> network. The
scope included an IP range, subnet mask, default gateway, and DNS server settings. </p>
<p align="center"> <img width="690" height="540" alt="image" src="https://github.com/user-attachments/assets/f5c199fb-3532-4f78-82aa-0147bf38800f" />



<img width="690" height="540" alt="image" src="https://github.com/user-attachments/assets/8a6ad84f-4a56-45fd-9b76-21ad85eccdd9" />

<img width="690" height="540" alt="image" src="https://github.com/user-attachments/assets/6914ec31-713f-44e0-b83a-0c4936f5d245" />
<img width="690" height="540" alt="image" src="https://github.com/user-attachments/assets/e6fc9be6-909d-4c93-b6b0-5c9278e88b0b" />
<img width="690" height="540" alt="image" src="https://github.com/user-attachments/assets/a7028408-857e-4d88-adea-1651d62a7f7b" />





<p> Once DHCP was configured, the Windows 11 client machine automatically received its network
configuration from the Domain Controller and was able to communicate on the internal network. </p>

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
