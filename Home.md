**Degens mining - TM sBTC workflow wiki**  
Main flows, common grounds and differences between those

<br />

#### table of content

[coordinator](#coordinator)  
[signer](#signer)  
[relay server](#relayserver)  
[miners flow](#minersflow)  

<br />

<a name="coordinator"/>

**coordinator**
- communicate to others to sign txs
- interact with stacks chain
  - read read-only 
  - call sc
  - do DGK
    - how to share key shards, create it etc.
    - TODO: more questions
- btc tx
  - create btc transaction
  - send btc through transactions to given addresses
    - for "5" and "10" to send to pox address
    - for "1" to send to personal script 
- TODO: complete with more points

  
<br />
 

<a name="signer"/>

**signer**
- btc tx tasks 
  - for "4" and "9"
    - verify tx
    - sign tx
  - notify coordinator to combine all signs/key shards and broadcast tx
- sign messages
  - how do they sign?
  - do we need them to?
  - can they sign txs or is the message signing with nonce combined necessary for each to confirm its shard part of the key?
  - TODO: update with responses from github etc.

<br />

<a name="relayserver"/>

**relay server**
- take step by step
- how can we run it?
- can we simulate a DKG with it?
- TODO: update with responses and the commands/flow etc.

<br />


<a name="minersflow"/>

**miners flow**
![image](https://github.com/stacks-degens/core-eng/assets/93231870/38847955-732c-4007-be59-1446e90028d5)

