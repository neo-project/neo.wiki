(This document is currently under translation from Chinese into English...)  
# **Antshares VM**  
## **A Light-Weight Universal Blockchain Virtual Machine**  
## **Whitepaper V1.0**  
  
# **1. A Breakdown of VMs**  
 
Virtual Machine as a concept was first introduced by IBM lab back in the 60s, which was applied for resource splitting and independent running in big machines. It was known as the IBM model VM. Back in the 70s, the renowned UNIX system utilized this concept in its process design. Each and every UNIX process run as independent VMs so as to utilize bottom-layer hardwares. This was called the UNIX model VM. In the 80s, UNIX furthered the design with a standard UNIX class database independent from the hardwares. They standardized the mechanism into something known as the OSI model VM. Later in the 90s, SUN introduced the well-known Java VM, supporting cross-platform languages. This is the Java model. Based on these models and systems, a greater number of VM products came into being, such as the OS VMWare, VirtualBox, light-weight product the Docker and so on. The rapid expansion of cloud computing and software-defined hardware are now pushing the application and innovations of VMs to a new high.  

On the other hand, the term Virtual Machine can now be applied to a wider scope, from systemic VM that is isolated from the hardware, to software VM that is isolated from bottom layer logics. But the essence is the same: to isolate the logics of software and hardware at the bottom layer, and support a consistent implementation of upper layer applications. Therefore, a broader definition of VM can be: an independent basic running mechanism to support unified logic implementation on the upper layer.  
 
# **2. Blockchain and VM**  

Blockchain Technology, since its birth, is accompanied by VMs. From early OpCode VM of Bitcoin to the smart-contract-supporting Ethereum VM as well as others such as Dockers in Fabric, we see VMs in all significant blockchain systems. These VMs vary with their own characteristics. Let's take a look.  

## 2.1 Bitcoin VM  
 
As the earliest blockchain system, Bitcoin has a VM at its bottom layer supporting certain OpCodes. This VM is based on a stack frame, runs opcode scripts and executes basic logics and signate validations. The output of a Bitcoin transaction (the recipient of a transfer) is not directed at a certain public key, but an address that has a part of the public key's script in it. If the outcome returns TRUE, the transfer succeeds, otherwise the validation would fail.  

Due to the UTXO mechanism of Bitcoin, every transaction can be validated and confirmed independently without maintenance to the general status. It can be seen as a stateless mechanism. Therefore only basic running logics are required for the Bitcoin VM to support, partial or general status maintenances are not concerned. We can hence call it a light-weight VM with relatively high running performance.  

Only limited opcode logics are supported in the Bitcoin VM, not constituting a Turing-Complete logic system. It has no compiling support for advanced languages either, just opcode. This in fact hinders the popularization of smart contracts/scripts.  

## 2.2 Ethereum Virtual Machine  

Ethereum is a platform for smart contracts, thus it provides a "heavier" VM: the Ethereum Virtual Machine, or EVM. EVM, by design, is a lot like Java VM. It also modified several advanced languages to writing smart contracts. The most commonly used one is solidity, a Javascript-based modified limited grammer set. Advanced languages are converted into command languages via a compiler and runs in the VM. The bottom layer for the commands is still a stack frame, in then out. The general running environment is an independent sandbox. Besides, Ethereum has a very different account balance mechanism than that of the Bitcoin, so the recording of account status updates becomes necessary. The execution of each smart contract could cause an update in the general status. VMs also need to be integrated with a status update and maintenance mechanism.  

Being a advanced-language-supported and status-maintenance-supported sandbox is the very reason for influences on  performance when multiple functionalities are supported. EVM to this date has a rather weak performance, and according to the roadmap, the complicated high volume computings (such as sig-validation and hashes) will be realized by utilizing outside codes, which makes the complete architectural design the EVM look redundant.  

## 2.3 Fabric and VM  

Fabric is an incubation project under the Hyperledger project. As a different distributed ledger architecture, its targeted scenarios are focused on consortium chains. Fabric has a chapter called *Fabric and VM* in its tech files, rather than something like "Fabric's VM". This is because, technically speaking, Fabric has no VM. It's not that Fabric is not using a VM, but the fact being Fabric did not develop and build its own VM. Fabric uses existing products on the market in "Dockers".  

The customized logics on Fabric are realized by Chaincode. Well Chaincode is something similar to scripts in Bitcoin and smart contracts in Ethereum. Chaincode can be written with Go, and have its code directives deployed on the blockchain. When it is really being commanded, the codes can run in a Docker. The environment of Chaincode is also a sandbox. Though Fabric has a UTXO system similar to Bitcoin, it still has records of the general status. And each Chaincode has its own specific information recording area. It is not a stateless mechanism.  

