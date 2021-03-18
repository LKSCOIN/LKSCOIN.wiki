# Masternodes

In parallel to other blockchain protocols that use Full Nodes P2P networks that are very important to the health of the network, our LKSCOIN blockchain protocol uses a secondary network, better known as a Masternode network. These nodes have high availability and provide the required level of service to the network in order to be able to receive predetermined block rewards.

# Masternode Reward Program

With time we could observe that full nodes on world known blockchains as Bitcoin were starting to decrease in number, as there was not enough incentive to run one (the more users using the network and the higher bandwidth, the higher the operational costs to run one). As the costs of operating full nodes raised, operators consolidated their services to be cheaper to run, or to run light clients which did not help the network at all.

Masternodes are full nodes, just like in the Bitcoin network, except they must provide a level of service to the network and have a bond of collateral to participate. The collateral is never forfeit and is safe while the masternode is operating. This allows masternode operators to provide a service to the network, earn payments for their services and reduce the volatility of the currency.

 To run a masternode, the operator must demonstrate to control over ​100.000 LKSCOIN​. When active, masternodes provide services to clients on the network, and in return receive regular payment from the block reward. Since LKS Foundation wants to incentivize masternodes, the rewards paid from blocks are ​80% (until block 614820, after this block the percentage will be 72%) dedicated to this program.

Due to the fact that the masternode rewards program is a fixed percentage and the masternode network nodes are fluctuating, expected masternode rewards will vary according to the current total count of active masternodes. Payments for a standard day for running a masternode can be calculated by using the following formula:

(n/t)* rba
n​ is the number of masternodes an operator controls
t​ is the total number of masternodes
r​ is the current block reward (500 LKSCOIN excluding PowerBlocks)
b​ is blocks in an average day. For the LKSCOIN network this usually is around 550 blocks. 
a​ is the average masternode payment (72% of the average block reward)

# Deterministic Ordering

A special deterministic algorithm is used to create a pseudo-random ordering of the Masternodes. By using the hash from the proof-of-work for each block, security of this functionality will be provided by the mining network.

Pseudocode, for selecting a masternode:

```
 For(mastenode in masternodes){
current_score = masternode.CalculateScore();
if(current_score > ​best_score){

  b​ est_score​=current_score;
winning_node = masternode; }
}

CMasterNode::CalculateScore(){
pow_hash = GetProofOfWorkHash(nBlockHeight); // get the hash of this block pow_hash_hash = Hash(pow_hash); //hash the POW hash to increase the entropy ​difference ​= abs(pow_hash_hash - masternode_vin);
return ​difference;
}
```

# Trustless Quorums

Currently the LKSCOIN network has around ​700 active masternodes. By requiring 100.000 LKSCOIN collateral to become an active masternode, we created a system in which no one can control the entire network of masternodes. For example, if someone wanted to control 50% of the masternode network, they would have to buy 20,000,000 LKSCOIN from the open market. This would raise the price substantially and it would become impossible to acquire the needed LKSCOIN.

With the addition of the masternode network and the collateral requirements, we can use this secondary network to do highly sensitive tasks in a trustless way, where no single entity can control the outcome. By selecting N pseudo random masternodes from the total pool to perform the same task, these nodes can act as an oracle, without having the whole network do the task.

# Roles and Proof-Of-Service

Masternodes can provide any number of extra services to the network. By utilizing what we call proof-of-service, we can require that these nodes are online, responding and even at the correct block height.

Bad actors could also run masternodes, but not provide any of the quality service that is required of the rest of the network. To reduce the possibility of people using the system to their advantage, nodes must ping the rest of the network to ensure they remain active. This work is done by the masternode network by selecting 2 quorums per block. Quorum A checks the service of Quorum B each block. Quorum A are the closest nodes to the current block hash, while Quorum B are the furthest nodes from said hash.

Masternode A (1) checks Masternode B (rank 2300) 
Masternode A (2) checks Masternode B (rank 2299) 
Masternode A (3) checks Masternode B (rank 2298)

