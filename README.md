
# Networkwalks-B082-week1-_cybersecurity-lab-setup
Cybersecurity Lab Environment Setup

Building an isolated virtual lab for penetration testing and ethical hacking practice

Project Overview: This project focuses on setting up a virtual cybersecurity and penetration-testing laboratory using VirtualBox and Kali Linux.

The purpose of the lab is to create a controlled environment where cybersecurity tools, network scanning, reconnaissance, vulnerability assessment, and other security-testing activities can be performed safely and repeatedly.

The lab is configured on a private virtual network so that additional machines can be added later and used as targets for authorized security testing.

🎯 Objectives:

The main objectives of this project are to:

1.Install and configure VirtualBox.
2.Install/import Kali Linux as a virtual machine. 
3.Create a private NAT Network for the cybersecurity lab.
4.Configure network connectivity for Kali Linux. 
5.Assign a consistent IP address to the Kali VM.
6.Verify network connectivity and DNS resolution.
7.Take a clean VM snapshot for recovery.
8.Document the complete setup process.
9.Prepare the environment for future cybersecurity projects.

Purpose of the Lab:

The lab provides an isolated and controlled environment for cybersecurity learning and authorized security testing. It can be used for activities such as: Network reconnaissance Port scanning Vulnerability assessment Packet analysis Web security testing Exploitation practice Security-tool experimentation.
Lab Setup Procedure:

Step 1. Download & install 7-zip: https://7-zip.org/download.html
Step 2. Download & install Virtualbox on your laptop/PC: https://virtualbox.org/wiki/Downloads
<img width="1356" height="665" alt="Screenshot 2026-08-14 122129" src="https://github.com/user-attachments/assets/b77f7b5f-a1f8-4156-85a1-d5df96b58828" />


Step 3. Configure the network settings on your Virtualbox (create NATNetwork in 10.0.0.0/24)
<img width="1345" height="697" alt="Screenshot 2026-08-14 121344" src="https://github.com/user-attachments/assets/2c3a2967-7a57-4a20-892a-9662864c08ac" />
Step 4. Download & import Kali Linux Virtual Machine in your Virtualbox: https://kali.org/get-kali
<img width="1600" height="1198" alt="WhatsApp Image 2026-08-13 at 12 25 32" src="https://github.com/user-attachments/assets/418eba2d-2952-40a6-812b-9322ba3d3a10" />


Step 5. Setup the IP configuration of Kali Linux
<img width="2040" height="1528" alt="WhatsApp Image 2026-08-13 at 12 34 19" src="https://github.com/user-attachments/assets/874a3755-b3f6-47b1-b6ad-019b9356184e" />
<img width="2040" height="1528" alt="WhatsApp Image 2026-08-13 at 12 38 38" src="https://github.com/user-attachments/assets/368dd4a2-f759-4953-99a4-fb221c3175cd" />

<img width="1198" height="1600" alt="WhatsApp Image 2026-08-13 at 12 38 42" src="https://github.com/user-attachments/assets/cbcf65af-87cf-4ce3-98ed-58af0c9c0370" />
<img width="2040" height="1528" alt="WhatsApp Image 2026-08-13 at 12 55 19" src="https://github.com/user-attachments/assets/be0a84d6-94a4-4dd4-900a-9621930538f3" />


Step 6. Take snapshot of the VM
<img width="2037" height="1121" alt="WhatsApp Image 2026-08-13 at 12 49 10" src="https://github.com/user-attachments/assets/40184d0b-001d-4ec1-9d3e-cbfe0be4120b" />
What I leran
Through this project, I gained practical experience in setting up and managing a virtual cybersecurity environment using VirtualBox and Kali Linux. I also developed a better understanding of how virtual networks can be used safely for cybersecurity testing.
1. VirtualBox Environment Setup
I learned how to create, configure, and manage virtual machines using VirtualBox. This included allocating system resources and selecting appropriate network adapter settings for a cybersecurity laboratory.
2. Network Connectivity Testing
I learned how to check communication between virtual machines and troubleshoot network connectivity problems. I used basic networking commands to verify IP addresses, connectivity, and network configuration.
3. Kali Linux Configuration
I gained practical experience working with Kali Linux and learned how to configure its network settings. I also became more familiar with using the Linux terminal to perform basic system and networking tasks.
. Virtual Network Isolation
I learned why isolated or controlled virtual networks are useful for cybersecurity practice. Keeping testing machines within a controlled environment helps reduce the risk of accidentally affecting external systems.
5. Network Troubleshooting
I learned how to identify common networking issues, such as incorrect IP configuration, unsuitable adapter modes, or communication problems between virtual machines. This improved my ability to troubleshoot problems systematically.
6. Safe Cybersecurity Testing
I learned the importance of performing security experiments only within an authorised and controlled environment. A virtual lab provides a safer way to practise cybersecurity techniques without targeting real-world systems.
7. Backup and Recovery
I learned how VM snapshots can be used to save a working state of a virtual machine. This allows the system to be restored easily if an experiment causes configuration problems.
8. Technical Documentation
I learned that recording configuration steps, commands, screenshots, problems, and solutions is an important part of a cybersecurity project. Good documentation makes the work easier to understand, reproduce, and evaluate.
Overall, this project improved my practical understanding of virtualisation, Linux networking, troubleshooting, and safe cybersecurity lab practices.

Tools & Resources

7-Zip: https://7-zip.org/download.html
VirtualBox: https://virtualbox.org/wiki/Downloads
Kali Linux: https://kali.org/get-kali

Author
 Rana Ayush
Cybersecurity Professional B082
https://www.linkedin.com/in/ayush-rana-5026a4312?utm_source=share_via&utm_content=profile&utm_medium=member_android

Project Information
Program Name: Cybersecurity at Networkwalks | Week: 01 | Project: Cybersecurity & Pentesting Lab Setup | Repository: GitHub


