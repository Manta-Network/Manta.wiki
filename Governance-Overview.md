This is just my current intepretation of the Polkadot governance system. The document will most likely change as my understanding evolves.
I have drawn from the following resources:

### Video Resources
1. [Governance on Polkadot by Bill Laboon](https://www.youtube.com/watch?v=9B10wX9Mphc)
2. [Governance with FRAME](https://www.crowdcast.io/e/substrate-seminar/25) 
3. [Polkadot Decoded 2020: The Power of Polkadot’s On-Chain Governance & Treasury](https://www.youtube.com/watch?v=kc3BIUBX8AA) 
4. [Gavin Wood - A Walkthrough of Polkadot's Governance](https://www.youtube.com/watch?v=o8sAhDY6IyY) 


### Blog Resources
1. [Polkadot Governance](https://polkadot.network/polkadot-governance/)
2. [Kusama Governance](https://polkadot.network/kusama-rollout-and-governance/)
3. [Kusama Treasury](https://polkadot.network/blog/kusama-treasury-funds-seven-teams-in-seven-weeks/)

### Wiki Resources
1. [Learn Governance](https://wiki.polkadot.network/docs/learn-governance)
2. [Participate In Governance](https://wiki.polkadot.network/docs/maintain-guides-democracy)

### Code
1. [Substrate Node Runtime](https://github.com/paritytech/substrate/tree/master/bin/node/runtime)
2. [Polkadot + Kusama Runtime](https://github.com/paritytech/polkadot/tree/master/runtime)

### The high-level idea

The system wants to be governed by the majority of the stake in it. This is not a democractic 1 person 1 vote system. 
We have the concept of proposals that can be turned into a referenda and voted on in a stake weighted manner.
After these referenda are passed by a majority of the stake, they will be enacted autonomously with a delay period.
So we can see three distinct periods here:
1. **Launch Period** - when a proposal is proposed and turned into a referendum. 
2. **Voting Period** - the actual voting on the referendum by all the token holders.
3. **Enactment Period** - the period between the end of the voting and the actual exection. Necessary so stake holders can either prepare for the change or leave the system if they are not happy with it.

Now that we are familiar with the different periods let's go through the lifetime of a proposal.

### Launch Period

We mentioned this is the period where a proposal gets turned into a referendum. First we need to establish there are 2 ways to generate proposals:

1. **Public Token Holders** using the democracy pallet
2. **Council** using a pallet_collective instance

In both cases first a pre-image hash of the proposal is created. Once we have that let's walk through each of them separately:

1. Any public token holder can submit a pre-image hash as a proposal, which goes into the public proposal queue. This proposal can then be seconded (with more stake) by other users during the launch period. There can be multiple proposals but ultimately only one, with the most backing, will be pushed to referendum at the end of the period.
2. Council can submit their own proposals using pre-image hashes, aka external proposals, aka council motions. Once the motion is put to vote each councilor has one vote and there's a threshold that needs to be reached. If the motion passes it will be moved to the external proposal queue and it will wait to be bumped to referendum.

It's important to pause and mention that even though we have described two independent mechanisms to create proposals only 1 at a time will be pushed to be voted on as a referendum. The reason for having 1 referendum at a time is to avoid situations where we vote for 2 completely opposite actions and both passing. In order for things to be fair, the public token holders and council will rotate who gets to make the proposal each launch period. 

Both types of proposals can be cancelled during this period by the Technical Committee.

Furthermore It is possible to have instant or fast-tracked launch periods. In our runtime instant launch periods can happen when the technical committee unanimous. It can be fast-tracked with two-thirds of the technical committee agree.

### Voting Period

At this point things converge and the process is the same no matter how the referendum was created.
The majority of the stake needs to make a decision. No matter what, if 51% of the total stake votes on something it will be passed.
But in the case of low voting turnouts there's a mechanism called `Adaptive Quorum Biasing`, which will change the pass thresholds depending on vote participation. Most of the time with a bias towards not passing.

Adaptive Quorum Biasing is used only for referendums created from external proposals, meaning only proposals created by The Council. The type of AQB depends on the type of proposal that was initially submitted `external_proposal_default` or `external_proposal_majority`

This period can be fast-tracked similarly to how the Launch Period could be fast tracked. A unanimous Technical Committee can make it instant or if not unanimous but in agreement, they can drastically reduce it.

Finally referendums can be canceled during the voting period by the Council submitting and passing a motion. However referendums can only be cancelled once, and then can then be resubmitted.

### Enactment Period

At this point the system has autonomy and simply executes the passed referendum using `pallet_scheduler`. As we mentioned before the reason for the delay is for stake holders to either prepare for the change or leave the system if they are not ok with it.

This period can be fast-tracked similarly to how the Launch Period and Voting Period could be fast tracked. A unanimous Technical Committee can make it instant or if not unanimous but in agreement, then can drastically reduce it.