All work done to check the network to prove that nodes are active is done by the masternode network itself. Approximately 1% of the network will be checked each block. This results in the entire network being checked about six times per day. In order to keep this system trustless, we select nodes randomly via the Quorum system, then we also require a minimum of six violations in order to deactivate a node.

In order to trick this system, an attacker would need to be selected six times in a row. Otherwise, violations would be cancelled out by the system as other nodes are selected by the quorum system.

The probability of tricking the system representing one individual masternode as failing proof-of-service

Where:
n is the total number of nodes controlled by the attacker 
t is the total number of masternodes in the network
r is the depth of the chain

The selection of masternodes is pseudo random based on the Quorum system.

# Masternode Protocol

The masternodes are propagated around the network using a series of protocol extensions including a masternode announce message and masternode ping message. These two messages are all that is needed to make a node active on the network, beyond these there are other messages for executing a proof-of-service request such as InstantSend.

Masternodes are originally formed by sending 100,000 LKSCOIN to a specific address in a wallet that will “activate” the node making it capable of being propagated across the network. A secondary private key is created that is used for signing all further messages. The latter key allows the wallet to be completely locked when running in standalone mode.(To raise the security of transactions, LKS Foundation raised collateral to 100.000 LKSCOIN tokens (from 1000 tokens on the Dash Network), while maintaining the 1000 LKSCOIN limit (same 1000 tokens on the Dash Network) for transactions).

A cold mode is made possible by utilizing the secondary private key on two separate machines. The primary “hot” client signs the 100,000 LKSCOIN input including the secondary signing private key in the message. Soon after the “cold” client sees a message including its secondary key and activates as a masternode. This allows the “hot” client to be deactivated (client turned off) and leaves no possibility of an attacker gaining access to the 100,000 LKSCOIN by gaining access to the masternode after activation.

Upon starting, a masternode sends a “Masternode Announce” message to the network, containing:

_Message: (100K LKSCOIN Input, Reachable IP Address, Signature, Signature Time, 100K LKSCOIN Public Key, Secondary Public Key, Donation Public Key, Donation Percentage)_

Every 15 minutes thereafter, a ping message is sent proving the node is still alive.

_Message: (100K LKSCOIN Input, Signature (using secondary key), Signature Time, Stop)_

After a time-to-live has expired, the network will remove an inactive node from the network, causing the node to not be used by clients or paid. Nodes can also ping the network constantly, but if they do not have their ports open, they will eventually be flagged as inactive and not be paid.

# Propagation of the Masternode List

New clients entering the LKSCOIN network must be made aware of the currently active masternodes on the network to be able to utilize their services. As soon as they join the mesh network, a command is sent to their peers asking for the known list of masternodes. A cache object is used for clients to record masternodes and their current status, so when clients restart they will simply load this file rather than asking for the full list of masternodes.

# Payments via Mining and Enforcement

To ensure that each masternode is paid its fair share of the block reward, the network must enforce that blocks pay the correct masternode. If a miner is non-compliant their blocks must be rejected by the network, otherwise cheating will be incentivized.

Our LKSCOIN network uses a strategy where masternodes form quorums, select a winning masternode and broadcast their message. After N messages have been broadcast to select the same target payee, a consensus will be formed and that block in question will be required to pay that masternode.

When mining on the network, pool software (websites that merge the efforts of individual miners) use the RPC API interface to get information about how to make a block. To pay the masternodes, this interface must be extended by adding a secondary payee to GetBlockTemplate. Pools then propagate their successfully mined blocks, with a split payment between themselves and a masternode.

# LKSCOIN Network Block Rewards

When LKS foundation was deciding on the rewards for the mined blocks, our utmost concern was to try to limit the deflation of value of LKSCOIN token in the first few years of token existence. More on that below.

