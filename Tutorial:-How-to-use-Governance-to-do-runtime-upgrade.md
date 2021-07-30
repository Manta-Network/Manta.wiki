1. Start a dev substrate chain as an experiment environment.

2. Go to Page `Governance` -`Democracy`, and submit a new preimage. Do this the same when we try in https://github.com/Manta-Network/Manta/wiki/How-to-do-runtime-upgrade-for-calamari. Update the wasm file here

![](https://i.imgur.com/nGELZiP.png)


3. Go the block explore, find the successful preimage submission. Copy the hash for the next step

![](https://i.imgur.com/M6zdLGU.png)

4. Submit a proposal for a runtime upgrade. Copy the hash code in there.

![](https://i.imgur.com/pnZjD9o.png)

5. You will see the proposal under the box. Click `Seconds` button to second this proposal. This will elevate his priority to be dealt with by the committee sooner.

![](https://i.imgur.com/yUy8KnO.png)

6. Wait for this launch period to end, you can change this time parameter in the code here:  `substrate/bin/node/runtime/src/lib.rs`. 
Then our proposal will go into referenda. Then you can vote for it. 

![](https://i.imgur.com/yjHdkoi.png)

Any super user's vote will go directly through the proposal. Vote for it and then you will see it:

![](https://i.imgur.com/vjQueCw.png)

7. Democracy use `pallet-schedule` to do runtime upgrade. In activate part, you can see how long this preimage will be executed. After this vote end, you can see this proposal on the dispatch page. 

![](https://i.imgur.com/07TPB06.png)

Wait for a long time and you will see the runtime upgrade successfully.

![](https://i.imgur.com/6ZdwlvQ.png)

![](https://i.imgur.com/XP2FneD.png)
