## Purpose
This repository is an extension of a previous project on the study of the integration of an Ethereum blockchain system in SXP project. 

See :
* [SXP-Ethereum repository](https://github.com/Swaxxx/SXP-Ethereum) for every informations on SXP-Ethereum principle and previous works on it
* [SXP repository](https://github.com/pja35/SXP)
* [SXP philosophy](https://pja35.github.io/SXP/wiki/)

## What's next ? (TODO)
# Sum up of what we've done (2018)
First of all, we started from the last version we had of SXP, which was [SXP-Ethereum](https://github.com/Swaxxx/SXP-Ethereum).
This version never started on any of our computer. We tried during almost two months to fix issues one by one, but as soon as fixed a bug, a new one appeared...


# Advices
SXP is a huge project, using a lot of external dependencies ! We are not even sure that all of them are still necessary/up to date...

Read the documentation !
It takes time and it's not the funniest part, but READ carefully [SXP's wiki](https://github.com/pja35/SXP/wiki), especially the "Understand the code" part !

Use the right JDK !
On the University's computers, the wrong JDK was used by default. Here, we need to use the version 1.8, so download the right package on Oracle website, and use the following command if you try to launch the project from a Ubuntu command prompt :
export JAVA_HOME="/amuhome/gXXXXXXXX/... path_to .../jdk1.8.0_181" (adapt file name following the downloaded version)

Use Eclipse properly !
-> from Project Explorer / Right-click / Import > Git > Projects from Git > Clone URI > etc.
Once you've import the project, right-click on it and choose Configure > Convert to Gradle Project (You need to have Gradle installed on your Eclipse environment).
By doing this, you can manage the compilation settings modifying the "build.gradle" file. After each alteration, save it and refresh your gradle project (on the project : Right-click / Gradle > Refresh Gradle Project).

## Authors
* CHARRIER Florent
* FERSULA Jérémy
* GOUDOUT Lénaïc
* ROUX Julien

## Contacts

**No PLEASE**
