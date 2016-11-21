(This document is currently under translation from Chinese into English...)  
# **Antshares VM**  
## **A Light-Weight Universal Blockchain Virtual Machine**  
## **Whitepaper V1.0**  
  
# **1. A Breakdown of VMs**  
 
Virtual Machine as a concept was first introduced by IBM lab back in the 60s, which was applied  
for resource splitting and independent running in big machines. It was known as the IBM model VM.  
Back in the 70s, the renowned UNIX system utilized this concept in its process design. Each and  
every UNIX process run as independent VMs so as to utilize bottom-layer hardwares. This was called  
the UNIX model VM. In the 80s, UNIX furthered the design with a standard UNIX class database independent  
from the hardwares. They standardized the mechanism into something known as the OSI model VM.  
Later in the 90s, SUN introduced the well-known Java VM, supporting cross-platform languages. This  
is the Java model. Based on these models and systems, a greater number of VM products came into being,  
such as the OS VMWare, VirtualBox, light-weight product the Docker and so on. The rapid expansion  
of cloud computing and software-defined hardware are now pushing the application and innovations of  
VMs to a new high.  

On the other hand, the term Virtual Machine can now be applied to a wider scope, from systemic VM  
that is isolated from the hardware, to software VM that is isolated from bottom layer logics. But  
the essence is the same: to isolate the logics of software and hardware at the bottom layer, and support  
a consistent implementation of upper layer applications. Therefore, a broader definition of VM can be:  
an independent basic running mechanism to support unified logic implementation on the upper layer.  
 
# **2. Blockchain and VM**  

Blockchain Technology, since its birth, is accompanied by VMs. From early OpCode VM of Bitcoin to  
the smart-contract-supporting Ethereum VM as well as others such as Dockers in Fabric, we see VMs in  
all significant blockchain systems. These VMs vary with their own characteristics. Let's take a look.  

## 2.1 Bitcoin VM  
 
As the earliest blockchain system, Bitcoin has a VM at its bottom layer supporting certain OpCodes.  
This VM is based on a stack frame, runs opcode scripts and executes basic logics and signate validations.  
The output of a Bitcoin transaction (the recipient of a transfer) is not directed at a certain public  
key, but an address that has a part of the public key's script in it. If the outcome returns TRUE, the  
transfer succeeds, otherwise the validation would fail.  

Due to the UTXO mechanism of Bitcoin, every transaction can be validated and confirmed independently  
without maintenance to the general status. It can be seen as a stateless mechanism. Therefore only basic  
running logics are required for the Bitcoin VM to support, partial or general status maintenances are  
not concerned. We can hence call it a light-weight VM with relatively high running performance.  

Only limited opcode logics are supported in the Bitcoin VM, not constituting a Turing-Complete logic system.  
It has no compiling support for advanced languages either, just opcode. This in fact hinders the popularization  
of smart contracts/scripts.  