This kind of VM mechanism utilizes existing Docker and advanced languages, which grant it with fair flexibility and low learning cost. But on the other hand, this mechanism cost the platform the control to the running logics to the VM. It is hard to limit the functionalities of a contract, hard to control the stopping issue of contracts; and it cannot conduct accurate assessment to the computing resources being consumed by the contract. Different hardwares on each node and real-time loads will cause impacts to the running of VM, causing a lot of uncertainty.  
 
Most importantly, when Chaincode is using uncertained logics internally (such as generating PRN), different nodes on the blockchain will have different computing results, causing trouble for consensus. In this case, another complicated mechanisms have to be introduced to exclude uncertained logics, which is a loss in performance. Moreover, universal dockers cause the platform difficulties in streamlining the performance of the VM for a blockchain.  

## 2.4 Blockchain VM Analysis  

By analysing the different VMs in different blockchains, we now discovered the distinctive pros and cons of each VM. Bitcoin VM is light, clear and with a good performance. But it has limited support for advanced languages, status maintenance and Turing-Completeness. Ethereum has a more complete VM, but its architecture is more of a limit: either be bottlenecked with performance within the architecture, or utilize outside codes but breaking the original design. Fabric has an interesting strategy, providing flexibility of choosing existing VM dockers and languages on the market. But it losses control to the VM and to certainty. Meanwhile, sandboxed VM has limitations over performance as well.  

Naturally enough, we are faced with a question: Is it possible to have a new design that has the all the pros of the aformentioned VMs?  

Of course, an absolute perfection absolutely exists in nowhere, otherwise why would we have such differentiation. But we can start with a design that has all the aforementioned pros under certain scenarios.  

After thorough comparision and analysis, Antshares VM's design has taken special attention to the following:  
)faster execution, better performance  
)better logic control (Turing-Complete)  
)support to advanced languages  
)more flexibility in ledger data interation and status maintenance  
)expandable offchain data interaction and integration  
)can be a universal VM for various blockchains

Based on the aformentioned principles, along with highlights in other VMs, we have designed and developed the first generation Antshares VM. Now Let's look closely at the Antshares VM.  

# **3. Antshares VM Design**  

## 3.1 VM Architecture
![Antshare VM Breakdown](http://i.imgur.com/DbZ8Erm.png)

Core components of the VM include:

**An Opcode VM with built-in opcodes**

Opcode VM reads the opcodes input and analyzes the commands to implement logics. Different operations and calls to externals can be achieved with different opcodes.

**Stack-based mechanism**

Commands and the variables in their execution are achieved by a stack-based structure. Certain commands push the data in the Opcode to the stack and pull them in the following operations.

**Custom integrated API**

Certain commands can intereact with external data and operation via integrated APIs. Developers may employ custom operations or intereact with external data in the VM via certain APIs.

## 3.2 Technical Highlights of the Architecture

**Insturction sets implementation of the business logics or smart contracts**

Business logics or smart contracts are achieved and executed via instruction sets, supporting Turing-complete logic implementations without extra language environment. This enables a lighter and more efficient running.

**Support to different blockchains or external applications**

Via external ports, different blockchains and applications may access the VM.

**Support to multiple advanced languages via compilers/interpreters**

Via compilers/interpreters, the switch between advanced languages and opcodes can be achieved, supporting business logics or smart contracts in different languages with more flexibility. For example, via Javascript compiler, developers may write smart contracts in Javascript while the compiler shall interprete it into opcodes for the Antshares VM.

## 3.3 VM Built-in Opcode Types

Opcode commands built in the VM support functionalities like computation, logic control, cryptography and systemic calls. This is a Turing-complete instruction set. The major command types are:

Flow Control: Program flow control and system/app calls

Stack Operation

Bitwise Logic

Arithmetic

Crypto Calls: triggers calls on various cryptographic algorithms

Array

String 

Constant: for certain rule sets

## 3.4 Some Important Opcodes
OP_SYSCALL: Call external integrated ports. 
OP_APPCALL: Call scripts to execute in the VM.
OP_CHECKSIG: Sign and validate calling external crypto algorithms.
OP_CHECMULTIKSIG: Multi-sig validate calling external crypto algorithms.

## 3.5 Design of the VM External Integrated Ports
ApiService

Defines external integrated method calls and achieves Invoke method. Call with opcode OP_SYSCALL.

Invokes: external call 

Para "method": name of the external method

Para "ScriptEngine": integrated instruction set engine

Return: True/Flase