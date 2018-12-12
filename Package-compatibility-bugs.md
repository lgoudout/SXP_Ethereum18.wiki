Two packages used in the SXP project present compatibility issues with a third one needed for Ethereum implementation :
* [JXSE](https://mvnrepository.com/artifact/com.kenai.jxse/jxse) (Java implementation of JXTA Protocols)
* [BouncyCastle](https://mvnrepository.com/artifact/org.bouncycastle)
* [Web3j](https://mvnrepository.com/artifact/org.web3j)

JXTA (Juxtapose) is an open-source peer-to-peer protocol specification, discontinued as of August 2011.
BouncyCastle is a crypto API used in a lot of parts of SXP, and Web3j is a package needed for the Ethereum implementation.

As of the re-implementation of the 2017 BlockChain files into a more recent version of SXP, the most important bugs and errors can be broke down to two compatibility conflict :

### BouncyCastle all versions jdk16 (Last maven release Feb 23, 2011) <-> JXTA



Details : JXTA need to access the field CN in a BouncyCastle object X590Principal (that extends X509Name), but field does not seems to exist (NoSuchFieldError) - although it does.


-> bc-java/core/src/main/java/org/bouncycastle/asn1/x509/X509Name.java

-> jxta/src/java/net/jxta/impl/membership/pse/PSEUtils.java


As JXTA is used in a lot of files in SXP, this compatibility issue prevents the launch of the program - not the build.


### BouncyCastle all versions jdkon15 (recent) <-> Web3j


Details : A method of Web3j (ECKeyPair.create) needs a cast of BC objects but can't do so : 

`org.bouncycastle.jce.provider.JCEECPrivateKey cannot be cast to org.bouncycastle.jcajce.provider.asymmetric.ec.BCECPrivateKey`


-> web3j/crypto/ECKeyPair.java 

-> bc-java/prov/src/main/java/org/bouncycastle/jce/provider/JCEECPrivateKey.java

-> bc-java/prov/src/main/java/org/bouncycastle/jcajce/provider/asymmetric/ec/BCECPrivateKey.java


SXP without BlockChain files works (kind of) normally (few unit tests bugs). But it is not possible to create a key pair (private/public) using web3j and a sun.security.krb5.Credential .