- Total number of LKSCOIN tokens: ​4.081.632.600 LKS
- Total number of mined LKSCOIN tokens today: ​∽ 2.000.000.000 LKS
- From block 1 to block 40 (40 blocks in total), the payment reward is ​50.000.000 LKSCOIN/block;​ total mineable tokens in this phase: ​2.000.000.000 LKSCOIN
- From block 41 to block 8.040 (8000 blocks in total), the payment reward is ​10.000 LKSCOIN/block;​ total mineable tokens in this phase: ​80.000.000 LKSCOIN
- From block 8.041 to block 44.319 (36.280 blocks in total), the payment reward is ​45 LKSCOIN/block;​ total mineable tokens in this phase: ​1.632.000 LKSCOIN ​- ​because we want to prevent deflation of value in the first 6-10 months of LKSCOIN token existence, and because of the low mining difficulty, we have decided on the reward of 45 LKSCOIN tokens
- From block 44.320 and on (3.500.740 blocks in total), the payment reward is ​500 LKSCOIN/block (excluding 740 PowerBlocks*); total mineable tokens in this phase: 1.750.000.000 LKSCOIN from standard blocks and ​250.000.000 LKSCOIN from PowerBlocks.
*As mentioned in chapter 3.1. PowerBlock will pay out every 4.670 blocks (roughly every 8 days) and will reward from 100.000 to 1.000.000 LKSCOIN


We want to disclose it straight away, that our changes didn’t alter any security or other critical features, that Dash blockchain has to offer. Based on LKSCOIN needs, we only changed/improved these three things:

A. wehavehiddenPrivateSendfeature,​
B. weaddedaPowerBlockfunctionality,​
C. we redistributed a % of rewards PoW miners and Masternode operators get.

A. We think that Dash PrivateSend functionality is a service that still needs to improve on. From our point of view, in this state, it will always have one of these two problems. The first problem is, that “Coin mixing” used for anonymisation of transactions is not 100% secure (there are algorithms that can pinpoint the source transaction with tremendous accuracy1), and the second problem is, that if the transactions were 100% anonymous, they would be lucrative for money laundering, and we do not want LKSCOIN to be associated with it.

B. Dash blockchain has proposed something similar to PowerBlock functionality and called it a SuperBlock. However, Dash SuperBlocks are not used to incentivize masternodes or miners, but to incentivize network upgrade proposals, as the rewards are paid out only to the approved proposals.

At the LKS Foundation we wanted to think a step forward. It was proven through time, that blockchain networks that got truly decentralised and received massive adoption, with time also received true blockchain fans. These fans are eager for the network to thrive and they propose blockchain improvements with or without rewards.

At LKS Foundation we think that the most critical aspect of a successful network, a significant node number and large user base, are not considered in Dash SuperBlock strategy.
LKS Foundation has decided to implement PowerBlocks, which reward the PoW miners and Masternode operators, and thus incentivise new users to join the network, purchase new masternodes, and make the network stronger.
Below is the outline of the difference between Dash SuperBlock and LKSCOIN PowerBlock.

**Dash Superblock & LKSCOIN Superblock:**
(Occurs each ​16616 blocks, or roughly every ​30 days. Payment of proposal owners to predesignated payment addresses.)

**LKSCOIN PowerBlock:**
(Occurs each ​4670 blocks, or roughly every ​8 days. Payment: 20% to PoW miners, 80% to Masternode operators until block 614820, after this block the 10% of the reward starts for the LKS Project Treasury (future improvements) so the percent for PoW miners becomes 18% and for masternodes 72%).

C. We want LKSCOIN to be truly decentralized and we want LKSCOIN users to have a voice when it comes to voting for blockchain changes and improvements. We married the idea of masternodes who have voting ability Dash proposed, but we thought the percentages of rewards Dash uses for rewarding miners and masternodes is not incentivising enough for the blockchain to have a tendency to organically gravitate towards a more decentralised network.

**Dash reward percentages:**
(45% for PoW miners, 45% for masternode operators, 10% for the Dash Project Treasury DAO future improvements)
   
**LKSCOIN reward percentages:**
(20% for PoW miners, 80% for masternode operators until block 614820, after this block the 10% of the reward starts for the LKS Project Treasury (future improvements) so the percent for PoW miners becomes 18% and for masternodes 72%)

By lowering rewards for PoW miners to 18%, the miners work in loss, and there is an incentive to purchase and operate more masternodes. Purchasing more masternodes helps the network to be more equally distributed, more decentralised, harder and harder to attack with a 51% attack, and more green (PoW mining consumes a lot of electrical energy).
 