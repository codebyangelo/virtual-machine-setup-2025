# virtual-machine-setup-2025

A personal virtual lab built on Linux Mint using QEMU/KVM and virt-manager. This project features a minimal Alpine Linux guest to provide a secure and contained environment for cybersecurity and command-line testing.

## Virtual Machine Setup
### 1. Overview of the Project

This project focused on the setup of a minimal and secure virtual machine environment. The goal was to create a safe, contained space for cybersecurity experimentation, applying security best practices learned from the Google Cybersecurity Certificate. The environment was built on a low-end Mecer Z140-Xpress-Plus system running Linux Mint, with QEMU and KVM as the hypervisor and Alpine Linux as the guest operating system. The date of completion for this process was 04 August 2025.

### 2. Key Concepts & Learning Outcomes

Throughout this setup process, I gained a deeper understanding and practical experience in the following areas:

**Security Best Practices:** Learned the importance of using a virtual environment to isolate and contain activities, ensuring safe experimentation without compromising the host system.

**Minimalist System Design:** Practiced selecting lightweight software (Alpine Linux) and appropriate resource allocation (2 cores, 1GB RAM) to build an efficient virtual environment on a system with limited hardware resources.

**System Preparation:** Understood the critical need to verify hardware support and ensure the host operating system is fully updated before installing a virtualization stack.

**Virtualization Toolchain:** Gained familiarity with the roles of different components in a virtualization stack, including QEMU/KVM for the core hypervisor, libvirt for orchestration, and virt-manager as the graphical frontend.

**User Permission Management:** Applied knowledge of Linux group management to configure user permissions, enabling the management of virtual machines without requiring elevated root privileges.

### 3. Hands-on Experience & Practical Application

The virtual machine setup provided numerous practical exercises, allowing me to apply learned concepts immediately:

**Virtualization Verification:** I successfully verified that my system supported virtualization by running the command ```egrep -c '(vmx|svm)' /proc/cpuinfo```, which returned a count of 4, confirming that my system's CPU had the necessary capabilities.

**System Updates:** I used ```sudo apt update && sudo apt upgrade``` to ensure the host system was secure and had the latest patches before installing any new software.

**Tool Installation:** I installed a full KVM-based virtualization stack with the command ```sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients virt-manager bridge-utils```, establishing the core tools for the environment.

**Permission Configuration:** I added my user to the libvirt group with ```sudo usermod -aG libvirt $(whoami)``` and activated the change with ```newgrp libvirt``` to enable VM management without root access.

**VM Creation & Configuration:** I downloaded the standard Alpine Linux ISO, then used virt-manager to create a new VM with 2 CPU cores, 1GB of RAM, and 8GB of disk space.

**Guest OS Installation:** I started the VM, logged in as the root user, and used the setup-alpine command to perform the initial configuration of the guest operating system. The local hostname was set to "home.alpine.vm."

### 4. Tools Used

**Host Operating System:** Linux Mint

**Virtualization Hypervisor:** QEMU + KVM

**GUI Frontend:** virt-manager

**Guest Operating System:** Alpine Linux

**Orchestration:** libvirt

**Network Configuration:** bridge-utils

**Commands:** ```egrep```, ```apt```, ```usermod```, ```newgrp```, ```setup-alpine```

### 5. Conclusion & Key Takeaways

The virtual machine setup project successfully created a minimal, secure, and contained environment for future cybersecurity activities. The process highlighted the importance of pre-planning, system verification, and user permission management as foundational steps in building a secure virtual lab. The choice of minimal tools and a lightweight guest OS was a direct and effective response to hardware limitations, demonstrating practical problem-solving. This project successfully fulfilled the initial goal of establishing a safe space to practice and grow cybersecurity skills in a controlled environment.
