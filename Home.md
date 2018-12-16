# Purpose
This repository is an extension of a previous project on the study of the integration of an Ethereum blockchain system in SXP project. 

See :
* [SXP-Ethereum repository](https://github.com/Swaxxx/SXP-Ethereum) for every informations on SXP-Ethereum principle and previous works on it
* [SXP repository](https://github.com/pja35/SXP)
* [SXP philosophy](https://pja35.github.io/SXP/wiki/)

# What's next ? (TODO)
## Sum up of what we've done (2018)
1. First of all, we started from the last version we had of SXP, which was [SXP-Ethereum](https://github.com/Swaxxx/SXP-Ethereum).  
This version never started on any of our computer. We tried during almost two months to fix issues one by one, but as soon as fixed a bug, a new one appeared...  
**~** _build.gradle_ file uncorrect (some plugins not existing anymore)  
**~** very old repositories (deprecated)  
**~** useless imports in the code  
**~** wrong JDK used  
**~** compatibility issues  
**~** ...  

2. As it seems to be endless, we decided to start over from the original [SXP](https://github.com/pja35/SXP) version.
Half of the team tried to re-implement _SXP Ethereum_'s code to _SXP_ step by step, the other half started to work on a independent module able to interact with a local blockchain, mainly using _Geth_ and _Web3j_.

* Re-implementing the code from _SXP Ethereum_ seemed to work first, but we finally get back to the same issues from the beginning (see below what we noticed)

* The independent module [smartContract_test](https://github.com/lgoudout/SXP_Ethereum18/tree/master/src/main/java/smartContract_test) was developed aside from SXP. Using a local blockchain through _Geth_, this module is able to create new wallets, send/received Ether (ETH), write a SmartContract and interact with it in a very simple way (see details below).

## About the code
### What we understood
** Web3j vs EthereumJ **  
EthereumJ looks a lot more appropriate to Java projects, but is very heavy for the user as it's apparently not compatible with the light client protocol.  
-> that's why _web3j_ seems to be a better solution, as you can interact with the light client.  
More info about this here https://github.com/ethereum/ethereumj/issues/602 

### Errors detected

see [Package compatibility issue](https://github.com/lgoudout/SXP_Ethereum18/wiki/Package-compatibility-issue)

## Advice
SXP is a huge project, using a lot of external dependencies ! We are not even sure that all of them are still necessary/up to date...

**Read the documentation !**  
It takes time and it's not the funniest part, but READ carefully [SXP's wiki](https://github.com/pja35/SXP/wiki), especially the "Understand the code" part !

**Use the right JDK !**  
On University's computers, the wrong JDK was used by default. Here, we need to use the version 1.8, so download the right package on _Oracle_ website, and use the following command if you try to launch the project from a Ubuntu command prompt :  
`export JAVA_HOME="/amuhome/... path_to .../jdk1.8.0_181"` (adapt file name following the downloaded version)

**Use Eclipse properly !**  
-> from Project Explorer / Right-click / Import > Git > Projects from Git > Clone URI > etc.
Once you've import the project, right-click on it and choose Configure > _Convert to Gradle Project_ (You need to have Gradle installed on your _Eclipse_ environment).  
By doing this, you can manage the compilation settings modifying the _build.gradle_ file. After each alteration, save it and refresh your gradle project (on the project : Right-click / Gradle > _Refresh Gradle Project_).

**Get familiar with the Blockchain, Ethereum and all the tools related to them**  
The blockchain technology is something pretty new (well actually not, but let's say it became "mainstream" only recently with the emergence of cryptocurrency) and there's a lot of complexe aspect about it that you need to be familiar with.  
All the info in the wiki of the precedent team ([here](https://github.com/Swaxxx/SXP-Ethereum/wiki)) are good and you should read it. You should also try to get familiar with web3j, find tutorials, build your own smart contract and try to interact with them to understand how it works.

# Authors
* CHARRIER Florent
* FERSULA Jérémy
* GOUDOUT Lénaïc
* ROUX Julien

# Contacts
* florent.charrier@etu.univ-amu.fr
* jeremy.fersula@etu.univ-amu.fr
* lenaic.goudout@etu.univ-amu.fr
* julien.roux.1@etu.univ-amu.fr
