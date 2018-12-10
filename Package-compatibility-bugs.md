Two packages used in the SXP project present compatibility issues with a third one needed for Ethereum implementation :
* [https://mvnrepository.com/artifact/com.kenai.jxse/jxse](JXSE) (Java implementation of JXTA Protocols)
* [https://mvnrepository.com/artifact/org.bouncycastle](BouncyCastle)
* [https://mvnrepository.com/artifact/org.web3j](Web3j)
[aa](zz)
JXTA (Juxtapose) is an open-source peer-to-peer protocol specification, discontinued as of August 2011.
BouncyCastle is a crypto API used in a lot of parts of SXP, and Web3j is a package needed for the Ethereum implementation.

However, 
bc version jdkon15 -> jxta X509Principal extends X509Name.CN introuvable
bc version jdk16 -> web3j cast from ECUtils.KeyPair to WhateverthefuckPair
bc pas importé -> aucun problème d'importation du package mais courbe inconnue : 256k machin chose

de plus elgamate string too long
de plus plantage de jxta une fois sur deux
de plus application non fonctionelle (erreur à chaque interaction avec le réseau)