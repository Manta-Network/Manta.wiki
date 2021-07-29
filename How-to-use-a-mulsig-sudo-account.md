# How to use a mulsig sudo account

1. Create a mulsig account.
This mulsig account has 5 signatories with threshold 3.
![](https://i.imgur.com/XR56cDo.png)


2. Send some tokens to this account.
3. Reassign sudo right to this mulsig account.
![](https://i.imgur.com/ujTs3TC.png)

4. Now, use this account has sudo right. For instance, we can use this account for runtime upgrade.
![](https://i.imgur.com/SQVa07w.png)

This is the first time for signing this extrinsic with `Alice`. 
![](https://i.imgur.com/YxRqSdy.png)
Now yo can see the status of this mulsig account who has collected one signature.

Do it again with the same params with `Eve`.
![](https://i.imgur.com/uHvPee8.png)

Now, there're two accounts who has signed this extrinsc, but we need to collect three signatures to approve this extrinsic.
Do do it again.
![](https://i.imgur.com/6nVhDM2.png)

After last account signs this extrinsic, this transaction should be executed. Please check the spec_version should be bumped. And some events you can find at front-end.
![](https://i.imgur.com/aomz2Jh.png)

![](https://i.imgur.com/6lYu1wV.png)

![](https://i.imgur.com/yZV4A2g.png)
