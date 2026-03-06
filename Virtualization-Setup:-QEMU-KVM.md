For running a Windows VM with near-native performance, we will use KVM (Kernel-based Virtual Machine) and Virt-Manager. This setup is restricted to x86_64 architecture to keep the installation minimal and efficie

### 10A. Setting up QEMU/KVM

We will install only the necessary components for x86_64 architecture to keep the system lean.

#### 1. Install Necessary Packages

Run the following command to install the virtualization stack:

```bash
sudo apt update && sudo apt install qemu-system-x86 libvirt-daemon-system libvirt-clients virt-manager ovmf bridge-utils -y
```
#### Package Breakdown:
* **qemu-system-x86:** The core emulator for x86/x64 hardware.
* **libvirt-daemon-system/clients:** The service and toolset to manage virtual machines.
* **virt-manager:** The graphical interface for creating and managing VMs.
* **ovmf:** Enables UEFI support for virtual machines (required for Windows 10/11).
* **bridge-utils:** Used for configuring virtual network bridges.

#### 2. Verify that Libvirtd service has started

```bash
sudo systemctl status libvirtd.service
```

#### 3. Initialize the Virtual Network

By default, the "default" network (NAT) is often created but not started. Use virsh to activate it and ensure it starts on every boot:

```bash
sudo virsh net-start default
```

```bash
sudo virsh net-autostart default
```

#### 4. Add User to libvirt to Allow Access to VMs

```bash
sudo usermod -aG libvirt $USER
sudo usermod -aG libvirt-qemu $USER
sudo usermod -aG kvm $USER
sudo usermod -aG input $USER
sudo usermod -aG disk $USER
```

#### 5. Power Optimization (Socket Activation)
To prevent `libvirtd` from draining your battery while idle, we disable the background daemons and enable **socket activation**. This ensures the service only starts when you open **Virt-Manager**.

```bash
sudo systemctl disable libvirt-guests.service libvirtd.service && sudo systemctl enable libvirtd.socket
```

---

# 🔄 REBOOT REQUIRED
> **Note:** For the group permissions (libvirt and kvm) and the new socket-activation settings to take effect, you must reboot your system.

<br>

### 10B. Installing a Windows VM (Official Windows 10)

This setup uses VirtIO drivers for near-native performance.

#### 1. Required Files
* **Windows 10 ISO:** Download from [Microsoft](https://www.microsoft.com/software-download/windows10).
* **VirtIO Drivers:** Download the [stable virtio-win ISO](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/latest-virtio/).

#### 2. Setup Guide & Video Tutorial
For a comprehensive, step-by-step visual guide on configuring the VM, loading the drivers during installation, and using the guest tools, follow this excellent guide by Chris Titus Tech:
* **Watch:** [Windows 10 KVM Guide - Chris Titus Tech](https://www.youtube.com/watch?v=6KqqNsnkDlQ)








