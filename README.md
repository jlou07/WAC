# Migrate from VMware to Hyper-V using Windows Admin Center – Jean-Loup & Azure

The acquisition of VMware by Broadcom acted like an electric shock. Today, the question is no longer should we migrate? , but how to migrate without breaking everything or losing all your hair? Between paid third-party solutions and risky manual methods, Microsoft has discreetly released a formidable weapon: the VM Conversion extension for Windows Admin Center (WAC).

![](images/b62b60bbb7e5.png)

After testing the tool, which is still in preview, I wanted to share my experience with you. And to guide you more easily in this very long article, here are quick links:

- **FAQ**
  - **[Why leave VMware?](#FAQ-I)**
  - **[What is Windows Admin Center?](#FAQ-II)**
  - **[What is the VM Conversion extension?](#FAQ-III)**
  - **[How much does VM Conversion cost?](#FAQ-IV)**
  - **[Which OS versions are supported?](#FAQ-V)**
  - [**What are the prerequisites for VM Conversion** **?**](#FAQ-VI)
  - **[How many VMs can I migrate simultaneously?](#FAQ-VII)**
  - [**How does the VM Conversion tool** **work?**](#FAQ-VIII)
  - **[What about downtime?](#FAQ-IX)**
  - ****[What happens to VMware Tools on the migrated VM?](#FAQ-X)****
- **Migration test**
  - **[Step 0 – Reminder of prerequisites](#Etape-0)**
  - **[Step I – Installing Windows Admin Center](#Etape-I)**
  - **[Step II – Installation of WAC prerequisites](#Etape-II)**
  - **[Step III – Connecting to Hyper-V from WAC](#Etape-III)**
  - **[Step IV – Windows Test: Synchronizing the VM](#Etape-IV)**
  - **[Step V – Windows Test: Migration of the VM](#Etape-V)**
  - **[Step VI – Linux Test: Synchronizing the VM](#Etape-VI)**
  - **[Step VII – Linux Test: Migration of the VM](#Etape-VII)**

<a id="FAQ-I"></a>
## Why leave VMware?

The acquisition of VMware by Broadcom acted like an electric shock. Many customers saw costs increase sharply after the takeover, as Broadcom changed the licensing model (e.g. from a perpetual license to a subscription model) and restructured the offerings. Some received renewals up to several times more expensive than before for the same needs.

These rapid changes in the structuring of products, bundles and support have created uncertainty about the roadmap and the future of VMware products, leading CIOs to rethink their long-term technology choices.

We also find quite a few bloggers talking about this exodus:

- [Why Leave VMware in 2025? Alternatives and Migration Guide](https://pandorafms.com/blog/why-leave-vmware-alternatives-2025/)
- [Navigating the VMware Exit: Why OpenStack is the Smart Alternative for 2025 and Beyond | OpenMetal IaaS](https://openmetal.io/resources/blog/navigating-the-vmware-exit/)
- [VMware: 6 options to get out, 1 way to stay there](https://www.cio-online.com/actualites/lire-vmware-6-options-pour-en-sortir-1-piste-pour-y-rester-16231.html)
- [Life After VMware: Accelerating VMware Exits with In-Place Migration • Platform9](https://platform9.com/blog/life-after-vmware-accelerating-vmware-exits-with-in-place-migration/)
- [Hyper-V 2026: Not the Same Beast You Ditched in 2012 (And That’s a Good Thing) | by Mr.PlanB | Jan, 2026 | Medium](https://medium.com/@PlanB./hyper-v-2026-not-the-same-beast-you-ditched-in-2012-and-thats-a-good-thing-5522709a5c7c)
- [Ditching Broadcom, Hyper-V Server, & Live Migrations | by Rich | Medium](https://happycamper84.medium.com/ditching-broadcom-hyper-v-server-live-migrations-3b41cf2a8830)

<a id="FAQ-II"></a>
## What is Windows Admin Center?

Present for years, Windows Admin Center (often abbreviated WAC) is a web administration tool developed by Microsoft to manage Windows servers, clusters and hyperconverged environments, from a modern interface accessible via browser.

![](images/f5257b0c0070.png)

Concretely, Windows Admin Center allows you to administer, without using RDP, a large number of Microsoft services:

-Windows Server
- Hyper-V
- Clusters (Failover Clustering)
- Virtual machines
- Remote servers (on-prem or Azure)
- Storage (Storage Spaces Direct)

<a id="FAQ-III"></a>
## What is the VM Conversion extension?

This is a new Microsoft tool integrated into Windows Admin Center which allows you to migrate virtual machines from VMware vCenter/ESXi to Hyper-V, in agentless mode:

![](images/cfb2f22c14b5.png)

Currently, this is an extension planned to minimize downtime through online disk replication.

Please note, this extension is not intended to migrate to Azure Local. Another article already written several months ago deals with this type of migration: [from VMware to Azure Local](https://jlou.eu/vmwareazurestackhci/).

<a id="FAQ-IV"></a>
## How much does VM Conversion cost?

The extension is currently in preview. Its use does not imply any additional licensing costs, but also no support guaranteed by Microsoft.

<a id="FAQ-V"></a>
## Which OS versions are supported?

Microsoft announces [a large list](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/use/vm-conversion-extension-overview#vcenter-versions-and-guest-operating-systems) on compatibility:- All VMware 6.x, 7.x and 8.x vCenters are supported
- Guest OS side:
  - Windows Server 2025, 2022, 2019, 2016, 2012 R2
  -Windows 10/11
  - Ubuntu 20.04, 24.04
  - Debian 11, 12
  - Alma Linux
  - CentOS
  -Red Hat Linux 9.0

The extension also works in a **Hyper-V Clustered (WSFC)** environment: it is cluster-aware and correctly detects nodes and resources.

It supports the migration of VMs from ESXi to Windows Server Failover (WSFC) clusters under Hyper-V. You can therefore distribute the migrated VMs across multiple Hyper-V nodes for HA or performance.

![](images/3e95926d134b.png)

<a id="FAQ-VI"></a>
## What are the prerequisites for VM Conversion?

- Windows Admin Center side:
  - WAC version at least v2410 build 2.4.12.10 or higher
  - PowerShell and PowerCLI installed
  - VMware VDDK version8.0.3 installed
  - Visual Studio 2013 and 2015 installed
- Hyper-V side:
  - Hyper-V role must be installed on the target host(s)
  - The account used during the process must be local administrator or member of the Hyper-V Administrators group).
  - If migrated VMs are under Linux, the Hyper-V modules (hv\_vmbus, hv\_netvsc, hv\_storvsc) and Linux Integration Services (hyperv-daemons or linux-cloud-tools) must be pre-installed in the initramfs before migration.

<a id="FAQ-VII"></a>
## How many VMs can I migrate simultaneously?

Up to 10 virtual machines per batch. These machines can be grouped according to their application dependency, their placement in a cluster or even according to business criteria (eg: separate test/production environment). This facilitates massive migrations per workload.

<a id="FAQ-VIII"></a>
## How does the VM Conversion tool work?

Microsoft explains the two phases present in the VM Conversion tool well:

> **Synchronization**: The extension performs an initial full copy of the virtual machine disks while the source VM continues to run. This phase minimizes downtime by allowing you to schedule the final migration at a time that suits you.
> 
> **Migration**: the extension uses the Change Block Tracking (CBT) functionality to find and replicate only blocks modified since the last synchronization. During the transition, the source VM is powered off and a final delta sync captures any remaining changes before importing the VM into Hyper-V.
> 
> [Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/use/vm-conversion-extension-overview#how-it-works)

![](images/01f3d2813b86.png)

<a id="FAQ-IX"></a>
## What about downtime?

During the synchronization phase, the source VM continues to run, while an initial copy of the disks is sent to the Hyper-V host, creating a snapshot to track changes.

At failover time, the source VM is shut down for a final delta-sync before import; this process therefore minimizes the shutdown window.

<a id="FAQ-X"></a>
## What happens to VMware Tools on the migrated VM?What happens to VMware Tools on the migrated VM?

The presence of VMware Tools in a Hyper-V VM can cause driver conflicts, so it is best to remove them.

- Initially, you had to delete VMware Tools manually after switching to Hyper-V.
- Since [version 1.8.0](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/use/whats-new-vm-conversion-extension), the extension automatically removes VMware Tools on migrated Windows VMs at the end of the process.
- For Linux VMs, it is recommended not to reinstall open-vm-tools on the Hyper-V target (we only rely on the added Hyper-V drivers).

![](images/e3cd13943076.png)

And finally, as always, in the rest of this article I suggest that we take a step-by-step together to cover the migration of virtual machines hosted on VMware to Hyper-V:

- **[Step 0 – Reminder of prerequisites](#Etape-0)**
- **[Step I – Installing Windows Admin Center](#Etape-I)**
- **[Step II – Installation of WAC prerequisites](#Etape-II)**
- **[Step III – Connecting to Hyper-V from WAC](#Etape-III)**
- **[Step IV – Windows Test: Synchronizing the VM](#Etape-IV)**
- **[Step V – Windows Test: Migration of the VM](#Etape-V)**
- **[Step VI – Linux Test: Synchronizing the VM](#Etape-VI)**
- **[Step VII – Linux Test: Migration of the VM](#Etape-VII)**

<a id="Etape-0"></a>
## Step 0 – Reminder of prerequisites:

Prerequisites are necessary to complete this exercise dedicated to migrating a virtual machine hosted on VMware to Hyper-V via Windows Admin Center. For all this, I used:

- A VMware environment
- A Hyper-V environment
- A network connection between the network and the two hypervisors

Let's start by installing Windows Admin Center on a new machine hosted on VMware.<a id="Etape-I"></a>
## Step I – Installing Windows Admin Center:

On a dedicated virtual machine in your VMware environment, download the latest version of Windows Admin Center from [official Microsoft page](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-admin-center):

![](images/71bb1e7a5499.png)

Choose the installation with the Express option:

![](images/28bbe65dee03.png)

In this demonstration, use a temporary certificate:

![](images/aa9f6affcf00.png)

Start the installation:

[![](https://jlou.eu/vmware-hyperv-wac/images/031d72c64b8c.png)](https://jlou.eu/?attachment_id=24024)

Once the installation is complete, open the Windows Admin Center page, then authenticate with your account:

![](images/faeb277ccda7.png)

Once logged into the Windows Admin Center console, wait a few minutes for the installation of the pre-installed extensions to complete:

![](images/392b80d68fe1.png)

Go to the settings in WAC to add the extension dedicated to migration:

![](images/5b4398211830.png)

<a id="Etape-II"></a>
## Step II – Installing WAC prerequisites:

As noted in the Microsoft documentation, there are certain prerequisites that must be installed on the Windows Admin Center machine.

Start by installing [Visual C++ Redistributable Packages for Visual Studio 2013](https://www.microsoft.com/en-us/download/details.aspx?id=40784&msockid=3d75fb163d8768940e5fedff3c3f690d)

![](images/784ff693f8bd.png)

Continue by also installing [Visual C++ 2015-2022 Redistributable 14.50.35719.0](https://aka.ms/vc14/vc_redist.x64.exe):

![](images/5e97da134e0d.png)

Obtain and unpack **VMware Virtual Disk Development Kit (VDDK),** in version 8.0.3, in the following WAC folder:

![](images/f0222f20f440.png)

Then restart your virtual machine containing Windows Admin Center.

<a id="Etape-III"></a>
## Step III – Connecting to Hyper-V from WAC:

Once the WAC virtual machine has restarted, reopen the console, then click here to add a connection to your Hyper-V server:

![](images/215c80a90730.png)

Click **Add**:

![](images/799157b1613b.png)

Enter the **IP address** of your Hyper-V, the identification elements, then click on **Add**:

![](images/d41a1e536815.png)

The connection is established, click on it to open it:

![](images/707c5ad6e260.png)

In the left menu, look for the migration extension, check the following box to install **PowerCLI**, then click here:

![](images/6e8e7bb9eda2.png)

Wait for the PowerCLI installation to complete:

![](images/8760cca9f176.png)

Once the installation is complete, click here to add a connection to your **vCenter**, fill in your connection information, then click here:

![](images/1e3cc7e51e99.png)

Once the connection is established with **vCenter**, the virtual machines will be displayed:

![](images/fbc7c3ac8129.png)

The testing protocol is now in place. Let's start the tests by migrating a virtual machine running Windows Server.

<a id="Etape-IV"></a>
## Step IV – Windows Test: VM Synchronization:

Still in the list of virtual machines, check one of the available Windows VMs, then click here to start the synchronization:

![](images/1ac000ee9064.png)

Complete the destination folder on your Hyper-V server, then click Synchronize:

![](images/ab4f75bee9fb.png)

The pre-migration verification phase has just started (accessibility, hardware compatibility, OS compatibility, network configuration, etc.):

![](images/ebb8560c858f.png)

The first copy of the VMDK disks to Hyper-V is in progress for the creation of the VHDX files afterwards:

![](images/d91df39482b5.png)

Notice the creation of the folder on the Hyper-V server:

![](images/a63d12126b82.png)

The migration switches to differential synchronization mode in order to copy only the blocks modified since the initial synchronization, thus reducing the volume of data to be transferred before the cutover:

![](images/f3772a15b83e.png)

Hyper-V target disk provisioning (VHDX): the infrastructure prepares the storage before applying synchronized blocks from the VMware VM:

![](images/42bf6b1cc763.png)

Delta sync phase: modified blocks identified via CBT are applied to the Hyper-V disk in order to align the target VM with the current state of the source VM:

![](images/c7febbc6f0e1.png)

Monitoring the network card clearly shows the data transfer:

![](images/b2efc8bd77c2.png)

Full synchronization (100%): all data from the source VM is now replicated on the Hyper-V side:

![](images/66d81c734ccb.png)

The target VM is now fully aligned with the VMware VM and can be failed over to Hyper-V with minimal last delta.

We will be able to proceed with the migration.

<a id="Etape-V"></a>
## Step V – Windows Test: Migration of the VM:

At this stage, the virtual machine running VMware is still on:

![](images/adf184ba8087.png)

Test the migration delta by adding new files to your source virtual machine:

![](images/6b8600414403.png)

Then return to Windows Admin Center to start the migration:

![](images/0c0691b5c43a.png)

Choose whether or not to uninstall VMware tools, then click here:

![](images/b61131752786.png)Launch of the migration: execution of preliminary checks before final switch to the target Hyper-V VM:

![](images/406cb87830f9.png)

Pre-migration checks completed: final synchronization of modified blocks (delta sync) is in progress before VM shutdown and failover:

![](images/9a1e8ff52162.png)

A snapshot is created on the VMware side:

![](images/e02db71a8657.png)

Delta Sync in progress: application of the last modified blocks in order to definitively align the target VM before the final cutover to Hyper-V.

![](images/a1ff20c28f45.png)

Shutting down the source VM: the VMware machine is turned off and the final synchronization phase is launched before starting the Hyper-V side:

![](images/cb7a63ead9e4.png)

The virtual machine is stopped on the VMware side:

![](images/98682dac23c2.png)

Migration complete (100%): The Hyper-V target VM is created, synchronized and ready to start in production:

![](images/ce0a4e7e4a7b.png)

The migrated VM is now running on Hyper-V, confirming the success of the cutover from the VMware environment:

![](images/e28856e68c3b.png)

Windows detects an unexpected shutdown related to the cutover, confirming that the VM has been switched from the VMware environment to Hyper-V:

![](images/9d8ad8b1c784.png)

  
VMware Tools error on first startup: old VMware components, now incompatible under Hyper-V, must be uninstalled after migration:

![](images/64f57f1df02b.png)

Uninstall the VMware Tools that have become unnecessary after switching the VM to Hyper-V:

![](images/45ca8d7dcf6b.png)

The files created before the Migrate command are present after the switch, confirming the integrity of the final synchronization:

![](images/748b65da7c30.png)

Our Windows server has been successfully migrated from VMware to Hyper-V. Now let's test the same operation with a Linux server.

<a id="Etape-VI"></a>
## Step VI – Linux Test: VM Synchronization:

Example made here on AlmaLinux / RHEL-like. The aim being to:

- Uninstall VMware Tools
- Install Hyper-V components
- Recreate initramfs if necessary
- Reboot

To do this, create a Linux virtual machine whose OS is compatible with the Migration tool:

![](images/a047c0bf9745.png)

Before migration, add the Hyper-V drivers to the initramfs, rebuild with **dracut**, then reboot to ensure proper booting under Hyper-V.

```
echo 'add_drivers+=" hv_vmbus hv_storvsc hv_netvsc "' | sudo tee /etc/dracut.conf.d/hyperv.conf  
sudo dracut -f --regenerate-all  
sudo reboot
```

Also before migration, install Hyper-V integration services (hyperv-daemons) to optimize performance and interaction between the Linux VM and the Hyper-V host.

Example carried out on a RHEL-like distribution (AlmaLinux / Rocky / RHEL). (Adapt the command if you are on Ubuntu or Debian):

```
sudo dnf install hyperv-daemons -y
```

![](images/b5b987e9fa32.png)

Check the loading of Hyper-V modules (hv\_\*) in the Linux kernel to confirm proper support for the Hyper-V environment:

![](images/4594df2b8e2a.png)

Still in the list of virtual machines, check one of the available Linux VMs, then click here to start the synchronization:

![](images/649b43e009da.png)

Complete the destination folder on your Hyper-V server, then click Synchronize:

![](images/dd41a1af128f.png)

The pre-migration verification phase has just started (accessibility, hardware compatibility, OS compatibility, network configuration, etc.):

![](images/7d6f3e7231bc.png)

The first copy of the VMDK disks to Hyper-V is in progress for the creation of the VHDX files afterwards:

![](images/0abe35f035da.png)

Notice the creation of the folder on the Hyper-V server:

![](images/7398189745d5.png)

The migration switches to differential synchronization mode in order to copy only the blocks modified since the initial synchronization, thus reducing the volume of data to be transferred before the cutover:

![](images/950fb3febe22.png)

Delta sync phase: modified blocks identified via CBT are applied to the Hyper-V disk in order to align the target VM with the current state of the source VM:

![](images/59aadef9d92d.png)

Monitoring the network card clearly shows the data transfer:

![](images/55a777e202bb.png)

Full synchronization (100%): all data from the source VM is now replicated on the Hyper-V side:

![](images/81cebfd1deb4.png)

The target VM is now fully aligned with the VMware VM and can be failed over to Hyper-V with minimal last delta.

We will be able to proceed with the migration.

<a id="Etape-VII"></a>
## Step VII – Linux Test: Migration of the VM:

Then return to Windows Admin Center to start the migration:

![](images/7e145f2bc6f8.png)

Launch of the migration: execution of preliminary checks before final switch to the target Hyper-V VM:

![](images/5ca4504640d3.png)

Shutting down the source VM: the VMware machine is turned off and the final synchronization phase is launched before starting the Hyper-V side:

![](images/18d8fcbd8058.png)

The virtual machine is stopped on the VMware side:

![](images/a59c5535f24f.png)

Migration complete (100%): The Hyper-V target VM is created, synchronized and ready to start in production:

![](images/efa4dad67e86.png)

The migrated VM is now running on Hyper-V, confirming the success of the cutover from the VMware environment:

![](images/9fcad9a6c2b6.png)

###  Conclusion

Migrating a VMware environment to Hyper-V is never a trivial decision. It is often motivated by economic, strategic or organizational issues. But whatever the reason, it must above all remain a controlled, structured and technically reliable operation.

The Windows Admin Center **VM Conversion** extension is not a simple graphical wizard. It offers an orchestrated and coherent approach: initial synchronization, delta via CBT, then controlled switchover phase. It’s not “magic” and it doesn’t exempt you from serious preparation. On the other hand, the tool provides a clear framework which greatly simplifies a historically complex process.

In my tests, the experience was stable and readable. Hyper-V cluster management (WSFC), progressive synchronization logic and the unified interface in WAC make migration much more accessible than with DIY methods. This remains an extension in preview, therefore to be seriously evaluated in a test environment before any use in production, but the technical basis is solid.

What is certain is that a credible alternative now exists for organizations wishing to diversify or reposition their hypervisor strategy. Migration should no longer be seen as a leap into the unknown, but as a structured, manageable and documented project.