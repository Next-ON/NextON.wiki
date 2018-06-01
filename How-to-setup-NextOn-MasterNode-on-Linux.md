1. Connect to your linux VPS server through ssh

2. Let’s make server updates:
`apt-get update -y && apt-get upgrade`
These commands will update server.

3. Now we can start  installation of additional programs that are required for a work. 
`apt-get install htop mc tmux nano -y`

4. After installation of the soft, lets run tmux to run the wallet and use it
`tmux`
![tmux view](https://lh5.googleusercontent.com/-GV6Rt_FwqVu7zY10gZhRTXqYloeb2-w55Zt5C6o8OHFPLxereTWfuDoBtCTtXoCLyXCqIBWDYzndqY-XERO7tPnYp_a_v8rxEf1Yi_QpJF63la-sZ_dgtO5wV1GY6CVu_DPhoTpCOlZ-_aj)

To split windows as on the picture above, press at the same time the keys:
   1. ctrl + b and after that  shift + 5 – screen split  vertically at  50%

   2.ctrl + b and after that shift + ‘ — screen split horizontally at 50%

   3.toggle between windows is made by pressing ctrl + b and using arrows to go the window you want


5. In upper right window lets run file manager htop
`htop`

6. Lets go to the bottom window and download our wallet from  repository:
`wget https://github.com/Next-ON/NextON/releases/download/0.0.1/Linux_X64.tar`

7. Now we need to unpack the archive with the wallet.
`tar -xzvf Linux_X64.tar`
![unpacked archive](https://lh4.googleusercontent.com/x1wK27irYfmCeAjqHrVmUpX1BwspLlX7S1OcHNNBExfbap1WO1C65asWv0T_FFKv-tTiokg1UnZRT-nziGy5Oy_qoRyTzHPNR1Kpj4miAzeiUGFnCVq4uH0GNw4NBhcAji31IHqB7fz1_xuQ)

8. After unpacking, lets go to the folder with the wallet.
`cd Linux_X64`
And launch our wallet
`./nxtond`
![Opened a wallet](https://lh4.googleusercontent.com/qOzFgGFrYZqIc4LtYrOjgOoHD2eSuxKHhN469zHERg8fGoSBz5WYC74c9zuyzdbX2f_XMbpaH4cvuWUrbHM0lbzw2eeQsYENarlQL2tidl7DSWC-fbB3asJ5giI5EjfFVRTvYMsR0YqL0eTF)

9. Wallet is informing that you need to create  user`s RPC and password, lets move to left window by pressing `ctrl + b` and using left arrow `←`,

10. After that you need to open the configuration file for editing  
`nano /root/.NXTON/nxton.conf`
![Nano editor](https://lh5.googleusercontent.com/DMS5HM5xAGy6QUDIq0Ge2ix5eKEQ4pvmqycbl5JOuh48rVoXr1LfN0wb9NXH1Sm_M5xV8yQmBZcnVHhWLQwDjo5Kakds1yWgVl1uIzJ951e0dO67smK7WylcR_iPRaqgFcdhtRdU2MpdcxUe)

11. After you filled the data about the user and the password you need to save opened file by pressing `ctrl + x` then `y` then `enter`

12. After saving configuration file lets go to the right window by pressing `ctrl + b` and then arrow right `→`. 

13. Then again fill the command  `./nxtond`, and wallet is launched.

14. Go back to the left window  `ctrl + b` and then arrow left `←`.

15. We need to understand that the wallet has launched and synchronized with the network, enter the command that will show the number of synchronized blocks.

Go to the folder with the wallet
`cd /root/Linux_X64`

And enter command
`./nxton-cli getblockcount`

16. After that we will see that the wallet has already synchronized.
Now we need to create the wallet for getting rewards, we will send  there our deposit 50000 for the masternode

`./nxtoc-cli getnewaddress MN1`
![Generate MN address](https://lh5.googleusercontent.com/vpWM_EbkJCyAq49EqxG3P7yJrilsFKiNVzODA8rBSeZIpJnhdt6mIwSILOPx3vfZecBTLoM1-NaOakejsaDmHDwtRwYeGQsKWhFHC6LRbv3a4PFgIRnsvFwIg__zyZObMIntDpa64GsKeleH)

17. Then we will get the generated number of the wallet, where we should send a deposit required by the masternode `50000 NXTON`
After sending NXTON coins, we need to wait 6 new blocks for the transaction to be confirmed by the network.

18. Let’s check the balance
`./nxton-cli getbalnce`
![Balance check](https://lh3.googleusercontent.com/0N55tDCdWjbgHi59m68sh8wZOQ4pj2HF4KV8GHJvckvVoDf1XYkaECOFhNbOp-fgR_sfptfLLKC2TKqA5u77OZdKh_lkyZ_fJu22wimzkG6Ab6lDRaogYv8bawV4xni_JzbhTPxAM_x3hleE)

19. We see that the balance is updated, we recommend to send a little bit more than 50000, for example 50001, as a fee will be charged for the transaction. Now you need to send the funds to the wallet that was previously generated

`./nxton-cli sendtoaddress your wallet number 50000`

After that you will get the transaction hash

![Transaction hash](https://lh5.googleusercontent.com/-B92mk3ACJKmywF1VBrob-ZJ4BDY3gly0qkNUidaFsrn2nIf8tZVPifrzvqgJTrDT0SCps_geMSM4IQuDeMxmfDNCt_lT47WfPHOO24YHyekhHhytfU9TRrjqcBvGssKVaN8m_2CIGyq9gD1)

20. You need to save it because we will use it in the future.
Now you need to wait 20 blocks for the transaction to be confirmed, after that, continue configuration

21. Now we need to generate a private key for the masternode:
`./nxton-cli masternode genkey`

22. Then we get our private key, copy it and save in the notepad
Now we need to get a full transaction hash:
`./nxton-cli masternode outputs`

![MN output](https://lh3.googleusercontent.com/7kSxNVVDbIqteIJ4BBp9j36n5zN8dILREzD-Vh5AzoYzTTfhbgrn9Ve7O2yjMK0VqlAt1GrE2l_WZCP38p4F0fjslpq7C9aSzIvTVYXZyK7u1rtwH5mKSisID_0FATRmZRjVcssGIlhY2cJp)

23. We copy this number and add to our transaction that we saved before.

24. Now we need to prepare configuration of the wallet for launching a master node.

25. Open configuration file of the wallet:

`nano /root/.NXTON/nxton.conf`

After our user RPC add these data:
`port=32698`
`rpcallowip=127.0.0.1`
`daemon=1`
`listen=1`
`server=1`
`masternode=1`
`externalip=ip of the masternode:32698`
`masternodeaddr=ip of the masternode:32698`
`masternodeprivkey= private key generated by command masternode genkey`

26. After that you need to edit configuration file of the masternode:
`nano /root/.NXTON/masternode.conf`

27. We add the line at the end of the opened file
`mn1 masternode ip :32698 masternode private key and transaction hash with number 1 or o at the end space-separated`

For example 
`mn1 109.234.37.132:32698 88oQLmMyu5FX8BDGWNjtDEmbqArmmcqRKiBRXeVqnvT64SMj6xC 801f3b5e59ade8937df64e24bcc61b9e89fa401e3cbd9b4c779c445d6c24e0a3 0`

28. After you have added the configurations you need to turn off the launched wallet
`./nxton-cli stop`

29. Then launch the wallet:
`./nxtond`

30. As you have launched the wallet, wait 10-15 minutes for the wallet synchronizing with the other masternodes, after that you may launch the masternode:

`./nxton-cli startmasternode "alias" "0" "mn1"`

31. Congratulations, masternode is launched, let it bring a great income.

Stay with us. Soon, we plan to make the installation of MN in 1 click