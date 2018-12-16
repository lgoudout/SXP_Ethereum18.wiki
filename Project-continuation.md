# Current state and legacy

Not working at all.

Only an independent module able to connect to the blockchain and do some stuff with it seems working and is the only little form of hope we have for this project. It doesn't really fills us with determination.

# General ideas

A first and long work would be take a step back from the project and study the fonctionnalities of every line of SXP. It's surely the longest form of work but a great documentation would able the next groups a better comprehension and to produce a more efficient work.

Moreover JXTA seems be the source of all our problems. Try to remove it and replace it or upgrading it will be a huge forward step.

# About Smart Contracts and how to improve what is already done  
If you manage to fix the dependancy issue and make the project work, you should be able to start working on what is already there.  
Your first task will be to check that everything works as it's suppose to be. Right now this are the feature expected to work
* Creation of Ethereum "account" 
* deploying a smart contract corresponding to a trade between two users of SXP
* signing it  
Now, if these works, what others features do we need?  
Here's some feature that need to be added and a few tips on how to achieve it :

## Add Expiration date  
Currently, there's no time limitation on the contracts. As SXP is about trade, it seems reasonable to think that a trade offer should be limited in time, and that signing a contract 3 years after it was written should not be possible (except if both user agree). It can also lead to some security issue.  
The problem is that time on the blockchain is a bit tricky. A blockchain is some kind of distributed system, and one of the most important aspect of any distributed system is the clock. But then there's two thing. The blockchain is decentralize, which means that there's no server to dictate the right time, but more importantly, there's no need to synchronize, as the only thing that really matters are blocks, and the only rule is that a new block must have a more recent timestamp than his parent ([more about this here](https://ethereum.stackexchange.com/questions/5915/can-a-child-block-have-an-earlier-timestamp-than-the-parent-block))  
In the Ethereum blockchain, miners can timestamp their new blocks, but nothing actually guarantee that the time is actually correct as this time depend on the miner's machine time.  
On the other hand, new blocks needs to be accepted by the other Ethereum nodes, with a difference in time too big, the block will be rejected ([According to this official paper, the threshold seems to be 15 minutes "Check that the timestamp of the block is greater than that of the referenced previous block and less than 15 minutes into the future"](https://github.com/ethereum/wiki/wiki/White-Paper#blockchain-and-mining)  )

So after all those explanation, how do we achieve a time limit? As SXP is about real life trade, we can assume that we don't need milliseconds-accuracy time. Using the timestamp of the latest block is ok with a tolerance of 15 minutes.
We can do that directly in our smart contract, for example with a modifier :  
```
modifier isExpired() {
   if (now > expirationDate) {
        selfdestruct(owner);
        throw;
    }

    _; 
}
```  
* now is a Ethereum method returns the current time  
* expirationDate is a variable that needs to be set to (now + nbDaysValid) in the constructor of the smart contract.  
* selfdestruct() is also a native ethereum method that will delete your smartcontract (not really, but no one will be able to interact with it)  
Note that after a selfdestruct, if you try to interact with the contract from java, an exception you will be throw. You can use this exception to handle what should be done if your contract expire on SXP.

Another solution is to count the number of block. We know that on average, new blocks are mined every 15 seconds, so we can add expiration date by counting new blocks since the deployment of the contract. The code would be similar as the one above.

Note that in both case, there's no event being trigger when we reach the expiration date. We can do that in SXP and then delete the contract on the blockchain, but the other way around doesn't work. One solution would be to use [The Ethereum Alarme Clock](https://www.ethereum-alarm-clock.com/).

## Multi party contract
Now, we want to be able to do contract between more than two people. For the solidity code, there's no real issue, instead of storing member A et member B, you would have to store an array of member, and change all the check in the contract. (there's a rough sketch in the git, [here](https://github.com/lgoudout/SXP_Ethereum18/blob/master/MultiPartyContract.sol))  

## Anonymous signing  
This is a really complicated issue as anonimity clash with one fondamental aspect of the ethereum blockchain. Everything is public and it's hard to make things anonymous.  
One solution that could work in our case is to use ring signature. What is a ring signature? Here's an example used from the people that created it :  
"Rivest, Shamir, and Tauman described ring signatures as a way to leak a secret. For instance, a ring signature could be used to provide an anonymous signature from "a high-ranking White House official", without revealing which official signed the message"  
The idea basically is that you define a ring of people (member of the contract) and you use their public key + your private key and other variable to crypt the signing process.  
The wikipedia article is pretty good at explaining the detail of it : https://en.wikipedia.org/wiki/Ring_signature  
Ring signature was also already succesfully implemented in the Ethereum blockchain, here's a post about it https://www.reddit.com/r/ethereum/comments/75rzdn/linkable_ring_signatures_on_ropsten/  
And the implementation : https://ropsten.etherscan.io/address/0x5e10d764314040b04ac7d96610b9851c8bc02815#code  