## 1. Log in PSC. 

Please note that the account you should use is your PSC account, not your XSEDE account that uses port 2222. Below is an example with username = 'yuke'
![image](https://user-images.githubusercontent.com/8482358/79353217-c59ba800-7f08-11ea-8545-a1c364c9aed1.png)

## 2. Interact with a GPU node on PSC
Command: '''interact -A bi561ip -p DBMI-GPU --gres=gpu:titan-xp:1 -t 8:00:00'''

## 1. Interacting with a GPU node in PSC

'''
interact -A bi561ip -p DBMI-GPU --gres=gpu:titan-xp:1 -t 8:00:00
'''

Assume we get a GPU location at dgpu003

## 2. Building a double tunnel from the local machine to the remote GPU nodes

Open another terminal on your local machine and do the following:

'''
ssh -L localhost:9996:localhost:9995 username@pghbio.bridges.psc.edu
'''

‘’‘
ssh -L localhost:9995:localhost:22 dgpu003
’‘’

## 3. Setting Pycharm

For macos, go to the Preferences:Project: Project Interpreter: 

Click the 'gear' icon and then 'add ...'

In the left menu bar choose 'SSH Interpreter' and then choose the 'New server configuration'

Host: localhost; Port 9996 (be consistent with the port as the one above)
Username: 'your psc user name'

Then go to the following pop window type your psc password.

Done!

Be careful when you configure the remote projection folder and the local folder dir.
