Virtualization, Cloud Computing & Operating Systems

Platform: TryHackMe
Category: Computer Fundamentals
Learning Stage: Foundation
Topics: Virtualization, Hypervisors, Cloud Computing, Operating Systems, Kernel Space, User Space, GUI and CLI.

1. Virtualization

What is Virtualization?

Virtualization is a technology that allows us to create multiple virtual environments or virtual machines (VMs) using the resources of a single physical computer.

Instead of purchasing separate physical computers for different operating systems, we can run multiple virtual machines on one physical system.

Why Do We Use Virtualization?

Reduce physical hardware requirements.

Reduce infrastructure and maintenance costs.

Utilize hardware resources efficiently.

Run multiple operating systems on one machine.

Create isolated environments for testing and learning.

Safely practice cybersecurity and penetration testing in authorized labs.

2 Types of Hypervisors

A hypervisor is software or firmware that creates, manages, and runs virtual machines.

Type 1 – Bare-Metal Hypervisor

Runs directly on physical hardware.

Does not require a conventional host operating system underneath.

Commonly used in enterprise environments and data centers.

Provides efficient resource management.

Examples:

VMware ESXi

Microsoft Hyper-V (bare-metal deployment)

Xen

Type 2 – Hosted Hypervisor

Runs as an application on an existing operating system.

Uses the host operating system to access hardware resources.

Commonly used for testing, development, and learning.

Examples:

Oracle VirtualBox

VMware Workstation

VMware Fusion

Difference Between Type 1 and Type 2

Feature

Type 1

Type 2

Installation

Directly on hardware

On host OS

Dependency

No conventional host OS required

Depends on host OS

Common usage

Enterprise and data centers

Learning and testing

Examples

ESXi, Xen

VirtualBox, VMware Workstation

What is a Virtual Machine?

A virtual machine is a software-based computer that behaves like a physical computer.

A VM can have:

Virtual CPU

Virtual RAM

Virtual hard disk

Virtual network adapter

Its own operating system

Practical example: Running Kali Linux inside Oracle VirtualBox on a Windows computer.

2. Cloud Computing

What is Cloud Computing?

Cloud computing provides computing resources such as servers, storage, databases, networking, and applications over the internet.

Instead of purchasing and maintaining all physical infrastructure yourself, you can rent computing resources from a cloud service provider.

Why Do We Use Cloud Computing?

Reduce the need to purchase physical hardware.

Access resources from different locations.

Scale computing resources according to demand.

Pay for the resources you use.

Improve infrastructure flexibility.

Support backup, recovery, and business continuity.

Popular Cloud Providers

Microsoft Azure

Amazon Web Services (AWS)

Google Cloud Platform (GCP)

Cloud Service Models

1. IaaS – Infrastructure as a Service

Provides virtualized computing infrastructure such as virtual machines, storage, and networking.

Example: AWS EC2 and Azure Virtual Machines.

2. PaaS – Platform as a Service

Provides a platform for developers to build, test, and deploy applications without managing the underlying infrastructure.

Example: Azure App Service.

3. SaaS – Software as a Service

Provides ready-to-use software through the internet.

Examples: Microsoft 365, Google Workspace.

Cloud Deployment Models

Public Cloud: Infrastructure provided to multiple customers by a cloud provider.

Private Cloud: Cloud infrastructure dedicated to one organization.

Hybrid Cloud: Combination of private and public cloud environments.

Virtualization vs Cloud Computing

Virtualization

Cloud Computing

Creates virtual resources

Delivers computing services

Can run locally

Commonly accessed over networks

Uses hypervisors

Uses virtualization and other technologies

Example: VirtualBox

Example: AWS, Azure

Important: Virtualization and cloud computing are related, but they are not the same thing. Cloud platforms may use virtualization, containers, automation, and other technologies.

3. Operating Systems (OS)

What is an Operating System?

An operating system is system software that acts as an interface between computer hardware, applications, and users.

It manages system resources and provides an environment in which applications can run.

Main Responsibilities of an Operating System

Process Management – Manages running programs and processes.

Memory Management – Allocates and manages RAM.

File Management – Organizes files and directories.

Device Management – Controls hardware devices and drivers.

Security Management – Manages user accounts, permissions, and access.

Resource Management – Allocates CPU, memory, storage, and other resources.

User Interface – Provides GUI and CLI interaction.

Common Operating Systems and Their Uses

Operating System

Common Usage

Windows

Personal and business computers

Linux

Servers, cybersecurity, cloud infrastructure

macOS

Apple computers

Android

Smartphones and tablets

iOS

Apple mobile devices

Unix

Enterprise and specialized systems

Common OS Categories

Desktop OS: Used for everyday personal computing.

Server OS: Designed to provide network services.

Mobile OS: Designed for smartphones and tablets.

Embedded OS: Used in dedicated devices.

Real-Time OS (RTOS): Designed to respond within defined timing requirements.

Distributed OS: Coordinates resources across multiple connected computers.

4. Kernel Space and User Space

These are two important memory and privilege areas in an operating system.

Kernel Space

Kernel space is the highly privileged area in which the operating system kernel operates.

The kernel directly manages system resources and provides controlled access to hardware.

Main responsibilities:

CPU scheduling.

Memory management.

Device management.

Process management.

System calls and hardware interaction.

User Space

User space is where regular applications and user-level processes execute.

Applications have restricted privileges to protect the operating system and other processes.

Examples:

Web browsers.

Text editors.

Media players.

Office applications.

Terminal applications.

Difference Between Kernel Space and User Space

Kernel Space

User Space

Highly privileged

Restricted privileges

Runs kernel components

Runs regular applications

Manages hardware resources

Requests resources through OS interfaces

A kernel failure can affect the entire system

Application failure is generally isolated

5. GUI – Graphical User Interface

GUI allows users to interact with an operating system through graphical elements.

Common elements:

Windows

Icons

Menus

Buttons

Mouse pointer

Desktop

Examples:

Windows Desktop

Ubuntu Desktop

macOS interface

6. CLI – Command Line Interface

CLI allows users to interact with an operating system by entering text-based commands.

It is particularly useful for system administration, automation, troubleshooting, and cybersecurity.

Examples:

Windows:

Command Prompt (CMD)

PowerShell

Linux:

Bash

Zsh

Example Linux commands:

pwd
ls
cd
mkdir
whoami
ip addr

Example Windows commands:

ipconfig
systeminfo
hostname
whoami
tasklist

GUI vs CLI

GUI

CLI

Graphical interaction

Text-based interaction

Uses mouse and keyboard

Primarily uses keyboard

Beginner-friendly

Requires command knowledge

Visual navigation

Fast and automatable

7. Cybersecurity Perspective

Understanding these concepts is important for cybersecurity professionals.

Virtualization: Build isolated penetration-testing and malware-analysis labs.

Hypervisors: Understand how virtual machines access physical resources.

Cloud Computing: Understand cloud infrastructure and cloud security.

Operating Systems: Understand system processes, files, permissions, and services.

Kernel Space: Understand privileged operations and kernel-level security.

User Space: Understand application-level security and process isolation.

CLI: Perform system administration, network troubleshooting, and security investigations.

Final Takeaway

Virtualization allows multiple virtual systems to operate using one physical machine. Cloud computing provides computing resources through network-based services. Operating systems manage hardware, software, processes, memory, and user interactions.

Understanding these foundations will help me progress towards Windows and Linux administration, networking, and eventually SOC Analyst operations.
